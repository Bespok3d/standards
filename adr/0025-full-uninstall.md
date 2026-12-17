# ADR-0025 - Full Uninstall (Teardown)

**Status:** Superseded by ADR-0028

> **Superseded by ADR-0028 (2026-05-29).** The two-phase daemon-plus-SSH teardown below exists only
> because plugin and base state escaped to many locations. ADR-0028 establishes the wipe invariant,
> under which uninstall is "wipe overlay-upper + wipe `/userdata/bespok3d` + reboot" with no
> per-plugin teardown. The enumerated cleanup here becomes an adapter reconcile detail until the
> escapes (config-include lines, `/home/lava` placements, WiFi-persistence symlink) are fixed.

---

## Context

Users need a way to completely remove bespok3d from a printer - all plugins reverted, all config changes undone, workspace deleted - leaving the printer exactly as it was before enrollment. This is irreversible and distinct from deactivation (ADR-0024).

---

## Decision

### Two-phase teardown

**Phase 1 - daemon** (`POST /teardown`):

1. For each installed plugin: run `uninstall(plugin_id, vars)` - reverts all patches, stops services, removes symlinks and plugin-specific config changes.
2. Remove the `[include bespok3d/klipper]` and `[include bespok3d/moonraker]` lines from `printer.cfg` and `moonraker.conf`.
3. Return `{ ok: true }`. The daemon stops itself after responding (the SSH phase will remove the binary and workspace).

**Phase 2 - SSH** (app IPC handler `printer:uninstall`, runs after daemon responds):

```bash
sed -i '/S99bespok3d/d' /etc/init.d/S90lmd
sed -i '/bespok3d\/etc\/nginx\/locations/d' /etc/nginx/sites-enabled/fluidd
rm -f /etc/init.d/S99bespok3d
rm -f /etc/udev/rules.d/70-wlan0-mac.rules
rm -f /var/db/dhcpcd
rm -rf /userdata/bespok3d
```

After SSH cleanup, the app removes the printer record from its local store.

### UI

- Uninstall is only available for `managed` printers.
- A mandatory confirmation dialog (no "don't show again") explains that the action is permanent and lists what will be removed.
- The confirm button uses danger styling ("Remove Bespok3d").
- On completion the enrollment modal closes and the printer is removed from the app's printer list.

---

## Consequences

- After uninstall the printer boots as if bespok3d was never installed: `printer.cfg` and `moonraker.conf` have no bespok3d includes, no autostart hooks exist, and `/userdata/bespok3d` is gone.
- The operation is not recoverable from the app; re-enrollment is required to use bespok3d again.
- Plugin patch reversals rely on `uninstall()` in `packages.py`, the same function used by the per-plugin delete route - no teardown-specific revert logic is needed.
- If a plugin's `uninstall()` raises, the teardown continues (errors are swallowed per plugin) so a single broken plugin does not block workspace removal.
