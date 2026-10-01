# chyzwar-skills

Personal [Claude Code](https://claude.com/claude-code) skills, packaged as a plugin marketplace.

## Install

```
/plugin marketplace add chyzwar/skills
/plugin install chyzwar@chyzwar-skills
```

## Layout

```
.claude-plugin/marketplace.json   marketplace manifest, lists plugins
plugins/<plugin>/
  .claude-plugin/plugin.json      plugin manifest
  skills/<skill>/SKILL.md         one directory per skill
```

## Adding a skill

1. Copy `plugins/chyzwar/skills/skill-template` to `plugins/chyzwar/skills/<name>`.
2. Edit the frontmatter. `name` must match the directory name.
3. Bump the plugin version in `plugins/chyzwar/.claude-plugin/plugin.json`.
4. Run `claude plugin validate .` before pushing.

## Configuration

- `BEGINNER_COMPACT_THRESHOLD`: context size in tokens at which the beginner plan skills ask you to run `/compact` (default `500000`).

## License

MIT
