# ADR-0045: The Bespok3d Organisation is the common ground of last resort

**Status:** Accepted (decided by the maintainer, 2026-12-15)

**Date:** 2026-12-15

## Context

Two plugins can want to control the same thing: the same Klipper value path (ADR-0044), the same
manufacturer file (ADR-0043), the same service. Two plugins controlling one thing are usually
doing one same job twice, so the real fix is separation of concerns, and only their developers
can make it. A user facing the overlap can only choose between two features they may need both.

## Decision

1. When two plugins want to control the same thing, the first answer is a common ground between
   them: a shared dependency both rely on, or one plugin yielding to the other and declaring it.
2. We never choose for the user. While no common ground exists, the user decides, and the app
   offers to open an issue on both plugins asking their developers to find one, or to ask the
   Bespok3d Organisation.
3. When the developers cannot find a common ground, the Bespok3d Organisation provides one. It
   never does it by duplicating code or by breaking separation of concerns: the common ground is
   a proper shared piece, as the base plugins that own manufacturer files are (ADR-0043).
4. This is a Rule of Engagement.

## Consequences

- Plugin overlaps get fixed where they start, in the plugins, instead of being settled by the user
  on every printer.
- The organisation takes on shared pieces nobody else owns, the same role ADR-0043 gave the base
  layer for manufacturer files.
