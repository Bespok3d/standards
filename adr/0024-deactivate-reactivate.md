# ADR-0024 - Deactivate / Reactivate

**Status:** Superseded by ADR-0028

> **Superseded by ADR-0028 (2026-05-29).** The targeted teardown below (stop services, strip
> include lines, remove the boot hook) was an incomplete decision: it undid scattered state instead
> of preventing the scatter. ADR-0028 establishes the wipe invariant, under which deactivate is
> "wipe overlay-upper + reboot" and reactivate re-derives state from `/userdata/bespok3d`. The
> per-step logic here is retained only as historical context; the escapes it cleaned up are now
> defects to fix so a wipe is sufficient on its own.

---

## Context

During support and troubleshooting, users sometimes need to run their printer in a stock state - no plugins, no daemon - without permanently losing their setup. A full uninstall followed by re-enrollment is too heavy; the user needs a reversible soft-disable that survives a reboot and can be undone in seconds.

---

## Decision

Add a **deactivate** / **reactivate** cycle distinct from uninstall.

### Deactivate

1. **Daemon** (`POST /deactivate`): stops all plugin services via `stop` commands, removes plugin autostart symlinks, removes the `[include bespok3d/klipper]` and `[include bespok3d/moonraker]` lines from `printer.cfg` and `moonraker.conf`. Writes a global deactivated marker at `$BESPOK3D/etc/deactivated`.
2. **SSH** (app IPC handler `printer:deactivate`): removes the injected S99bespok3d line from `/etc/init.d/S90lmd` so the daemon does not start on the next boot.
3. App persists `deactivated: true` and `status: 'deactivated'` on the printer record.

All plugin files, the daemon binary, and the workspace remain untouched.

### Reactivate

SSH-only (the daemon is not running):

1. Remove `$BESPOK3D/etc/deactivated`.
2. Re-insert `[include bespok3d/klipper]` into `printer.cfg` (SAVE_CONFIG-aware; see ADR-0025 context for the insertion strategy) and `[include bespok3d/moonraker]` into `moonraker.conf`.
3. Re-patch `/etc/init.d/S90lmd` (idempotent - skip if the line already exists).
4. Start the daemon service: `$BESPOK3D/etc/init.d/autostart/s10bespok3d-daemon start`.
5. Poll TCP port 4269 until the daemon responds (10 s timeout, 2 s interval).
6. Call `POST /packages/recover` to re-apply all plugins in dependency order.
7. App sets `deactivated: false`, `status: 'managed'`.

### Global deactivated marker

`$BESPOK3D/etc/deactivated` is a presence marker. Any autostart logic that references the bespok3d workspace must check for this file and skip if it exists. This prevents partial re-activation if the S90lmd hook survives a firmware update but the include lines have been removed.

### UI

- `status: 'deactivated'` is added to `PrinterStatus`.
- `Printer.deactivated?: boolean` is persisted in the JSON printer record and re-checked on startup.
- **Settings → Printers**: managed printers show Deactivate and Uninstall buttons; deactivated printers show only Reactivate.
- **Main window**: a `DeactivatedBanner` is shown when the selected printer is deactivated, with a one-click Reactivate action.
- A confirmation dialog (with optional "don't show again") guards the deactivate action.

---

## Consequences

- Users can soft-disable bespok3d for diagnostics or customer support in under a minute.
- One-click reactivation restores all plugins without re-enrolling or reinstalling anything.
- The deactivated marker prevents partial state if S90lmd survives an OTA update while include lines do not.
- The reactivate path calls `POST /packages/recover`, reusing the existing OTA recovery infrastructure.
