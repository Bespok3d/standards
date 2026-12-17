# ADR-0027: Service model (selectors, cardinality, exclusive slots)

**Status:** Accepted (dependency lifecycle items still open, see below)  
**Date:** 2026-05-29

## Context

ADR-0010 gives the manifest flat `provides` (an exclusively owned resource string), `depends`
(`name@>=version`), and `conflicts` (package names). This cannot express the real relationships
between plugins: "I want any UI", "I want fluidd from any publisher", "I need that specific
publisher's fluidd", consuming many providers of the same kind at once, or a runtime resource
that only one plugin may hold (port 80) with the user deciding the winner.

Package identity is `user@githost/item` (ADR-0013 / ADR-0023). The service model layers a
capability axis on top of that identity axis.

## Decision

**Provider side.** `provides: [{ service, exclusive? }]`. `service` is a bare capability category
(`ui`, `camera`, `rfid`, ...). `exclusive: true` marks a slot only one provider may hold at a
time. A provider declares only the bare service; its package identity (`user@githost/item`)
supplies the item name and publisher, so there is no separate service-instance name for anyone to
squat on.

**Consumer side.** `require: [{ service, selector, cardinality, optional? }]`.

**Selector grammar.** A request is `service:selector`. The selector widens or narrows:

- `any`: any provider of the service (`ui:any`)
- `<item>`: any publisher's item of that name (`ui:fluidd`)
- `<user@githost/item>`: that exact package (`ui:alice@github/fluidd`)
- pipe-OR for ordered fallback: `ui:u1@gh/fluidd|ui:u2@gh/fluidd|ui:u3@gh/mainsail`

**Cardinality.** `one` binds a single provider (if several match, the Settings preference or a
prompt picks one). `many` fans in over every match (e.g. a dashboard consuming every `webcam`).
`optional: true` binds if a provider is present and never blocks install.

**Hard exclusion.** `conflicts: [selector]` blocks co-install outright. This is distinct from
exclusive-slot contention, where both plugins install and one wins the slot.

**Exclusive-slot arbitration.** When two providers claim the same exclusive slot (canonical case:
the primary HTTP port / port 80), the **daemon** detects the contention and surfaces the choice to
the **user** (portable policy, identical UX on every printer). The **adapter** realizes the
resolved binding (e.g. rewrites its own routing so the winner is on 80 and the loser on the next
adapter-assigned port). A plugin never edits another plugin's files. The user may pre-set
preferences in Settings > General so the auto-resolver decides without prompting; an explicit
override always wins. (Realization belongs to the adapter contract, ADR-0029.)

## Open (not yet decided)

These were proposed but not confirmed and must be settled before the schema freezes:

- Cardinality as `one|many` vs explicit `min/max` counts.
- Whether package-level `depends` collapses into `require` (selector = exact `user@githost/item`,
  with `base` becoming a service the daemon plugin provides) or stays a separate concept.
- Provider-loss lifecycle: when a bound provider is removed, does a `cardinality: one, required`
  consumer auto-rebind to another match, or deactivate?
- Provider-side access restriction ("offer this service only to consumer X"); include or not.
- Version-constraint syntax attached to the selector.

## Consequences

- The model expresses one-to-one, one-to-many, optional, exact-publisher, and fallback
  relationships in one selector grammar.
- Exclusive slots give a clean, abuse-resistant answer to port contention: no plugin reaches into
  another's files; the daemon arbitrates and the adapter realizes.
- Evolves the flat `provides`/`depends`/`conflicts` of ADR-0010.
- The packaging GUI renders services/requirements from this schema; the open items above gate the
  parts of that UI that show cardinality and lifecycle.
