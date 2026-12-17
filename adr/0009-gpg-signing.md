# ADR-0009: GPG for package signing and identity

**Status:** Accepted  
**Date:** 2026-05-19

## Context

Plugins are code that runs on a user's printer. The system needs a way to communicate
who published a plugin and whether that identity can be trusted - without a central
authority that controls who is allowed to publish.

Options considered:

- **Custom key infrastructure:** total control, but solving a solved problem and
  creating a system that only Bespok3d understands
- **SSH keys:** familiar to developers, but no established ecosystem for signing
  software artifacts or building a web of trust
- **GPG keypairs:** established standard, same model used by apt and rpm, tooling is
  ubiquitous, web of trust is well understood, keys are portable across systems

## Decision

Every plugin is signed with the publisher's GPG key. Trust is communicated in tiers (see ADR-0013 for full enrollment details and display
colors):

- No known key → "unknown publisher" (yellow)
- Verifiable identity (confirmed GitHub account) → "community package" (blue)
- Bespok3d org key → "maintained by project" (green)
- Manufacturer key (verified with Bespok3d org) → "verified manufacturer" (magenta)

Trust tiers communicate identity confidence, not safety. A new key is not necessarily
dangerous; an established key is not necessarily trustworthy. Safety is community-driven:
install counts, user reports, incident history.

The gate to publishing is identity (a GPG key), not permission. Anyone can publish.

## Consequences

- No central authority controls who can publish plugins
- Users get a consistent, meaningful signal about who is behind a plugin
- Plugin authors need a GPG key - low bar, well-documented
- The Bespok3d project cannot revoke a publisher's key (by design); it can only remove
  a plugin from the curated registry
- Trust tier and safety are explicitly separate concepts - conflating them in the UI
  or docs would be a bug
