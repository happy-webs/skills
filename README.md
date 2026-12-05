# Agent Skills

[![Install via skills.sh](https://img.shields.io/badge/skills.sh-install-green)](https://skills.sh/happy-webs/skills)

This repository contains [Agent Skills](https://agentskills.io/home) published by Happy Webs for AI coding agents (Claude Code, Codex, Gemini CLI, Antigravity, Cursor, and compatible harnesses).

## Installation

```bash
npx skills add happy-webs/skills
```

When prompted, select specific skills or all skills, the target agents to configure, and the installation scope (project or global).

To install a single skill directly:

```bash
npx skills add happy-webs/skills --skill migrate-to-go
```

If `npx` is not available in your environment, install [Node.js](https://nodejs.org/en/download), which includes `npm` and `npx`.

## Updating Skills

To update previously installed skills to the latest versions:

```bash
npx skills update
```

## Available Skills

<!-- BEGIN SKILLS -->
- **Application development**
  - [**Migrate Legacy Codebases to Idiomatic Go**](./skills/developers/migrate-to-go)
<!-- END SKILLS -->

## Additional Skills

- [**GOV.UK Design System Skill**](https://github.com/chrisjohnleah/govuk-design-system-skill) — Agent skill for `govuk-frontend` (including using it without GOV.UK branding).

## Repository Layout

```text
skills/
  developers/
    migrate-to-go/
      SKILL.md
      references/
      scripts/
scripts/
  build_index.py        # Regenerates index.json and the README catalog
index.json              # Machine-readable catalog of all skills
```

## Support

If you find an issue or want to suggest a skill, open an issue in the [GitHub Issue Tracker](https://github.com/happy-webs/skills/issues).

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for authoring conventions and how to validate new skills with `python3 scripts/build_index.py --check`.

## License

You are free to copy, modify, and distribute these skills under the terms of the Apache 2.0 license. See the [LICENSE](./LICENSE) file for details.
