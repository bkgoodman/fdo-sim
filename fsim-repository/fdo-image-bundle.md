# FDO OS Image Bundle (`fdo-image.yaml`)

Status: draft (2026-12-07)

## Purpose

An *OS image bundle* is everything an Owner (management plane) needs to install an operating
system on a device during FDO onboarding: the installer image the device boots (delivered with
`fdo.bmo`), the install media, a default install configuration, extra files for the installer, and
presentation data such as an icon. The bundle is produced by whoever provides the installer
(ideally the OS vendor) and consumed by any Owner.

The bundle lets an Owner install the OS **without knowing anything about the OS**: the manifest
says which file goes to the device by which FSIM, under which MIME type and in which order. What a
file *means* (a kickstart, an autoinstall file, a package, an ISO) is the installer's business; the
Owner only delivers it. OS-specific behaviour (applying packages, keys, configs) lives in the
installer image, never in the Owner.

## Bundle

A bundle is a ZIP archive with `fdo-image.yaml` at its root and the files it lists, at the paths it
lists. An Owner MAY also accept the manifest and the files separately (e.g. uploaded one by one).
Paths are relative, use `/`, and MUST NOT contain `..` or start with `/`.

## Manifest

```yaml
format_version: 1                 # this document; see Extensibility
name: fedora-44-server            # identifier: letters, digits, . _ -
version: "1.0"                    # version of the bundle (not of the OS)
os:
  family: fedora                  # lower-case family used to match packages (ubuntu, fedora, opensuse, sles, windows, ...)
  name: Fedora Linux Server       # display name
  version: "44"
  vendor: Fedora Project
arch: amd64                       # CPU architecture of the device: amd64, arm64, ...
description: Fedora 44 Server, unattended install via kickstart
requires: []                      # features the Owner MUST support to use this bundle (see Extensibility)
files:
  - path: fedora-44-server-dvd-fdo.efi
    role: boot
    mime: application/efi       # fdo.bmo image_type
  - path: Fedora-Server-dvd-x86_64-44.iso
    role: media
  - path: kickstart.ks
    role: config
    editable: true                # the Owner MAY let its operator edit it before delivery
    description: Default kickstart (partitioning, base packages)
  - path: icon.svg
    role: icon
mime:                             # file name pattern -> MIME type, for files without `mime`
  "*.efi": application/x-uefi-image
  "*.iso": application/x-iso9660-image
  "*.ks": application/vnd.fedora.kickstart
```

### Top-level fields

| Field | Req. | Meaning |
|---|---|---|
| `format_version` | yes | Integer; `1` for this document. |
| `name`, `version` | yes | Identify the bundle; an Owner MAY refuse a second bundle with the same pair. |
| `os.family` | yes | Lower-case OS family. Owners match per-device packages to images by `os.family` and `arch`. |
| `os.name`, `os.version`, `os.vendor` | no | Display. |
| `arch` | yes | CPU architecture the installer and OS run on. |
| `description` | no | Display. |
| `requires` | no | List of feature names (see Extensibility). Default empty. |
| `files` | yes | Ordered list of files (below). |
| `mime` | no | Map of file name pattern (`*` and `?` wildcards, case-insensitive) to MIME type. |

### Files

| Field | Req. | Meaning |
|---|---|---|
| `path` | yes | Path in the bundle. |
| `role` | yes | `boot`, `media`, `config`, `payload`, `icon`; `package` in package manifests (below). |
| `mime` | no | MIME type sent to the device: for `boot`, the `fdo.bmo` `image_type`; for files delivered by `fdo.payload`, the payload MIME type. Default: the first matching `mime` pattern; then, for `boot` only, `application/efi`. A delivered file with no MIME type is an error. |
| `delivery` | no | Delivery methods in order of preference (below). Default: `[bmo]` for `boot`, `[payload]` for `media`, `config`, `payload`. |
| `editable` | no | `config` only: the Owner MAY offer the file for editing (default false). |
| `template` | no | The file contains setting placeholders the Owner fills in before delivery (see [Settings](#settings-placeholders)). Default: true for `config`, false otherwise. |
| `sha256` | no | Hex SHA-256 of the file; if present the Owner MUST check it on import. |
| `description` | no | Display. |

Roles:

| Role | Count | Delivered | Meaning |
|---|---|---|---|
| `boot` | exactly 1 | `fdo.bmo`, before everything else | The image `fdo.bmo` delivers in phase 1: what the device's firmware boots, flashes or writes, as its `mime` (the `fdo.bmo` `image_type`) says. E.g. a UEFI application (UKI, WinPE stub: `application/efi`), a bootable ISO or raw disk image, or device firmware (`application/vnd.fdo.firmware-image`). See `fdo.bmo.md` §Supported Image Types. `uki` is accepted as an alias. |
| `media` | 0..1 | yes | The install media (ISO, WIM, ...). |
| `config` | 0..1 | yes | The primary install configuration; the one an Owner shows in its UI. |
| `payload` | 0..n | yes | Any other file for the installer, delivered as-is under its MIME type. |
| `icon` | 0..1 | never | SVG (preferred) or PNG, at most 1 MiB, square. |
| `package` | 1 | yes | Package manifests only (see Per-device packages): a native OS package for the installed system. |

Delivery order is the order of `files`, with the `boot` file first. Per-device additions (packages,
credentials) chosen by the Owner come after the bundle's files; they are not part of the bundle.
The installer decides what to do with each file; files it does not understand are refused with
an error result (fdo.payload), which the Owner reports.

### Delivery methods

`delivery` lists the ways the installer in this bundle can receive the file, most preferred
first. The Owner uses the **first method it supports**; if it supports none, it MUST NOT use the
bundle (it MUST NOT fall back to a method that is not listed). An entry is a method name or a map
with `method` and method-specific fields.

Defined methods:

| Method | Meaning |
|---|---|
| `bmo` | The file is sent with `fdo.bmo` (inline). |
| `payload` | The file is sent with `fdo.payload` under its MIME type. |

| `nbd` | The Owner serves the file read-only over NBD (with a dm-verity hash tree) and sends the installer an `application/vnd.fdo.nbd-media+json` descriptor via `fdo.payload` in its place: `fdo-delivery-nbd.md`. |

Listing several methods states the installer's preference; listing one makes it required (e.g. a
device too small to receive the whole media inline lists only `nbd`). An Owner that supports more
than one of the listed methods SHOULD let its operator choose per device (e.g. `payload` when the
device cannot reach the NBD server) and SHOULD show which methods a bundle supports.

Reserved names, to be specified separately: `url` (the installer
fetches the file from a URL the Owner sends, verified by hash), `meta` (an Owner- or vendor-signed
meta-payload pointing at the content, as in `fdo.bmo` meta delivery). A method that needs the
Owner to send extra information names that information's MIME type, e.g.:

```yaml
  - path: SLES-16.1-Full-x86_64-GM.install.iso
    role: media
    delivery:
      - method: nbd
        descriptor_mime: application/vnd.fdo.nbd-media+json   # sent via fdo.payload, generated by the Owner
        verity: required
      - payload                                               # this installer also takes the ISO inline
```

### Extensibility

- **Unknown fields are ignored.** Fields defined by later versions of this document, or by vendors,
  MUST be ignored by an Owner that does not know them. Vendor fields SHOULD be prefixed `x-`
  (e.g. `x-example-cloud: {...}`).
- **Features an Owner must understand go in `requires`.** If a bundle needs Owner behaviour that an
  Owner ignoring unknown fields would get wrong, it lists a feature name in `requires`; an Owner
  MUST refuse a bundle that requires a feature it does not support. Delivery methods are features
  too: a bundle whose only `delivery` for a file is `nbd` needs no `requires` entry, because the
  delivery rule above already refuses it.
- **New roles** are added by later versions of this document; an Owner MUST refuse a bundle with a
  role it does not know (a file whose role is unknown cannot be handled safely).
- **`format_version`** increases only for changes that old Owners would get wrong despite the rules
  above; an Owner MUST refuse a `format_version` it does not support.

## Settings (placeholders)

An install configuration is OS-specific (kickstart, autoinstall, Agama, unattend, ...), but the
settings an operator usually wants to change are not. A bundle's `config` (and any file with
`template: true`) can mark them with **placeholders**; the Owner fills them in per device before it
delivers the file, so an operator sets "hostname" the same way for every OS and the values stay with
the device when its OS changes. The device and installer see an ordinary config file.

### Syntax

```
{{key}}                         value required (no default)
{{key|default}}                 default used when the device has no value
{{key|default|opt1|opt2|...}}   value must be one of the options; default (if any) is one of them
{{key||opt1|opt2}}              one of the options, no default: the operator must choose
```

- `key`: lower case, `[a-z][a-z0-9_.-]*`; the standard names below, or `x-<name>` for others.
- Segments are separated by `|` and trimmed of surrounding white space. A default or option cannot
  contain `|`, `{` or `}`.
- A key may appear several times; the first occurrence defines its default and options, the others
  are filled in with the same value.
- Text that is not a placeholder is never changed. `{{ssh_authorized_keys}}` is not a setting (an
  Owner MAY fill it with the device's authorized keys for configs that list them; keys are normally
  delivered by fdo.credentials).

### Owner rules

- Value: the device's value for the key, else the default. A placeholder with neither MUST NOT be
  delivered: the Owner asks its operator for a value (or refuses the assignment).
- How the Owner arrives at a device's value is its own business (not visible to the device). For
  example, an Owner MAY keep owner-wide defaults that apply to devices without a value of their
  own, and MAY derive values from what it knows about the device (e.g. a host name pattern
  `edge-{serial}` filled with the serial number from the ownership voucher). Such a value is
  validated like any other once derived; a default the placeholder's options do not include does
  not apply (the placeholder's own default does).
- The Owner MUST validate a value before filling it in: against the options when the placeholder has
  options, else against the rules of a standard name, else as plain text limited to
  `[A-Za-z0-9 ._:/@+,=-]`.
- The Owner MUST escape the value for the file's syntax, known from its MIME type: JSON (`+json`):
  JSON string escaping (placeholders sit inside strings); XML (`+xml`): XML character escaping; other
  types: no escaping (the validation above keeps values safe).
- Settings are per device and SHOULD be kept when the device's OS assignment changes; keys the new
  image does not use are kept and ignored.
- Settings are not secrets: passwords, keys and tokens are delivered with fdo.credentials.

### Standard setting names

| Key | Meaning | Value | Example |
|---|---|---|---|
| `hostname` | Host name of the installed system | RFC 1123 host name or FQDN | `edge-07` |
| `timezone` | Time zone | IANA time zone name | `America/New_York` |
| `locale` | Regional formats and character encoding | POSIX locale | `en_US.UTF-8` |
| `language` | User interface language | ISO 639[-3166] | `en_US` |
| `keyboard` | Keyboard layout (console / installer) | layout name as the installer expects it | `us` |
| `ntp-server` | Time source | host name or IP address | `pool.ntp.org` |

A bundle author uses these names where they fit, so that a value set once applies to every OS. Where
an installer needs a different form (e.g. Windows time zone names), the bundle author uses an `x-`
key with options rather than overloading a standard name.

Example (Agama profile):

```json
"localization": { "language": "{{locale|en_US.UTF-8}}", "keyboard": "{{keyboard|us|us|gb|de|fr}}",
                  "timezone": "{{timezone|UTC}}" },
"hostname": { "static": "{{hostname|fdo-installed}}" }
```

## Examples

Windows (install image is a WIM, config is an unattend file):

```yaml
format_version: 1
name: windows-server-2025
version: "1.0"
os: { family: windows, name: Windows Server 2025 Standard (Core), version: "2025", vendor: Microsoft }
arch: amd64
files:
  - { path: windows-server-2025-fdo.efi, role: boot, mime: application/efi }
  - { path: windows-server-2025-standard-core.wim, role: media, mime: application/vnd.microsoft.wim }
  - { path: unattend.xml, role: config, editable: true, mime: application/vnd.microsoft.unattend+xml }
  - { path: icon.svg, role: icon }
```

Ubuntu with an extra bundle for the installer (e.g. an apt repository snapshot):

```yaml
format_version: 1
name: ubuntu-26.04.1-ros2-lyrical
version: "1.0"
os: { family: ubuntu, name: Ubuntu 26.04.1 LTS + ROS 2 Lyrical, version: "26.04.1", vendor: Canonical }
arch: amd64
files:
  - { path: ubuntu-26.04.1-ros2-lyrical-fdo.efi, role: boot, mime: application/efi }
  - { path: ubuntu-26.04.1-live-server-amd64.iso, role: media }
  - { path: autoinstall-ros2.yaml, role: config, editable: true, mime: application/vnd.canonical.autoinstall+yaml }
  - { path: ros2-lyrical-apt-bundle.tar, role: payload, mime: application/vnd.ros2.apt-bundle+tar }
  - { path: icon.svg, role: icon }
```

Embedded device whose phase 1 is a firmware update (no OS installer):

```yaml
format_version: 1
name: acme-gw200-firmware
version: "4.2.1"
os: {family: acme-gw, name: ACME GW200 firmware, version: "4.2.1", vendor: ACME}
arch: arm64
files:
  - {path: gw200-4.2.1.fw, role: boot, mime: application/vnd.fdo.firmware-image}
  - {path: gw200-defaults.json, role: config, editable: true, mime: application/vnd.acme.gw-config+json}
```

## Per-device packages (not part of a bundle)

Packages an Owner adds per device (e.g. a management agent) are described the same way, as a
manifest with one file of role `package`:

```yaml
format_version: 1
name: dap-agent
version: 0.1.2
os: { family: fedora }
arch: amd64
files:
  - { path: dap-agent-0.1.2-1.x86_64.rpm, role: package, mime: application/x-rpm }
```

The Owner offers a package for a device whose image has the same `os.family` and `arch` (a package
without `os.family` or `arch` fits any) and sends it with `fdo.payload` after the image's files.
