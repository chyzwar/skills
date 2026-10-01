---
name: beginner-executing-plans
description: Use when executing an implementation plan written by beginner-writing-plans, implementing it yourself in the current session
hooks:
  PostToolUse:
    - matcher: "*"
      hooks:
        - type: command
          command: bash "${CLAUDE_PLUGIN_ROOT}/scripts/context-guard"
  UserPromptSubmit:
    - hooks:
        - type: command
          command: bash "${CLAUDE_PLUGIN_ROOT}/scripts/context-guard"
  SessionStart:
    - matcher: compact
      hooks:
        - type: command
          command: bash "${CLAUDE_PLUGIN_ROOT}/scripts/context-guard"
---

# Executing Plans

Execute the plan yourself, task by task, in this session. Everything happens
here, in view: no subagents. One review pass of the whole branch at the end.

**The record is the plan file.** Each step's checkbox is ticked as it
completes, and every decision, completion, and review result is written to
the plan's `## Execution Notes` section. Anyone who opens the plan sees
where the work stands and why; after compaction, so do you.

**Core principle:** The plan already did the thinking. Execute it exactly,
prove each step with a test you watched fail and then pass, and leave a
record that survives your own forgetting.

**Narration:** between tool calls, narrate at most one short line — the
plan file and the tool results carry the record.

**Continuous execution:** Do not pause to check in with your human partner
between tasks. Execute all tasks from the plan without stopping.

**Rulings, not stalls.** Conflicts, ambiguities, plan defects — decide them.
The spec is the binding authority, the plan is its argument, and your
judgment settles what neither answers. Record every decision in Execution
Notes as `Ruling: <what you decided> — <why> — <what it costs if wrong>`,
and keep going. Deviating from the plan without a recorded ruling is a
decision made in secret.

Five things stop you, and only these: an irreversible or destructive
operation; a security-sensitive action; a side effect outside this worktree
that norms say you ask about first (a merge, a push to a shared branch, a
publish); a plan so broken that every path forward is a guess; and a
context reminder from the hook. For the first four, stop and ask. For a
context reminder, see Context Reminders below.

## When to Use

- You have a plan from chyzwar:beginner-writing-plans and your human
  partner has reviewed it.

A long plan works too: compaction drops what you remember, not what the
plan file records. The ticked checkboxes and Execution Notes are what make
it recoverable.

## The Process

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="Per Task";
        "Read Task N's section; note BASE" [shape=box];
        "Work the steps in order: TDD, run every verification, read every output" [shape=box];
        "Step output matches plan's Expected?" [shape=diamond];
        "Plan wrong? Rule and note. Code wrong? systematic-debugging" [shape=box];
        "Tick the step's checkbox" [shape=box];
        "Final commit: code + plan file" [shape=box];
        "Completion contract met?" [shape=diamond];
        "Run the task's tests; note completion; mark todo complete" [shape=box];
    }

    "Setup: worktree, read plan + spec, Execution Notes, pre-flight scan" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Final review pass (inline, references/code-reviewer.md)" [shape=box];
    "Re-grade, then: Critical/Important → ONE fix pass, each fix RED→GREEN + green suite; Minor → notes" [shape=box];
    "Use superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Setup: worktree, read plan + spec, Execution Notes, pre-flight scan" -> "Read Task N's section; note BASE";
    "Read Task N's section; note BASE" -> "Work the steps in order: TDD, run every verification, read every output";
    "Work the steps in order: TDD, run every verification, read every output" -> "Step output matches plan's Expected?";
    "Step output matches plan's Expected?" -> "Plan wrong? Rule and note. Code wrong? systematic-debugging" [label="no"];
    "Plan wrong? Rule and note. Code wrong? systematic-debugging" -> "Work the steps in order: TDD, run every verification, read every output";
    "Step output matches plan's Expected?" -> "Tick the step's checkbox" [label="yes"];
    "Tick the step's checkbox" -> "Work the steps in order: TDD, run every verification, read every output" [label="more steps"];
    "Tick the step's checkbox" -> "Completion contract met?" [label="before the final commit"];
    "Completion contract met?" -> "Work the steps in order: TDD, run every verification, read every output" [label="no - finish the task"];
    "Completion contract met?" -> "Run the task's tests; note completion; mark todo complete" [label="yes"];
    "Run the task's tests; note completion; mark todo complete" -> "Final commit: code + plan file" ;
    "Final commit: code + plan file" -> "More tasks remain?";
    "More tasks remain?" -> "Read Task N's section; note BASE" [label="yes"];
    "More tasks remain?" -> "Final review pass (inline, references/code-reviewer.md)" [label="no"];
    "Final review pass (inline, references/code-reviewer.md)" -> "Re-grade, then: Critical/Important → ONE fix pass, each fix RED→GREEN + green suite; Minor → notes";
    "Re-grade, then: Critical/Important → ONE fix pass, each fix RED→GREEN + green suite; Minor → notes" -> "Use superpowers:finishing-a-development-branch";
}
```

## Setup

Ensure the work happens in an isolated workspace: use
superpowers:using-git-worktrees to create one or verify the existing one.
Never start implementation on a main/master branch without your human
partner's explicit consent.

Conversation memory does not survive compaction. An executor that loses
its place re-implements tasks whose commits already exist. Track progress
in the plan file, not only in todos. Harness todos are a live view; the
plan file is the record.

- **Checkboxes:** tick a step's `- [ ]` to `- [x]` when its `Expected:`
  output matched (or, for a step with no command, when it is done). Never
  tick ahead of the evidence.
- **Execution Notes:** if the plan has no `## Execution Notes` section,
  append one at the end of the file. Pre-flight rows, rulings, task
  completion lines, and final review results all go there, one line each.
- **Commit the record with the work:** plan-file edits go into the same
  commit as the task's code, so the git history and the plan never
  disagree.
- **Resuming:** if the plan already has ticked steps, they are DONE — do
  not redo them; resume at the first unticked step. Their commits exist in
  git even when your context no longer remembers making them: after
  compaction, trust the plan file and `git log` over your own
  recollection. A ticked step with no matching commit is a finding: note
  it and re-verify that step before moving on.

Read the plan once, note its context and Global Constraints, and create a
todo per task. If the plan names a Spec, read that too: the spec is the
authority the plan argues from, and conflicts inside the plan resolve
against it. A plan with no reachable spec gets a note saying so — rulings
made without one are provisional.

**REQUIRED SUB-SKILL:** load superpowers:test-driven-development now,
before Task 1. It governs every step of every task below; a plan whose
steps already say "write the failing test first" does not exempt you
from reading it.

Before Task 1, scan the plan for conflicts between tasks. The plan's
Interfaces blocks tell you where to look: for every task that consumes
what an earlier task produces, one Execution Notes row — the two tasks,
what one produces against what the other consumes, and what you found.
Tasks that share nothing get no row; a plan whose tasks share nothing gets
the single line `Pre-flight: no shared interfaces`. Rule on each conflict a
row surfaces with the spec as the binding authority, record the ruling
beside its row, and start Task 1. Each task's own text is checked when you
read its section, not here.

## The Task Loop

Everything you print, and every tool result, stays resident in your
context for the rest of the session. Redirect long test output to a file
and read its tail; read the task's section, not the whole plan.

### 1. Take the task

- Read Task N's section of the plan, including tasks you remember from
  setup: what you remember is a summary, the section has the exact values,
  signatures, and test cases.
- Note BASE (`git rev-parse HEAD`): the commit this task's range starts
  from.
- Mark the task's todo in_progress.

Bookkeeping rides along with work — a checkbox tick in the same edit
session as the step it records, a notes line in the same commit as the
code, never a separate round of its own.

### 2. Work the steps

The plan's steps are already in RED-GREEN order; follow them in that
order under superpowers:test-driven-development, loaded at setup. A test
step's code is written first and run first. Watching it fail is a step,
not a formality — a test that passes before the implementation exists is
a finding about the test.

Every step that runs a command has an `Expected:` line. Run the command,
read its output, and compare. Three outcomes:

- **Matches.** Tick the step. Next step.
- **The code is wrong.** Use superpowers:systematic-debugging. Find the
  cause; never patch the symptom to make the step's output match.
- **The plan is wrong** — a step contradicts the spec, an interface from an
  earlier task doesn't match what this task consumes, a command that
  cannot work. Rule on the smallest change that satisfies the spec, note
  it as `Task <N>: Ruling: <finding> — <what you decided and why>`, and
  continue. The ruling is carried, not remembered: later tasks that touch
  the same interface read it from Execution Notes.

Commit as the plan's commit steps say. A task that spans several commits
is fine; BASE is where the task's range starts, never `HEAD~1`.

### 3. The completion contract

Before a task's completion line, all of the following are true, with
evidence in this session — not inferred from the diff looking right:

- Every test the task names exists and ran in this task, and you read
  the output.
- The final test run for the task passed — the task's test command, run
  in this session and its output read.
- Every `Expected:` line in the task was compared against real output,
  and its step is ticked.
- Every deviation from the task has a `Ruling:` line in Execution Notes.

**REQUIRED SUB-SKILL:** superpowers:verification-before-completion governs
the claim. If any item is missing, the task is not complete: finish it.

### 4. Complete the task

Before the task's final commit, run the test command the task names for
the whole task and read the output. Only if it passes, append the
completion line to Execution Notes:

`Task <N>: complete (from <base7>, tests: <command> → <result>)`

and include it, with the ticked checkboxes, in the task's final commit.
The commit range is `<base7>..` the commit that carries this line; `git
log` holds it, so the line never needs a hash that does not exist yet. A
failing run records nothing; the task is not complete. When it records,
mark the todo complete and take the next task.

## Context Reminders

A hook watches how large this session's context has grown. When it
passes the threshold, a reminder arrives telling you the size. When it
does:

1. Bring the current step to a recoverable state: its output read, its
   checkbox ticked if it passed, any ruling noted, the work committed. Do
   not start the next step.
2. Stop and tell your human partner the context is at that size and ask
   them to run `/compact`. You cannot run it yourself.
3. After compaction, follow After Compaction below.

## After Compaction

Compaction replaces the conversation with a summary. The summary is not
the record; the plan file is. A hook reminds you of this right after
compaction and lists the plans with unticked steps. Before any other work:

1. If this skill's instructions are no longer in your context, invoke
   chyzwar:beginner-executing-plans again.
2. Re-read the plan file in full: every task, the checkboxes, and
   Execution Notes. Read the spec again if the plan names one.
3. Run `git log --oneline` and check that each ticked step's commit
   exists. A ticked step with no matching commit is a finding: note it and
   re-verify that step.
4. Tell your human partner where the work stands: which tasks are
   complete, which task is current, and its first unticked step.
5. Recreate the todos for the remaining tasks and resume at the first
   unticked step.

## Final Review

After the last task's completion line, review the whole branch as a
separate pass. MERGE_BASE is the commit the branch started from, e.g.
`git merge-base main HEAD`. Write the review material to a file and read
it from there:

```bash
{ git log --oneline MERGE_BASE..HEAD; git diff --stat MERGE_BASE..HEAD; git diff -U10 MERGE_BASE..HEAD; } > review.diff
```

Review it by following [references/code-reviewer.md](references/code-reviewer.md),
with the plan and spec beside it. Check each line of the plan's Review
Focus section deliberately (the input classes and failure modes the plan's
tests do not exercise), and weigh the `Ruling:` lines in Execution Notes
as calls someone else made. Do not shortcut it into a skim of a diff you
remember writing.

Write `Final review: self-review (inline)` to Execution Notes, and say so
in your final message: a self-review by the author is weaker than a fresh
reviewer, and your human partner decides whether that is enough before
merge.

Sort the findings before you act on any of them. The review's severity
labels are advice; the gate is yours. Its "Declined to judge" list is
yours too: every line there is a ruling you make and note, exactly like
a plan conflict — `Final: Ruling: <behavior the review set aside> —
<what a reasonable person using this software gets, and why that stands
or why it is now a finding> — <cost if wrong>`. Re-grade first, by effect: the
spec is a vision document, and a finding's grade is what a reasonable
person using this software gets if it ships, not whether the spec names
the input that triggers it — a finding graded Minor because the spec was
silent has graded the spec, not the effect. Then:

- **Critical and Important** enter the fix pass.
- **Minor** goes to Execution Notes as `Final: minor (deferred): <one-liner>`
  and to your final message under "Deferred minors". Minors never enter
  the fix pass, and never become rulings — a ruling is a decision about a
  conflict, not a note that you declined a polish suggestion.

Fix the Critical and Important findings in ONE pass. Each fix is verified
by TDD: write the test that reproduces the finding, watch it fail, make it
pass, then run the whole suite. Record each in Execution Notes as
`Final: fixed <finding> — <test name> RED→GREEN, suite <N>/<N>`. A fix
without a test that failed first is not verified; a suite that is not
green after the pass means the pass is not over. Do not run a second
review: the covering tests already answer "addressed" and the suite run
already answers "broke nothing".

A finding you decide not to fix is a ruling — `Final: Ruling: <finding> —
<why the code stands> — <cost if wrong>` — and reaches your human partner
in the rulings list. There is no second fix pass.

Delete `review.diff` when the pass is done; it is scratch, not record.

## Finish

Collect every Execution Notes line containing `Ruling:` into your final
message under "Rulings I made", in the order you made them, each with what
it costs if wrong, and every `minor (deferred)` line under "Deferred
minors". Both lists are exhaustive. Your final message is the only place
the decisions you took on your human partner's behalf — and the findings
you chose not to act on — reach them.

Use superpowers:finishing-a-development-branch.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I remember what Task N says" | You remember a summary. The task's section has the exact values. Read it. |
| "The plan's code is right, skip watching the test fail" | A test you never saw fail proves nothing. It is one step. Run it. |
| "I'll run the full suite at the end instead of per step" | Per-step runs are how you learn which step broke it. The end-of-task run is the contract, not a substitute. |
| "The plan is wrong here, I'll just do the right thing" | Do the right thing and note the ruling. An unrecorded deviation is a decision made in secret. |
| "I'll tick the boxes and write the notes after a few tasks" | Compaction does not wait for a convenient moment. Tick each step as it passes; commit the notes with the code. |
| "Let me check in before the next task" | Progress prompts spend your partner's time. Only the five stops stop you. |
| "The per-task tests passed; the final review pass is redundant" | Tests check what you anticipated. The review pass reads the whole diff against the spec and the Review Focus lines. |
| "Tests should pass, the change was trivial" | "Should" is not evidence. The contract requires the command and its output. |
| "The review said Minor, so it's Minor" | The label graded the spec's silence. Grade what the person gets. Re-grade, then gate. |
| "The fix is obvious, no need for a failing test first" | The failing test is the only proof the finding was real and is now gone. Without it you have a diff and a hope. |
| "I'll fix the minors too while I'm in there" | Every minor you fix is a test, a fix, and a suite run your partner did not ask for. Note them; your partner decides. |
| "The context reminder can wait until this task is done" | A task can be many steps. Finish the current step, commit, and stop. |

## Example Workflow

```
You: I'm using the beginner-executing-plans skill to implement this plan.

[Setup: worktree verified]
[Read plan once: docs/plans/feature-plan.md; spec read]
[No ticked steps, no Execution Notes — fresh start; append ## Execution Notes]
[Pre-flight scan: 2 shared-interface rows, clean; written to Execution Notes]
[Create todos for all tasks]

Task 1: Hook installation script

[Read Task 1's section; BASE a1b2c3d]
[Step 1: write failing test — written; tick]
[Step 2: run it — FAIL: install_hook not defined. Matches Expected; tick]
[Step 3: implement — written; tick]
[Step 4: run it — PASS 1/1. Matches Expected; tick]
[Contract: tests ran, output read, no deviations]
[npm test -- hooks → 1/1 pass; Execution Notes: Task 1: complete (from a1b2c3d, tests: npm test -- hooks → 1/1 pass)]
[Step 5: tick; commit code + plan file — d4e5f6a]

Task 2: Recovery modes

[Read Task 2's section; BASE d4e5f6a]
[Step 2: run failing test — FAIL, but on an import error: Task 1 exported
 installHook, Task 2 consumes install_hook]
[Ruling: Task 2's consumer name is a typo against Task 1's Produces block;
 use installHook — Execution Notes: Task 2: Ruling: install_hook → installHook — matches Task 1 Produces — cost if wrong: one rename]
[Steps 2-4 as planned, each ticked]
[npm test -- recovery → 8/8 pass; Execution Notes: Task 2: complete (from d4e5f6a, tests: npm test -- recovery → 8/8 pass)]
[Step 5: tick; commit code + plan file — b7c8d9e]

...

[Hook: context at ~512k tokens]
[Task 4 Step 3 passed: ticked, committed. Stop.]
You: Context is at about 512k tokens. Please run /compact; I'll resume from the first unticked step in the plan.

[User runs /compact. Hook: context was compacted; plans with unticked steps: docs/plans/feature-plan.md]
[Re-read the plan in full + Execution Notes; git log matches ticked steps]
You: Tasks 1-3 complete. Task 4 is current; Step 4 (run the test) is next.
[Recreate todos for Tasks 4-6; continue at Task 4 Step 4]

...

[After all tasks: write review.diff for MERGE_BASE..HEAD; review it per references/code-reviewer.md]
Review: One Important finding — progress reporting interval hardcoded. Two Minor.
[Re-grade: Important stands; minors → Execution Notes as deferred]
[Fix pass: test_progress_interval_configurable RED → extract PROGRESS_INTERVAL → GREEN; suite 12/12; commit]
[Execution Notes: Final: fixed hardcoded interval — test_progress_interval_configurable RED→GREEN, suite 12/12]

Final review was a self-review by the implementer (inline).

Rulings I made:
- Task 2: install_hook → installHook (typo; cost if wrong: one rename)

Deferred minors:
- README lacks a usage example
- recovery.js could split verify/repair into two files

Using superpowers:finishing-a-development-branch.
```
