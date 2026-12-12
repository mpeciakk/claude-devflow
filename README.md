# Claude Code — workflow & skills

A trimmed adaptation of [obra/superpowers](https://github.com/obra/superpowers):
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

Run state lives in `flow-state`, so "continue" in a fresh session resumes at
the first task not done. `.flow/` commits `plans/`, `specs/`, `design/`,
`probes/` and `reviews/`; `run/` (run state, review packages) is ignored.

**Always-on discipline:** `systematic-debugging`,
`requesting-code-review` §3 (acting on findings). `CLAUDE.md` → "Code" and
"Communication" hold the code rules (from [karpathy-guidelines](https://github.com/multica-ai/andrej-karpathy-skills) and
[ponytail](https://github.com/dietrichgebert/ponytail)), candor, and response
shape (from [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)).

**Outside the flow:** `writing-specs` establishes a project's living spec
(`spec.md` = current state, `decisions.md` beside it = why) and migrates
old specs that still hold a decision table.

## Model & effort

Roles carry their model alias in `agents/`: branch-reviewer `opus` · high,
plan-red-team `opus` · high. The session runs on the model you start it
with and implements the tasks itself.

## Code navigation

Grep and Read by range. The codebase-memory graph and the Haiku `explorer` agent
were removed on 2026-10-25: two weeks of transcripts showed no graph query and two
explorer calls.

## How this differs from obra/superpowers

- **Inline by default** — a run is opened deliberately, not for every change.
- **One plan document, one plan gate**; tasks are domains with outcomes and
  acceptance criteria, not pre-written code.
- **No per-task review** — one stronger branch review that runs the tests and
  the change's real verification and checks spec decisions.
- **Grep-based caller check in the branch review**, **candor ruleset**,
  **red-team pre-mortem**.

## Install

Requires `python3`, `git`, bash 4.4+ and GNU grep (`review-package --worktree`
uses `mapfile -d` and `grep -z`, so stock macOS bash will not do), and the
[context7](https://github.com/upstash/context7) plugin, which `CLAUDE.md` sends
library and API questions to. The [Codex plugin](https://github.com/openai/codex-plugin-cc)
is optional: `requesting-code-review` and `systematic-debugging` call it for a
second opinion and skip it, saying so, when it is missing.

1. Clone the repository anywhere and link its parts into `~/.claude`:
   `CLAUDE.md`, each file in `agents/` and `hooks/`, and each directory in
   `skills/` (as `~/.claude/skills/<name>`).
2. Merge this into `~/.claude/settings.json`:

   ```json
   {
     "permissions": {
       "allow": [
         "Bash(~/.claude/hooks/flow-state:*)",
         "Bash(~/.claude/skills/requesting-code-review/scripts/review-package:*)"
       ]
     },
     "worktree": { "baseRef": "head" },
     "statusLine": { "type": "command", "command": "~/.claude/hooks/statusline", "padding": 0 },
     "hooks": {
       "PreToolUse": [
         { "matcher": "Edit|Write|MultiEdit|NotebookEdit|EnterWorktree|Agent|ScheduleWakeup",
           "hooks": [{ "type": "command", "command": "~/.claude/hooks/flow-guard", "timeout": 10 }] },
         { "matcher": "Bash",
           "hooks": [
             { "type": "command", "command": "~/.claude/hooks/flow-guard", "if": "Bash(*worktree add*)", "timeout": 10 },
             { "type": "command", "command": "~/.claude/hooks/flow-guard", "if": "Bash(*.flow/run*)", "timeout": 10 }
           ] }
       ],
       "PostToolUse": [
         { "matcher": "Bash",
           "hooks": [{ "type": "command", "command": "~/.claude/hooks/context-check", "if": "Bash(*flow-state task *)", "timeout": 10 }] }
       ],
       "SessionStart": [
         { "matcher": "*", "hooks": [{ "type": "command", "command": "~/.claude/hooks/flow-context", "timeout": 10 }] }
       ],
       "SubagentStart": [
         { "matcher": "*", "hooks": [{ "type": "command", "command": "~/.claude/hooks/flow-context", "timeout": 10 }] }
       ]
     }
   }
   ```

   Set `"advisorModel"` (for example `"opus"`) as well: `CLAUDE.md` says when
   to call the advisor, and without the setting the session has no advisor.
3. Run `~/.claude/hooks/flow-guard-test`; it ends with `N passed, 0 failed`.

Rules that belong to you and not to the workflow (your machines, where notes
go) go in `~/.claude/rules/*.md`, which Claude Code loads in every project
next to `CLAUDE.md`.

## Language

Specs, `decisions.md` and the project `CLAUDE.md` block follow the language of
the project's existing docs; a new project gets the language you write in.
`writing-prose` covers English and Polish.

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
lets the call through. Tests: `hooks/flow-guard-test`; its wiring checks read
`~/.claude/settings.json`.

## Testing

Discipline skills are pressure-tested per `skills/writing-skills/SKILL.md`
"Testing a discipline skill" (baseline vs treatment, manual read). The flow is smoke-tested end-to-end mechanically before use.

## License

MIT, see `LICENSE`, which also carries the notices of the MIT-licensed
projects adapted here: obra/superpowers, ponytail and i-have-adhd.
`skills/prompt-master` is vendored from
[nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master) under its own
MIT license in `skills/prompt-master/LICENSE`.
