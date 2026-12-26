---
name: development-workflow
description: Use when opening a planned run for a code change that spans several domains or needs more than one sitting.
---

# Development Workflow

The map of a planned run. Each stage has its own skill; read it when you get
there. Run continuously between the two user gates (✋).

## The run

| # | Stage | Skill | State after | Gate |
|---|-------|-------|-------------|------|
| 1 | Plan | writing-plans (red-team for 2+ tasks) | `stage=plan plan=<path>` | ✋ approve the plan ("go") |
| 2 | Isolate | using-git-worktrees | `stage=isolate worktree= branch= base=` | — |
| 3 | Implement | executing-plans | `stage=implement`, one ledger entry per task | — |
| 4 | Review | requesting-code-review (branch-reviewer) | `task branch-review done` | — |
| 5 | Finish | finishing-a-development-branch | `stage=finish`, then `clear` | ✋ merge + push / PR / keep / discard |


## Run state

The run lives in a file, not in your memory:

```bash
~/.claude/hooks/flow-state init <task-slug>     # opening the run
~/.claude/hooks/flow-state set stage=plan plan=<abs path>
~/.claude/hooks/flow-state show                 # resuming: where am I?
~/.claude/hooks/flow-state clear                # run finished
```

One file per repository (`<main-checkout>/.flow/run/state.json`), shared by
every worktree.

## Rules

- **Run continuously between gates.** The approved plan is the instruction.
  Stop only at a gate, on a blocker you cannot resolve, on a plan conflict
  that is the user's call (`executing-plans`), or when the context check
  after a task asks for `/clear` + "continue".

## `.flow/`

Private repo: `plans/`, `specs/`, `probes/`, `reviews/` are committed;
`run/` — the run state and review packages, in the main checkout only — is
ignored.

Public repo (`gh repo view --json visibility -q .visibility` prints
`PUBLIC`): all of `.flow/` stays local. Before writing the first file there:

```bash
git check-ignore -q .flow/plans || echo '.flow/' >> "$(git rev-parse --git-common-dir)/info/exclude"
```

## Models

A reviewer is at least as strong as what it reviews.
