---
name: tracer-bullet-delivery
description: Deliver software through small observable slices with one focused independent review and direct runtime verification. Use when scoping, implementing, reviewing or accepting an Orca delivery ticket or milestone.
---

# Tracer Bullet Delivery

Author: Ting Zhou

Apply `~/.agents/orca-policy.md` to supervised Orca work. Use the same delivery
loop for a direct task without inventing an Orca Run. The current task's
instructions and permissions remain authoritative. Read
[the sources and local adaptations](references/sources.md) when changing this
skill or comparing it with upstream workflows.

## Choose the next observable slice

Read the task and relevant repository guidance. State who can do what when the
slice works. Choose a narrow complete path through the layers it needs, with
real inputs and an observable result. One supported case that runs is a useful
first slice. Preserve correctness for that case and name the excluded scope.

For a multi-ticket effort, read and apply
`../principle-sequence-verifiable-units/SKILL.md`. Sketch the milestone and its
likely slices; detail only the next runnable slice and immediate dependencies.
A ticket fits a fresh worker context and names:

- The user-visible outcome and deliberate limitations.
- The scope, ownership and contracts that must be preserved.
- A few observable acceptance criteria and the command or interaction that
  demonstrates them, with the expected result.
- Its real blockers and the next checkpoint if it cannot finish in one session.

Keep coupled schema, backend and interface work with one owner. Deliver and
verify the first slice before expanding parallel work. Parallel owners need
independent artifacts or clear write boundaries. A mechanical refactor or
infrastructure prerequisite can be its own checked unit; name the consumer
and the next behavior it enables. A focused prototype can answer an uncertain
technical question before committing to its implementation.

## Build with a short feedback loop

Inspect the existing call path and begin from the caller's required input and
output. Prefer one authoritative schema or typed boundary that also explains
valid inputs to callers. External refusals should identify the field and the
problem without exposing private values.

Implement a small behavior, exercise it, then extend it. Where an automated
behavior test is useful, observe it fail for the intended reason before the
fix and pass afterward. Test public boundaries and meaningful invariants;
use independent expected values. Confirm the intended test boundary from the
approved task and repository conventions; ask only when its choice changes a
product commitment or material risk.

Run affected tests and type checks during work. Run the required broader
checks at the integration point; repeat them when subsequent changes or
failures justify it. Preserve acceptance intent while correcting mistaken
assumptions with evidence and coordinator agreement. Keep the runnable slice
small enough to demonstrate before completing the rest of the milestone.

## One focused code review

For a supervised ticket, the coordinator dispatches one fresh independent
reviewer through Orca with the ticket, base and head, relevant standards,
known limitations and evidence. For direct tasks use the independent review
mechanism the user authorized. If none is available, report the review gap;
a self-check is not an independent review. Do not start extra agents merely
to review a reversible documentation edit outside a supervised Run.

One reviewer covers both intended behavior and code quality. Inspect the diff
and affected callers, then run focused probes where they resolve uncertainty.
Reuse trustworthy test results for unchanged code. Bound the review to the
slice, supported inputs and credible security threats.

A blocking finding names the violated behavior or requirement, the affected
path, a plausible trigger and its impact. Supply a failing probe when feasible
or a concrete source-level demonstration; record uncertain concerns as
questions rather than facts. Authorization leaks, data loss, incorrect
results shown to users, broken required behavior and build failures block.
Personal style, speculative abstractions, implausible numeric inputs and
unrelated cleanup are follow-ups unless a documented requirement makes them
material. A missing test blocks when it leaves a material behavior unverified.

Return one batch of blockers, optional follow-ups and a verdict. The owner
fixes blockers and reruns affected checks. Check small fixes through the diff
and those results; use a focused re-review for substantial changes. When
review exposes a product decision, take that decision to the user while
continuing independent work. Repeated failures use the replan branch below.

## Verify the real surface and report

Read and apply `../principle-prove-it-works/SKILL.md` before claiming success.
Run the intended interaction on the relevant built artifact or service. Use a
browser for browser behavior, the CLI for CLI behavior, and the actual host
surface for host-specific claims. Automate stable checks when useful; keep
sensitive inputs out of captured evidence.

Show a concise result, command output, screenshot or recording and the steps
the human can repeat. A live check is required only for behavior it can prove:
a policy edit can be verified by reading its routing and exercising deployment.
Compilation, suite totals and another worker's completion message are
supporting evidence. If access is missing, report source-ready with runtime
verification pending, preserve the checkpoint and continue independent work.

At a milestone, exercise the integrated journey and relevant regressions.
Obtain human feedback early and use it to choose the next slice. Ordinary
completion does not add another whole-program model review.

## Replan repeated failures and encode lessons

After two fixes sharing a premise fail the same check, read and apply
`../principle-attack-the-premise/SKILL.md` before another patch. Write down the
assumption, probe it and choose a smaller slice, a corrected contract or one
scoped advisor based on the result. Stop repeating the same failed loop.
A retry limit never turns an unresolved blocker into a pass.

When a correction recurs or another instruction is about to repeat it, read
and apply `../principle-encode-lessons-in-structure/SKILL.md`. Prefer a local
schema, type, runtime check, lint or rerunnable probe that prevents the mistake.
Use prose for the judgment that remains. Do not build a new framework merely
to enforce a one-off preference.
