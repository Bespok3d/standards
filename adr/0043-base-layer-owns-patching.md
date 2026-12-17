# ADR-0043: The base layer owns patching the manufacturer's code

**Status:** Accepted (decided by the maintainer, 2026-08-21); point 1 corrected to the owner's ruling the same day; open items listed before Consequences

**Date:** 2026-08-21

## Context

Three plugins patch six of Snapmaker's own Klipper source files today, twelve fragments in all.
`extras/print_task_config.py` is patched by two of them. Nothing stops a third from arriving.

That is not a style problem, it is a data-loss one. `derive_stock`
(`daemon/core/packages/baseline.py`) reverse-applies one plugin's own fragment set, all or nothing,
to recover the stock text. When two plugins hold fragments in the same file, the second one to
install captures the first one's patched text as its baseline, and uninstalling either one writes
back a file that was never stock. A file is written back when ANY fragment applied
(`daemon/core/packages/patches.py`), so a fragment set that only partly fits installs silently and
leaves the file half patched.

The fix is ownership: exactly one base plugin owns each manufacturer source file, it exposes the
extension points, and every feature plugin arrives as an ordinary Klipper extra beside it. This ADR
settles the five questions that ownership raises. It does not settle the migration, the firmware
matrix, or the app-side work; those are separate Stages of the same Effort.

Rulings cited rather than restated: ADR-0037 (the daemon orchestrates and owns the filesystem and
the protocol, the jinni actuates and owns device knowledge), ADR-0031 (install-time baseline,
carried diff, applied on the printer), ADR-0026 (the manifest declares intent, never mechanism),
ADR-0028 (the wipe invariant).

## Decision

### 1. The base layer is a Collection of base plugins, one per Snapmaker file, installed like any plugin

The base layer is plugins (owner, 2026-08-21). One base plugin per patched Snapmaker file, each a
normal plugin in a plugin repo under `plugins/`, grouped as a Collection through the existing
`kind: "collection"` + `members` mechanism so the app installs the set in one batch. Each base
plugin is patch-only: no config, no placed files, `install.restart: ["klipper"]`, its firmware
matrix in `variants` + `when`, a `require` on the daemon's `migrate-patch` service, and exactly one
declared service, the door a feature plugin needs. The six service names are the ones the Plan
already chose, and each is its own base plugin:

| Base plugin, and the service it provides | The Snapmaker file it owns | Who requires it today |
| --- | --- | --- |
| `u1-base-print-task-config` | `extras/print_task_config.py` | rfid-ntag, print-prefs-core |
| `u1-base-fm175xx-reader` | `extras/fm175xx_reader.py` | rfid-ntag |
| `u1-base-filament-detect` | `extras/filament_detect.py` | rfid-ntag |
| `u1-base-resonance-tester` | `extras/resonance_tester.py` | klipper-motion |
| `u1-base-shaper-calibrate` | `extras/shaper_calibrate.py` | klipper-motion |
| `u1-base-toolhead` | `toolhead.py` | klipper-motion |

The reason is the safety net. A plugin whose patch no longer fits a new firmware is deactivated by
the daemon on its own, files kept, dependents named, and the printer keeps running stock. So a
fragment that breaks on a firmware update takes down one base plugin and what depends on it, never
the printer and never the other five files. A base layer placed by the adapter at enrollment would
sit outside that net and would need the adapter to run again at every firmware update, with every
fragment in one body that either all fits or blocks everything.

An unmet `require` on install is already a hard refusal in both layers, so a feature plugin can
never land on a printer whose base layer lacks its door, and the app adds a missing base plugin to
the install batch itself. A batch install coalesces the Klipper restarts into one, so six base
plugins cost one restart, not six.

**Removal.** A base plugin is protected the way every provider is: removing or deactivating it
while an installed plugin requires its service is refused, and the automatic deactivation on
failure names every dependent it takes down (daemon 0.13.0). With no dependent installed it is
removed like any plugin and the file goes back to stock.

**Withdrawn, 2026-08-21: one `u1-base` package in the adapter realm, placed at enrollment.** This
ADR first recorded the base layer as one package beside the jinni, copied onto the printer by the
adapter at enrollment and never installed or removed from the store. That was the model's shape,
not the owner's: it put the base layer outside the plugin safety net and tied every firmware update
to an adapter run. Its objections to the Collection are answered: the floor is withdrawn (section
3, D2), removal is the dependents guard above, and the refusal is D1, awaiting the owner.

**Rejected: the daemon package.** ADR-0037 keeps device knowledge out of the generic `core/`, and
which stock file sits at which path carrying which text is device knowledge in its purest form. The
daemon package also declares no permissions and no instrument entries at all (`daemon/manifest.json`),
which is the property that makes it auditable.

**Rejected: the adapter client.** The client runs on the owner's Mac. A hunk that has to be
re-applied after a firmware update must live on the printer, not on the machine that happened to
enroll it.

### 2. Three hook shapes, all of which already exist on disk

R-HOOK-4 is the acceptance rule for all three: **a printer carrying the base layer and no plugin
behaves exactly as it did on stock firmware.** A base fragment that changes observable behaviour on
its own is a defect, not a feature, and that is the test each fragment ships with.

**Entry-point hook** (R-HOOK-1). The stock module gains a registration point a plugin calls at
runtime: `register_card_type_handler`, `register_card_protocol_parser`, `set_filament_info`. Nothing
is registered by default, so nothing changes until a plugin registers.

**Suppression hook** (R-HOOK-2). A stock behaviour stays on and is turned off only when a plugin
asks for it to be off: the pressure-advance reset that today has three `FLOW_RESET_K` calls replaced
outright, and the FORCE guard that today has one `if` edited. Default is stock; the plugin opts out.

**Behaviour replacement** (R-HOOK-3). Upstream mathematics swapped in with no API at all: the
klipper-motion backports into `resonance_tester.py`, `shaper_calibrate.py` and `toolhead.py`. There
is no door to open here, so the base layer carries the replacement text as a plain fragment. This
shape is what stops R-HOOK-1 and R-HOOK-2 from becoming a wall an algorithm backport cannot pass.

**Rejected: forcing every fragment into a hook.** An upstream algorithm has no extension point to
expose, and inventing one would mean writing an abstraction over mathematics that nobody calls.

**Hook-absent tolerance, one release only.** A rewritten feature extra that finds no door logs that
and does nothing. The reason is the limbo a user reaches by updating a feature plugin before the
daemon that refuses unmet requires on update has landed: in that limbo the old fragment is still
applied and still provides the behaviour, so tolerating the missing door is what keeps the printer
correct. Fresh installs never reach it.

### 3. No base version floor: a version in the `require` line, when dependency versions land

**Withdrawn, 2026-08-22: `min_base_version`, a third floor beside `min_daemon_version` and
`min_jinni_version`.** That floor was the single-package shape: one base package with one version,
so a feature plugin could name the oldest one it runs against. The base layer is six plugins, each
versioned like any plugin (owner: nothing ships in lockstep), so one base version does not exist.

What a feature plugin needs is the oldest version of each base plugin it runs against. That is a
version in its `require` line, read by the app before a byte is sent and by the daemon at resolve
time: the Plan's step 2, dependency versions as a global feature, with the next app release. It has
no Stage and no requirement row on the books yet. Until it lands, `require` carries a service name
and nothing else, which is what the daemon reads today. That is why the base layer may only ADD a
hook in this period, never change or remove one, and why a rewritten feature extra that finds no
door logs it and does nothing.

**Rejected: pinning versions inside `require` before the readers exist.**
`daemon/core/packages/dependencies.py` reads a service name; a version there would be read by
nothing and would look enforced while enforcing nothing.

### 4. The baseline hand-over is an explicit step, never a side effect

When a feature plugin drops its instrument entries and the base layer takes the file over, the stock
text must be recovered **while the old plugin still holds its baseline**. `derive_stock` reverse
applies only that plugin's own fragments, all or nothing, so the moment the entries are gone nothing
can recover stock text, and the base layer would capture an already patched file as its own
baseline and hand that back on every future uninstall.

So the migration restores the stock file first, as a named step with its own result, and only then
places the base layer. It is never left to fall out of an install order.

**Rejected: relying on install order.** Ordering is not a guarantee, it is a hope, and the failure
is silent: the printer keeps working and the wrong bytes are only discovered at the uninstall that
writes them back.

### 5. What "is the base layer" means to the daemon

The daemon accepts a `klipper-source` instrument entry **only from the base layer** and refuses it
from anything else, at resolve time, before a byte lands. That refusal needs an identity.

**The identity is device knowledge, asked of the jinni: which plugin names own the family's
files.** The jinni declares the base layer's plugin names for its device family through a read verb
on the contract surface it already carries, alongside `capability_flags()` and
`blocked_actions()`, and the daemon refuses a `klipper-source` entry from any package the jinni does
not name. As first built the verb returns one name; under the Collection it returns the six base
plugin names and the refusal tests membership, rework inside Stage 3. The mechanism is the model's
and awaits the owner's yes (Open, D1).

This is the shape consistent with the two rulings that already apply. ADR-0037 puts device
knowledge in the adapter realm, and which plugins own a device family's stock source is device
knowledge. `daemon/core/packages/machinery.py` states the doctrine in the generic case: which names
are the printer's own machinery is a fact the build carries, never a claim a package makes about
itself, because a package that can declare itself un-removable can also keep itself running while
it breaks Klipper. The jinni is the build that carries that fact for its family; the base plugins
live under `plugins/` and claim nothing about themselves.

**Rejected: a manifest mark.** A package declaring itself the base layer is the self-claim
`machinery.py` refuses on the record, and it would let any package that can reach the printer take
ownership of Snapmaker's source.

**Rejected: the route the package arrived by.** Base plugins arrive through the published index
like any plugin, so the route says nothing, and a record taken on one day rots the moment the base
layer adds a seventh plugin.

**Rejected: a declared service.** Any package can declare any service name. It is a dependency
mechanism, not an authority one.

**Rejected: naming it in `MACHINERY_PACKAGES`.** That set is generic daemon code, and the base plugin
names are one device family's names. Putting them there is the ADR-0037 violation this ADR exists
to avoid.

## Open, awaiting the owner (2026-08-21)

Nothing below is settled. Each is the model's proposal; the owner's answer is recorded here when
given, and a Stage that needs an unanswered one stops with BLOCKED.

| # | Question | Proposal |
| --- | --- | --- |
| D1 | Whether the daemon refuses a `klipper-source` patch from any package that is not a base plugin (R-BASE-4, on the books as the owner's). That refusal is the only reason the daemon would need the base plugin names; as built, the jinni names one package | **Closed by the owner, 2026-08-22: no printer check.** "Only the base layer edits Klipper" is a publishing rule, enforced where plugins get published, never on the printer. The daemon does not refuse a `klipper-source` entry from any package, and the jinni names no base plugin list for it to test against. The refusal Stage 3 first built was removed in Stage 3. The rule itself is stated in the base layer's contributing doc and in the human docs and LLM packs of the adapters repo, the daemon repo and the b3-builder home (Stage 9) |
| D2 | What `min_base_version` names when the base layer is six plugins | Answered by the owner, 2026-08-22: nothing ships in lockstep; each base plugin is versioned like any plugin. The floor key is withdrawn (section 3). A feature plugin that needs a base plugin at or above a version says so in its `require` line, the Plan's step 2; that has no Stage and no requirement row on the books yet |
| D3 | Where the base plugins live | Answered by the owner, 2026-08-22: where every plugin lives, `plugins/u1-base/`, a multi-plugin repo in the layout of `plugins/u1-extras`, holding the six base plugins and the Collection manifest |

## Consequences

- One base plugin owns each of Snapmaker's source files per device family, so the double-patch
  baseline corruption cannot recur: it needs two owners of one file, and no feature plugin patches.
  The daemon does not also refuse a second owner; single ownership is held at publishing time (D1).
- Feature plugins get smaller. Every patch entry leaves them and one `require` line per door arrives.
- A fragment that stops fitting on a new firmware deactivates one base plugin and its dependents;
  the printer keeps running stock and the other five files stay owned.
- A batch install coalesces the Klipper restarts into one, so the base plugins and the feature
  plugins that pull them in cost one restart.
- Contributing to the base layer becomes a PR against the base plugin repo under `plugins/` that
  adds a door. The add-only rule holds until dependency versions land.
- A file Snapmaker ships that no plugin needs yet has no base plugin. The base layer grows a plugin
  when something requires the door, never speculatively.
