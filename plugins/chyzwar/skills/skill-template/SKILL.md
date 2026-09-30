---
name: skill-template
description: Template for new skills in this repo. Copy this directory, rename it, and replace this description with when the skill should trigger.
version: 0.1.0
license: MIT
---

# Skill Template

Copy `plugins/chyzwar/skills/skill-template` to a new directory named after the skill.
Rewrite the frontmatter and replace this body.

## Frontmatter

- `name`: kebab-case, must equal the directory name.
- `description`: written as a trigger. Say when to use it, not what it is.
- `version`: bump on every change to the skill body.

## Body

Keep the body to the instructions the agent needs at the moment it acts.
Move long reference material into `references/*.md` next to `SKILL.md` and link to it.
