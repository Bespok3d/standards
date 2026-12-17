# ADR-0041: b3-builder is the plugin build system, its own publisher-facing repo (revises ADR-0038 Layer 3)

**Status:** Accepted (decided by the maintainer, 2026-07-06). Revises the "Layer 3" framing of ADR-0038
(Proposed, not yet public); does not supersede ADR-0038, whose contract and adapter-base-library layers stand.

**Date:** 2026-07-06

## Context

ADR-0038 framed the drop-in plugin build tool as Layer 3 of the Bespok3d SDK, `@bespok3d/plugin-build`,
one of four interdependent packages alongside the contract and the adapter base libraries. Two things
have since sharpened the picture:

1. **Audience.** The SDK (`lib_bespok3d`) is INTERNAL: the common code shared across the app, the daemon,
   and the jinni, whose public surface serves adapter and jinni developers (deep integrators). The build
   system is PUBLISHER-facing: the tools and docs for anyone who wants to build and ship a `.b3` with
   ease, on their own machine AND on GitHub Actions. These are two different audiences with two different
   entry costs; bundling the build tool inside the internal SDK repo would couple a publisher's onboarding
   to the integrator's SDK.
2. **The requirement set is now complete.** The VPN/kernel-module work
   shipped the last unvalidated artifact class, a
   cross-compiled kernel module (`tun.ko`), which the build tool was deliberately held to wait for (the
   hardest thing it must support). The requirement set is captured in
   the build-system consolidation requirements (six artifact classes, requirements R1 to R6), so the build system
   can be designed against the whole of it.

## Decision

The plugin build system is its own repo and its own domain: **b3-builder**
(the `b3-builder` repo), NOT a package inside `lib_bespok3d`.

- It is PUBLISHER-facing. Its shape is unchanged from ADR-0038's Layer 3: a drop-in `bespok3d build` CLI,
  plus an importable library, plus a reusable GitHub Action, all over ONE core. The core's pipeline is a
  fixed order: `bake` (per-class bake dispatch, R1) then `pack` (the `.b3`) then `index` (the bundled
  index, the per-plugin atom, and the co-repo sub-list, unified) then `sign` (GPG, R4) then `gate` (one
  class-aware refuse-to-pack gate, R2). It is extracted from `Bespok3d/scripts/{pack-plugins.sh,
  generate-index.mjs}` and the forked co-repo generators (`generate-atom.mjs`, `assemble-list.mjs`),
  collapsing the per-repo CIs (R5) and the daemon-test-hosted packaging invariant.
- It is **GPG-aware from the start**: the `sign` step is part of the one pipeline from day one, a seam that
  is a no-op until R4 fills it in (signing is sequenced last, per ADR-0038: build tool, then GPG).
- The core being an importable library is what lets a downstream TARGET consume the build system later:
  the app's in-app `.b3` builder will one day import it. That target is a separate effort the build system
  SERVES, NOT part of the consolidation.
- It carries its OWN gate and its OWN LLM-steering pack (`CLAUDE.md` / `AGENTS.md`), modeled on the
  `daemon/` repo: a self-gating sibling so an external contributor's LLM is steered by the same rules.

The consolidation was carried out as a series of build steps, recorded below.

## Consequences

- ADR-0038's Layer 3 (`@bespok3d/plugin-build`) is superseded by this decision AS TO ITS HOME: the same
  tool, its own repo now. ADR-0038's Layer 1 (the contract) and Layer 2 (the adapter base libraries) are
  unaffected; the SDK is now a three-concern effort (contract, adapter base libs), with the build system a
  sibling domain rather than a fourth SDK package.
- The build system is proven byte-for-byte against the current output by a golden-equivalence harness
  before any repo depends on it, and shipped and proven on one co-repo (networking) before the mass
  migration. Behavior preservation is an acceptance gate at every step, never "looks right".
- The kernel axis (R3) is modeled distinctly from the arch tuple: N vermagic-keyed `.ko` variants, and
  verification is an on-device capability exercise, never a vermagic string (ADR-0039's honest limit).
- A publisher builds and ships a `.b3` with one command (or one Action), with centralized CI secrets,
  instead of copying scripts and a `release.yml` per repo. This is the fix for the CI-secrets sprawl.

## The hard boundary (seam correction, 2026-07-13)

The first build of b3-builder (its first two build steps) first-classed a `monorepo-bundle` build kind and
ported the app's offline-bundle assembly into the core. That was a category error: which plugins an app
bundles, dev/release channel curation, dev variants, `+dev` build-tags, a combined "Official" catalog,
doc-staging next to an app-served index, and org identity are all the CALLER's concerns, not the build
tool's. The plan was corrected and the seam redrawn (the third step). The boundary is now LAW:

- **b3-builder's unit is a plugin dir, or a repo of plugin dirs.** A plugin dir builds to one `.b3` plus
  its atom; a repo of plugin dirs builds to a `.b3` + atom each, plus one assembled leaf sub-list.
- **It never contains, reads, or reasons about:** bundle curation (`bundle.json` / `bundle.dev.json`),
  dev/release channels, dev variants, `+dev` build-tags, any "official"/combined catalog, doc-staging into
  app directories, or org/publisher identity. Publisher/org identity (the atom doc_url repo, the sub-list
  name and publisher) is ALWAYS a parameter passed in, with no baked default.
- **The npm/Action distribution metadata is exempt:** `@bespok3d/builder`, the `bespok3d` bin, and the
  Action marketplace slug are legitimate packaging identity, not the org-hardcode the boundary bans. The
  ban is on org identity inside build LOGIC and OUTPUT defaults.
- **The Bespok3d app is ONE consumer among several.** The consumers are identical in how they call
  b3-builder; only the caller and the moment differ:

  | # | Consumer | How it calls b3-builder |
  | - | --- | --- |
  | 1 | A publisher, locally, inside a plugin dir | direct CLI (`bespok3d build`) |
  | 2 | A plugin repo's GitHub Actions | the reusable Action on push |
  | 3 | The app's DEV build | the app's own build glue calls b3-builder per plugin dir; skip-if-unchanged |
  | 4 | The app's RELEASE build | the same glue, release moment (the daemon is just the first plugin) |
  | 5 | Drag-n-drop of a prebuilt `.b3` | b3-builder NOT involved at drop time (the `.b3` was built via 1/2 earlier) |
  | 6 | (future) the app's Create-tab dev tools | the app imports the library at runtime, an ordinary dependency |

  Scenarios 3 to 6 are the app's concern; the app's local-index / offline-bundle loader has nothing to do
  with b3-builder and must never leak into it.

- **skip-if-unchanged is b3-builder's, opt-in.** Correct change detection requires the builder's own input
  semantics (its filtered payload walk, manifest normalization, and the builder version as a fingerprint
  input); a caller-side copy would hand-mirror and drift. Every consumer gets it uniformly; the caller
  decides when to pass it.

The consolidation plan's correction record (kept internal) is the
authoritative statement of this boundary and the module disposition inside the plan.

## The bake dispatch (R1, 2026-07-14)

The `bake` step (the first of the five) landed as the per-class dispatcher. The design decisions, recorded
here because the gate and the pilot migration build on this shape:

- **The declaration.** A plugin whose payload is a build output declares HOW to build it. Two sources, one
  dispatcher (`src/core/bake/dispatch.ts`): Python deps (class 2) stay presence-driven off a
  `requirements.txt` / `klipper_requirements.txt` (ADR-0036 fixes them as a FILE, never a manifest field);
  the four compiled / fetched classes are declared in a new `bake` manifest field, a list keyed on `class`
  (`go`, `download`, `docker-c`, `docker-ko`). This honors each class's established contract rather than
  forcing one uniform declaration that would contradict ADR-0036.
- **Opt-in, like skip-unchanged.** Baking is a request mode (`request.bake`), off by default. A real
  publisher / CI build turns it on to build payloads from source; a build over an already-baked tree (the
  golden-equivalence rail, the app's own build glue which packs a pre-baked `dist`) leaves it off and
  `bake` is a passthrough. This keeps the fast hermetic gate free of docker / pip / network, permanently,
  even after the pilot adds `bake` fields to real plugins (the rail packs their pre-baked tree with baking
  off; the real from-source build with baking on is the pilot's device-side proof, not the unit gate).
- **The runner seam + how "reproduces the outputs" is proven.** A multi-minute QEMU Docker build cannot run
  in a hermetic gate. So each baker shells out through an injectable `CommandRunner`: a real build runs the
  command, a unit test injects a fake runner that records the invocation (asserting it equals the command
  the legacy `build.sh` runs, the ground truth) and simulates its filesystem effect so the baker's own
  staging / verify logic runs against a fixture output. The `download` class, being cheap and hermetic, is
  additionally exercised for REAL (curl `file://` + tar + sha256 verify) against a local fixture. So R1's
  "reproduces each baker's output" is proven as command-equivalence to the legacy scripts (plus a real
  fixture run for download), NOT by running docker in the gate. Running the heavy bakers end-to-end against
  the legacy scripts is a documented opt-in integration step, and lands for real in the pilot migration.
- **The kernel axis stays distinct (R3).** A `docker-ko` step carries `kernel { release, vermagic }`, its
  own axis, NOT an arch tuple. The bake asserts vermagic at build time only; a match is necessary but NOT
  sufficient (ADR-0039), so the bake never claims the module works. The on-device capability exercise is
  the pilot's job.
- **A baker asks for a toolchain it needs.** The Docker classes preflight `docker info` and, if the daemon
  is down, emit "Docker is required for the docker-c / docker-ko bake and is not running. Please start
  Docker and retry.", not the raw socket error.

## The refuse-to-pack gate (R2, 2026-07-14)

The `gate` step (the last of the five) landed as the one class-aware check that every payload a plugin
DECLARES was actually baked (`src/core/bake/assert-baked.ts`), so an unbaked payload can never be packed
into a broken `.b3` regardless of which repo the plugin lives in. It generalizes `pack-plugins.sh`'s
Python-only `ensure_baked` / `check_baked_deps` / `check_baked_kmodule` to every class: class 2 off the
requirements files (`files/wheels` / `files/site-packages` non-empty), classes 3 to 6 off the `bake` field
(each step's output exists; a `docker-ko` plugin declares one step per vermagic variant, so iterating the
steps generalizes the kernel-module placement check). A binary-only plugin (class 1) declares nothing and
packs clean.

- **Output existence, not "did bake run".** The gate asserts the baked output is present, independent of
  whether a bake ran in this build: a plugin baked out-of-band and a `--bake` build both pass, only a
  genuinely unbaked one fails. It is deliberately not coupled to the bake mode.
- **The `.ko` line stays honest (ADR-0039).** The gate asserts a variant `.ko` FILE was baked, never that
  it loads or works. A vermagic string is not a gate; the on-device capability exercise is the pilot migration's job,
  never this step.
- **The app-bundle path (a library consumer) gets the SAME gate.** The app's bundle glue
  (`Bespok3d/scripts/app-bundle.mjs`) packs via the `packIfChanged` primitive, not the full pipeline, so
  the pipeline's own `bake` + `gate` steps never run on it. Per the hard boundary it is a consumer, so it
  imports the core's exported `assertBaked` + `bakePlugin` and bakes-then-gates before it packs. This is
  where the retired shell `ensure_baked`'s two jobs (bake the presence-driven Python deps, whose baked
  wheels / site-packages are gitignored, then refuse an unbaked one) now live. `pack-plugins.sh` keeps only
  its delegator plumbing (bundle-list resolution, a doc-video weight precheck, prune); it no longer carries
  any bake-gate logic. The packaging invariant that was encoded in a daemon test
  (`test_pack_plugins_never_ships_an_unbakeable_python_plugin`) is rehomed here as the gate's own per-class
  unit coverage (`b3-builder/test/bake/assert-baked.test.ts`); the daemon suite stays green.

## Relation to other decisions

Revises ADR-0038 (the SDK; Layer 3 re-homed here). Complements ADR-0009 / ADR-0010 (GPG signing, the `.b3`
format; the `sign` step and the pack shape), ADR-0012 (the federated registry; the index and atom shapes
this core produces), ADR-0036 (plugin Python deps baked into the package; the class-2 gate this
generalizes), and ADR-0039 (kernel modules as a plugin artifact class; the class-6 bake and the
device-exercise verification). The requirement set is the build-system consolidation requirements (R1 to R6).
