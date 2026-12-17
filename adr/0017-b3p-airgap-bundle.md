# ADR-0017: `.b3p` airgap bundle format

**Status:** Accepted  
**Date:** 2026-05-21

## Context

Installing plugins requires the client app to be on the same network as the printer.
This is fine for most users, but two cases need offline installation:

- **True airgap:** a printer in a production environment that is deliberately not
  networked, or a user who prefers to keep their printer off the internet entirely
- **Fleet pre-provisioning:** a farm operator who wants to prepare a USB stick that
  installs the same plugin set on every printer without having to use the Bespok3d app
  for any reason. When the app is available it can provision an entire fleet with a
  single button - the USB path is for when it cannot be, or when the operator prefers it

Both cases need the same thing: a self-contained artifact that carries everything the
daemon needs to install one or more packages, including pre-answered configuration, and
that the daemon can verify without a network call.

## Decision

A `.b3p` (Bespok3d Package Bundle) is a zip archive prepared by the client app:

```text
bundle.b3p
├── bundle.json        ← manifest: packages, hashes, config answers, optional target
├── bundle.json.sig    ← signed by the user's key
└── packages/
    ├── spoolman-1.2.3.b3
    ├── rfid-ntag-1.0.0.b3
    └── ...
```

`bundle.json`:

```json
{
  "created_by": "USER_GPG_FINGERPRINT",
  "for_printer": "PRINTER_GPG_FINGERPRINT",
  "target_adapter": "snapmaker-u1",
  "packages": [
    {
      "name": "spoolman",
      "version": "1.2.3",
      "file": "packages/spoolman-1.2.3.b3",
      "sha256": "..."
    }
  ],
  "expires_at": "2026-12-31T00:00:00Z",
  "config": {
    "spoolman": {
      "SPOOLMAN_IP": "192.168.1.10",
      "SPOOLMAN_PORT": "7912"
    }
  }
}
```

**`for_printer` is optional.** If present, the daemon rejects the bundle if its own
key fingerprint does not match - useful when a bundle is prepared for a specific printer
and should not install on others. If absent, any daemon whose ACL contains the signing
key will accept and install the bundle. This is the right default for fleet use: one
USB stick, many printers, same result.

**`expires_at` is optional.** If present, the daemon rejects the bundle after this
timestamp. Useful for fleet operators who want to ensure outdated bundles cannot be
inadvertently installed from a stale USB stick. If absent, the bundle does not expire.

**Bundles must be self-contained.** Every package in the bundle - including all
transitive dependencies - must be included in the `packages/` directory. In airgap
mode there is no network fallback. The client app resolves the full dependency graph
before bundling and includes every required package. The daemon rejects a bundle where
a declared dependency is neither in the bundle nor already installed on the printer.

**Install flow on the printer:**

1. udev detects USB insertion and notifies the daemon
2. Daemon scans for `.b3p` files on the USB volume
3. For each bundle found:
   a. Verifies `bundle.json.sig` against its ACL - rejects if the signing key is not
      authorized
   b. If `for_printer` is set, checks it matches the printer's own key fingerprint -
      rejects if not
   c. Verifies sha256 of every `.b3` in `packages/` against `bundle.json`
   d. Resolves install order from dependency declarations in each package's manifest
   e. Installs each package using config values from `bundle.json`
4. Logs the result; optionally writes a `bundle-result.json` back to the USB volume
   so the operator knows what happened without needing a display

**The config block** contains all variables the packages declare as `required`. The
client app collects these before bundling - the user answers all install-time questions
in the app, and the daemon installs unattended. There is nothing interactive on the
printer side.

**Recovery bundles.** A `.b3p` bundle with a specific purpose: re-enrolling after the
main client key is lost. The client app offers "Create recovery bundle" during
enrollment (prominently, not buried in settings). At that point the user still holds
their main key M, so they can sign the bundle. The bundle carries a recovery keypair R
and instructs the daemon to add R to its ACL.

`bundle.json` for a recovery bundle:

```json
{
  "created_by": "MAIN_KEY_FINGERPRINT",
  "bundle_type": "recovery",
  "acl_add": ["RECOVERY_KEY_FINGERPRINT"],
  "recovery_key": "files/recovery-key.pub.asc"
}
```

Stored alongside the bundle: the recovery keypair private key, encrypted with a
passphrase the user chooses at creation time.

**Recovery flow:**

1. Main key M is lost
2. Insert recovery USB - daemon validates bundle (signed by M, still in ACL) → adds R
3. Use R to authorize the new main key M2
4. Remove R from the printer's ACL
5. Generate a new recovery bundle signed by M2, retire the old USB

**For a fleet:** omit `for_printer` - one recovery bundle, signed by M, works on every
printer whose ACL contains M. One USB stick recovers the entire fleet.

## Consequences

- Fleet operators can provision any number of printers from a single USB stick with no
  per-printer interaction
- The signing requirement means a rogue USB stick cannot install arbitrary packages -
  only packages bundled and signed by an ACL-authorized key will install
- `for_printer` gives per-printer targeting when needed, without making it mandatory
- Config is pre-answered in the bundle - the daemon has no UI to prompt the user; all
  required variables must be present in `bundle.json` or the install is rejected with
  an error logged to `bundle-result.json`
- Writing `bundle-result.json` back to the USB volume requires the volume to be mounted
  read-write; if read-only, the result is only in the daemon log
- Bundles are point-in-time snapshots: they carry specific package versions; updating
  to a newer version requires preparing a new bundle
- Recovery bundles must be prepared while the main key is still held; there is no
  recovery path if both the main key and the recovery bundle are lost - SSH break-glass
  is the last resort (requires network or physical access to the printer)
- Recovery keypair private keys should be stored encrypted and separately from the
  recovery bundle itself - a USB stick with both on it is a single point of failure
