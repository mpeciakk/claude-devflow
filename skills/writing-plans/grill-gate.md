# Grill Gate

Runs after the first clarifying questions, before you write the plan's
decisions. Every decision that shapes the design is made by the user, not
assumed by you; when none is open, it stays silent.

## The rule

Before you write the plan's decisions, scan your current understanding for **open
decision points**. An open decision point is any one of:

- an **assumption** you would otherwise make that the user has not stated, and
  that changes the design if it turns out wrong
- a **requirement** that can be read two different ways
- a **fork** (X vs Y) where you would otherwise silently pick a side
- a **dependency between decisions** not yet resolved (deciding A changes what B
  can be)
- a **success / acceptance criterion** not yet pinned down
- an **error or edge-case behavior** left undefined

Then branch:

- **None open:** the request pins down purpose, solution shape, success
  criteria and obvious edge cases, so any competent implementer would build
  materially the same thing ("rename this env var everywhere"). Ask nothing and
  don't announce the skip. An outcome that depends on an unvoiced choice is
  open, however small.
- **One or more open → grill.** Sensitivity is deliberate: err toward
  surfacing a decision rather than assuming it.

## The grill loop (only when triggered)

Ask until every open decision point is closed. Walk down each
branch of the decision tree, resolving dependencies **first** (a decision that
gates other decisions comes before them).

- **One question at a time.**
- **Every question leads with your recommendation** and one line of reasoning,
  so "tak" accepts it. A real fork lists its 2–4 options with a one-line
  trade-off under that line (CLAUDE.md "Response shape"); never a bare
  "X czy Z?".
- **Facts you look up; decisions you ask.**
- **Re-scan after each answer.** An answer can open new points or close several
  at once. Continue until the scan returns zero.

## Recording decisions

Every resolved decision lands in the plan's Decisions section (chosen and
rejected, one line each). On a provided spec, fold it back into that spec.

A decision point where both branches lead to materially the same
implementation is not open: pick one, record it the same way, and move on.
