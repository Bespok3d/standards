# Agent skills

Skills for the coding agent you already use (Claude Code, or any agent that reads `SKILL.md`
skills), so it knows the Bespok3d rules before it writes or reviews a line.

Each skill is a folder with a `SKILL.md`. The skills link the published [ADRs](../adr/) instead of
repeating them, so your agent always reads the current rule.

| Skill | What it does |
| --- | --- |
| [plugin-check](plugin-check/SKILL.md) | Checks your plugin, its `.b3` package or your main-index pull request the way the maintainers will, and tells you what to fix before you submit. Also checks a pull request that adds a door to a base-layer repo. |

## Install

Copy the skill folder into your agent's skills folder. For Claude Code:

```sh
git clone https://github.com/Bespok3d/standards.git
mkdir -p ~/.claude/skills
cp -r standards/agent-skills/plugin-check ~/.claude/skills/
```

Then ask your agent to "check my Bespok3d plugin" from the plugin's repo, or to "check main-index
pull request 123".

The skill only reads and reports. It never posts, pushes or opens anything on your behalf.

## Contributing a skill

A skill earns its place here when it helps people build for Bespok3d: writing a plugin, an adapter,
a door, a release workflow. Keep it short, link the ADRs for the rules, and open a pull request.
