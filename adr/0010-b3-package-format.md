# ADR-0010: `.b3` package format

**Status:** Accepted  
**Date:** 2026-05-21

## Context

Plugins need a portable, verifiable, distributable format. The format must support
integrity verification, clean uninstall, incremental updates, and a clear security
boundary between what a package can declare and what the system will actually do.

Several approaches were considered:

- **Shell scripts** (`install.sh`, `update.sh`): the current POC approach, fine for
  manual use but an unbounded attack surface - an install script can do anything the
  running user can do. Cannot be audited at install time; user has no visibility into
  what will happen before it happens.

- **Two-file model (signed integrity manifest + separate descriptor JSON)**: initially
  considered to give the integrity manifest a narrow, tamper-evident scope. Rejected
  because it creates a sync problem (two sources of truth) and adds complexity with no
  real benefit - a single signed file covers both concerns.

- **Encrypted manifest**: considered as a way to guard the file list against tampering.
  Rejected. Encryption hides content from the user and from auditors. A public package
  system wants everyone to be able to inspect what a package declares. Signing provides
  integrity and provenance; encryption would prevent the inspection that makes trust
  possible.

- **Single signed declarative manifest**: one file, signed, containing all declarations.
  The daemon validates and executes them. Packages declare; the daemon acts. Selected.

## Decision

A Bespok3d package is a zip archive with the `.b3` extension containing:

```text
my-plugin.b3
├── manifest.json        ← single source of truth: metadata + declarations + checksums
├── manifest.json.sig    ← detached GPG signature over manifest.json
└── files/
    └── ...              ← all plugin files, organized by convention
```

**The manifest** (`manifest.json`) contains everything in one signed envelope:

- Package identity and metadata
- What the package provides, depends on, and conflicts with
- What hardware capabilities the target printer must have
- What configuration variables the user must supply before install
- What permissions (daemon capabilities) the package requires
- What the daemon should do to install it (symlinks, dirs, patches)
- A sha256 checksum for every file in `files/`

The manifest is GPG-signed with a detached signature (`manifest.json.sig`). Verification
is: `gpg --verify manifest.json.sig manifest.json`. No encryption; the manifest is
readable by anyone.

**Declarative-only.** There are no `install.sh`, `update.sh`, or `uninstall.sh` files
inside the package. The daemon implements all install, update, and uninstall operations.
What the daemon can do defines the attack surface, not what an arbitrary script chooses
to do. Packages declare intent; the daemon acts within its defined capability surface.

**Capability-based permissions.** The package declares a `permissions` array listing
named capabilities it requires. Before installing, the client shows the user exactly
what the package will touch, derived from these declarations. The user confirms before
anything happens. This is the security UX contract.

The defined permission surface:

| Permission | What the daemon does |
| --- | --- |
| `klipper.extra` | Deploy files to `$KLIPPER_EXTRAS`, create symlinks |
| `moonraker.component` | Deploy files to `$MOONRAKER_COMPONENTS` |
| `nginx.location` | Drop `.conf` in `$BESPOK3D/etc/nginx/locations/` |
| `init.autostart` | Create symlink in `$BESPOK3D/etc/init.d/autostart/` |
| `init.service` | Register in `$BESPOK3D/etc/init.d/` (manual start only) |
| `patches.klipper_cfg` | Add/remove an `[include]` line in `$PRINTER_CFG` |
| `patches.moonraker_cfg` | Add/remove a section in `$MOONRAKER_CFG` |

**Patches.** A patch entry declares a target file and a `.patch` file (unified diff
format) to apply to it. The manifest records the pre-patch checksum of the target file
so the daemon can detect conflicts and cleanly reverse the patch on uninstall.

**File integrity.** Every file in `files/` has a sha256 entry in the manifest. The
daemon verifies checksums before installing anything and after extracting. This enables:

- Install-time integrity verification
- Incremental updates (only transfer files whose checksum changed)
- Clean uninstall (manifest is the complete list of owned files)

## Consequences

- No install-time script execution - the daemon's capability surface is the security
  boundary, not the package author's judgment
- Users see a clear list of what a package will touch before confirming
- Packages are auditable: anyone can inspect a `.b3` without installing it
- The daemon must implement all operations that packages can declare - new capabilities
  require a daemon release, not a package escape hatch; this is intentional
- Plugin authors must work within the declared capability surface; workarounds that
  require arbitrary script execution are not supported by design
- Patches can express any transformation against any target file; the attack surface is
  equivalent to Klipper extras (both allow arbitrary code), so restricting patches
  offers no real security benefit and only burdens plugin authors
