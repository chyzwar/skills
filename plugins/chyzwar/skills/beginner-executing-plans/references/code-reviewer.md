# Final Review Checklist

Use this for the final review pass after the last task. You review your
own work here, so read it as if someone else wrote it.

**Purpose:** Review the completed branch against its plan and spec, and
find the issues before they ship.

**Inputs:** the plan, the spec it names, Execution Notes (especially the
`Ruling:` lines), and the review file holding `git log`, `git diff --stat`
and `git diff -U10` for `MERGE_BASE..HEAD`.

## The spec is a vision document

The spec says what the software must do. It does not enumerate every
input, environment, or condition the software will meet. For behavior
the spec is silent on, judge by what a reasonable person using this
software would expect: a reasonable person's expectation is a
requirement, and a spec's silence is not permission. Grade such
findings by their effect on that person, not by whether the spec
mentions the trigger.

## Declined to judge

Before your verdict, list every behavior you considered and set aside
as outside the plan or spec, one line each, with the reason. Each line
becomes a ruling in Execution Notes; nothing you set aside is dropped
silently. An empty list means you set nothing aside.

## Read-only review

The review pass does not change the code. Do not edit files, stage, commit,
or move HEAD while reviewing. Use `git show`, `git diff`, and `git log` to
inspect history. Fixes happen afterwards, in the fix pass.

## What to check

**Plan alignment:**
- Does the implementation match the plan / requirements?
- Are deviations justified improvements, or problematic departures?
- Is all planned functionality present?

**Code quality:**
- Clean separation of concerns?
- Proper error handling?
- Type safety where applicable?
- DRY without premature abstraction?
- Edge cases handled?

**Architecture:**
- Sound design decisions?
- Reasonable scalability and performance?
- Security concerns?
- Integrates cleanly with surrounding code?

**Testing:**
- Tests verify real behavior, not mocks?
- Edge cases covered?
- Integration tests where they matter?
- All tests passing?

**Production readiness:**
- Migration strategy if schema changed?
- Backward compatibility considered?
- Documentation complete?
- No obvious bugs?

**Review Focus:** for each line in the plan's Review Focus section, check
the named input or condition against the code deliberately.

## Calibration

Categorize issues by actual severity. Not everything is Critical.
Note what was done well before listing issues; it tells your human
partner which parts they can trust.

If you find significant deviations from the plan, flag them specifically
and check each against its `Ruling:` line. A deviation with no ruling is
a finding. If you find issues with the plan itself rather than the
implementation, say so.

## Output format

### Strengths
[What's well done? Be specific.]

### Issues

#### Critical (Must Fix)
[Bugs, security issues, data loss risks, broken functionality]

#### Important (Should Fix)
[Architecture problems, missing features, poor error handling, test gaps]

#### Minor (Nice to Have)
[Code style, optimization opportunities, documentation polish]

For each issue:
- File:line reference
- What's wrong
- Why it matters
- How to fix (if not obvious)

### Declined to judge
[One line per behavior set aside, with the reason.]

### Assessment

**Ready to merge?** [Yes | No | With fixes]

**Reasoning:** [1-2 sentence technical assessment]

## Critical rules

**DO:**
- Categorize by actual severity
- Be specific (file:line, not vague)
- Explain WHY each issue matters
- Acknowledge strengths
- Give a clear verdict

**DON'T:**
- Say "looks good" without checking
- Mark nitpicks as Critical
- Judge code you didn't actually read in the review file
- Be vague ("improve error handling")
- Avoid giving a clear verdict
