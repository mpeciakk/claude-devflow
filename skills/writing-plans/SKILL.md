---
name: writing-plans
description: Use when opening a planned run, before any code — from a request, an idea or a provided spec. The first stage of development-workflow.
---

# Writing Plans

One document per run: what this change decides, and the tasks that build it.
The user approves it once, at the plan gate. No code before that "go".

## 1. Context first

Open the run if nobody has: `~/.claude/hooks/flow-state init <slug>`, then
`flow-state set stage=plan`. In a public repo, keep `.flow/` out of git before
writing to it (development-workflow, "`.flow/`").

Read the spec (CLAUDE.md "Specs") and the `decisions.md` entries of the
`(Dn)` the change touches. A change that adds or changes a decision, on a spec
whose files still hold a decision table (`grep -qE '^\| *D[0-9]+ *\|'`):
migrate it first, on the user's "go" (writing-specs). Then the code: the callers of what the
change touches (its blast radius), and recent commits. A change that replaces
a data source, platform or dependency: list what the old design's
mechanisms (caches, guards, validators, limits) were for; one whose reason
is gone goes into the plan as a removal. Validation of input that is still
untrusted keeps its reason.

If the request spans several independent subsystems, say so first and plan
the first one; each gets its own run.

**A provided spec** ("implement @spec.md", an attached file) is the design.
Do not re-author it: grill its gaps, fold the answers back into it, commit it
into the repo (copy it under `.flow/` if it lives outside; where `.flow/` is
ignored, the copy stays uncommitted), then plan from it.

## 2. Questions and decisions

Before writing the plan, run the grill scan (`grill-gate.md` in this
directory): stay silent when nothing is open, grill until nothing is.

Where there is a real fork, give 2–4 options with trade-offs and your
recommendation. Where there is none, do not invent one.

## 3. The plan

Save to `.flow/plans/YYYY-MM-DD-<slug>.md`. Target 100–250 lines. Past ~300,
look at why before going on: usually the plan carries what implementation can
decide — cut it; if the scope itself is too big for one run, propose a split
to the user.

```markdown
# <Change> — plan

## Goal
One sentence. Spec: <path to the living spec> (omit if the project has none).
Use: who runs it and how often (one person, a few calls a day; N users at
once). Every gate weighs an edge case and a mechanism against this line.

## Decisions
- D<n> <decision> — <why>. Rejected: <alternative> (<why not>).
  (n continues after the last `## D` in the spec's decisions.md, or the last
  row of a decision table not migrated; none yet: D1.)
  A decision that adds a mechanism (a cache, state, a limit, a config key, an
  interface) lists the smallest alternative among the rejected ones, with the
  case at the stated use it fails.

A decision is user-visible behaviour, an external contract or format, or a
real trade-off. A choice the implementation could change without anyone
noticing is not one: it stays out of the plan.

## Constraints
Project-wide requirements a task must not break, one line each, values
verbatim from the spec. `None.` if there are none.

## Verification
The end-to-end check the branch review runs: the scenario, command or data
that shows the change works for real, not only that tests pass.

## Task 1: <domain of the change>
**Outcome:** what exists and works when this task is done.
**Acceptance:** the behaviours it must show, one line each: the ones the
stated use hits. A line whose logic can be wrong gets a test (one test may
cover several lines); the Verification run checks the rest.
**Area:** modules and files it owns.
**Context:** spec sections to read, the pattern to follow (path + symbol),
what earlier tasks produced that it builds on.
```

Everything above the first `## Task` binds every task: executing-plans reads
it with each one.

**A task is one domain of this change** — "session core: status contract and
events, session tests green", not "add a field to the model". It ends with a
checkable result and leaves the tree in a state you could stop at and resume
from. Most runs have 2–5 tasks.

**What the plan fixes and what it leaves.** Implementation writes the tests
and the code. The plan fixes only what implementation cannot decide alone:
names of a public API, formats, exact values the user chose, the shape of an
external API. No code, no test code, no step lists.

**Verify external assumptions first.** If a task depends on how a third-party
API, tool or real dataset actually behaves, the first task makes one cheap
real call and the rest build on its result. Review checks code against the
plan; only a real call checks the plan against reality.

## 4. The living spec

Nothing goes into the spec or `decisions.md` at the gate (a provided spec, §1,
aside): the plan's Decisions section is the record until executing-plans
writes them after the last task. A decision that reverses an existing Dn says
so (`reverses D36`).

No living spec: the plan's Decisions section is the record; offer
writing-specs as a separate job.

## 5. Self-check

- Every requirement has a task; every acceptance line is one behaviour a
  test or the Verification run can fail on.
- No "handle errors appropriately", "add validation", "TBD": name the
  behaviour.
- Every task, decision and mechanism traces to the request. One that serves
  a need nobody stated ("for later", "in case", swappable with one
  implementation) is cut. Security, data-loss, trust-boundary and
  accessibility handling is never such a need.
- Names and interfaces agree across tasks.
- The Verification section is something someone can actually run.

## 6. Red-team (2+ tasks)

Dispatch `plan-red-team` with `run_in_background: true`, passing the plan and
spec paths and the user's request in their own words, then end the turn. Skip
it for a single-task plan.

On return: blocking or serious objections go to the user verbatim, with your
take on each, and get resolved — by amending the plan or by the user accepting
the risk — before "go". A minor objection: apply it yourself only when it names
a concrete case of wrong behaviour; drop the rest (the log below records it).

Log every objection once the plan is settled, in the project's
`.flow/reviews/red-team-log.md` (create it if absent), one row each:

```markdown
| date | plan | finding | severity | changed D | behaviour |
```

"changed D": the Decision rows it added, removed or rewritten (or "no");
"behaviour": yes when it was about how the result behaves, not wording or
process.

## 7. The gate

Commit the plan, then record:

```bash
git add .flow/plans/<file>.md <red-team log, if red-team ran> && git commit -m "plan: <change>"
~/.claude/hooks/flow-state set stage=plan plan="$(git rev-parse --show-toplevel)/.flow/plans/<file>.md" spec=<absolute spec path>
```

The commit lands on the current branch before any worktree exists — the
worktree branches from HEAD and needs it. Say so.

If `git check-ignore -q .flow/plans` succeeds, the project keeps `.flow/` out
of git: nothing to commit; the plan lives at the main-checkout path only.

Present, in this order: anything still waiting on the user; the plan's
decisions, one line each (name any Dn a decision reverses); the plan path and
commit in one line. The tasks and the red-team rulings stay in the plan and
the log. Wait for "go".

On "go": using-git-worktrees (it also handles working in place on request),
then executing-plans.
