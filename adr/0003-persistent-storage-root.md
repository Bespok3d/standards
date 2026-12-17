# ADR-0003: All Bespok3d data lives in persistent storage

**Status:** Accepted  
**Date:** 2026-05-19

## Context

On Klipper printers, the application user's home directory (`$DEFAULT_USER_HOME`) and
most system config locations are volatile - wiped when the manufacturer pushes a firmware
update (OTA). Placing Bespok3d data there would mean every OTA destroys the installation.

Each printer has at least one persistent storage location that survives OTA. On the
Snapmaker U1 these are `/userdata/` (large data partition) and `/oem/printer_data/config/`
(config partition). Other printers expose equivalent partitions under different paths.

## Decision

All Bespok3d data is stored in persistent storage, addressed through adapter variables
(`$BESPOK3D` for runtime data, `$PRINTER_DATA/config/bespok3d/` for user-facing config).
No Bespok3d-owned file is written to a volatile location.

Files that must exist in volatile system locations (Klipper extras under `$KLIPPER_EXTRAS`,
Moonraker components under `$MOONRAKER_COMPONENTS`) are symlinked from their canonical
source in `$BESPOK3D`. After an OTA wipes the volatile locations, re-running install.sh
recreates the symlinks. The files themselves never move.

Idempotency of all install scripts is a hard requirement that follows directly from this
decision.

## Consequences

- Bespok3d survives OTA updates without data loss
- Re-running install.sh after OTA is the documented recovery path (not a workaround)
- Install scripts must be idempotent - skip steps already done, never assume a clean slate
- Adapter must declare which paths are persistent (`$BESPOK3D`, `$PRINTER_DATA`) and
  which are volatile (`$KLIPPER_DIR`, `$MOONRAKER_DIR`, system config dirs)
