# chyzwar-skills

Personal [Claude Code](https://claude.com/claude-code) skills, packaged as a plugin marketplace.

## Install

```
/plugin marketplace add chyzwar/skills
/plugin install chyzwar@chyzwar-skills
```

The beginner plan skills also use skills from [superpowers](https://github.com/obra/superpowers)
(test-driven development, debugging, verification, git worktrees, finishing a branch). Install it too:

```
/plugin install superpowers@claude-plugins-official
```

To try a local checkout without installing, start Claude Code with the plugin directory:

```
claude --plugin-dir ./plugins/chyzwar
```

## Skills

### Beginner plan skills

A pair of skills for someone learning to program. Claude plans the project with them, builds most of it while
explaining each step, and hands the learner small, self-contained functions to write themselves, coaching
them through each one.

| Skill | What it does |
|-------|--------------|
| `beginner-writing-plans` | Asks questions in rounds, each explained with short code examples of the options and a recommendation. Writes `docs/plans/<date>-<name>.md` with steps marked 🧑 for the learner, and a visual overview `docs/plans/<date>-<name>.html` with diagrams and a glossary. |
| `beginner-executing-plans` | Executes the plan in the session, with no subagents. Explains every task, stops at each 🧑 step to coach, ticks checkboxes in the plan as it goes, and refreshes the overview page. Finishes with a review pass and a recap. |

#### Planning

Describe what you want to build and say you're new to programming:

```
> I'm new to programming. I'd like to make a small Python program that keeps my todo list.
```

Or ask for the skill by name:

```
> Use chyzwar:beginner-writing-plans. I want to build a tiny quiz game in JavaScript.
```

Claude starts with a round of numbered questions: your experience, what you want to learn, how hands-on you
want to be (few, some or many steps of your own), and the first design choices, each with examples and a
recommendation. Answer them in any form:

```
> 1: never programmed. 2: Python is fine. 3: loops and files. 4: some. 5: A
```

When the questions run out, Claude summarizes what will be built, writes the plan, and opens the overview in
your browser. Read it, and move steps between you and Claude if you want:

```
> Looks good. Give me the save_todos step too.
```

#### Executing

```
> Use chyzwar:beginner-executing-plans to execute docs/plans/2026-10-01-todo-list.md
```

Claude opens each task by explaining what it builds and the new ideas in it, then waits: ask anything, or
say `go`. Inside a task it works through its own steps without stopping, one line per step on what happened.
At a 🧑 step it stops, tells you which function to write and how to test it, and waits. While you work, you
can say:

| You say | Claude |
|---------|--------|
| a question | explains the idea with an example that doesn't give your answer away |
| `hint` | gives the next hint, a little more concrete each time |
| `check` | reads your code, runs the test, says what's right and gives one nudge |
| `do it for me` | writes the code and explains it line by line |

Claude never edits your code during your turn. When the test passes, it reviews your code (what's good, at most
two improvements), then continues.

Progress lives in the plan file: ticked checkboxes plus an `## Execution Notes` section. You can stop and come
back later; Claude resumes from the first unticked step.

#### Long sessions

Once the session's context passes `BEGINNER_COMPACT_THRESHOLD` tokens, Claude finishes the current step and
asks you to run `/compact`. After compaction it re-reads the plan, tells you where things stand, and
continues.

## Layout

```
.claude-plugin/marketplace.json   marketplace manifest, lists plugins
plugins/<plugin>/
  .claude-plugin/plugin.json      plugin manifest
  scripts/                        hook scripts shared by the plugin's skills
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
