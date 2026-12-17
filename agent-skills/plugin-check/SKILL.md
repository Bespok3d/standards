---
name: plugin-check
description: Check a Bespok3d plugin, or a pull request that adds it to the Bespok3d main index, against the Bespok3d rules (the published ADRs) before it is submitted. Use when asked to check, review or prepare a Bespok3d plugin, a .b3 package, a main-index pull request, or a pull request that adds a door to a base-layer repo such as u1-base.
---

# Plugin check

Check one Bespok3d plugin, or one pull request, the way the Bespok3d maintainers will, and tell its
author what to fix before submitting. The goal is a submission that is merged on the first review.

Two things protect every printer running Bespok3d: a plugin respects the APIs and contracts, and it
keeps separation of concerns. Everything below serves those two.

The rules are the Architecture Decision Records (ADRs) in
<https://github.com/Bespok3d/standards/tree/main/adr>. Each check names the ADR it comes from: read
the ADR when a finding needs more than one line to explain.

This skill only reads and reports. It never posts on GitHub, never pushes, never opens or merges a
pull request.

## Rules

- **Violations first.** A broken contract, API, boundary or realm is the first line of the report,
  each naming the ADR it breaks. A violation reported below process details is a failed check.
- **Every violation comes with its fix.** The best way to fix it, where (which repo, which door), and
  who else already works on the same thing.
- **A clean plugin passes right away.** No findings means the report says "Ready to submit" and stops.
- **Read every file of the package.** Never run a package you did not build yourself.
- **No guesses.** A door, a hook or an ADR is quoted from its current source, never from memory.

## Steps

### 1. Collect

1. **What is being checked.** The plugin's own repo, a built `.b3` package (a zip), or an open pull
   request on `Bespok3d/main-index`:
   `gh pr view <n> --repo Bespok3d/main-index --json title,author,headRefName,baseRefName,files,statusCheckRollup,body`.
   For a pull request, note the base branch (`main` = Live, `dev` = Staging) and every check's state.
2. **The index entries.** Plugin name, version, channel, publisher, `download_url`, `require`,
   `provides`, `conflicts`, `printer_specific`, description.
3. **The repo.** The release workflow: action SHAs, tag format, how the `.b3` is built and signed.
4. **The package.** Unzip each `.b3` into its own new empty folder and read every file, manifest first.

### 2. Contracts and boundaries (report first)

For each file, look for:

- **Private state of another module.** Access to `_name` or `_Class__name` attributes of an object the
  plugin does not own; `setattr` or assignment that replaces another module's function or method;
  writing into another module's registry instead of calling its `register_*` door.
- **The manufacturer's code changed outside the base layer**
  ([ADR-0043](https://github.com/Bespok3d/standards/blob/main/adr/0043-base-layer-owns-patching.md)):
  any `klipper-source` patch, any edit of a stock file, any flag set on a stock module, any stock
  command wrapped at runtime. Only the base layer may do this; a plugin uses the doors it opens.
- **Stock settings changed by hand** instead of through Klipper dynamic config.
- **Writes outside the Bespok3d folders**
  ([ADR-0003](https://github.com/Bespok3d/standards/blob/main/adr/0003-persistent-storage-root.md),
  [ADR-0028](https://github.com/Bespok3d/standards/blob/main/adr/0028-wipe-invariant-lifecycle.md)):
  removing the plugin must leave the printer as if it had never been installed.
- **Mechanism in the manifest** instead of intent
  ([ADR-0026](https://github.com/Bespok3d/standards/blob/main/adr/0026-intent-not-mechanism.md)).

For every hit, find the door the plugin should have used in the base layer's current source (for the
Snapmaker U1, <https://github.com/Bespok3d/u1-base>, branches `main` and `dev`), and say whether that
door exists.

### 3. Related work

When a door is missing, search before advising:

- open pull requests on `Bespok3d/u1-base` and the other base-layer repos;
- open pull requests on `Bespok3d/main-index` touching the same base plugin or service;
- listed plugins that `require` the same base plugin.

Name each related pull request and its author. When two plugins need the same thing, the fix is one
shared door built together, never two sets of workarounds
([ADR-0045](https://github.com/Bespok3d/standards/blob/main/adr/0045-common-ground-of-last-resort.md)).

### 4. Separation of concerns

One plugin does one job. A second, unrelated job inside a plugin is a finding; the fix is a separate
plugin, grouped with a Collection if they should install together.

### 5. Security and leftovers

Against the published ADRs, at least
[ADR-0010](https://github.com/Bespok3d/standards/blob/main/adr/0010-b3-package-format.md),
[ADR-0026](https://github.com/Bespok3d/standards/blob/main/adr/0026-intent-not-mechanism.md),
[ADR-0028](https://github.com/Bespok3d/standards/blob/main/adr/0028-wipe-invariant-lifecycle.md) and
[ADR-0040](https://github.com/Bespok3d/standards/blob/main/adr/0040-constrained-board-resource-policy.md):

- network calls: which hosts, what is sent, whether it is what the description says;
- secrets: a config template (`*.cfg.tmpl`) is the correct way; plain text on the printer is an
  accepted fact, not a finding;
- processes, root, subprocess, code downloaded at runtime, `eval`/`exec`;
- Python dependencies declared in a requirements file and baked into the `.b3` by CI; no pip ever
  runs on the printer
  ([ADR-0036](https://github.com/Bespok3d/standards/blob/main/adr/0036-plugin-python-dependencies.md));
- files, services and links left behind after removal;
- anything that can stop or harm a running print. The print always comes first.

### 6. Manifest features

Flag work done by hand that the package format already offers: services and their selectors
([ADR-0027](https://github.com/Bespok3d/standards/blob/main/adr/0027-service-model.md)), `require`,
`conflicts`, `variants` and `when`, config templates, Collections, Klipper dynamic config.

### 7. Process

From the main index's
[CONTRIBUTING.md](https://github.com/Bespok3d/main-index/blob/main/CONTRIBUTING.md):

- Tag format `plugin-<name>-v<version>`, one tag per plugin release.
- Every action in a workflow pinned to a full commit SHA.
- Every commit carries a `Signed-off-by` line (`git commit -s`). Read each commit: no check catches a
  missing one.
- The version matches the target branch: a version ending in `-pre` or `-pre.N` goes to `dev`
  (Staging), any other version to `main` (Live).
- The channel follows
  [ADR-0022](https://github.com/Bespok3d/standards/blob/main/adr/0022-release-channels.md): a `0.x.x`
  version is always `experiment`.

### 8. Things the reviewers will ask about

Report them, decide nothing:

- affiliate or shop links in a description (the team has not settled on these yet);
- an `experiment` channel plugin: report everything as usual, violations first. The reviewers will
  ask the author to acknowledge each point on the pull request before it passes.

### 9. Linked pull requests

When the plugin needs a door that is not released yet:

- name the door pull request and say the submission waits for the base release carrying it;
- check the plugin looks for the door before calling it and tells the user when it is missing: a
  `require` entry cannot name a base plugin version yet
  ([ADR-0043](https://github.com/Bespok3d/standards/blob/main/adr/0043-base-layer-owns-patching.md),
  D2), so an older base plugin is a real case.

## Door pull requests

A pull request on a base-layer repo (such as `Bespok3d/u1-base`) that adds a door. Check it against
that repo's `CONTRIBUTING.md`, "How to PR a new door":

1. The door goes in the base plugin that owns the file.
2. It only adds: no existing door changed or removed; stock lines touched only to route to the new
   door, and only when something is registered.
3. Nothing changes with nothing registered, and tests prove it on every firmware fragment.
4. Version bumped and the changelog says what door is open; the plugin's `doc/README.md` lists the
   door, its thread and its rules.
5. Opened against `dev`, checks green, every commit signed off.
6. Built on another open pull request: that author's commits stay under their name, and the earlier
   pull request merges first.
7. Read the patch itself: thread safety against the stock code it sits in, every path that can leave a
   caller waiting forever, errors logged and never swallowed.

## Report

To the plugin's author, in this order, in plain words:

1. **Verdict line:** "Ready to submit", or "Fix N things first".
2. **Violations**, each as:
   ```text
   Problem: <what breaks, and for whom>.
   Reason: <the cause, one sentence>.
   Rule: <the ADR, linked>.
   Fix: <the best way, which door, which repo; the related pull request and its author if any>.
   ```
3. **Separation of concerns**, **security**, **manifest features**, **process**: one line each, only
   if something was found.
4. **Things the reviewers will ask about.**

For runtime patching and wrapped stock commands, the fix always gives the two reasons: no patch war
(plugins patching the same code break each other and every firmware update), and plugins stay
portable across printers (a door is the same on every printer, a patch fits one firmware).

## Lessons from real reviews

- **Green checks say nothing about runtime patching.** A submission passed every check and followed
  the process, yet wrote into the RFID reader's private handler table, replaced its private callback
  and its public request function at runtime, read a private flag, and set a stock fail-fast flag.
  Another contributor had already proposed the door it needed. Read the code for private access first.
- **The fix done right.** The same author came back a day later with two new doors in the reader's
  owner plugin, built on the other contributor's pull request with their commit kept under their name,
  add only, tested on every fragment, documented. What was still missing: `Signed-off-by` on the
  commits, and the plugin had to wait for the base release carrying the doors.
- **One tag per plugin release.** A repo with two plugins used one shared tag (`release-v1`); the
  format is `plugin-<name>-v<version>`.
