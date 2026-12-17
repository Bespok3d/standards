# ADR-0037: Daemon orchestrates, jinni actuates

**Status:** Accepted. Realization DONE (gate-enforced and device-verified on the U1).
DONE: the jinni runtime moved out of the daemon into the shared adapter-layer `adapters/klipper-jinni`
(the daemon keeps ONLY the protocol, not the jinni runtime, see the note under "Definition of done");
`core/safety` is de-named and judges the jinni's generic `DeviceHealth` report (the jinni reads and
parses its own logs into `FailureSignals`); the boundary is gate-enforced.
DONE (2026-06-16): the daemon's install/uninstall EXECUTOR no longer actuates device mutation. Every
device-realm action moved behind a jinni verb: `run_actions` (run a plugin's start/restart/stop
commands), `wire`/`unwire` (symlink placed files and site-package links into the system, backing up
any stock original), `fetch` + `write_files` (read a stock file to patch and write the patched result
back), and `remove_bespok3d_includes` / `prune_bespok3d_config_dir` / `prune_dead_config_links` (the
config-include unwire). The jinni records each reversion as data in the plugin's `wiring.json` as it
wires (the escape-hatch record, decision 6). The daemon now mutates only the `$BESPOK3D` tree (unpack,
render, generate service scripts, the per-plugin venv, modes, ownership) and orchestrates (resolve,
sequence, dedupe, drive the safety net, report). A re-sweep of `core`/`api`/`protocol` finds no device
token in code beyond two documented keeps: `klipper_requirements.txt` (the ADR-0036 plugin-author
file name) and `klipper_version` (an app-facing relayed value). The protocol handshake bumped to v3.
DEFERRED (refinements, not blockers): patches keep the in-place write model (`fetch` + `write_files`)
rather than the ADR-0031 symlink-the-patched-copy realization, a conservative choice on the
safety-critical patch path; the escape-hatch trigger + replay is app/SSH-side
(decision 6).
**Date:** 2026-06-16

## The realm definition (the whole point; non-negotiable)

The daemon ORCHESTRATES: it is a paper-pusher between the UI and the jinni, and its realm is the
**bespok3d filesystem** (`$BESPOK3D` tree) and orchestration only. The jinni ACTUATES on the printer and
owns **everything that is not the bespok3d filesystem**: Klipper, Moonraker, the printer's services, init
system, paths, hardware, every device fact. The test for any file, class, constant, or import: if it
names a printer service or a device fact, it is the jinni's, never the daemon's.

**Definition of done (met 2026-06-16, gate-enforced).** The daemon repo holds ZERO device or printer knowledge.
- The generic Klipper jinni moved to the shared adapter-layer `adapters/klipper-jinni` that device
  jinnis extend. DONE. (Refinement to the original wording: the daemon keeps ONLY the protocol, the
  contract dataclasses + the wire + the frame transport, NOT the jinni runtime. The `Jinni` ABC,
  `loader`, `service`, `__main__`, and the generic base facets moved to `klipper-jinni` too, since
  the rule is that the two apps share nothing but the protocol. The daemon reaches the jinni only
  over the socket and injects a fake for tests.)
- Generic `core/` (the safety net included) names no Klipper or Moonraker service. DONE.
- The daemon's executor stops ACTUATING device mutation (the symlink wiring into device dirs, the
  restart subprocesses, the device-file patching, the config-include edits): those become jinni
  verbs ("wire placed files", "restart services", "fetch a device file to patch"), and the jinni
  records each reversion as data as it wires. DONE (2026-06-16): the verbs are `run_actions`,
  `wire`/`unwire`, `fetch` + `write_files`, and `remove_bespok3d_includes` /
  `prune_bespok3d_config_dir` / `prune_dead_config_links`; the jinni writes the reversion record to
  the plugin's `wiring.json`. The escape hatch (decision 6) is client/SSH-driven and consumes that
  reversion record, so the only daemon/jinni obligation for it is to emit the record during wiring,
  which it now does.

## Context

ADR-0006 puts printer differences behind an adapter; ADR-0029 defines the action contract the daemon
dispatches to that adapter. In practice the daemon-side adapter (the jinni) became an in-process
class hierarchy the daemon imports and subclasses (`Jinni` to `KlipperPrinterJinni` to the device
jinni, with concern mixins). That coupling leaked device and printer specifics into generic `core/`
code:

- a service-action predicate literally named `restarts_lmd` (LMD is the Snapmaker U1 display
  compositor, not a generic concept);
- a `ServiceActionVocabulary` of `init.d` / `nginx` tokens that the daemon string-matches itself (a
  Voron is systemd, so the matching is meaningless there);
- a hardcoded safety-net fixer chain that includes the U1-only `broker_down` (the stock MQTT broker
  on port 1883), plus an `mqtt_up` field baked into the otherwise generic evidence shape.

The root cause is the mechanism, not the file layout: shared mutable `self`, subclass-as-reuse, and
the daemon holding a live device object. "What happens when the daemon runs on a Voron?" exposes it,
a Voron is Klipper + Moonraker + systemd + no LMD + no stock MQTT broker, a combination the linear
tier hierarchy cannot express cleanly (Klipper does not imply init.d; the U1 does).

Two terms (now in the glossary) frame the fix. The DAEMONIC REALM is everything Bespok3d owns: the
`$BESPOK3D` tree, the daemon, the jinni's code and lifecycle, and the records Bespok3d writes. The
DEVICE REALM is the printer's own stock system: Klipper/Moonraker and their config dirs, the
services, the init system, hardware. The jinni LIVES in the daemonic realm and ACTUATES into the
device realm.

## Decision (settled)

1. **Daemon orchestrates, jinni actuates.** The daemon owns the daemonic realm and all
   orchestration: unpacking and placing files in the bespok3d tree, applying patches, sequencing,
   the dependency graph, grouping and deduping restarts (five plugins asking to restart one service
   becomes a single ask), driving the safety net, reporting to the app. The jinni performs the
   device-realm action the daemon asks for and returns the result.

2. **The boundary is a data contract, not an object graph.** The daemon and jinni exchange
   serializable request/result values only. No live object handle crosses; there is no shared
   mutable state; reuse across adapters (the shared Klipper/Moonraker actuation) is by calling shared
   functions, never by subclassing a daemon base. The OOP tier hierarchy, `as_klipper_printer`, and
   `ServiceActionVocabulary` are retired. This refines ADR-0029: the action CONTRACT stands; its
   REALIZATION changes from an imported class tree to a data contract across the orchestrate/actuate
   boundary.

3. **The contract surface** (the verbs, drawn from a plugin-install walkthrough): can-you-act-now
   (the precautionary guard, queryable in advance for UX and re-checked by the jinni at the instant
   it actuates); wire placed files into the system; restart a set of services (already grouped and
   deduped by the daemon); fetch a device-realm file for the daemon to patch (the patched file then
   rejoins the normal place-and-wire path); and report device state / logs / health for the safety
   net. The daemon never classifies a command or names a service; it asks the jinni semantic
   questions ("would this interrupt a print?", "is the printer healthy?").

4. **The safety net splits along the same line.** The daemon DRIVES recovery (gathers evidence,
   walks the fixer chain, decides, reports, and guarantees the generic floor of last-resort plus
   catch-all). The device-specific knowledge moves behind the contract: which services exist and how
   to judge them healthy, which logs to read, the U1 broker fact. `broker_down` and `mqtt_up` stop
   being generic.

5. **Generic-daemon enforcement.** A gate check fails CI if any `core/` file imports device code or
   reaches the jinni outside the single seam module. The boundary is enforced, not merely documented
   (the in-process equivalent of a process boundary's physical enforcement).

6. **Recovery scope, and the escape hatch (a base proposition).** Bespok3d's automatic recovery is
   bounded to the daemonic realm. A failure rooted in the device or underlying system (resource
   exhaustion, hardware or memory fault) is detected and reported, not heroically recovered; the
   daemon must also bound its own behavior (no tight respawn loop) so it never manufactures such a
   condition. Above all: **the return-to-stock / deactivate path is the safety escape hatch and MUST
   be executable with neither a live jinni nor a live daemon.** An escape hatch that depends on the
   thing it escapes from is not one. It is realized by (a) a boot-gated inert mode (a marker the boot
   hook honors so the printer boots stock) and (b) the app replaying an on-disk DECLARATIVE wiring
   record over its out-of-band SSH channel. The device-specific "how Bespok3d is wired in and how to
   unwire it" is therefore persisted as data, not held only in a live process. This guarantees the
   manufacturer proposition: a user can always deactivate Bespok3d and get a stock printer to
   troubleshoot, no matter how broken the Bespok3d runtime is.

   The revert is ONE generic replay of that record, not duplicated logic. A standalone,
   dependency-free routine in the bespok3d tree (runnable without the daemon's venv or the jinni
   socket) reads the recorded reversions and applies them over generic filesystem operations; every
   trigger invokes that same routine, and nothing reimplements the unwiring. The jinni writes the
   record as data while it actuates; the replay is device-agnostic. Note that a naive `rm -rf
   $BESPOK3D` is NOT a safe revert: it would strand the `[include bespok3d/...]` lines and any
   patched stock files, leaving the printer worse than stock. That is exactly why the reversions are
   recorded and replayed rather than guessed.

   Trigger channels are pluggable. The app over SSH is the default (DIY and enthusiast printers).
   The mechanism (flip the marker, run the revert routine) is simple enough that an integrator
   shipping a "bespok3d-ready" system without user SSH can expose an equivalent trigger in its own UI
   rather than lose the hatch. An integrator who disables SSH and provides no alternative trigger
   forfeits the last-resort guarantee and is advised of it; the absolute floor in every case is
   reflashing stock firmware, which is the manufacturer's domain and always available, so nobody is
   ever truly bricked.

   This invariant is testable and must be gated: deactivate-to-stock succeeds with both the daemon
   and the jinni dead.

7. **The jinni is a live process, reached over a Unix socket (decided).** Not an in-process module.
   The data contract above is identical either way; what decides it is developability and testing in
   isolation: an adapter author can stand the jinni up alone and exercise the protocol with no
   daemon, and the daemon can be tested against a fake jinni, whereas a helper or library drags the
   whole daemon into every test. The jinni's lifecycle is the daemon's: the init system launches the
   daemon, the daemon spawns and parents the jinni (reviving it is re-exec a file in the daemonic
   realm, not a device-realm action). Polyglot adapters are not a current need, but the socket keeps
   that option open for free. The in-process tier hierarchy is fully retired.

## Process-model invariants (the cost B obligates)

A live process introduces partial-failure and lifecycle hazards an in-process call did not. The
decision survives a stress test only with these, which are part of the contract:

- **Idempotent, reconcilable actuation.** A request may complete on the device and then the jinni
  dies before replying, so delivery is at-least-once and the daemon cannot read a non-reply as
  no-effect. The verbs are idempotent by nature (symlink wiring converges, restart repeats safely,
  fetch is read-only, instrumentation always patches from the pristine backup per ADR-0031), so on
  uncertainty the daemon retries and reconciles current device state to the intended state. This
  keystone is what makes the boundary safe.
- **Every request is timeout-bounded, and the daemon may forcibly recycle the jinni.** A hung jinni
  is killed and respawned; no request blocks forever.
- **Single-instance, daemon-parented lifecycle.** One jinni, one pidfile or lock; kill-before-respawn
  so there is never split-brain; bounded respawn with backoff (never a tight loop that could itself
  exhaust descriptors); on its own startup the daemon adopts or recycles an orphaned jinni rather
  than leaving two.
- **Versioned protocol with a startup handshake.** The daemon and jinni update separately; an
  incompatible peer is refused with a clear "update the adapter" path, never silent misbehavior.
- **Strict frame validation.** Torn or garbage frames are rejected and reads are timeout-bounded
  (permissive input, strict output). The existing framed-JSON transport provides this.
- **Defined concurrency.** Actuations are serialized through one queue; reads (state, health) may be
  concurrent.
- **The escape hatch (decision 6) is now more load-bearing,** since the process has more ways to be
  dead; its runtime-independence is what keeps a dead jinni from trapping the user.

## Open

- The exact recovery ladder for device/system-resource failure modes (detect, restrain, report,
  power-cycle, escalate) is specified with the safety-net implementation, not here.
- Formal, single-source definitions and explicit versioning for ALL bespok3d protocols and shared
  data structures (not just the jinni protocol) are a separate later pass, recorded in
  [protocol-definitions-and-versioning](../protocols/protocol-definitions-and-versioning.md).

## Consequences

- Generic `core/` stops naming any device or printer service. A new target (a Voron, say) ships only
  a jinni that satisfies the contract, with no daemon change.
- The jinni becomes a standalone service the adapter ships and the daemon parents. The recent
  in-process tier hierarchy (the concern-facet mixins, `as_klipper_printer`) is fully retired: the
  daemon's `jinni/` becomes a socket client plus the contract message shapes, and the device
  implementation, including the shared Klipper actuation, moves into the jinni service.
- A second long-lived process now runs on the printer. Its memory footprint on the U1 is a
  must-measure (not a must-argue); the socket boundary keeps open the option of a leaner jinni or a
  lighter runtime later, precisely because it is reached only through the protocol.
- Adapter authors gain isolated developability: a jinni can be built and tested standalone against
  the protocol, and the daemon against a fake jinni.
- Implementation proceeds RED-test-first, one concern at a time, starting with the service-action
  classification as the proof, then the safety net, then retiring the tier hierarchy.
- Refines ADR-0006 and ADR-0026; refines the realization side of ADR-0029.
