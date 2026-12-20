# Skill Maker Plugin for Claude Code

Creates new Claude Code skills and plugins end-to-end: interviews on the idea, writes SKILL.md, packages as a plugin, creates GitHub repo, and adds to your marketplace.

## Installation

### Via Marketplace

```bash
/plugin marketplace add nagisanzenin/nagisanzenin-plugins
/plugin install skill-maker@nagisanzenin
```

### Load Directly

```bash
claude --plugin-dir /path/to/skill-maker-plugin
```

## Usage

Triggers when you want to create a new skill or plugin:

```
> Make me a skill for code review
> I need a plugin that handles database migrations
> Create a new skill for API testing
> Build a skill for deployment workflows
```

## What it does

1. **Interviews you** — 3-4 quick questions about what the skill should do
2. **Writes SKILL.md** — Following Claude Code skill conventions (CSO-optimized, proper frontmatter)
3. **Packages as plugin** — Creates `.claude-plugin/plugin.json` + directory structure
4. **Creates GitHub repo** — Pushes to your GitHub account
5. **Adds to marketplace** — Updates your marketplace repo so others can install instantly

## License

[MITNC-1.0](LICENSE)
