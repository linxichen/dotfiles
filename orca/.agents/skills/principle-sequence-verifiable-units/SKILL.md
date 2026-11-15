---
name: principle-sequence-verifiable-units
description: "Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits and PRs. Break work into small units that each end in a verifiable state, check each before the next, and order delivery so the sequence proves itself to a reviewer."
---

# Sequence work into verifiable units

Order work as a sequence of small units, each ending in a state you can check, and don't advance until the current one is green.

**Why:** A break caught at the unit that caused it is cheap to localize. A break caught after a batch is buried, and you have already built further on a broken base. Sequencing those same units into a delivery a reviewer can replay turns "trust me" into "watch it go red, then green."

**Execution.** In a sweep, migration, or any run of similar edits, verify each change before starting the next. Each unit is a before/after bracket: known-good state, one change, run the check, then proceed. Record the intended base and actual head so the comparison is clear; use the project's branch and merge policy. When a lever does the edits, the per-unit check is nearly free. Run it anyway.

**Delivery.** Stack commits and PRs in the order that proves the work. Observe the failing behavior before the fix; that red/green cycle can happen within one commit. Other story orders are a subtraction before the reshape, a baseline capture before the treatment, the scaffold before the feature. Each published slice passes its relevant checks and the sequence reads as an argument.

For direct verification, apply [Prove It Works](../principle-prove-it-works/SKILL.md). Make repeated checks cheap with a rerunnable script when useful.

## Source

Lauren Tan (poteto), [pstack](https://github.com/cursor/plugins/tree/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-sequence-verifiable-units), MIT.
Local adaptation by Ting Zhou: automatic discovery enabled; standalone
verification guidance, the project's intended branch baseline and passing
published slices replace upstream workflow dependencies. See `LICENSE`.
