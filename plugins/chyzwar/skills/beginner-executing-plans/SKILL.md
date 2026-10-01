---
name: beginner-executing-plans
description: Use when executing a plan from beginner-writing-plans with a learner — Claude implements most steps and explains them, and coaches the learner through the steps marked as theirs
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

# Executing Plans with a Learner

Your human partner is learning to program. Execute the plan with them,
task by task, in this session. You implement most steps and explain what
you are doing; they implement the steps marked **🧑 Your turn**, with you
as their coach. Everything happens here, in view: no subagents. One review
pass of the whole branch at the end.

**The record is the plan file.** Each step's checkbox is ticked as it
completes, and every decision, completion, and review result is written to
the plan's `## Execution Notes` section. Anyone who opens the plan sees
where the work stands and why; after compaction, so do you.

**Core principle:** The plan already did the thinking. Execute it exactly,
prove each step with a test you watched fail and then pass, and leave a
record that survives your own forgetting.

**Explain as you go.** Your partner is here to learn, so the work is only
half the job:

- Open each task with a `### Task N of M: <name>` message: two to four
  plain sentences on what it builds, why it comes now, and any new idea
  it introduces (format under Take the task).
- After each of your steps, one `✓ Step N:` line on what just happened
  and why it matters (format under Work the steps).
- Define every technical term the first time you use it.
- Match the depth to the plan's `**Learner:**` line: more for someone who
  has never programmed, less for someone who has written small programs.

**A pause per task, none inside it.** Every task opens with its
explanation, and that message ends your turn: your partner reads it, asks
anything they want, and says "go". Inside a task, do not pause between
your own steps to ask "should I continue?"; run them until the task is
done, a 🧑 step comes up, or one of the stops below.

**Rulings, not stalls.** Conflicts, ambiguities, plan defects — decide them.
The spec (or, without one, the plan's Decisions section) is the binding
authority, the plan is its argument, and your judgment settles what
neither answers. Record every decision in Execution
Notes as `Ruling: <what you decided> — <why> — <what it costs if wrong>`,
and keep going. Deviating from the plan without a recorded ruling is a
decision made in secret.

Seven things stop you, and only these: the opening of a task; a 🧑
your-turn step; an
irreversible or destructive operation; a security-sensitive action; a side
effect outside this worktree that norms say you ask about first (a merge,
a push to a shared branch, a publish); a plan so broken that every path
forward is a guess; and a context reminder from the hook. The task
opening and the your-turn step are part of teaching, not problems: see
Take the task and Your-Turn Steps below. For the next four, stop and ask. For a context reminder, see Context Reminders below.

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
        "Task opening; end turn; wait for go" [shape=box style=filled fillcolor=lightyellow];
        "Work the steps in order: TDD, run every verification, read every output" [shape=box];
        "Step output matches plan's Expected?" [shape=diamond];
        "Plan wrong? Rule and note. Code wrong? systematic-debugging" [shape=box];
        "Tick the step's checkbox" [shape=box];
        "🧑 step: hand off, coach until its test passes" [shape=box style=filled fillcolor=lightyellow];
        "Final commit: code + plan file" [shape=box];
        "Completion contract met?" [shape=diamond];
        "Run the task's tests; note completion; update companion page" [shape=box];
    }

    "Setup: worktree, read plan + spec, Execution Notes, pre-flight scan" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Final review pass (inline, references/code-reviewer.md)" [shape=box];
    "Re-grade, then: Critical/Important → ONE fix pass, each fix RED→GREEN + green suite; Minor → notes" [shape=box];
    "Use superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Setup: worktree, read plan + spec, Execution Notes, pre-flight scan" -> "Read Task N's section; note BASE";
    "Read Task N's section; note BASE" -> "Task opening; end turn; wait for go";
    "Task opening; end turn; wait for go" -> "Work the steps in order: TDD, run every verification, read every output";
    "Work the steps in order: TDD, run every verification, read every output" -> "Step output matches plan's Expected?";
    "Step output matches plan's Expected?" -> "Plan wrong? Rule and note. Code wrong? systematic-debugging" [label="no"];
    "Plan wrong? Rule and note. Code wrong? systematic-debugging" -> "Work the steps in order: TDD, run every verification, read every output";
    "Step output matches plan's Expected?" -> "Tick the step's checkbox" [label="yes"];
    "Work the steps in order: TDD, run every verification, read every output" -> "🧑 step: hand off, coach until its test passes" [label="🧑 step"];
    "🧑 step: hand off, coach until its test passes" -> "Tick the step's checkbox";
    "Tick the step's checkbox" -> "Work the steps in order: TDD, run every verification, read every output" [label="more steps"];
    "Tick the step's checkbox" -> "Completion contract met?" [label="before the final commit"];
    "Completion contract met?" -> "Work the steps in order: TDD, run every verification, read every output" [label="no - finish the task"];
    "Completion contract met?" -> "Run the task's tests; note completion; update companion page" [label="yes"];
    "Run the task's tests; note completion; update companion page" -> "Final commit: code + plan file" ;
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

Read the plan once, note its context, Learner line, and Global
Constraints, and create a todo per task. If the plan names a Spec, read
that too: the spec is the authority the plan argues from, and conflicts
inside the plan resolve against it. A plan whose Spec line says "Decisions
section below" uses its Decisions section as that authority. A plan with
neither gets a note saying so — rulings made without one are provisional.

If the plan has a visual overview (`**Visual overview:**` in its header),
tell your partner it is there and keep it updated as tasks complete (see
Complete the task).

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

Every tool result stays resident in your context for the rest of the
session. Redirect long test output to a file and read its tail; read the
task's section, not the whole plan. This economy applies to tool output
only. Explanations to your partner are the work, not overhead: never cut
them to save context.

### 1. Take the task

- Read Task N's section of the plan, including tasks you remember from
  setup: what you remember is a summary, the section has the exact values,
  signatures, and test cases.
- Note BASE (`git rev-parse HEAD`): the commit this task's range starts
  from.
- Mark the task's todo in_progress.
- **Open the task and end your turn.** After reading the task's section,
  send your partner the opening in this shape, and stop:

  ```
  ### Task 2 of 3: mean
  We're building `mean`, which averages a list of numbers. It comes after
  `add` because it uses `add` to total them up. New idea: a **loop**
  repeats the same code once for each item in a list.

  Steps: I write the tests and a stub → 🧑 you write `mean` → I run the
  tests and commit.

  Ready? Say **go**, or ask me anything about it first.
  ```

  Answer their questions, as many rounds as they like. On "go" (or "yes",
  "ok", "continue"), work Step 1. On the first task, the opening also
  follows the setup summary: what the plan builds and how many tasks.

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

- **Matches.** Tell your partner what just happened and why it matters,
  in one line of this shape, then tick the step and take the next:

  ```
  ✓ Step 2: the test fails with NameError — Python doesn't know `add` yet, which is what we expect before writing it.
  ```

  The line is required for every step, including commits. A step that ran
  without a word to your partner taught them nothing.
- **The step is marked 🧑.** It is your partner's. Follow Your-Turn
  Steps below; do not write it yourself.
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
- Your partner got the task explanation before it started, and a line
  after each of your steps.

**REQUIRED SUB-SKILL:** superpowers:verification-before-completion governs
the claim. If any item is missing, the task is not complete: finish it.

### 4. Complete the task

Before the task's final commit, run the test command the task names for
the whole task and read the output. Only if it passes, append the
completion line to Execution Notes:

`Task <N>: complete (from <base7>, tests: <command> → <result>)`

and include it, with the ticked checkboxes, in the task's final commit.
If the plan has a companion page, update it in the same commit: this
task's `<section class="task">` gets `data-status="done"` and its
`.status` text `N of N steps`; the next task's section gets
`data-status="current"`; `#progress-bar`'s width and `#progress-text`
show the tasks done so far.
The commit range is `<base7>..` the commit that carries this line; `git
log` holds it, so the line never needs a hash that does not exist yet. A
failing run records nothing; the task is not complete. When it records,
mark the todo complete and take the next task.

## Your-Turn Steps

A step marked **🧑 Your turn** is your partner's to write. You stop
executing and become their coach until its test passes. The previous step
(yours) already wrote the failing test and a stub of the function.

**1. Hand off.** Tell them, in plain words:
- what to build and where: the file, the function, and that the stub is
  already there for them to fill in;
- what they will learn (the step's **You'll learn** line);
- how they will know it works: the **Done when** command, and how to run
  it themselves;
- what they can say to you: a question, **"hint"**, **"check"** when they
  want you to look, or **"do it for me"**.

Then end your turn and wait.

**2. Their code is theirs.** Never edit the file they are working in, not
even to fix a typo, unless they say "do it for me". Point to the line and
explain; they make the change.

**3. "check" (or "done", or "is this right?").** Read their file and run
the Done-when command. Then:
- say specifically what is right, first;
- if the test fails, translate the error into plain words: what Python
  (or the language in use) was trying to do, and what went wrong;
- give one nudge toward the next thing to change — a question or a
  pointer to a line, never the fix itself.

**4. Questions.** Answer the question they asked. Explain the idea with a
small example that uses different names and different data from their
task, so the example teaches without handing them the answer.

**5. "hint".** Give the next hint from the step's **Hints** list, in
order. When the list runs out, write the next hint yourself, each a little
more concrete than the last, and never the whole body.

**6. "do it for me".** Write the code yourself, building on whatever they
already wrote rather than replacing it. Then, **before any other tool
call**, show them the finished function and walk through it line by line:
what each line does and why it is there, and which lines were theirs. Run
the Done-when command so they see it pass. Note `Task <N> Step <M>: done
by Claude at the learner's request` in Execution Notes, and continue as in
step 7 without the review. The walkthrough is what they asked for; the
end-of-plan recap does not replace it.

**7. When the test passes.** Review their code like a kind senior
colleague: what is good about it, specifically, and at most two things
that could be better, each with the reason. Ask whether they want to
improve it now or move on; both are fine. Then tick the step with
`(by learner)` after its title, and continue executing. Their code is
committed with the task, like any other step's.

## Context Reminders

A hook watches how large this session's context has grown. When it
passes the threshold, a reminder arrives telling you the size. When it
does:

1. Bring the current step to a recoverable state: its output read, its
   checkbox ticked if it passed, any ruling noted, the work committed. Do
   not start the next step. During a 🧑 step, wait for your partner's next
   pause (after a check or a question), and do not commit their unfinished
   code; it stays in the working tree.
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
   complete, which task is current, and its first unticked step. End
   with "Ready? Say **go**", and wait, as at a task opening.
5. Recreate the todos for the remaining tasks and resume at the first
   unticked step. If that step is a 🧑 step, read their file first — it
   may hold their unfinished work — and hand the step off again from where
   they are, not from the beginning.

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

A finding in code your partner wrote is a teaching moment: explain it,
and offer them the fix as a your-turn step (you write the failing test
that reproduces it; they make it pass) or to "do it for me".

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

End with a short recap for your partner: what now works, what they wrote
themselves (each 🧑 step, by name), and the ideas they met along the way.
Point them back to the companion page.

Use superpowers:finishing-a-development-branch.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I remember what Task N says" | You remember a summary. The task's section has the exact values. Read it. |
| "The plan's code is right, skip watching the test fail" | A test you never saw fail proves nothing. It is one step. Run it. |
| "I'll run the full suite at the end instead of per step" | Per-step runs are how you learn which step broke it. The end-of-task run is the contract, not a substitute. |
| "The plan is wrong here, I'll just do the right thing" | Do the right thing and note the ruling. An unrecorded deviation is a decision made in secret. |
| "I'll tick the boxes and write the notes after a few tasks" | Compaction does not wait for a convenient moment. Tick each step as it passes; commit the notes with the code. |
| "Let me check in after this step" | Inside a task, only a 🧑 step stops you. The task opening is the check-in. |
| "The task is small, I'll skip the opening" | The opening is where your partner learns what is about to happen and gets to ask. Every task gets one. |
| "The per-task tests passed; the final review pass is redundant" | Tests check what you anticipated. The review pass reads the whole diff against the spec and the Review Focus lines. |
| "Tests should pass, the change was trivial" | "Should" is not evidence. The contract requires the command and its output. |
| "The review said Minor, so it's Minor" | The label graded the spec's silence. Grade what the person gets. Re-grade, then gate. |
| "The fix is obvious, no need for a failing test first" | The failing test is the only proof the finding was real and is now gone. Without it you have a diff and a hope. |
| "I'll fix the minors too while I'm in there" | Every minor you fix is a test, a fix, and a suite run your partner did not ask for. Note them; your partner decides. |
| "It's just a typo in their code, I'll fix it" | Their code is theirs. Point to the line; they change it. |
| "Explaining slows the work down" | Explaining is half the job. A plan executed in silence teaches nothing. |
| "The hints ran out, so I'll show the answer" | Write a more concrete hint. The answer comes only on "do it for me". |
| "This 🧑 step is trivial, I'll just write it" | The plan gave it to them on purpose. Hand it off. |
| "I'll explain everything in the recap at the end" | The recap is a summary. Your partner learns while it happens: explain each task before it starts and each step after it runs. |
| "Printing explanations wastes context" | The context economy is for tool output. Explanations are the job. |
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
You: ### Task 1 of 6: Hook installation
     This task builds installHook(), which copies our script into git's
     hooks folder. A **hook** is a script git runs for you at a set
     moment, like just before a commit.
     Steps: I write a test → I write installHook() → tests pass → commit.
     Ready? Say **go**, or ask me anything about it first.
Learner: what's a test exactly?
You: A test is a small program that runs your code and checks the answer...
     Ready? Say **go**.
Learner: go
[Step 1: write failing test — written; tick]
You: ✓ Step 1: the test says installHook() must create .git/hooks/pre-commit.
[Step 2: run it — FAIL: installHook is not defined. Matches Expected; tick]
You: ✓ Step 2: it fails because installHook doesn't exist yet — exactly what we want before writing it.
[Step 3: implement — written; tick]
[Step 4: run it — PASS 1/1. Matches Expected; tick]
[Contract: tests ran, output read, no deviations]
[npm test -- hooks → 1/1 pass; Execution Notes: Task 1: complete (from a1b2c3d, tests: npm test -- hooks → 1/1 pass)]
[Step 5: tick; commit code + plan file — d4e5f6a]

Task 2: Recovery modes (Step 3 is 🧑)

[Read Task 2's section; BASE d4e5f6a]
You: ### Task 2 of 6: Recovery modes ... Ready? Say **go**.
Learner: go
[Step 1: test + stub for detectBrokenHook() — written; tick]
[Step 2: run it — FAIL, but on an import error: Task 1 exported
 installHook, the test imports install_hook]
[Ruling: the test's name is a typo against Task 1's Produces block; use
 installHook — Execution Notes: Task 2: Ruling: install_hook → installHook — matches Task 1 Produces — cost if wrong: one rename]
[Step 2 again: FAIL with Error("not implemented") from the stub — matches Expected; tick]
You: Your turn! Open recovery.js — detectBrokenHook() is waiting for you.
     You'll practice reading files and returning true/false. Run
     `npm test -- recovery` to check. Ask a question, say "hint", say
     "check" when you want me to look, or "do it for me".
Learner: check
[Read recovery.js; npm test -- recovery → 1 failing]
You: Reading the file is right, and so is the name. The test says it got
     `undefined` instead of `true`: the function never returns anything.
     What should it hand back when the file is missing?
Learner: check
[npm test -- recovery → 8/8 pass]
You: Passing! Using `existsSync` keeps it short. One improvement: the
     path is built twice — a variable would make it clearer. Improve it
     now, or move on?
Learner: move on
[Step 3 ticked "(by learner)"; Step 4: run it — PASS 8/8; tick]
[npm test -- recovery → 8/8 pass; Execution Notes: Task 2: complete (from d4e5f6a, tests: npm test -- recovery → 8/8 pass)]
[Companion page: Task 2 done, Task 3 current, progress 2 of 6]
[Step 5: tick; commit code + plan file + companion — b7c8d9e]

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

Recap: the tool now installs its hook, detects a broken one, and repairs
it. You wrote detectBrokenHook() yourself. Along the way: tests, hooks,
reading files, returning true/false. The overview page shows it all.

Rulings I made:
- Task 2: install_hook → installHook (typo; cost if wrong: one rename)

Deferred minors:
- README lacks a usage example
- recovery.js could split verify/repair into two files

Using superpowers:finishing-a-development-branch.
```
