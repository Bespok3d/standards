# ADR-0005: Boot hook by patching existing init scripts

**Status:** Accepted  
**Date:** 2026-05-19

## Context

Consequence of ADR-0001 (stock firmware only): Bespok3d cannot modify the base init
system, and cannot guarantee that files written to init script directories via SSH will
be picked up at boot.

On printers using an overlay filesystem (read-only base + writable overlay via SSH),
the init system may expand its script list before the overlay mounts. Any script added
by SSH lands in the overlay's upper layer and is invisible to that expansion - it will
never run at boot, regardless of naming or permissions.

This was confirmed on the Snapmaker U1: `rcS` globs `/etc/init.d/S??*` once, before
`S01aoverlayfs` runs. Scripts added by SSH are not in that glob.

## Decision

To hook into boot, Bespok3d patches an existing base-firmware init script - one that
was already in the read-only base when the init system built its execution list.
The patched script delegates to the Bespok3d dispatcher before doing its own work.

The dispatcher (`S99bespok3d`) reads `autostart/s??*` symlinks under
`$BESPOK3D/etc/init.d/` and starts them in order. Plugins opt into autostart by
creating a symlink there.

The choice of which stock script to patch is adapter-specific. The criteria: runs late
in boot (network and storage must be up), present across firmware versions, adjacent to
where plugins need to hook in.

*U1 reference: patches `S90lmd` (stock camera daemon init script). It meets all three
criteria and is present on every U1 firmware version tested.*

Patching is always live: download the file from the printer, apply the patch locally
with an idempotency check, re-upload. Never commit a static copy of a stock file.

## Consequences

- Boot hooks work reliably on overlay-filesystem printers
- Each adapter must identify its candidate init script for patching
- The patching approach is inherently fragile if the manufacturer changes the stock
  script significantly - the idempotency check and live-download pattern mitigate this
- Plugins that do not need autostart still register in `$BESPOK3D/etc/init.d/` but
  not in `autostart/` - the dispatcher can start them on demand
