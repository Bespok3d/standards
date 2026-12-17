# ADR-0028: Wipe-invariant lifecycle

**Status:** Accepted (supersedes ADR-0024 and ADR-0025)  
**Date:** 2026-05-29

## Context

ADR-0024 (deactivate/reactivate) and ADR-0025 (full uninstall) define targeted, multi-step
daemon-plus-SSH teardown: stop each service, strip the `[include]` lines, reverse each patch,
remove symlinks, the S99 hook, the udev rule, the dhcpcd symlink, and finally the workspace. That
machinery exists only because plugin and base state had escaped to many locations. It is fragile
(every escape must be enumerated and individually undone) and was an incomplete decision: it
treated the symptom (scattered state) instead of establishing the invariant that prevents scatter.

The carrier model (ADR-0004 / ADR-0026) and on-printer instrumentation (ADR-0031) make it possible
to keep all mutable state in two places, which makes removal trivial.

## Decision

**The invariant.** overlay-upper is ephemeral and fully re-derivable. `/userdata/bespok3d` is the
source of truth. `$PRINTER_DATA/config/bespok3d` holds the user's own files plus (possibly
dangling) links into the plugin tree. Nothing the system installs may write outside these.

**Uninstall** = wipe overlay-upper + wipe `/userdata/bespok3d` + reboot. The printer returns to
stock with no per-plugin teardown.

**Deactivate** = wipe overlay-upper + reboot. Carried files stay in `/userdata/bespok3d`;
reactivate re-derives the overlay state from them (reusing the recover path). Deactivate is
all-or-nothing at the overlay level; per-plugin disable remains a daemon concern.

The exact wipe mechanism is adapter-defined. *(U1: `rm -rf /oem/overlay/upper*` for deactivate;
plus `rm -rf /userdata/bespok3d` for uninstall.)*

**Escapes are now defects, not facts.** For the wipe to be safe, the following must be fixed so
nothing lands outside the two targets:

- The `[include bespok3d/...]` lines and dangling links in the preserved config partition. A bare
  wipe must not leave Klipper/Moonraker pointing at a now-empty glob (empty-include is a boot
  brick). Resolved by an adapter-owned include strategy (placeholder or single absolute include
  that tolerates the tree being gone).
- `/home/lava/fluidd` and any other placement outside the targets: must become a logical
  destination class (ADR-0026) realized inside the wipe targets.
- The WiFi-persistence symlink living in overlay-upper: a raw wipe can drop the printer off WiFi.
  Its persistent half must survive the wipe.

Until the escapes are fixed, an adapter reconcile step bridges the gap; the goal is wipe-alone
sufficiency.

## Consequences

- Uninstall and deactivate become trivially correct and uniform across adapters; no per-plugin
  teardown enumeration, no swallowed-error loops.
- The model forces every placement through logical classes that land inside the wipe targets. An
  escape is a bug to fix, not a lifecycle step to maintain.
- Reactivate re-derives overlay state from `/userdata/bespok3d` (reuses recover).
- The daemon teardown logic of ADR-0025 is retired as the user-facing model; any residual
  reconcile (config-include cleanup) becomes an adapter realization detail.
- The escapes must be closed before the wipe can be the sole path. Tracked.
