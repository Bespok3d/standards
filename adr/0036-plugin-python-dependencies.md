# ADR-0036: Declarative Python dependencies for plugins

**Status:** Accepted  
**Date:** 2026-06-08 (decision revised and implemented 2026-06-09)

## Context

A plugin may need Python packages that the printer does not ship. Two shapes exist:

- A plugin that runs **its own** long-running Python process (a managed service, ADR-0026/0027).
  OctoEverywhere's agent and any "ships a small Python daemon" plugin are this shape.
- A plugin that drops a **Klipper or Moonraker extra** (a `.py` those interpreters import) which
  in turn imports a third-party package. The Moonraker `[notifier]` (Apprise) feature is this
  shape.

Until now the catalog had no declarative way to express either. `thermal-p1` worked around the gap
by vendoring `pyusb` + `numpy` + `Pillow` into its own dir and `sys.path.insert`-ing them at
startup. That proves the pattern but it is undocumented and unenforced, and it offers nothing for a
plugin whose dependency is a compiled wheel that must not be shadowed onto a shared interpreter.

The hard constraint, learned the painful way (see the venv-isolation incident, eight hours lost):
**never `pip install` into the system, Klipper, or Moonraker interpreters.** Overlaying packages
onto a shared `site-packages` shadows firmware versions with wrong ownership and breaks Moonraker
and other services. The daemon already obeys this for its own dependencies: it lives in a private
venv at `$BESPOK3D/venv`. Plugins must obey the same rule.

## Decision

A plugin declares Python dependencies as a plain **requirements file**, never a manifest field and
never a script (carries forward the no-plugin-scripts rule of ADR-0010 and ADR-0026). Which file it
ships picks the destination; the two are mutually exclusive and the daemon refuses a plugin that
ships both. CI bakes the resolved dependencies into the `.b3`, so installs are fully offline and
**no pip ever runs on the printer**.

### Invariant (above everything)

The daemon NEVER pips into the system, Klipper, or Moonraker interpreter. A dependency is either
installed into a fresh private venv, or symlinked (as a net-new, baked package) into the system
site-packages. Neither path lets pip touch a shared interpreter.

### Own-service Python: `requirements.txt` -> a per-plugin venv

A plugin that runs its own Python process ships a `requirements.txt`. The daemon provisions a venv
at `$BESPOK3D/venv-plugins/<plugin-id>/` (mirroring the daemon's own venv) and installs offline from
the baked wheels: `pip install --no-index --find-links files/wheels -r requirements.txt`. It exposes
`$PLUGIN_VENV` to the manifest, so the `install.service` command is `$PLUGIN_VENV/bin/python3`.
Uninstall and deactivate delete the venv. The venv lives under `$BESPOK3D` (survives OTA), next to
the daemon's own venv, because it is daemon-managed state, not plugin-shipped content.

### Klipper / Moonraker extras: `klipper_requirements.txt` -> a system site-packages link

On the U1, Klipper and Moonraker share the system `python3` and its `site-packages`; they have no
private env, and we do not own their launchers, so we cannot give them a private `PYTHONPATH`. So a
plugin whose **extra** needs a third-party library ships a `klipper_requirements.txt`; CI bakes the
unpacked packages into `files/site-packages/`, and the daemon **symlinks** each baked top-level
package into the system `site-packages`. The extra is then a plain, unmodified `import foo`, so
existing third-party Klipper extras drop in with no edits.

This stays within the invariant because it is a symlink of a baked, correctly-owned, **net-new**
package, not a pip install. Two guards keep it safe: the daemon never links a name the base
interpreter already provides (no shadowing the firmware's own packages, the exact thing that broke
Moonraker once), and it refuses a different-version collision with another plugin (one interpreter
holds one version). Pure-Python only: an extra shares Klipper's process, so a compiled dependency
could clash with what Klipper ships; a plugin that needs a compiled dependency runs its own service
(the venv case) and talks to Klipper over its API. Uninstall and deactivate remove the links.

### Auto-deactivate safety net

Because a linked library or a placed config can break Klipper or Moonraker on the next restart, the
daemon gains one more automatic-recovery behaviour (alongside the existing recover-time
deactivation). When a restart leaves a service unhealthy, the daemon reads the service log tail,
attributes the failure to the plugin that placed the offending config section, extra module, or
linked library, deactivates that plugin, and restarts again, iterating until the service is healthy
or nothing more is attributable. The offending plugin's files stay on disk (deactivated, not
removed) so a fixed version can revive it. This is what makes a real OTA firmware update safe: a
plugin that breaks against the new firmware peels itself off and the printer stays usable.

### Build side

Wheels (and, for extras, the unpacked packages) are produced by the plugin's CI: pure-Python deps
are universal; a compiled dep is built on an arm64 runner (the same machinery as the camera plugin's
Docker build and the daemon's `pgpy` wheel) and baked into the `.b3`. The daemon never compiles or
fetches on the printer.

## Consequences

- A plugin carries its Python dependencies declaratively with zero scripts, and existing
  third-party Klipper extras work unmodified (a plain `import`). The daemon's executor stays the
  only code path.
- The own-service venv reuses the daemon's proven venv code; the extra case reuses the existing
  symlink/deposit/teardown so deactivate and uninstall already cover it.
- The site-packages link is the honest answer for a foreign interpreter we do not own: a net-new,
  guarded symlink, never a pip install. The `thermal-p1` `sys.path` workaround is superseded.
- The auto-deactivate safety net makes the shared-interpreter linking tolerable and turns "never
  update firmware or you lose your printer" into a safe update.
- This unblocks own-service Python plugins (e.g. an OctoEverywhere agent, AGPL so redistributable;
  a notifier sidecar) and extras needing a pure-Python lib (e.g. Moonraker Apprise). It does NOT
  unblock features blocked on a Go binary (Prometheus), an NPU toolchain (RKNN), OS-level installs
  (Tailscale), or kernel builds: those are other mechanisms.
- Extends ADR-0026 (the `install` schema gains no field; the declaration is a file) and ADR-0029
  (the service the venv launches is realized by the adapter's service hook). Reinforces the
  venv-isolation rule for the plugin surface.

## Addendum (2026-06-10): the build contract, enforced

The decision above describes the design correctly, but the first device trials of the worked
examples exposed that the *build half* had never been wired to match it, and nothing tested the
seams between the packer, the `.b3`, and the daemon. Each layer passed its own unit tests (with
hand-built fixtures) while the joints were broken. The fixes below make the contract real and guard
it against regression.

### What broke (all implementation/integration gaps, not design gaps)

1. **The packers dropped the declaration.** `requirements.txt` / `klipper_requirements.txt` live at
   the plugin root, but every packer zipped only `files/`, `doc/`, and `manifest.json`. So the
   daemon never saw the file and silently provisioned nothing (status-feed: a venv that was never
   created; print-time-human: humanize never linked).
2. **The bundled build path never baked.** Only each co-repo's CI ran `bake-deps.sh`; the monorepo
   `pack-plugins.sh` (used to bundle plugins into the app's offline index) did not. A plugin bundled
   that way shipped its declaration with no `files/wheels/` or `files/site-packages/`.
3. **`bake-deps.sh` baked for the build runner's architecture.** It used the runner's native `pip`
   with no platform pin, so on an x86 CI runner a compiled dependency was baked as an x86 wheel that
   cannot import on the U1's aarch64 interpreter. It happened to work only for pure-Python deps.
4. **The daemon accepted declared-but-unbaked deps silently.** A `klipper_requirements.txt` with no
   baked packages produced an empty, "successful" link phase, and the dependent component (Moonraker
   `[notifier]` -> `import apprise`) then failed at runtime instead of at install (moonraker-notify).

### The enforced contract

- **The declaration ships in the `.b3`.** All packers now include the root `requirements.txt` /
  `klipper_requirements.txt` and list it in the manifest `files[]`.
- **The bake targets the printer, not the runner.** `bake-deps.sh` cross-downloads for the U1
  (`--platform manylinux2014_aarch64 --python-version 3.11 --implementation cp --abi cp311 --abi
  abi3 --abi none --only-binary=:all:`), so a compiled dependency with a prebuilt aarch64 wheel is
  correct on the device even when baked on an x86 runner; pure-Python deps come through as
  `py3-none-any`. `--only-binary=:all:` makes the bake **fail loudly** when a package in the closure
  has no compatible prebuilt wheel (sdist-only, or no aarch64 build): that is the signal to publish
  an arm64 wheel for it (one arm64 build) or to use the own-service venv route. For an extra, the
  wheels are unzipped into `files/site-packages/`.
- **No path emits an unbaked python `.b3`.** `pack-plugins.sh` refuses to pack a plugin that
  declares deps but has no baked artifacts, and the daemon refuses to install one
  (`_reject_unbaked_deps`). The co-repo CI bakes before packing; the daemon guard is the universal
  backstop.
- **"Pure-Python only" for extras is relaxed to "arch-correct + non-shadowing."** The empirical
  result: apprise's closure includes compiled members (PyYAML, charset-normalizer), and they bake as
  correct aarch64 wheels; the daemon's existing `_already_importable` guard skips any the host
  already provides, and the version-clash guard prevents shadowing. A compiled net-new dep is fine
  as long as it is the right architecture. (The remaining hard limit is a dep with no prebuilt
  aarch64 wheel, which the bake rejects.)

### Guards against regression

- `test_plugin_packaging.py`: every packer ships the root declaration; one cross-seam test runs the
  **real** packer to a `.b3` and installs it through the **real** daemon, asserting the dep is
  linked; one test pins the arm64 bake flags so the architecture target cannot silently regress.
- `test_packages.py`: the daemon rejects a declared-but-unbaked `.b3` for both shapes.

### Not yet done (recommended follow-up)

A post-provision import check on the device (after linking/venv-install, verify the library actually
imports in the target interpreter and fail the install otherwise) would turn any remaining
arch/closure surprise into a loud install failure instead of a runtime one. Deferred to avoid
reordering the install phases in the same pass; the guards above cover the known failure modes.

## Addendum 2 (2026-06-10): the safety net must cover EVERY path

The auto-deactivate safety net is what lets a user experiment freely and survive a firmware OTA with
a working printer, so it is non-negotiable: no operation may leave the printer's base functions
broken. It was only wired into `recover` and `update_batch`. A **fresh install** (and `reconfigure`)
restarted Klipper/Moonraker *inline* with no auto-fix, so installing a plugin that broke a core
service (moonraker-notify, whose `[notifier]` imported the never-baked apprise) left Moonraker broken
and the user with no signal.

Fixes:

- **Install and reconfigure now restart through `_restart_services`** (the auto-fix path), exactly
  like recover/OTA. A plugin that breaks Klipper/Moonraker is deactivated, the service is brought
  back, and the install reports the plugin as not-installed with the reason. The printer keeps
  working. (`_restart_phases` folds the outcome into the install/reconfigure phase log.)
- **The service log tail is captured on every failed restart** (`_service_log_tails` -> an item in
  the restart phase, plus the `auto-recovery` phase output), so the actual Klipper/Moonraker
  traceback is handed to the user to act on or report, not just "did not come back up."

Principle going forward: any code path that restarts a core service routes through the auto-fix net,
and any failure captures and surfaces the logs. The base printer functions are paramount.

## Addendum 3 (2026-12-02): manylinux_2_28 fallback for the plugin's own venv

Some packages no longer ship a `manylinux2014_aarch64` wheel at all. python-gphoto2 (needed by Layer
Intervalometer's USB camera companion) has only `manylinux_2_28_aarch64` wheels for CPython 3.11 on
every release from 2.6.1 to 2.6.4, so the bake failed. The 2_28 wheel runs on the U1 (glibc 2.38).

Decision:

- **`requirements.txt` (the plugin's own venv):** the bake asks pip for `manylinux2014_aarch64` first
  and `manylinux_2_28_aarch64` after it.
- **`klipper_requirements.txt` (Klipper/Moonraker extras):** unchanged, `manylinux2014_aarch64` only.

Why the split:

- On the venv path the daemon installs the wheels with the printer's own pip (`--no-index --no-deps`),
  and pip refuses a wheel whose platform tag the printer does not support. On a printer older than
  glibc 2.28 the install is refused; nothing breaks.
- On the extras path the wheels are unzipped at build time and symlinked into the Klipper/Moonraker
  site-packages. No pip runs, so nothing checks the tag. On an old glibc, Klipper or Moonraker would
  fail on import.

Known effect: pip ranks candidates by version first; platform order only breaks ties between wheels
of the same version. So the fallback does not only help packages with no 2014 wheel: if a dep's
newest release ships only 2_28 wheels, a plugin that bakes a 2014 wheel today moves to that newer
2_28 wheel on its next build. Rebuilding a plugin and comparing wheel lists proves today's build only,
not the next one. This is fine on the U1 (glibc 2.38).
