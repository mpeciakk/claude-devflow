# Grill Gate

Runs after the first clarifying questions, before you write the plan's
decisions. Every decision that shapes the design is made by the user, not
assumed by you; when none is open, it stays silent.

## The rule

Know the stated use first: who runs the result and how often (one person a
few times a day; many users at once). Not given and not in the spec: it is
the first question. Before you write the plan's decisions, scan your current
understanding for **open decision points**. An open decision point is any one of:

- an **assumption** you would otherwise make that the user has not stated, and
  that changes the design if it turns out wrong
- a **requirement** that can be read two different ways
- a **fork** (X vs Y) where you would otherwise silently pick a side
- a **dependency between decisions** not yet resolved (deciding A changes what B
  can be)
- a **success / acceptance criterion** not yet pinned down
- an **error or edge-case behaviour** the stated use will hit, or one that
  touches security, data loss, a trust boundary or accessibility. A case
  only a rare input reaches is not open: it stays unhandled, unasked and out of the plan.
  Guarding one rare case leaves the dozens nobody listed unguarded, and
  every later change pays for the guard.

Then branch:

- **None open:** the request pins down purpose, solution shape, success
  criteria and obvious edge cases, so any competent implementer would build
  materially the same thing ("rename this env var everywhere"). Ask nothing and
  don't announce the skip (the stated use is still asked if unknown). An
  outcome the user would notice that depends on
  an unvoiced choice is open.
- **One or more open → grill.** Ask only where the smallest version that
  meets the request still leaves such an outcome undecided.

## The grill loop (only when triggered)

Ask until every open decision point is closed. Walk down each
branch of the decision tree, resolving dependencies **first** (a decision that
gates other decisions comes before them).

- **One question at a time.**
- **Every question leads with your recommendation** and one line of reasoning,
  so "yes" accepts it. The first option is the smallest one: no new
  mechanism, or the behaviour as it is today. Recommend it unless a case the
  stated use will hit breaks it, and name that case. A real fork lists its
  2–4 options with a one-line trade-off under that line (CLAUDE.md "Response
  shape"); never a bare "X or Z?".
- **Facts you look up; decisions you ask.**
- **Re-scan after each answer.** An answer can open new points or close several
  at once. Continue until the scan returns zero.

## Recording decisions

Every resolved decision lands in the plan's Decisions section (chosen and
rejected, one line each). On a provided spec, fold it back into that spec.

A decision point where both branches lead to materially the same
implementation is not open: the implementation picks one, and it stays out
of the plan's Decisions.
