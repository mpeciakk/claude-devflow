---
name: using-git-worktrees
description: Use when a run needs its worktree (development-workflow), or before executing an implementation plan
---

# Using Git Worktrees

Put the work in an isolated workspace and **write down where it is**. A
worktree nobody recorded is a worktree the next turn loses — and lost
workspaces are how commits end up on main.

**Use `EnterWorktree`**: `git worktree add` makes a workspace the harness
cannot see. Invoking this skill is the project instruction `EnterWorktree`
asks for.

## Step 0 — already isolated?

```bash
git rev-parse --git-dir --git-common-dir --show-toplevel
git branch --show-current
git rev-parse --show-superproject-working-tree   # non-empty ⇒ submodule, not a worktree
```

Different git-dir and git-common-dir (and not a submodule) means you are
already in a linked worktree. Do not create another — record it (Step 2) and
go to Step 3.

Otherwise you are in a normal checkout: create a worktree without asking
(CLAUDE.md "How you work" is the consent), unless the user said otherwise this
session. If they decline isolation, work in place: on main/master, create a
feature branch first unless they asked for main; then record this checkout
with Step 2's block, because resuming and `stage=finish` need a recorded
workspace.

## Step 1 — create it

**First, check the plan (and any spec migration) is committed:** the worktree
branches from local HEAD (`worktree.baseRef: "head"`), so uncommitted files
are not in it. A plan in an ignored `.flow/` stays in the main checkout.

**Then make sure `.claude/worktrees` is ignored**, or `git add -A` stages it as
an embedded repository. Run this in the main checkout, as is:

```bash
mkdir -p .claude/worktrees && git check-ignore -q .claude/worktrees || { printf '\n.claude/worktrees/\n' >> .gitignore && git add .gitignore && git commit -m "chore: ignore worktrees"; }
```

Call `EnterWorktree` with a name derived from the work (`feat/json-export`). It
creates the worktree under `.claude/worktrees/` and switches this session into
it.

Fallback, only if `EnterWorktree` is unavailable: `git worktree add
.worktrees/<branch> -b <branch>` (same ignore check), and then
`EnterWorktree` with `path` pointing at it — that is what moves this session's
cwd into the worktree. Skip that and every subagent inherits the main
checkout's directory while the run believes it is isolated. If creation fails
on a sandbox permission error, say so and work in place.

## Step 2 — record the workspace

```bash
~/.claude/hooks/flow-state set stage=isolate worktree=. branch=. base=HEAD
```

Run it from inside the worktree: `flow-state` resolves `.` and `HEAD` to the
toplevel, the branch and the SHA.

If that prints "no run state", nobody opened the run: `flow-state init
<task-slug>` and re-run the block.

On a detached HEAD, run the block without `branch=.` — it cannot resolve there
and the whole `set` fails — and note that a branch has to be created at finish
time.

## Step 3 — setup and clean baseline

Install what the project needs with its own package manager (Python with a
`uv.lock`: `uv sync --frozen`, before anything else), then run the test suite
and the build. Tests alone can pass on a tree that does not build: a
config that resolves from the main checkout (a `tsconfig.json` `extends`) needs
the main checkout's dependencies installed too.

Tests must be green *before* your changes exist — otherwise you cannot tell
your bugs from the ones you inherited. If they fail, report the failures and
ask whether to proceed or investigate.

Record it, so a resumed run does not repeat it:

```bash
~/.claude/hooks/flow-state task 0 done "baseline green: <result>"
```

Report: worktree path, branch, test result, and what you are about to
implement.
