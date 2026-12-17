# ADR-0004: Stow-like canonical source with symlinks

**Status:** Accepted  
**Date:** 2026-05-21

## Context

Plugins need to place files in multiple locations on the printer: Klipper extras in
`$KLIPPER_EXTRAS`, Moonraker components in `$MOONRAKER_COMPONENTS`, nginx configs in
`$BESPOK3D/etc/nginx/locations/`, init scripts in `$BESPOK3D/etc/init.d/`. The naive
approach is to install each file directly into its destination.

Problems with direct installation:

- Uninstall requires tracking every file across multiple directories
- No clear answer to "which plugin owns this file?"
- Two plugins that install files with the same name silently overwrite each other
- After OTA wipes `$KLIPPER_DIR`, there is nothing to re-symlink - the file is gone

## Decision

Each plugin's files live canonically under `$BESPOK3D/usr/local/plugins/<plugin>/`,
mirroring the shape of the bespok3d tree. Every other location contains only symlinks
pointing into that directory. Inspired by GNU Stow.

Install creates the canonical files and the symlinks. Uninstall removes the canonical
directory and its symlinks. The bespok3d tree outside `usr/local/plugins/` is never
a source of truth - only a routing layer.

## Consequences

- Clean uninstall: one directory to remove, plus its symlinks
- Ownership is unambiguous
- Symlink collision is an explicit, visible conflict - cannot be silently overwritten
- OTA recovery: canonical source in `$BESPOK3D` is untouched; install.sh recreates
  symlinks in volatile locations
- Install scripts must create symlinks, not copy files, for system-integration paths
