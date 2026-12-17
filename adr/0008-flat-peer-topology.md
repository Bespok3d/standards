# ADR-0008: Flat peer daemon topology - no hub-and-spoke

**Status:** Accepted  
**Date:** 2026-05-19

## Context

Managing multiple printers (a print farm) typically implies a central server: a hub
that all printers connect to, that stores state, brokers commands, and provides a
single point of access. This is the common model (OrcaSlicer's fleet, Obico, etc.).

Problems with a central server:

- Single point of failure - the server goes down, the fleet is unreachable
- Central dependency - someone has to run and maintain the server
- Gatekeeping - access to the fleet is mediated by whoever controls the server
- Different product for farm operators vs individual users - complexity scales with
  use case rather than falling out of the base architecture

## Decision

Every node runs the same daemon. A "client" is a node without a printer attached.
A "fleet manager" is a client with authorized keys to many printer daemons. No
hierarchy, no relay, no central server. mDNS handles discovery on the local network.

Fleet management falls out of this naturally: one client, many printers, same protocol.
No extra abstraction is needed and none will be added.

## Consequences

- No infrastructure to run or maintain for any use case
- Works fully offline and on isolated networks
- A single-printer user and a fifty-printer farm operator use the same system
- Remote access (across network boundaries) is explicitly not Bespok3d's problem -
  bring your own VPN
- The daemon must be designed so that authorizing a new client key is possible from
  any already-authorized client, with no central authority
