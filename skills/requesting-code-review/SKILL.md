---
name: requesting-code-review
description: Use when completed work needs a fresh reviewer ("review my changes", "code review this", "review the branch", before merging to main), and when acting on review feedback from the branch reviewer, the user or a PR, before implementing it.
---

# Requesting Code Review

A reviewer subagent with no session history judges the work, not your
reasoning about it, and your context stays free.

## 1. Bound the change

BASE is where the work began:

- a run: `~/.claude/hooks/flow-state get base`;
- a branch: `git merge-base HEAD main` (or `master`);
- inline work on main: the HEAD you noted before the first edit. Not noted:
  the parent of the change's first commit, from `git log`.

`HEAD~1` only when the change is exactly one commit. If none of these
resolves, ask where the work began.

HEAD is the last commit — or `--worktree` while the change is not all
committed: the package then runs from BASE to the working tree, untracked
files included. Size it: `git diff --shortstat BASE` (working tree) or
`git diff --shortstat BASE HEAD`.

## 2. Dispatch

`subagent_type: "branch-reviewer"`, `run_in_background: true`, then end the
turn. The prompt carries:

- what was built and the requirements (plan path, or a few lines for inline
  work), and the stated use: the plan's `Use:` line, else the user's words,
  the spec or the README; none of them says: ask;
- the living spec path, its `decisions.md` path and the D numbers the
  change adds, changes or must honour;
- BASE and HEAD (or `--worktree`);
- the verification to run (the plan's Verification section, or the command or
  scenario that shows inline work working).

In the same turn, start Codex's adversarial review of the same change as a
background Bash command (`run_in_background: true`):

```bash
focus=$(cat <<'EOF'
Stated use: <use>. Report only failures this use reaches, and any security,
data-loss, trust-boundary or accessibility issue.
EOF
)
node "$(ls -d ~/.claude/plugins/cache/openai-codex/codex/*/scripts/codex-companion.mjs | sort -V | tail -1)" adversarial-review --base <BASE> "$focus"
```

The use goes in through the quoted heredoc, never into the command line
itself: a backtick or `$(` in it would run. That covers committed work
(BASE...HEAD). With `--worktree`, Codex gets every uncommitted and untracked
file in the repo, so run it only when `git status --porcelain` lists nothing
outside this change, with `--scope working-tree "$focus"` in place of `--base
<BASE>` and the focus opening with "The change starts at <BASE>: review git
diff <BASE> plus the untracked files."; otherwise skip Codex and say why.
Codex missing, not logged in or failed: say so in one line and go on with
`branch-reviewer` alone.

## 3. Act on it

Findings are claims to verify, not orders, whoever sent them.

- **Read all of it first.** If any item is unclear, implement nothing yet and
  ask about the unclear ones: items are often related, and a partial
  understanding gives a partial, wrong fix.
- **Verify each against the code:** does the problem exist here, is the fix
  right for this stack and these callers, is there a reason for the current
  form? A reviewer subagent read a diff; you hold the cross-task context it
  lacks. Cannot verify: say what you would need ("I can't verify this
  without X — investigate, ask, or proceed?").
- **Scope is not the reviewer's to grant.** "Implement this properly" for
  something nothing calls → grep its callers; unused, propose removing it.
- **Push back** with the code or test that proves it when the suggestion
  breaks existing behaviour, adds an unused feature, is wrong for this stack,
  or conflicts with a decision the user made. An architectural or scope
  change goes to the user, with both sides.
- **Decide each before fixing.** Fix it when the case is reachable at the
  stated use, or touches security, data loss, a trust boundary or
  accessibility; otherwise decline it in one line, and a declined Critical
  goes to the user with the reviewer's case. Weigh what the fix adds (state,
  a cache, a guard, a config key, tests) against that harm. Findings that share one cause get one
  decision. A finding about a mechanism an earlier fix added: remove that
  mechanism first, if the requirement holds without it.
- **Order of work:** unclear items, then blockers (breakage, security), then
  simple fixes, then complex ones. Run the suite once and commit.
- **Reply** to a correct finding with "Fixed — <what, where>" or just the
  fix; to your own wrong pushback with "Checked X — it does Y. Fixing." On
  GitHub, reply to an inline comment in its thread
  (`gh api repos/{owner}/{repo}/pulls/{pr}/comments/{id}/replies`), not as a
  top-level PR comment.

Act once both reviews have returned. Codex and `branch-reviewer` findings
form one list: drop duplicates, then verify each. Codex runs in round 1 only.

**At most 3 rounds.** Round 1 reviews the whole change; a later round reviews
only the new diff. In a run, record each round once its fixes are committed —
a round marked done with findings still open is lost on `/clear`:
`flow-state task branch-review-<n> done "<fix range>"`. Critical findings
still open after round 3 go to the user, with the reviewer's case and what
you tried — no fourth round.

- **Critical or Important you keep:** fix them yourself and commit. After a
  fix to a Critical finding, the next round re-reviews only the fix range
  (`<pre-fix HEAD>..HEAD`, or the same BASE with `--worktree` while inline
  work is uncommitted): a
  `branch-reviewer` whose requirements are the findings list, not the plan,
  plus the stated use and the original verification scenario.
- **Minor you keep:** fix them with the rest; no re-review.
- **Minor you drop:** say which and why in one line.
- **A finding that contradicts the plan:** as a plan conflict in
  executing-plans — a reversible in-scope ruling is yours,
  logged under `## Rulings` in the plan copy named there; scope, a spec decision or anything irreversible
  is the user's call.
