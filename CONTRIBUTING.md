# Contributing to Happy Webs Agent Skills

Thank you for your interest in improving these [Agent Skills](https://agentskills.io/home)!

## How You Can Help

- **Report Issues**: Open an issue if you find an outdated API, broken command, or misleading instruction in any skill.
- **Suggest New Skills**: Propose new developer, migration, or workflow skills via the issue tracker.
- **Submit Pull Requests**: Improvements, fixes, and new skills are welcome.

## Authoring a Skill

Every skill lives under `skills/<category>/<skill-name>/` and must follow the Agent Skills specification:

1. Include a `SKILL.md` with valid YAML frontmatter:
   ```yaml
   ---
   name: my-skill-name
   metadata:
     version: "1.0.0"
     publisher: happy-webs
     category: ApplicationDevelopment
   description: >-
     Clear summary of what the skill does, when to use it, and when not to use it.
   ---
   ```
2. Keep `SKILL.md` focused and scannable; place detailed reference guides, templates, and helper scripts under `references/` and `scripts/`.
3. Ensure any bundled scripts run cleanly with Python 3 standard library (or declare minimal dependencies) and pass automated checks.
4. Regenerate `index.json` and the `README.md` skills catalog before committing:
   ```bash
   python3 scripts/build_index.py
   ```
5. Verify everything passes validation:
   ```bash
   python3 scripts/build_index.py --check
   ```

## License

By contributing, you agree that your contributions will be licensed under the Apache 2.0 license (see [LICENSE](./LICENSE)).
