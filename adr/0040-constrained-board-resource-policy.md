# ADR-0040: Constrained-board resource policy (detect first, prevent later)

**Status:** Accepted. OOM DETECTION shipped (gate-enforced; still to be checked
against a real OOM kill on the 512MB board). OOM PREVENTION (an oom_score floor, a print-versus-plugin
coexistence policy) is deliberately DEFERRED, see Decision.
**Date:** 2026-07-06

## Context

Snapmaker plans a cost-reduced U1 with 512MB of RAM (down from ~1GB), not a user choice, so a share
of owners will be stuck on it and Bespok3d must still be good there. The constraint is RAM, not
CPU/CMA. The measured resource study (our test printer, 985MB/4-core, camera 1080p + camera viewer + screen
viewer):

- CPU under the full camera + screen load is only ~13% of 4 cores: wide headroom.
- Generic CMA is NOT the consumer (CmaFree unchanged at 15.8/16MB under load); the VPU codec memory
  comes from a separate dma-heap or allocates only under active capture.
- RAM is the tight axis: resident sum of the whole stack is ~160MB (capture ~15, camera-stream ~18,
  remote-screen ~25, gui ~15, unisrv ~24, lmd ~2, daemon ~61), and a full print already uses ~450MB
  on the 1GB board. On 512MB (usable well under 512 after kernel/firmware/VPU carve-outs) the stack
  "fits" at ~95% of usable, so it FITS but with near-zero margin for a spike (a big mesh calc, an
  object-heavy slice, a camera buffer realloc).
- The mesh-VPN plugins (Tailscale, ZeroTier, ADR-0039) add another resident process
  during a print. VPN daemon + camera + Klipper + Moonraker + nginx during a print can push a 512MB
  board into the OOM killer, and the killer is free to take Klipper.

The governing principle is "the printer is never broken": the print is non-negotiable. The right
framing is two problems, not one: GUARANTEE the print,
DEGRADE the rest. Do not try to shrink everything to fit.

The daemon already holds two thirds of the substrate from earlier work (no ADR; the variant engine):

- A `board_class` fact: the U1 jinni reads `/proc/meminfo` MemTotal and reports `constrained`
  (<=640MB) / `standard` / `unknown`.
- A variant engine (`daemon/core/conditions.py`) that matches `board_class` as a first-class
  dimension, so a plugin shipping `variants: [{ when: { board_class: constrained }, src: ... }]`
  already gets the lighter file placed. "Lighter-config variant selection" needs only the plugins to
  author variants; the mechanism is done.

What was missing is any handling of the print-versus-plugin memory contention itself.

## Decision

Ship OOM DETECTION now as a read-only safety net; DEFER OOM PREVENTION until the real 512MB board
and firmware exist to measure against.

The decision was made with the maintainer directly (2026-07-06), overriding the original
scope (a "runtime coexistence gate that stops VPN and camera from both running during a print"). Two
reasons drove the narrowing:

1. **No hardware to prove prevention against.** Our test printer cannot mount the neutered board yet, and
   Snapmaker has not started shipping it. Snapmaker is also expected to trim their own memory
   footprint for that board, which moves the numbers. Building and tuning a prevention policy now
   would be guessing against unmeasured hardware, exactly the premature work
   the project's "no stale data, no wasted time" rule and the plan's own watch-point ("simulate and
   mark device-unverified") warn against.

2. **Killing the camera to keep a VPN defeats the VPN.** The naive coexistence rule (during a print,
   run at most one of camera/VPN, sacrifice the camera) is wrong for how people actually use these:
   a person installs a VPN FOR remote monitoring, and remote monitoring without the camera is
   pointless for the vast majority. So a camera-off coexistence gate is a bad default, not a safe
   one. This supersedes the earlier "guarantee the print, degrade the camera" note in
   the internal constrained-board notes for the VPN-coexistence case specifically.

### What ships (detection)

A read-only OOM safety net, mirroring the kernel-module autofixer's shape (ADR-0039): the jinni reads
the device and classifies, the daemon relays a machine token, the app localizes.

- **Jinni (`adapters/klipper-jinni`, ADR-0037 device realm):** an `oom_report()` verb (facet
  `jinni/oom_probe.py`, pure parsing in `jinni/oom.py`) reads `/proc/vmstat`'s cumulative `oom_kill`
  counter and the kernel ring buffer's most recent `Killed process (comm)` line. It returns an
  `OomReport` { kills, token, detail }: `token` is `oom-kill` when the killer fired (or "" when it
  did not), and `detail` is the victim line. The kernel-ring-buffer read is shared with the
  module-load classifier via `jinni/kernel_log.py`.
- **Daemon (`daemon/`):** the `OomReport` protocol contract, an `oom_report()` verb wrapper, and a
  read-only `GET /oom` route (`api/routes/health.py`) returning `{ kills, token, detail }`. A client
  polls it and dedupes a repeat by the `kills` delta. Detection only: the daemon prevents no OOM.

It reports the kill and its victim, NOT a core-versus-auxiliary verdict. That classification was
DROPPED before shipping (code review): the naive one keyed the victim `comm` on `klippy` /
`moonraker`, but Klipper and Moonraker run under the python interpreter, so the kernel names the
victim `python3` (and there are several python processes), so a comm match cannot tell a lost print
from a sacrificed plugin, and would systematically mislabel a lost print as a survived sacrifice. A
correct classification needs the real board (pid-to-service mapping, verified against a real kill); it
is a follow-up below. A lost core service also surfaces independently as unhealthy in `health()`, so
the report is not the only signal.

### The resource-budget dimension (for the deferred prevention layer)

When the real board lands, prevention is expected to layer as:

- **The hard floor (the actual guarantee):** the daemon asks the jinni to set `oom_score_adj`
  protective on Klipper/Moonraker and sacrificial on plugin processes, so under memory pressure the
  kernel takes a plugin, never the print (writing oom_score is jinni actuation, ADR-0037). Optionally
  a cgroup v2 memory cap on the plugin slice, and mlock to keep Klipper out of swap. This is
  board-independent and is what makes `GET /oom` normally report `oom-kill:auxiliary` rather than
  `oom-kill:core`.
- **The experience layer (spend the headroom honestly):** board-aware profile at enrollment (the
  `board_class` fact + variant engine, already built): a constrained board defaults to lighter camera
  config (720p, webrtc off, fewer V4L2 buffers, idle teardown) shown transparently, never a silent
  cap. Resolution and webrtc are SETUP-TIME choices, not live-adaptive (the memory spike case is the
  floor's job, not a live flip).
- **Per-plugin resource metadata, never hard-coded names:** any coexistence reasoning must read a
  declared per-plugin weight / role from the manifest, never name "camera" or "vpn" in generic
  `core/` (daemon rule 4, generic daemon / device-specific jinni). The floor's victim selection is
  the kernel's (by oom_score), which needs no such naming; a future explicit policy would.

## Consequences

- The board is measurably safer to reason about: an OOM kill, whenever it happens, is now visible
  (kill count + core-vs-auxiliary victim) instead of a silent dead process, so a lost-print event is
  reportable and a sacrificed-camera event is distinguishable from it.
- Detection is unit-tested on both sides. The victim `comm` and the `oom_kill` counter must still be
  checked against a real OOM on the real board (the parser is written to the standard kernel
  formats, but the U1 firmware has not been observed firing the killer).
- Prevention is not built, so on the real 512MB board today nothing stops the kernel from taking
  Klipper under a spike; only the report tells you afterward. Closing that is the deferred floor.

## Follow-ups (open until the 512MB board is measured)

- Classify the victim core-versus-auxiliary once the real board is observed firing the killer: map
  the OOM'd pid to a known service (Klipper / Moonraker / a plugin), not the `comm` (which is
  `python3` for the python services), and report `oom-kill:core` vs `oom-kill:auxiliary`. The token is
  forward-compatible (a string the app localizes), so this extends `oom-kill` without a shape change.
- Wire the app to poll `GET /oom` and surface the kill + victim to the user. App is a separate repo;
  this ADR ships the daemon contract.
- Optionally attribute an OOM that coincides with an op through the safety-net fixer chain (needs a
  pre/post oom_kill snapshot); today the report is a standalone poll.
- Build the hard floor (oom_score_adj + cgroup + mlock) and re-measure `/proc/meminfo` + CmaFree +
  per-proc RSS UNDER an active print on the real 512MB board and firmware.
- Revisit whether any coexistence policy is even wanted once the floor exists and Snapmaker's own
  footprint work is known; if so, drive it off declared per-plugin resource metadata, not names.
