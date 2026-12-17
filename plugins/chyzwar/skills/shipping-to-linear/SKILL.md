---
name: shipping-to-linear
description: Use when the user wants to ship the current changes end-to-end — create a Linear ticket from the changes, move them onto a correctly-named feature branch, review the diff, push, and open a PR against the base branch. Triggers include "ship this", "make a ticket and PR for this", "ship this to Linear", "create a Linear ticket + branch + PR for these changes".
---

# Shipping to Linear

## Overview

Turns the current work into a shipped unit: a Linear ticket, a feature branch named by the repo's convention that carries **only that work**, a reviewed and pushed branch, and a PR against the base branch. One invocation, four artifacts.

This skill **commits and pushes**. Invoking it is the explicit authorization to do so, overriding any "don't commit unless I say so" rule in the repo instructions for this run only.

**The single thing that makes this safe:** the new branch forks from `origin/$BASE` and carries only the new work — *not* from whatever branch you happen to be on. Get step 1 right and the rest follows.

**Scope is not your call.** "Ship" means ship **everything currently in the tree** that isn't already shipped (already on `origin/$BASE`, or commits belonging to an existing PR). Never ask which changes to include, never propose excluding files, never suggest splitting the work across tickets — the user decided the scope by telling you to ship. The only questions this skill asks are its two checkpoints (ticket wording, PR open) and, only if the review skill is missing, step 6's fallback; those are about wording and timing, not scope.

Surfacing a *risk* in what you're about to ship (an edited vendored or generated file, a major-version dependency bump, a stray runtime artifact) is not the same as narrowing scope — report it at the step 2 checkpoint and ship it anyway unless the user says otherwise.

**Repo instructions win.** Read the repo's `CLAUDE.md` / `AGENTS.md` before step 1. Where they name a base branch, verify commands, commit format, trailers, hook quirks or vendored directories, follow them over this skill's defaults.

## When to Use

- "Ship this" / "ship this to Linear"
- "Make a ticket and a PR for these changes"
- You have local work (uncommitted, or committed on a throwaway branch) that needs a ticket + branch + PR

Do **not** use for: pushing more commits to an already-open PR, hotfixes that skip Linear.

## Prerequisites (check first; abort with a clear message if missing)

| Need | Check |
|------|-------|
| Git repo | `git rev-parse --git-dir` |
| `gh` authed, right repo | `gh auth status`; `gh repo set-default --view` must print the repo behind `origin`. With an `upstream` remote (fork, template) `gh` may resolve to it — then pass `--repo <owner>/<name>` to every `gh pr` call |
| Linear MCP | load with ToolSearch: `select:mcp__linear__save_issue,mcp__linear__save_comment,mcp__linear__get_issue,mcp__linear__list_teams` |
| Base branch | the one the repo instructions name, else `BASE=$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name)` |
| Fresh base | `git fetch origin "$BASE"` |

## Quick Reference

| # | Step | Mechanism | Checkpoint? |
|---|------|-----------|-------------|
| 1 | Determine what's shipping **and the fork point** | decision table below | — |
| 2 | Generate ticket title + description from the diff | you write it | **approve title/desc** |
| 3 | Create Linear issue (`team`, `assignee:"me"`) | `save_issue` | — |
| 4 | Switch to a branch named by the repo convention **from the fork point** | `git switch -c <branch> <fork>` | — |
| 5 | Verify + commit (only if dirty) | repo lint/build/test → `git commit` | — |
| 6 | Review the PR diff, fix Critical/Important findings | `superpowers:requesting-code-review` | — |
| 7 | Push | `git push -u origin <branch>` | — |
| 8 | Open PR → `$BASE`, ready, body with the review verdict, links ticket | `gh pr create` | **confirm before opening** |
| 9 | Comment the PR link on the Linear issue | `save_comment` | — |
| 10 | Report identifier, branch, PR URL | — | — |

Two checkpoints (steps 2 and 8).

## Workflow

### 1. Determine what's shipping and the fork point — DO THIS CAREFULLY

```bash
git fetch origin "$BASE" --quiet
CURRENT=$(git branch --show-current)
git status --porcelain                        # non-empty → tree is DIRTY (includes untracked '??')
git rev-list --count "origin/$BASE..HEAD"     # >0 → current branch has commits ahead of base
```

Pick the **fork point** (what the new branch forks from) and **scope** (what lands) from this table. The fork point is almost always `origin/$BASE` — forking from current `HEAD` is only correct when *this branch's own commits* are the thing you're shipping.

| Situation | Fork point | Scope (what lands) | If nothing to ship |
|-----------|-----------|--------------------|--------------------|
| On `$BASE`, tree dirty | `HEAD` (=base) | your uncommitted changes | n/a |
| On a feature branch that is **already pushed or has a PR** (check below) | **`origin/$BASE`** | your uncommitted changes only — its commits belong to *its* ticket | abort if tree clean: that branch's work is already shipped |
| On a feature branch, **local-only, no PR**, commits ahead | `HEAD` | those commits **plus** uncommitted changes — the whole tree ships as the new ticket. Do not ask, do not split | — |
| On any feature branch, no commits ahead, tree dirty | `origin/$BASE` | your uncommitted changes | — |
| Tree clean **and** no commits ahead | — | — | abort: nothing to ship |

Scope within a row is always **all** of it: every dirty/untracked source file, every local-only commit the row names. Cherry-picking files or commits out of the tree is never this skill's job.

Is the current branch already pushed / has a PR?
```bash
git ls-remote --exit-code --heads origin "$CURRENT" >/dev/null 2>&1 && echo PUSHED
gh pr list --head "$CURRENT" --state all --json number -q '.[].number'   # non-empty → has a PR
```

> Why this matters: if you're on `feature/eng-70-…` (already PR'd, 2 commits ahead) and you fork the new ticket's branch from `HEAD` and diff against the base, you scoop ENG-70's already-shipped commits into the new ticket and PR. Fork from `origin/$BASE` instead and only your new work lands.

The diff for the ticket/PR description is `git diff <fork-point>` — by construction that is exactly the scope. Use `git diff <fork> --stat` for the overview and `git diff <fork>` for detail; list untracked files separately (`git status` `??` lines).

**Account for changes you didn't make.** The tree may contain edits from the user or a tool run between turns (a dependency bump, a codegen run). Diff, don't assume. Worth a look before shipping:
- Vendored code (git subtrees, copied packages) and generated files — edits there get overwritten upstream. Say so at step 2.
- Major-version dependency bumps — re-run build + test before committing rather than trusting an earlier green run.
- Untracked runtime artifacts (logs, local databases, editor droppings) — list them at step 2.

### 2. Generate ticket title + description — CHECKPOINT

Write from the actual diff, matching the team's existing Linear titles (look at a few recent issues if unsure). Typical style: short noun-phrase or imperative, e.g. "Products list category column", "Add web fetch tool".

- **Title**: concise, area + change. No conventional-commit prefix (that's for the commit/PR).
- **Description** (markdown):
  ```markdown
  Short summary of what and why.

  ## Changes
  - bullet per notable change

  ## Test plan
  - how to verify (omit if not applicable)
  ```

Present both, get explicit approval before creating. If the user edits, revise and re-confirm. Use `AskUserQuestion` (Approve / Edit) for a clean gate. Flag any risks found in step 1 here.

### 3. Create the Linear issue (auto)

`save_issue` accepts a team key or name and the literal `"me"` directly — no lookups needed once the team is known.

```
save_issue({ team: "<KEY>", title: "<title>", description: "<markdown>", assignee: "me" })   // omit id → create
```

- **Team**: the repo instructions' team if named. Else infer the key from existing branch names (`git branch -r` → `feature/eng-123-…` → `ENG`). No branches to infer from, or several prefixes → `list_teams`; use the single team or ask.
- **Status**: don't set it. Linear's PR automation moves it to In Review when the PR links.
- Capture from the response: `identifier` (e.g. `ENG-71`), `url`, `gitBranchName`, and the issue `id` (UUID, needed for the comment in step 9).
- The ticket now exists before the branch/PR. If a later step fails, **reuse this same ticket on retry** (keep its id) — don't create a duplicate.

### 4. Name and switch the branch (auto)

The branch name follows the **repo's** convention, not Linear's default. Find it from existing remote branches:

```bash
git branch -r --sort=-committerdate | head -20   # e.g. origin/feature/eng-64-…, origin/fix/eng-66-…
```

- If Linear's `gitBranchName` already matches that convention (same prefix, lowercase identifier, kebab title), use it verbatim.
- Otherwise build `<prefix>/<identifier-lowercased>-<kebab-title>` — Linear's default is often `<username>/eng-71-…`, which won't match. Prefix = the dominant one in the repo (default `feature`). Title → kebab: lowercase, non-alphanumeric → `-`, collapse repeats, trim, cap ~50 chars at a word boundary.
- Example: `ENG-324` + "Local dev database" → `feature/eng-324-local-dev-database`.
- The identifier in the name is what makes Linear auto-link the branch/PR.

Switch **from the fork point chosen in step 1**, carrying the working changes:
```bash
git switch -c feature/eng-71-my-change "origin/$BASE"
```
- If the fork point is `HEAD`, omit the trailing ref (`git switch -c <branch>`).
- If git refuses because uncommitted changes would be overwritten by the base diff: `git stash -u` → `git switch -c <branch> "origin/$BASE"` → `git stash pop`. If the pop conflicts (your file also changed between the base and the old branch), resolve in favor of your working changes, then continue.

### 5. Verify + commit — only if the tree is dirty

Skip entirely if the scope is already-committed work (nothing uncommitted).

Verify with the commands the repo instructions give (lint, typecheck/build, test), for every package or workspace the diff touches. No instructions → the scripts in the affected `package.json` / `Makefile` / equivalent.

```bash
# one subshell per package so cwd never leaks into later commands:
( cd packages/app && <lint> && <build> && <test> )
# stage ONLY the in-scope paths from step 1 — never -A / . :
git add <changed source paths>
git commit -m "feat(app): add category column to products list"
```

- **Stage explicit paths, never `git add -A` / `git add .`.** A blanket add sweeps unrelated untracked files.
- Deleted files (`D` in status) still need staging — `git add` the path or `git rm` it.
- **Commit message**: the repo's convention; match recent `git log`. Default: conventional commit `<type>(<scope>): <subject>` — `feat` / `fix` / `refactor` / `chore` / `docs`, scope = the package or area the change centers on, omitted for repo-wide changes.
- **Trailers**: follow the repo instructions and the session's attribution rules. If the repo forbids `Co-Authored-By`, leave it out.
- **Hooks**: running lint before committing avoids a surprise pre-commit failure. If a pre-commit hook fails, fix the cause; use `--no-verify` only when the repo instructions say the hook is known-broken. If a post-commit hook amends the commit (formatters, codegen, `git add .`), check `git status` afterwards — the tree must be clean before pushing — and never `git reset --hard` to undo a sweep; the pre-amend commit is only reachable from the reflog.

### 6. Request code review (auto, required)

Before anything is pushed, invoke `superpowers:requesting-code-review` on **the PR diff** — not the whole branch history:

```bash
BASE_SHA=$(git merge-base "origin/$BASE" HEAD)   # the fork point = the PR base
HEAD_SHA=$(git rev-parse HEAD)
```

Drive that skill with the context you already wrote in step 2 — no need to re-derive it:
- **DESCRIPTION** — the ticket title + summary
- **PLAN_OR_REQUIREMENTS** — the ticket description
- **BASE_SHA / HEAD_SHA** — the range above

Fix Critical and Important findings and commit the fixes (same rules as step 5); re-review if the fixes are substantial. Keep the verdict and every finding you leave open, with the reason, for the PR body. If the skill is unavailable, ask the user before continuing.

### 7. Push (auto)

```bash
git push -u origin feature/eng-71-my-change
```
If the remote branch already exists and has diverged, **stop and report** — never force-push from this skill.

### 8. Open the PR — CHECKPOINT

Confirm with the user, then write the body to a scratch file (preserves markdown) and create:

```bash
gh pr create --base "$BASE" --head feature/eng-71-my-change \
  --title "feat(app): add category column to products list" --body-file "$SCRATCH/pr-body.md"
```

PR title = the commit subject when the repo's PR titles follow commit style (check `gh pr list --state merged --limit 10`), else the ticket title. PR body:
```markdown
## Summary
…

## Changes
- …

## Test plan
- …

## Code review
`superpowers:requesting-code-review`: <verdict>. Open findings: <none, or each finding with the reason it stays open>

Linear: [ENG-71](<issue url from step 3>)
```

Append the session's PR attribution line if it has one.

- Ready for review (no `--draft`).
- Reference the identifier only — no closing keywords ("Closes ENG-71"). Linear's own automation moves the issue when the PR merges; GitHub keywords would fight it, and on a non-default base they close prematurely.
- Capture the PR URL from the command output.

### 9. Comment on the Linear issue (auto)

Post change summary + PR link using the issue `id` from step 3:

```
save_comment({ issueId: "<issue UUID>", body: "Opened PR: <pr-url>\n\n<short summary of changes>" })
```

### 10. Report

Output: ticket `identifier` + URL, branch name, PR URL, review verdict.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| **Asking the user what to include, or proposing to split/exclude changes** | Scope = the whole current tree (step 1 table). "Ship" already answered the scope question |
| **Forking the new branch from current `HEAD` while on an already-PR'd feature branch** | Fork from `origin/$BASE` — step 1 table. Otherwise the new ticket/PR swallows the previous branch's commits |
| Assuming the base is `main` / `master` | Repo instructions, else `gh repo view --json defaultBranchRef` |
| `gh` resolving to the `upstream` remote | `gh repo set-default <owner>/<name>` or `--repo` on every `gh pr` call |
| Diffing against current `HEAD` to describe the work | Diff against the **fork point**; that's the true scope |
| Assuming the tree only holds *your* edits | The user or a tool may have changed files between turns — diff before describing, re-test after dependency bumps |
| Silently shipping edits to vendored or generated code | Ship them, but flag at step 2 |
| Using Linear's `gitBranchName` when it doesn't match the repo's branches | Build `<prefix>/<id>-<slug>` from the repo convention |
| Committing when the scope is already-committed work | Step 5 only runs if the tree is dirty |
| `git add -A` / `git add .` sweeping unrelated untracked files | Stage explicit scope paths |
| `cd packages/x` leaking into later commands | Use a subshell `( cd … && <lint> )`. The shell's cwd persists across tool calls |
| Pushing before the review | Step 6 runs on the local commits; push only after Critical/Important findings are fixed |
| Reviewing the whole branch history instead of the PR diff | BASE = `git merge-base origin/$BASE HEAD` (fork point), HEAD = local HEAD |
| Setting issue status manually | Leave it; Linear automation moves it on PR link |
| `Closes ENG-71` in the PR body | Reference only; let Linear's automation handle state |
| Force-pushing a diverged remote branch | Stop and report instead |
| Creating a second ticket on retry | Reuse the ticket from step 3 |

## Cross-references

- `superpowers:requesting-code-review` — invoked at step 6 to review the PR diff before it is pushed
- `superpowers:finishing-a-development-branch` — the general "what to do when work is done" decision
