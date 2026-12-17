# ADR-0039: Kernel modules as a plugin artifact class

**Status:** Accepted. Mechanism DONE (gate-enforced and
device-verified on the U1). The first specimen (`tun.ko`) ships with its CI cross-build, and the
Tailscale and ZeroTier plugins run over it.
**Date:** 2026-07-05

## Context

Every plugin artifact class so far is either a text file the daemon places (a config, a Klipper
extra, an nginx location), a carried diff (ADR-0031), a baked Python dependency (ADR-0036), or a
static native binary run as a managed service (ADR-0026/0027). None of them loads code into the
running kernel.

The mesh-VPN plugins force the gap. ZeroTier's `zerotier-one` needs a real `/dev/net/tun`, and the
Snapmaker U1's stock kernel ships `tun` neither built in nor as a module (`# CONFIG_TUN is not set`;
found by our kernel recon). The recon confirmed the
module is buildable: our test printer is a stock Rockchip RK3562 BSP kernel (6.1.99 aarch64), we hold its exact
`.config` (`/proc/config.gz`), `MODVERSIONS` is off, and its vermagic is fully reproducible. So a
cross-built `tun.ko` is a real, loadable artifact, and the plugin system needs a first-class way to
ship it: place the `.ko`, create its device nodes, and `insmod` it at the right point in boot, all
declaratively (no plugin scripts, ADR-0010/0026) and OTA-survivably.

A kernel module differs from every prior class in two ways that shape the design:

- It is device-realm actuation of the sharpest kind. `insmod`/`mknod`/`rmmod` touch the running
  kernel, which is exactly what the daemon must never do itself (ADR-0037). The daemon orchestrates;
  the jinni actuates.
- It must load BEFORE the services that depend on it, and a bad `.ko` must never wedge the printer
  into an unusable state (the printer-is-never-broken invariant).

## Decision

Add a kernel module as a declared artifact, realized the same way managed services are: a placed file
plus a jinni-rendered boot script the daemon wires into the autostart dir. Nothing about it is a
plugin script.

### The `kernel-module` placement class

A plugin ships its `.ko` and places it with `{ "class": "kernel-module", ... }`. The bespok3d layout
resolves the class to `$BESPOK3D/lib/modules/{name}` (a base-tier placement, next to `system-bin`),
symlinked from the plugin dir like any other placed file. A `.ko` that must differ per kernel carries
`variants` keyed on the kernel dimension (ADR-0026 variant engine); a variant-carrying placement must
name its target explicitly (the stable-name guard), so teardown stays destination-stable.

### The `install.kmodule` section

A new install section declares the load: `{ name, module, device_nodes?, autoload? }`. `name` is the
in-kernel module name (`lsmod`/`rmmod` use it), `module` is the placed `.ko` file, `device_nodes` are
`mknod` specs the module needs (`/dev/net/tun c 10 200`), and `autoload` loads it at install time.
The daemon asks the jinni to render an `s05<name>` loader script (`render_module_script`) that
`mknod`s the nodes, `insmod`s the module, and `rmmod`s on stop, then wires it into the autostart dir.
The loader normalizes a hyphen in `name` to an underscore, matching how the kernel names a loaded
`foo-bar.ko` as `foo_bar`, so a hyphen in the declared name is not a footgun. The daemon drives the
loader with `restart` (unload then load), so a plugin update that ships a changed `.ko` reloads it in
place; the boot runner drives it with plain `start`.

### s05 before s65: modules load before services

The loader takes an `s05` prefix; managed services take `s65`. The boot runner (`S99bespok3d`) starts
the autostart dir sorted ascending, so every module loads before every service, across plugins (the
tun module and the ZeroTier service are separate plugins sharing one autostart dir). A service that
needs a module declares `require` on it, so the dependency graph installs the module first too.

### The daemon owns the ordering; the jinni owns the actuation (ADR-0037)

The module load runs immediately in its own install phase (`load_modules`), NOT through the deferred
core-service restart batch: a kernel-module load restarts no core service, and it must precede the
services. The daemon decides this ordering (orchestration); the loader script the jinni rendered does
the `insmod`/`mknod`/`rmmod` (actuation). A new read verb, `device_node_present`, lets the daemon
confirm a module's outcome (a `/dev/net/tun` after `tun` loads) without a heavy probe. `kernel-module`
stays a PLACEMENT; `kernel` remains refused as an instrument class.

### Gated on a `kernel-modules` capability

The feature is gated on a new `kernel-modules` capability flag. A plugin that ships a `.ko` declares
`requires.capabilities: ["kernel-modules"]`, so a printer that cannot load modules refuses the install
up front; the loader-generation phase re-checks the flag as defense in depth (mirroring
`managed-service`). The U1 advertises `kernel-modules`.

### Never leave the printer broken

A failed load reports `ok=false`, so the install safety net deactivates the plugin (drops its
symlinks, runs its `rmmod` stop), exactly as a failed managed-service or core-service restart does.
The placement, the loader, and the device nodes are all reversed on uninstall/deactivate;
uninstalling dependents first means the service releases the module before the module is `rmmod`'d.
Honest limit (three gates, the first two each necessary but NOT sufficient; sharpened by the first `tun.ko`
defect worked below): (1) a vermagic string match proves nothing at runtime, since MODVERSIONS is off
so no symbol-CRC net exists. (2) A successful `insmod` also proves nothing on its own: a module can
load with exit 0, appear in `lsmod`, and be silently ABI-broken, the mismatch surfacing only when the
kernel actually uses its structs. (3) The only real gate is exercising the capability: create an
interface (`ip tuntap add`, or install a consumer plugin and confirm its interface comes UP), never
"the `.ko` loaded" or "the device node exists". Worked example: the original `tun.ko`,
cross-built from the wrong `rockchip-linux/kernel` commit, loaded cleanly with a matching vermagic,
yet `TUNSETIFF` failed EINVAL because `register_netdevice` hit an `ethtool_check_ops` WARN on a
mismatched struct. It passed gates 1 and 2 and was still non-functional; only gate 3 (`ip tuntap add`
succeeds) caught it. A device-verify that stops at "loads" or "node present" is the exact hole that
shipped that broken `.ko`.

## Consequences

- The plugin system can ship a kernel module the same declarative way it ships any file: place +
  declare, no script. `tun.ko` is the first specimen; ZeroTier and Tailscale build on it.
- A future OTA kernel bump breaks a module's vermagic. The recover path re-runs variant selection with
  the new kernel facts and a failed required load falls through the existing deactivate/dependent-skip
  machinery. The load-failure classifier and fixer (built) add the specific diagnosis: the
  jinni's `classify_module_load` reads the kernel ring buffer for the version-magic rejection and emits
  a `kernel-module:vermagic-mismatch` token; the `kernel_module_failure` fixer relays it as the
  deactivation reason so the app localizes "built for a different kernel" instead of a bare "install
  phase failed". The classifier keys on the kernel's actual version-magic verdict (gate 3 of the honest
  limit), not on a mere non-zero load exit: a module that instead loads then misbehaves shows no such
  line and is not this cause. A `kernel` capability fact (release + vermagic, read via `modinfo`) and a
  `vermagic` variant dimension land with it.
- The kernel is a categorically different variant axis from `arch`/`fw`: "target platform" is an exact
  kernel build (source point + `.config` + toolchain, keyed on vermagic/kernel_release), which the
  build-system consolidation (ADR-0041) must account for.
