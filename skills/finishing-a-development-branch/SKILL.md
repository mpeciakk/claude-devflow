---
name: finishing-a-development-branch
description: Use when implementation is done and a branch or worktree needs wrapping up — the user asks to merge, open a PR, keep or discard the branch — or when the final suite has not been run yet.
---

# Finishing a Development Branch

## Step 1 — tests green, on the real suite

If the branch review ran the suite green on the current HEAD (its
Verification section names the commit), cite that run. Otherwise — fixes landed
after the review — run the project's full suite. A branch with no code changes
needs no suite. If anything fails, report the failures and stop: merging red
code or opening a failing PR costs more than the delay.

If a fix after the branch review changed what the spec or `decisions.md`
describes, update them now and commit.

## Step 2 — what kind of workspace is this?

```bash
git rev-parse --git-dir --git-common-dir --show-toplevel
git branch --show-current
```

| State | Menu | Cleanup path |
|---|---|---|
| git-dir == git-common-dir (normal checkout) | 4 options | nothing to remove |
| worktree under `.claude/worktrees/` (created by `EnterWorktree`) | 4 options | `ExitWorktree` |
| worktree under `.worktrees/` or `worktrees/` (created by git) | 4 options | `git worktree remove` |
| worktree elsewhere, or detached HEAD | 3 options (no local merge) | leave it; the host owns it |

## Step 3 — base branch

`git merge-base HEAD main` (or `master`). If neither resolves, ask: "This
branch split from main — correct?"

## Step 4 — present the options, without commentary

If the plan (the copy executing-plans, "Plan conflict" names; read it
before Step 5 leaves the worktree) has a `## Rulings` section, list its lines
first in the reply: the user has not seen them yet.

Then ask with the `AskUserQuestion` tool, not as a question typed in the chat.
One single-select question in the user's language, the branch name in it,
these options in this order:

1. Commit, merge into <base-branch> and push it (if origin exists)
2. Commit, push the branch and open a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Detached HEAD drops option 1 and offers: push as a new branch and open a PR /
keep as-is / discard. No remote (`git remote` prints nothing) drops option 2,
and option 1 stops after the local merge.

"Commit" in options 1 and 2 means anything still uncommitted on the branch
goes into a commit first, after the suite in Step 1 ran on it.

## Step 5 — execute

Record the stage now:

```bash
~/.claude/hooks/flow-state set stage=finish
```

**1. Merge and push.** Merge before removing anything — a failed merge with the
worktree already gone is unrecoverable work.

Still inside an `EnterWorktree` worktree (Step 2, second row; compare `git
rev-parse --show-toplevel` with `flow-state get worktree`)? Leave it with
`ExitWorktree` `action: "keep"` first: git on the main checkout is refused
until you do, and `"remove"` would delete the unmerged branch. A worktree the
session only `cd`'d into (third row) needs no exit.

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
git checkout <base-branch> && git pull   # skip the pull with no remote
git merge <feature-branch>   # conflict in decisions.md (both sides added the same Dn):
                                # renumber the branch's entries after main's last, fix their (Dn) in the
                                # spec and in decisions.md status lines, commit
<test command>                     # only if the merge was not a fast-forward
git push origin <base-branch>      # only if a remote exists
git push origin --delete <feature-branch>   # only if it was pushed
```

Then Step 6: the branch stays checked out in the worktree until the worktree
is gone.

**2. Push and open a PR.** `git push -u origin <feature-branch>`, then open the
PR. Keep the worktree and the run open for review feedback; tell the user
`~/.claude/hooks/flow-state clear` ends the run.

**3. Keep as-is.** Report the branch and worktree path. Change nothing. Then
`~/.claude/hooks/flow-state clear`: the branch and worktree stay, the run is
over.

**4. Discard.** List exactly what disappears — branch, commits, worktree path,
the ignored files Step 6 asks about, the branch on origin, if pushed — and
require the user to type `discard`. Then clean up the workspace (Step 6) and,
if it was pushed,
`git push origin --delete <feature-branch>`. The plan commit on <base-branch>
(`git log --grep='^plan: '`), if any, stays as a record of the attempt.

## Step 6 — clean up the workspace

Only for options 1 and 4.

**Before either removal below**, list what it deletes without a warning:

```bash
git -C "$WORKTREE_PATH" status --porcelain --ignored   # ignored: the `!!` lines
```

Ignored files that cannot be rebuilt (`.env`, data, results, `.flow/` notes):
show them and ask whether to move them to the main checkout or delete them,
unless the user already typed `discard` with them on the list. Dependency
directories and caches need no question.

**Created by `EnterWorktree` (under `.claude/worktrees/`):** check where you are
first — `git rev-parse --show-toplevel` against the recorded `worktree`.

- **Still inside it** (discard, option 4 — nothing needed the main checkout):
  call `ExitWorktree` with `action: "remove"`. It deletes the worktree **and
  its branch**, and returns the session to its original directory — no
  separate `git branch -d` afterwards; running one errors with "branch not
  found".
- **Already back in the main checkout** (option 1): `ExitWorktree` no longer
  tracks it; use the git path below with the recorded worktree path.

`ExitWorktree` with `remove`:

- It **refuses** to remove a worktree holding uncommitted files or commits not
  on the original branch, and returns the list. After a confirmed `discard`,
  re-invoke with `discard_changes: true`; answering with `action: "keep"`
  leaves the worktree and blocks the branch delete.
- It removes only a worktree it created in this session: not after a resume,
  not one re-entered with `path`. Then use the git path below, and confirm the
  worktree is gone before reporting cleanup done.

**Created by git, or from an earlier session (under `.worktrees/`,
`worktrees/`, `.claude/worktrees/`):** `cd` to the main root first: removing a
worktree from inside it leaves the session in a deleted directory where every
git call fails ("Unable to read current working directory").

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune
git branch -d <feature-branch>        # -D for a confirmed discard
```

A refusal (ignored files never cause one) means modified or untracked files
that exist nowhere else. After a confirmed `discard`, use `--force`. Otherwise
list them (`git -C "$WORKTREE_PATH" status --porcelain -uall`) and ask whether
to commit them to the branch, move them to the main checkout or delete them.

Finally, end the run: `~/.claude/hooks/flow-state clear` — and tell the user the
next step is `/clear` before the next change.

Force-push only when the user asks.
