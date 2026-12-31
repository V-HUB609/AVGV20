# AVGV20

Home of the `power-user` plugin and shared Claude skills. This repository is public.

- Never commit passwords, API keys, customer data, or links to private documents.
- Plugin skills live in `plugins/power-user/skills/<name>/SKILL.md`. Raise `version` in `plugins/power-user/.claude-plugin/plugin.json` when one changes.
- Third-party skills go in `.claude/skills/`. Read the whole skill first, and tell the user if it runs scripts, needs keys, or has no license.
- Keep one skill to one job. Its `description` must say when to use it, with phrases the user would type.
- Check changes with `claude plugin validate .` and `claude plugin validate plugins/power-user`.
