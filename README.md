# Claude Code — workflow & skills

A personal, trimmed adaptation of [obra/superpowers](https://github.com/obra/superpowers):
inline work by default, a planned run for changes that need one, always-on
discipline (candor, verification).

## The flow

**Default: inline.** Read what the change needs, make the smallest sensible
change, verify it. Inline work that changes behaviour across modules or
touches a spec decision gets a `branch-reviewer` before it lands on main.

**A run** (`development-workflow`) when the change spans several domains or
needs more than one sitting; a single decision for you is a question inline,
not a run (✋ = you decide):

| # | Stage | Skill | Gate |
|---|-------|-------|------|
| 1 | Plan — decisions + tasks in one document | `writing-plans` (+ red-team for 2+ tasks) | ✋ "go" |
| 2 | Isolate | `using-git-worktrees` | — |
| 3 | Implement — the session works each task (a domain of the change) in the worktree | `executing-plans` | — |
| 4 | Review — spec and `decisions.md` first, then the whole branch: tests, real verification, spec | `requesting-code-review` | — |
| 5 | Finish — suite unless the review's run still holds, merge | `finishing-a-development-branch` | ✋ merge + push / PR / keep / discard |

Run state lives in `flow-state`, so "kontynuuj" in a fresh session resumes at
the first task not done. `.flow/` commits `plans/`, `specs/`, `design/`,
`probes/` and `reviews/`; `run/` (run state, review packages) is ignored.
In nixfiles itself `.flow/` is gitignored (public repo), so plans stay local.

**Always-on discipline:** `systematic-debugging`,
`requesting-code-review` §3 (acting on findings). `CLAUDE.md` → "Code" and
"Communication" hold the code rules (from [karpathy-guidelines](https://github.com/multica-ai/andrej-karpathy-skills) and
[ponytail](https://github.com/dietrichgebert/ponytail)), candor, and response
shape (from [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)).

**Outside the flow:** `writing-specs` establishes a project's living spec
(`spec.md` = current state, `decisions.md` beside it = why) and migrates
old specs that still hold a decision table;
`knowledge-transfer` (kept private, outside this repo) packages handovers,
reviewed by the `kt-cold-reader`
agent.

## Model & effort

Roles carry their model alias in `agents/`: branch-reviewer `opus` · high,
plan-red-team `opus` · high, kt-cold-reader `sonnet` · medium. The
session runs on the model you start it with and implements the tasks itself.

Why it looks like this (in the private archive `mpeciakk/dotfiles`, where this
config lived until 2026-11): `.flow/specs/2026-10-10-lean-workflow-design.md`
(rollback tag `workflow-v1`), then `.flow/plans/2026-10-31-lean-workflow-v2.md`
(rollback tag `workflow-v2-pre`), then `.flow/plans/2026-10-31-skills-cleanup.md`
(rollback tag `skills-cleanup-pre`).

## Code navigation

Grep and Read by range. The codebase-memory graph and the Haiku `explorer` agent
were removed on 2026-10-25: two weeks of transcripts showed no graph query and two
explorer calls (`.flow/specs/2026-10-25-lean-workflow-measurement/report.md` in the
archive).

## How this differs from obra/superpowers

- **Inline by default** — a run is opened deliberately, not for every change.
- **One plan document, one plan gate**; tasks are domains with outcomes and
  acceptance criteria, not pre-written code.
- **No per-task review** — one stronger branch review that runs the tests and
  the change's real verification and checks spec decisions.
- **Grep-based caller check in the branch review**, **candor ruleset**,
  **red-team pre-mortem**.

## Cross-session messages

`crossSessionInbound: "accept"` in `settings.json` lets a session in auto or
default mode message a session started with `--dangerously-skip-permissions`
without your approval, so hostile text the first one reads can make the
second act with no prompt; without the key, Claude Code holds such a message
(`mode-mismatch`) for you to approve.

## Hooks

`flow-guard` (PreToolUse; for Bash only when the command contains
`worktree add` or `.flow/run`) denies:

- In every session: a `ScheduleWakeup` under 1200 s whose `reason` or
  `prompt` reads as waiting for a subagent (a reviewer or fixer role, or
  "agent" next to a word like "done" or "finish"). The subagent's completion
  notification wakes the session on its own; `stop: true` and 1200 s or more
  pass.
- While the repo has an open run (`flow-state` records a worktree and the
  stage is neither `inline` nor `finish`):
  - a second workspace: `EnterWorktree` to any path but the recorded
    worktree, `git worktree add` in the run's repo, `Agent` with
    `isolation: worktree` or `remote`;
  - writes to `.flow/run/`, from the edit tools and from Bash (redirects,
    in-place `sed`, `rm`, `mv`, `cp`, `tee`, `dd`, interpreter one-liners).
    In Bash the run is found from the path in the command, also after `cd`.

It does not block the main thread writing code. A denial is a
`permissionDecision: deny` printed with exit code 0; an error inside the hook
lets the call through. Tests: `hooks/flow-guard-test`.

## Testing

Discipline skills are pressure-tested per `skills/writing-skills/SKILL.md`
"Testing a discipline skill" (baseline vs treatment, manual read). The flow is smoke-tested end-to-end mechanically before use.
