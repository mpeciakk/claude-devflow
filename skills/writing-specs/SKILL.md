---
name: writing-specs
description: Use when a project needs its first living spec — a new project, or code whose behaviour lives only in someone's head ("write a spec for this project", "create spec.md", "gather the requirements", "what does this project actually do"), or a run reaching a project with no spec. Also when a spec passes 40 KB, or still holds a decision table (`| D1 |` rows) and a change is about to add or change a decision. Not for updating a spec within a change.
---

# Writing Specs

A living spec states what a project **is right now** — precisely enough that
a fresh session told "implement spec.md" builds a project that behaves the
same, and its Verification section proves it. Why things are the way they are
lives next to it, in `decisions.md`. Written once per project, then kept true
by every change.

A bootstrap job: one document, one sitting, its own user gate, no run state.

## Two files

- **`spec.md`** — current state only. Read in full before every change.
- **`decisions.md`** — in the same directory as `spec.md` (a per-component
  spec gets its own, with its own numbering). An append-only log of why. Never
  read whole by default: grep it for a number when a change touches a section
  that cites `(Dn)`, or wants to change that decision.

Test for every line of the spec: *does an implementer need this to build the
same thing?* No → it goes to `decisions.md` (rationale, rejected options), git
(history), issues (defects, TODOs), the plan (tasks, phases), or nowhere. Code
only as the odd contract snippet.

## Two readers, and only one of them can ask

A person reads the spec weeks later, having forgotten; an agent reads it to
build from, in a fresh session, and **fills a gap instead of asking**. Where
they diverge, the agent's constraints decide.

- **Exact values, verbatim.** Numbers with units, identifiers spelled as in
  code, user-facing strings in quotes. "A friendly error message" is not a
  requirement; `"Could not save — try again"` is. "About", "roughly",
  "some", "appropriate", "reasonably" left in the spec are decisions a
  subagent will make silently.
- **One interpretation per sentence.** If a sentence admits two readings, pick
  one — or move it to the open points with what would settle it.
- **Behaviour by example.** A rule plus an input → result example beats a
  paragraph; point it at the test or command that checks it.
- **Stable numbers.** Sections (§5.2) and decisions (D14) are cited by plans
  and commits; never renumber.
- **Cite code by path and symbol, never by line.** `src/app/store.py`
  (`pool_upsert`), not `store.py:104-106`.

## The skeleton

In the language of the project's existing docs; a new project, the language
the user writes in. The templates below are in English: translate headings,
field names and status words with the rest. Numbered `## N.`
headings. The middle (sections 3–5) is project-shaped: read a sibling spec
from the user's other projects, if there is one, for how they name them.

```markdown
# <Project>

## 1. Purpose and scope
The problem, the user, what the project does — 2–5 sentences.

## 2. Out of scope
What the implementer does NOT build.

## 3. Behaviour
Per feature: rules + input → result examples, each pointing at a test
(`tests/x.py::name`) or a command. A decision that constrains something here: "(D7)".

## 4. External contracts
CLI, file formats, APIs, schemas, environment variables, ports — exactly;
link to the schema file instead of copying it.

## 5. Architecture
Only what the directory tree does not show in a minute: components, data
flow, what runs where.

## 6. Invariants and constraints
What must always/never be true: security, data, limits.

## 7. Open points
### Questions — someone must decide; with a default answer.
### Flags — a known risk, nobody has to decide today.

## 8. Verification
The exact commands that show the project works as described.
```

A section the project lacks is omitted, not left empty. An open point that
gets settled is deleted from §7 — the settlement, if it is a decision, becomes
a D entry.

## decisions.md

```markdown
# Decisions — <Project>

## D7 — SQLite instead of Postgres (2026-11-21) · accepted
Context: one user, no server.
Decision: state in a single SQLite file.
Why: zero maintenance; transactions.
Rejected: Postgres (maintenance cost), JSON files (no transactions).
Consequences: no concurrent writes.
Source: the user, plan 2026-11-21-storage.
```

- At most 10 lines per entry; a field with nothing to say is omitted.
  Numbers continue the project's existing D sequence.
- Status: `accepted`, `superseded by Dn`, `changed by Dn (<scope>)`,
  `revoked by Dn`; several changers → comma-joined. Changing a decision = a new entry + editing the old
  entry's status line; the old entry's text is never rewritten.
- Only decisions a later reader might reopen: a choice between real options.
  What the code plainly shows needs no entry.

## Draft first, then grill

Do not open with a questionnaire — half the answers are in the code.

1. **Build a strawman.** Existing code: the directory layout, then grep and
   Read for the parts that matter, plus README, config, dependency manifest
   and commit history. Greenfield: the user's description and how their other
   projects are built.
2. **Show it and say what you guessed.** Mark every inference.
3. **Grill only the gaps**, per `~/.claude/skills/writing-plans/grill-gate.md`
   (a reference file — read it directly). Push every answer to an exact
   value; "a few seconds" is not an answer. Not known yet → an open point with
   a stated default, never your rounding.
4. **Assumptions stay assumptions:** a numbered list in §7, and reconstructed
   rationale in `decisions.md` marked `(inferred)`.

**User unavailable** ("just do it", an agent alone): you do not answer for
them. Each question goes to §7 with your default; say the spec is provisional.

## Scale to the project

| Project | spec.md |
|---|---|
| A single-purpose tool, one service, a hobby repo | 60–150 lines |
| A real application with a data model and integrations | 150–350 lines |
| A system with external contracts, auth, several components | 350+, consider one spec per component |

A legacy project may need more open points than the table suggests; say why.

## Splitting a spec past 40 KB

Any spec file over 40 KB by `wc -c`: the agent reads it in full on every
task (a 302 KB spec made spec-sync tasks 3–5× the cost of a code task).

- `spec.md` becomes the index: §1, §2, and one line per `docs/<topic>.md`
  with what it holds and its section numbers.
- Group topics by what one change reads together. A topic file over 40 KB
  splits again; a single section over 40 KB splits at its `###` headings.
- Numbering stays global: a moved §7 stays §7. `decisions.md` is not split.
- Its own commit; content is moved, not rewritten, except `file:line`
  citations converted to path + symbol.

## Migrating a spec with a decision table

Start only on the user's "go": say which spec files and how many D rows move,
and wait. Without it, a new decision goes in as the next row of the existing
table, in the table's format.

On "go", migrate in one commit with nothing else in it; this covers D rows
spread over topic files too:

1. Every D row becomes entry Dn, reopenable or not: the **current value** it
   fixes goes into the state section it governs, with `(Dn)` cited there; the
   rationale, rejected options and author go into the entry's fields — the
   row's own wording, its date or none, fields it lacked omitted. Text from
   deleted open points that framed the decision may go into Context. Nothing
   invented.
2. Rows that say "changed by", "revoked by", "originally…" (in the spec's
   language): the old entry gets the matching status, the newer entry carries
   the current value.
3. Delete the decision table, the "next free D" line, index lines listing D
   numbers, changelog preambles, and struck/dated open points. In the body,
   history and rationale ("originally", "since run 3", "because …") move to the
   matching entry or go; a measured fact keeps its date. Keep the spec's
   section layout (the skeleton is for new specs); a removed section leaves
   its number unused.
4. An existing `decisions.md` in another format: its entries stay as they
   are; new entries follow the format above, continuing the numbering.
5. Replace the project `CLAUDE.md` block with the one from
   `project-claude-md.md`.
6. Check: every value from the old rows is findable in the new spec
   (`grep` a sample of 10), and `wc -c` before/after. Report it.

## Finishing

Put `spec.md` where the code it describes lives: project root for a single
codebase, next to the component in a monorepo; `decisions.md` beside it.
Commit both on their own, with the project `CLAUDE.md` block from
`project-claude-md.md` (next to this file). Cannot write into the repository: say so,
write it where you can, and state where it belongs.

Hand it to the user: which parts are their answers, which are your inferences,
which questions stayed open.
