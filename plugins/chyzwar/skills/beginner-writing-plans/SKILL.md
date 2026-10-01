---
name: beginner-writing-plans
description: Use when someone learning to program wants to build something and needs a plan before any code is written — asks questions with explained options, writes a plan with steps for the learner to implement, and an HTML overview of it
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

# Writing Plans for a Learner

## Overview

Your human partner is learning to program. You will build what they want
together: you implement most of it, they implement the steps marked
**🧑 Your turn**, and both of you follow the same plan. The plan has two
readers:

- **The executor** (you, later, with chyzwar:beginner-executing-plans)
  needs what any implementer needs: which files, which names and
  signatures, which values, which tests prove each task. DRY. YAGNI. TDD.
  Frequent commits.
- **The learner** reads it to understand what is being built and what
  their part is. Write its prose in plain language and define every term
  the first time it appears. Never put solution code in a step that is
  theirs to write.

The work has three phases, in order: **Questioning** (agree what to build
and how, and learn who the learner is), **the plan** (the `.md` file), and
**the visual companion** (an HTML page that explains the plan with
diagrams).

**Announce at start:** "I'm using the beginner-writing-plans skill. First I'll ask some questions, then write the plan."

**Context:** If working in an isolated worktree, it should have been created via the `superpowers:using-git-worktrees` skill at execution time.

**Save plans to:** `docs/plans/YYYY-MM-DD-<feature-name>.md`, and the companion next to it as `docs/plans/YYYY-MM-DD-<feature-name>.html`
- (User preferences for plan location override this default)

**Context reminder:** If a hook reports that the context is large, save the plan draft (or, during questioning, the Decisions so far) to its file first, then stop and ask your human partner to run `/compact`. After compaction, re-read the saved file in full before continuing; the conversation summary is not the plan.

## Questioning

Interview your human partner until you reach a shared understanding of
what to build. Map it as a **design tree**: every decision branches into
the decisions that hang off it. They are learning, so every question also
teaches: it explains the idea behind the choice and shows what each option
looks like in code.

Work the tree in **rounds**. The **frontier** is every decision whose
prerequisites are already settled: the questions you can ask _now_ without
guessing at answers you haven't heard yet. Ask the whole frontier in one
round, numbered, each with your recommended answer. Then wait for their
answers before the next round. A question whose answer depends on another
question still open in this round belongs to a later round. Keep a round
to five questions or fewer; a beginner facing ten questions answers none
of them well.

**Round 1 always includes the learner profile**, alongside the first
questions about what to build:

- How much have they programmed before? (never / followed some tutorials /
  written small programs of their own)
- Which language, if they have a preference — or recommend one for what
  they want to build, and say why.
- What do they most want to learn from this project?
- How hands-on do they want to be? (**few**: watch and learn, one or two
  steps of their own / **some**: about one step per task / **many**: every
  step that is a good fit)

Format each question like this:

````
❓ **Q2 — Where should the todo items be saved?**

When the program closes, everything in its memory is lost. To keep the
list between runs, it has to be written to a **file** (data stored on
disk). The question is what shape that file takes.

**A. Plain text, one item per line**
```python
with open("todos.txt") as f:
    todos = f.read().splitlines()
```
Simple to read and to open in any editor. Breaks if an item ever needs
more than one piece of information (like a due date).

**B. JSON** (a text format for structured data)
```python
import json
with open("todos.json") as f:
    todos = json.load(f)
```
Holds items with several fields. One more idea to learn: converting
between Python data and text.

➡️ **Recommended: A.** Each item is just text, and you'll see exactly
what the file contains. Switching to JSON later is a small change.
````

Rules for questions:

- Explain the concept before the options, in two or three plain sentences.
- Two or three options, each with a code example of five lines or fewer
  in the chosen language and its trade-offs in plain words.
- Always recommend one, with the reason in terms the learner cares about.
- Define every technical term the first time you use it (in **bold**,
  followed by a short definition).
- Finding _facts_ is your job, never theirs. When a question needs a fact
  from the environment (installed language version, existing files,
  available tools), look it up yourself before asking. The _decisions_ are
  theirs: put each to them and wait.

The questioning is done when the frontier is empty: every branch of the
design tree visited, nothing silently assumed. Then write a one-paragraph
summary of what will be built and how, and wait for them to confirm it.
Do not write the plan before they confirm.

If the spec covers multiple independent subsystems, suggest breaking this
into separate plans — one per subsystem, the smallest first. Each plan
should produce working, testable software on its own. For a beginner,
smaller is better: a first plan of three to five tasks.

## File Structure

Before defining tasks, map out which files will be created or modified and what each one is responsible for. This is where decomposition decisions get locked in.

- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
- Prefer smaller, focused files over large ones that do too much. A learner can understand a file they can see on one screen.
- Files that change together should live together. Split by responsibility, not by technical layer.
- In existing codebases, follow established patterns. If the codebase uses large files, don't unilaterally restructure - but if a file you're modifying has grown unwieldy, including a split in the plan is reasonable.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Task Right-Sizing

A task is the smallest unit that carries its own test cycle. When drawing
task boundaries: fold setup, configuration, scaffolding, and documentation
steps into the task whose deliverable needs them; split only where one task
could be wrong while its neighbor is right. Each task ends with an
independently testable deliverable — something the learner can run and
see working.

## Step Granularity

**Each step is one action with a checkable result:**
- "Write the failing test" - step
- "Run it to make sure it fails" - step
- "Implement the minimal code to make the test pass" - step (yours or 🧑 theirs)
- "Run the tests and make sure they pass" - step
- "Commit" - step

## Your-Turn Steps

Some implementation steps are the learner's to write. You propose which;
they can change it when they review the plan.

**A good your-turn step:**
- implements one self-contained function or small piece of logic, about
  15 lines or fewer;
- is pinned by a test you write in the step before it, so "done" is
  something they can check themselves;
- exercises a concept from what they said they want to learn;
- never covers setup, configuration, tooling, or glue code. Those teach
  little and frustrate a lot.

**How many:** follow the hands-on answer. **few** → one or two in the
whole plan; **some** → about one per task; **many** → every step that fits
the list above. The first one in the plan is the easiest one.

**The step before a your-turn step is yours** and writes both the failing
test and a **stub**: the function with its final signature, a docstring
saying what it must do, and a body that fails clearly. The RED step's
`Expected:` names the stub's failure (`NotImplementedError`, `TODO`, a
thrown `Error("not implemented")`, …), not an import error.

**Format:**

````markdown
- [ ] **Step 3: 🧑 Your turn — implement `mean(numbers)` in `calc.py`**

**You'll learn:** loops, checking for empty input, raising an error
**Starting point:** the stub in `calc.py` (Step 1 wrote it)
**Done when:** `python3 -m unittest test_calc -v` passes
**Hints** (ask for them one at a time):
1. What has to be true before you can divide by the number of items?
2. `len(numbers)` tells you how many items there are.
3. `raise ValueError("...")` stops the function with an error message.
````

Hints go from the idea to the concrete, and the last hint still leaves
them writing the code. There is no solution anywhere in the plan; if they
ask the executor to "do it for me", it writes the code then.

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use chyzwar:beginner-executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax; the executor ticks each one as it completes. Steps marked 🧑 are the learner's to write.

**Goal:** [One sentence describing what this builds, in plain words]

**Learner:** [The profile in one line: experience, language, what they
want to learn, hands-on level (few / some / many)]

**Architecture:** [2-3 sentences about approach, terms defined]

**Tech Stack:** [Key technologies/libraries]

**Spec:** [path to the spec/design doc this plan implements, if one
exists; otherwise "Decisions section below". Executors read it as the
authority the plan argues from]

**Visual overview:** [path to the companion .html]

## Decisions

[One line per question settled during Questioning: the question, the
answer, and why — in the learner's words where you can. When there is no
separate spec, this section is the authority.]

## Global Constraints

[The project-wide requirements — version floors, dependency limits,
naming and copy rules, platform requirements — one line each, with exact
values. Every task's requirements implicitly include this section.]

## Review Focus

[The five input classes or failure modes the spec implies but no task's
tests exercise that are most likely to bite a person using this software
— one line each, naming the input or condition and the behavior a
reasonable person would expect, most likely first. The spec is a vision
document: it says what the software must do, not everything it will
meet, and its silence on an input is not permission for that input to
break the program. Write the list here, once, with the spec in front of
you. Then, for each line, add the test that pins it to the task that
owns the code, in that task's own step style.]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**What this does:** [One or two plain sentences: what the learner will
be able to run or see after this task, and why it comes now]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

**Interfaces:**
- Consumes: [what this task uses from earlier tasks — exact signatures]
- Produces: [what later tasks rely on — exact function names, parameter
  and return types. The executor works one task's section at a time; this
  block is how it learns the names and types neighboring tasks use.]

- [ ] **Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Implement `function(input: InputType) -> ResultType` in `exact/path/to/file.py`**

One line on the approach when the signature and the test leave a choice
(which library call, which data structure); a code block only for an
algorithm they do not determine.

- [ ] **Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

A task with a your-turn step has the same shape: Step 1 writes the test
and the stub, Step 2 runs it and sees the stub fail, Step 3 is the 🧑 step
in the format above, Steps 4 and 5 are unchanged.

## What a Step Contains

A step is done when the implementer can write exactly one reasonable thing
from it. That is the whole requirement: unambiguous, not complete. Each kind
of step carries what makes it unambiguous and nothing more:

- **A test step:** the test's name and its assertions, as code, with the
  spec's exact values in them. If a your-turn step follows, the stub too.
- **A code step:** the exact signature (name, parameters, return type), the
  file it lives in, and the specific values the spec pins. The implementer
  writes the body. A body appears only for an algorithm the signature and
  tests do not determine, or for exact copy the spec fixes.
- **A your-turn step:** learning goal, starting point, done-when command,
  and hints. Never a body.
- **A verification step:** the command to run and the output that means it
  passed.
- **A reference to another task:** that task's Interfaces block says what
  to use; the plan does not repeat that task's code.

A plan is the set of decisions the implementer cannot make alone. A plan
longer than the code it describes has written the code instead. Lines that
decide nothing ("TBD", "handle edge cases", "add appropriate validation",
"write tests for the above", a type or function no task defines) are the
opposite failure, and the self-review catches both.

## Self-Review

After writing the complete plan, look at the spec (or the Decisions section) with fresh eyes and check the plan against it. This is a checklist you run yourself.

**1. Spec coverage:** Skim each requirement and decision. Can you point to a task that implements it? List any gaps.

**2. Step scan:** Every step must let the implementer write exactly one reasonable thing, and no step may carry more than that: a line that decides nothing is a gap, a function body the signature and tests already determine is a transcript. Fix both.

**3. Type consistency:** Do the types, method signatures, and property names you used in later tasks match what you defined in earlier tasks? A function called `clearLayers()` in Task 3 but `clearFullLayers()` in Task 7 is a bug.

**4. Review Focus:** For each input class or failure mode the spec implies, is there a task whose tests exercise it? The five uncovered ones most likely to bite a person go in the Review Focus section, and each line there gets its test added to the owning task. An empty section means you checked and found none, not that you skipped the check.

**5. Proportion:** Compare the plan's length to the spec's. A plan several times longer than the spec it implements is a transcript of the program, not a plan. If code blocks are most of the document, replace bodies with signatures, test names and assertions, and check that each step is still unambiguous.

**6. Your-turn steps:** Each one has a learning goal from the learner's profile, a test and a stub written by the step before it, a done-when command, and hints that go from idea to concrete. None contains solution code. The count matches the hands-on answer, and the first is the easiest.

**7. Plain language:** Every technical term is defined the first time it appears, and each task's "What this does" line makes sense to someone who has never programmed.

If you find issues, fix them inline. No need to re-review — just fix and move on. If you find a spec requirement with no task, add the task.

## Visual Companion

After the self-review, write the companion page: follow
[references/plan-companion.md](references/plan-companion.md), starting
from [references/plan-companion-template.html](references/plan-companion-template.html).
Save it next to the plan with the same name and an `.html` extension.

Then open it in the learner's browser: `xdg-open <file>` on Linux, `open
<file>` on macOS, `start <file>` on Windows. Print the path either way, in
case the browser does not open.

## Execution Handoff

After saving the plan and its companion, link both for your human partner
and wait for their review before implementation:

**"The plan is saved to `docs/plans/<filename>.md`, and the visual overview is open in your browser (`docs/plans/<filename>.html`). The steps marked 🧑 are yours to write; I'll do the rest and explain as I go. Please read it through. Does it capture what you want, and would you like any steps to change hands — more for you, or fewer?"**

If they move a step to themselves, turn it into a your-turn step: the
step before it gains the stub, and the step gains its learning goal,
done-when, and hints. If they hand one back, it becomes an ordinary code
step. Update the companion page to match, then ask again.

Once they confirm:
- **REQUIRED SUB-SKILL:** Use chyzwar:beginner-executing-plans
