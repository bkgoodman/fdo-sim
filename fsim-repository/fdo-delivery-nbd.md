# Delivery method `nbd`: install media over a network block device

Status: draft (2026-12-08). Delivery method for OS image bundles (`fdo-image-bundle.md`).
Reference implementation: fdo-uki-build SLES 16.1 installer (`rootfs-sles/`, `README-SLES.md`).

## Why

`payload` delivery streams the whole install media through the FDO session before the install
starts. `nbd` lets the installer read the media **on demand** from a read-only network block
device served by the Owner: only the blocks the installer needs travel (SLES 16.1: about 1.3 GiB
of a 12.7 GB ISO), the install starts at once, and the device needs no RAM or disk to hold the
whole image. An installer may therefore prefer `nbd` (speed) or require it (small devices); an
Owner may be unable to offer it (no route from the device to an NBD server, policy).

Integrity does not depend on the NBD server or the network: every block is checked when it is
read, against a dm-verity hash tree whose root hash the device receives inside the authenticated,
encrypted TO2 session.

## In the bundle manifest

```yaml
files:
  - path: SLES-16.1-Full-x86_64-GM.install.iso
    role: media
    mime: application/x-iso9660-image
    delivery:
      - method: nbd
        verity: required            # required (default) | optional
        verity_tree: SLES-16.1.verity   # optional: hash tree shipped in the bundle (path)
        root_hash: "d4762bbd...f4f"     # with verity_tree: hex root hash
        salt: "4f96fdcb...5ae"          # with verity_tree: hex salt ("-" = none)
        hash_alg: sha256                # with verity_tree (default sha256)
        data_block_size: 2048           # with verity_tree (default 4096)
        hash_block_size: 4096           # with verity_tree (default 4096)
      - payload                     # omit to make nbd required
```

- The order of `delivery` is the installer's preference. Listing only `nbd` means the installer
  **requires** NBD; an Owner that cannot provide it MUST NOT use the bundle for that device.
- `verity: required` (the default) means the installer refuses media without dm-verity. An installer
  SHOULD NOT accept `optional`.
- If the bundle ships `verity_tree` with `root_hash` and `salt`, the root hash comes from the bundle's
  author (e.g. the OS vendor) and the Owner MUST use it unchanged. Otherwise the Owner computes the
  tree over the media itself (`veritysetup format --no-superblock`), which roots trust in the Owner.
  The `verity_tree` file is not delivered by itself; it is served as the hash export.
- The verity data block size is the sector size of the verified device: for ISO 9660 media it MUST
  be 2048 (a 4096-byte data block size makes the media unmountable).

## Owner responsibilities

When it chooses `nbd` for a file, the Owner:

1. Serves the file and its hash tree **read-only** as two named exports of one NBD server reachable
   from the device (the media export, and a hash export).
2. Sends the device, **in place of the file** (same position in the delivery order), an
   `fdo.payload` with MIME type `application/vnd.fdo.nbd-media+json` and the descriptor below.
3. Keeps the exports available until the install has finished (the installer reads blocks for the
   whole install, and again after a retry).

The Owner SHOULD let its operator choose among the methods the bundle lists that the Owner
supports (e.g. `payload` for a device that cannot reach the NBD server), and SHOULD show which
methods a bundle supports and which one a device will get.

## Descriptor (`application/vnd.fdo.nbd-media+json`)

```json
{
  "server": "192.0.2.10",
  "port": 10809,
  "export": "sles-16.1",
  "verity": {
    "hash_export": "sles-16.1-verity",
    "hash_alg": "sha256",
    "data_block_size": 2048,
    "hash_block_size": 4096,
    "data_blocks": 6212096,
    "hash_size": 200359936,
    "root_hash": "<hex>",
    "salt": "<hex>"
  }
}
```

| Field | Req. | Meaning |
|---|---|---|
| `server` | yes | Host name or address of the NBD server, as reachable from the device. |
| `port` | no | TCP port, default 10809. |
| `export` | yes | Export name of the media. |
| `verity.hash_export` | yes* | Export name of the hash tree (same server). |
| `verity.hash_alg` | yes* | Hash algorithm of the tree (`sha256`). |
| `verity.data_block_size`, `verity.hash_block_size` | yes* | Block sizes in bytes. |
| `verity.data_blocks` | yes* | Number of data blocks; the media export MUST be exactly `data_blocks × data_block_size` bytes. |
| `verity.hash_size` | yes* | Size in bytes of the hash export. |
| `verity.root_hash` | yes* | Hex root hash. |
| `verity.salt` | yes* | Hex salt, `-` for none. |

\* required when `verity` is present; `verity` is required unless the bundle said `verity: optional`.

The device MUST reject a descriptor with unknown keys, wrong types or sizes, or (when verity is
required) without `verity`: a descriptor cannot downgrade the installer's own policy. New fields
come with a new version of this document and the bundle declaring support for them (e.g. a future
`tls` block for NBD over TLS).

## Device (installer) responsibilities

- Attach both exports read-only (`nbd-client -N <export>`), with no partition scanning on the
  unverified device; check the export sizes against the descriptor.
- Stack dm-verity over them (`dmsetup create ... verity 1 <data> <hash> <data_block_size>
  <hash_block_size> <data_blocks> 0 <hash_alg> <root_hash> <salt>`) and use only the verified device
  for the install. A block that does not verify is a read error, never data.
- Never fall back to an unverified device or to another delivery method on its own. On failure
  (server unreachable, verification error) report the failure to the Owner and retry or wait for a
  new onboarding, as the installer's error handling defines.

## Security notes

- The descriptor is trusted because it arrives inside TO2 from the authenticated Owner; the NBD
  server, the network and the stored files are not trusted.
- NBD without TLS exposes the media content to the network (confidentiality, not integrity). Media
  that is not public needs a transport that protects it (a future `tls` option) or a protected
  network.
