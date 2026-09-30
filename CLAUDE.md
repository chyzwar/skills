# chyzwar-skills

Claude Code plugin marketplace. Skills live under `plugins/<plugin>/skills/<skill>/SKILL.md`.

- One directory per skill. `name` in frontmatter equals the directory name.
- `description` is the trigger condition. It decides when the skill loads, so write it as "use when ...".
- Long reference material goes in `references/` next to `SKILL.md`, not inline.
- Bump the plugin version in `.claude-plugin/plugin.json` whenever a skill changes.
- Validate with `claude plugin validate .` before committing.
