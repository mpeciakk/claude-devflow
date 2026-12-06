# Genres

Read the section for the text you are writing. A project's own convention
(its git log, its existing docs, its style guide) outranks everything here:
look at three recent examples before writing the fourth.

## Contents

- Commit message
- Pull request description
- Error message and UI text
- Email
- Chat message at work (Slack, Teams)
- Documentation, README, spec
- Report and summary of work
- Post (LinkedIn, blog, newsletter)
- Marketing and offer
- Academic text
- Legal and official text

## Commit message

- Read `git log` first and match its language, prefix style, capitalisation
  and mood. A repository that writes „workstation: prodversion 158 dla
  Helium” gets its next subject in that form.
- Subject: what the commit does, short enough to read in a one-line log
  (about 50 characters, 72 at most), no full stop.
- Body, after a blank line, when the reason is not obvious from the subject:
  the problem and why this change solves it. The diff already shows what
  changed.
- Plain text. No Markdown, no headings, no bold, no list of files touched.
- Polish: the subject in the form the log already uses (bezokolicznik,
  rzeczownik or tryb rozkazujący), consistently; „ ” and – as in any Polish
  text.

## Pull request description

- First sentence: what the PR changes, for a reviewer who has not seen the
  branch.
- Then why, then how to verify (the command and the expected result), then
  what is deliberately left out.
- A list for separate changes; prose for the reasoning.
- No narrative of how the work went, and no praise of the result.

## Error message and UI text

- Say what happened and what the user can do next, in that order: „Nie
  udało się zapisać pliku: brak miejsca na dysku. Zwolnij 20 MB i spróbuj
  ponownie.”
- Name the thing in the user's words, with the value that was wrong.
- No blame ("you entered an invalid…"), no jokes, no "Oops", no apology
  ritual, no exclamation mark.
- Buttons and menu items: a verb for the action („Zapisz”, „Usuń konto”),
  the same word for the same action everywhere.
- One form of address across the product. Polish: decide between „ty” and
  the impersonal form once; do not mix „Zapisz” with „Należy zapisać”.

## Email

- The request or the news in the first two sentences. Context after it, only
  as much as the recipient lacks.
- One request per message where possible, phrased so it can be answered in a
  line: a date, a yes or no, a choice between named options.
- Subject line: the content ("Faktura 12/2026: prośba o korektę NIP"), never
  "Quick question" or „Pytanie”.
- Half the length usually works: in a field experiment a 49-word request got
  nearly twice the response rate of the 127-word version.
- One greeting, one sign-off. No "I hope this email finds you well", no
  "Please don't hesitate to reach out".
- Polish: the greeting and sign-off are required politeness, not filler.
  „Dzień dobry,” or „Szanowni Państwo,” then a new line starting with a
  lowercase letter; „Z poważaniem” or „Pozdrawiam” without a full stop,
  name below. „Pan/Pani/Państwo” to anyone you are not on first-name terms
  with, capitalised.
- Plain text: no Markdown.

## Chat message at work (Slack, Teams)

- The ask or the fact first. No greeting-body-signature structure.
- Longer than five sentences: lead with one summarising line, or move it to
  a document.
- Write as the channel writes. Formal phrases („Uprzejmie informuję”, "Please
  be advised") are out of register here.

## Documentation, README, spec

- Decide what the page is before writing: a tutorial (learning by doing), a
  how-to (steps to a goal), reference (facts to look up) or an explanation
  (why it is so). Do not mix them on one page.
- README opening: what the thing is and who it is for, in one or two
  sentences; then how to run it.
- Steps: numbered, one action each, imperative, with the command and what
  the reader should see.
- Terms stay fixed. Code, commands, keys, paths and error text in code
  formatting, exact.
- Describe what is, in the present tense. History ("previously", "we
  changed") belongs in the changelog or the commit.
- No motivation paragraph, no "simply" or "just" before a step, no promise
  that something is easy.
- A spec states behaviour that can be checked: who, what, under which
  condition, with what result.

## Report and summary of work

- First: the result and whether it is verified. Then what was done, what was
  not, and what the reader has to decide or do.
- Numbers with units and with what they are compared to.
- Failures and skipped steps stated as plainly as successes.
- Written for someone who was not there: no working labels, no references to
  "the earlier approach" without saying what it was.

## Post (LinkedIn, blog, newsletter)

Voice matters most here, so the user's own samples decide. Without samples,
keep the writer's stance and cut only the templates:

- an opening that withholds the subject to force a click, a proverb, a row
  of rhetorical questions, "What if I told you";
- one sentence per paragraph throughout; arrows and emoji as structure;
  words in capitals for emphasis;
- announced vulnerability or modesty ("I'll be honest", "I'm no expert,
  but") in front of a confident claim;
- a personal story bent toward a tidy lesson; a fabricated dialogue;
- a closing request for engagement ("Agree?", "Thoughts?", „A Wy jak
  myślicie?”) and a block of hashtags.

Open with the specific thing that happened or the claim. A real story may
end without a lesson. If the post has no example of the writer's own, say so
and leave a marked gap; do not write one.

## Marketing and offer

- What the product does and for whom, before any adjective about it.
- Each benefit tied to something the customer does or a number the source
  provides. Never invent metrics, customers, testimonials, certificates or
  dates.
- Calls to action are verbs and stay: „Sprawdź”, „Pobierz”, „Umów rozmowę”.
- Polish offer or formal proposal: „Państwo” capitalised, one format for
  dates and amounts, no emoji.

## Academic text

- Hedging that matches the evidence stays, word for word. Correlation stays
  correlation.
- Numbers, citations, variable names, abbreviations and reported statistics
  are untouchable.
- The passive and impersonal forms are conventional in methods sections.
- Cut only inflation: significance claimed beyond the result, generic
  future-work endings, transitions that connect nothing.

## Legal and official text

- A contract, statute, regulation or formal decision is edited only for
  errors, and only when asked. Its formulas carry legal force.
- The obliged party stays named („wnioskodawca”, „przedsiębiorca”,
  „strona”). Modal force stays exact: „jest zobowiązany” is a duty, „może”
  a right, „powinien” weaker than both.
- Definitions, deadlines, references to provisions and required clauses stay
  verbatim.
- An explanation of the law written for citizens is a different text: plain
  language applies there (`polish.md`, „Prosty język i jego granice”), with
  the legal basis after the practical information.
