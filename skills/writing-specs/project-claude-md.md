# The project CLAUDE.md block

A session without the author's `~/.claude` setup — a colleague's Claude Code —
loads the project's `CLAUDE.md` and nothing else. It does not know the spec
exists, that it must stay true, where decisions go, or what `.flow/` holds. This block tells it.

**When:** with every new spec, and when migrating a spec off a decision table
(writing-specs), in the same commit.

**Where:** `CLAUDE.md` in the repository root, where Claude Code loads it. If the
file exists, add the block as its own sections and leave the rest untouched.

**Adapt, do not invent:**

- The spec path. Per-component specs: list each path with its component and
  its `decisions.md`. A split spec: say `spec.md` is the index and the
  content is in `docs/<topic>.md`.
- Drop the lines for `.flow/` directories the repository does not have; drop
  the whole `.flow/` section if there is none or git ignores it (a public
  repo).
- The spec's language: translate the block when the spec is not in English.

At most 30 lines: every session in the project pays for it.

## The block

```markdown
## Project documentation

`spec.md` describes what the project is now: purpose, behaviour, contracts,
invariants, open points and how to verify it. Read it in full before a change
and before asking the user something the spec may settle. `decisions.md`
beside it is the decision log: why it is this way, what was rejected.

- A change to behaviour the spec describes updates the spec with the code (in
  a run: one commit after the last task); a stale spec is worse than none.
- "(D7)" in the spec points to an entry in `decisions.md` — read it before
  changing that place. A change that contradicts a decision is agreed with the
  user first; then add a new entry (the next number after the last `## D`)
  and change the old entry's status; never rewrite the old entry's text.
- The spec describes state, not history or work: no rationale, changelog, TODOs.
- Section (§N) and decision (DN) numbers never change. Cite code by path+symbol.

## The `.flow/` directory

`.flow/` is the author's workshop: change plans prepared with Claude Code. It is
history; the source of truth about the project's state is the spec.

- `.flow/plans/YYYY-MM-DD-<change>.md` — the plan of one change as of planning
  time: decisions, tasks and a `## Rulings` section with rulings made during
  the work. Read it when looking for why a change was made. It may describe a
  state that no longer exists.
- `.flow/specs/`, `design/`, `probes/`, `reviews/` — older design notes, probes
  and reviews: evidence for decisions.
- `.flow/run/` — the author's local tool state, outside git.

Do not edit these files or create plans of your own there.
```
