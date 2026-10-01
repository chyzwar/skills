# Plan Companion Page

The companion is a single HTML page that explains the plan to the learner
with pictures and plain words. The `.md` plan is the record the executor
works from; the page is the version a beginner can read on its own and
come back to while the work runs.

Start from `plan-companion-template.html` (next to this file). Copy it to
`docs/plans/<plan-basename>.html` and replace every `<!-- fill: … -->`
marker. Keep the CSS, the legend, and the Mermaid script as they are. Do
not leave any marker behind.

## Writing for a beginner

- Short sentences. One idea per sentence.
- Every technical term gets a glossary entry, and its first use on the
  page links there: `<a href="#term-function">function</a>`.
- Describe what the program does for a person before how it is built.
- Use the learner's own words from the Decisions where you can.

## Sections

**Title and subtitle:** the feature name, and the plan's Goal rewritten
for someone who has never programmed.

**Progress:** starts at 0. Set the task count in the text.

**What we're building:** what using the program will look like. Show an
example run in a `<pre>` block (the commands typed and the output seen).
End with one sentence on what the learner will know how to do by the end.

**The big picture:** a Mermaid `flowchart LR` of the files (or modules)
and how they connect: who calls whom, where data is read and saved. Five
to eight nodes. Label edges with verbs (`calls`, `reads`, `saves to`).
Node labels in plain words with the file name underneath, e.g.
`store["Saves the list<br/><code>store.py</code>"]`.

**The road map:** a Mermaid `flowchart TD` with one node per task, in
order. Under each task with a your-turn step, add a node for that step
and give it the `yours` class (`step3["You write mean()"]:::yours`), so
the learner sees at a glance where their turns are.

**The tasks:** one `<section class="task">` per task, `id="task-N"`:
- `data-status`: `current` for Task 1, `todo` for the rest.
- `.status`: `0 of N steps`.
- What it does and why it comes at this point.
- **New ideas:** the concepts this task introduces, each linked to the
  glossary.
- **Files:** the files it creates or changes.
- **Steps:** one `<li>` per step in plain words ("Write a test that checks
  adding 2 and 3 gives 5"). Your-turn steps get `class="yours"`; the CSS
  adds the "🧑 Your turn" label.

**Decisions we made:** one entry per line of the plan's Decisions
section: the question, the choice, and why.

**Glossary:** every term used on the page or in the plan, alphabetical.
Definitions of one or two sentences, with a tiny code example where it
helps. Give each `<dt>` an `id="term-<slug>"` for the links.

## Mermaid

The diagrams use Mermaid 11, loaded from a CDN. Without a network
connection the page still works and shows the diagram source as text, so
keep the source readable: one statement per line, meaningful node IDs.

Check node labels for characters Mermaid treats as syntax (`()`, `[]`,
`{}`, `"`): wrap labels in double quotes, and write `#quot;` for a quote
inside a label.

## Updates

- **During planning:** whenever the plan changes (a step changes hands,
  a task is added), update the page to match before asking for review
  again.
- **During execution:** chyzwar:beginner-executing-plans updates each
  task's `data-status` and `.status` text, and the progress bar
  (`#progress-bar` width as a percentage and `#progress-text`), as tasks
  complete. Keep those IDs and attributes exactly as the template has
  them.
