# Bespok3d Standards

Welcome, and thank you for your interest in Bespok3d, and for wanting to contribute to it.

Bespok3d is a printer-agnostic plugin manager for Klipper printers that runs on the stock firmware.
No flashing, no hand-edited config files, no SSH session at two in the morning. You pick a plugin,
it installs, and when you change your mind it leaves your printer exactly as it found it. The
Snapmaker U1 is the first printer we support, and it will not be the last.

That promise only holds if every plugin, adapter and pull request plays by the same rules. This
repo is where those rules live, in the open, so you can read them before you write your first line
rather than discover them in your first review. Think of it as the house rules of a friendly
workshop: we are happy to lend you the tools, and we would like them back in one piece.

## What is in here

| Where                                            | What you will find                                                                                                                                  |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [adr/](adr/)                                     | The Architecture Decision Records: every decision that shapes the system, why we took it, and what it means for your code.                          |
| [protocols/](protocols/)                         | How the app, the daemon, the jinni and the plugins talk to each other, and how those conversations are defined and versioned.                       |
| [agent-skills/](agent-skills/)                   | Skills for your coding agent. Start with `plugin-check`: it reviews your plugin the way we will, before you open the pull request.                  |
| [rules-of-engagement.md](rules-of-engagement.md) | The charter: what Bespok3d stands for, and how we treat users, contributors, plugins and manufacturers. Every rule and decision here answers to it. |

## The short version

If you read nothing else, read this. Every rule here has an ADR behind it, and the ADR has the
reasons.

- **The print comes first.** Nothing a plugin does may stop, slow or endanger a running print
  ([ADR-0040](adr/0040-constrained-board-resource-policy.md)).
- **Stock firmware, always.** We never flash anything
  ([ADR-0001](adr/0001-stock-firmware-only.md)).
- **Leave no trace.** Removing a plugin leaves the printer as if it had never been installed
  ([ADR-0028](adr/0028-wipe-invariant-lifecycle.md)).
- **Say what you want, not how to do it.** A manifest declares intent; Bespok3d owns the mechanism
  ([ADR-0026](adr/0026-intent-not-mechanism.md)).
- **Doors, not crowbars.** Only the base layer touches the manufacturer's code. Plugins use the
  doors it opens, and when the door you need does not exist yet, we build it together
  ([ADR-0043](adr/0043-base-layer-owns-patching.md),
  [ADR-0045](adr/0045-common-ground-of-last-resort.md)).
- **One plugin, one job.** Two jobs are two plugins; a Collection installs them together
  ([ADR-0045](adr/0045-common-ground-of-last-resort.md)).

Plugins that patch the same code at runtime break each other and break again with every firmware
update. A door is the same on every printer; a patch fits one firmware. That is the whole reason for
the doors, and it is a good one.

## Contributing

- **Building a plugin?** Run the [plugin-check](agent-skills/plugin-check/SKILL.md) skill on it
  first, then open your pull request on
  [Bespok3d/main-index](https://github.com/Bespok3d/main-index).
- **Need a door that is not there?** Open a pull request on the base layer
  ([Bespok3d/u1-base](https://github.com/Bespok3d/u1-base) for the U1) and follow its
  `CONTRIBUTING.md`.
- **Think a decision is wrong?** Tell us. Open an issue here, or come and argue it on
  [Discord](https://discord.gg/ErHMzNCHrE). Decisions change through a new ADR, never by quietly
  editing an old one, so a good argument becomes part of the record.

## License

[AGPL-3.0](LICENSE).
