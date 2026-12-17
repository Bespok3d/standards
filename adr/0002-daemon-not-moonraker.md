# ADR-0002: Runtime transport is the Bespok3d daemon, not Moonraker

**Status:** Accepted  
**Date:** 2026-05-19

## Context

Moonraker ships with every Klipper installation and provides a documented HTTP/WebSocket
API for printer state, config reloads, and Klipper restarts. The obvious choice for
a Klipper plugin manager would be to build on top of it.

The problem: Moonraker is part of the Klipper stack. A plugin can break it. If the
runtime transport for Bespok3d ran through Moonraker, a failed plugin install could
leave the printer unreachable with no recovery path short of SSH. That is exactly the
kind of situation Bespok3d is supposed to prevent.

## Decision

The Bespok3d daemon is the runtime transport. It is independent of Klipper and Moonraker
and must remain so. It can reach the printer even if both are down.

Moonraker is not prohibited - plugins that legitimately need Klipper integration
(reading print state, triggering config reloads) may use it. But that is a plugin-level
concern. The Bespok3d layer itself never depends on Moonraker being healthy.

## Consequences

- Bespok3d can always recover a printer with a broken plugin
- Requires building and maintaining a standalone daemon (not yet done at the time)
- Bootstrap phase still uses SSH; the daemon takes over after it is installed
- Plugins that want Klipper-awareness must use Moonraker themselves, not rely on
  Bespok3d to broker it
