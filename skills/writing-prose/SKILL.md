---
name: writing-prose
description: Use when writing or editing prose a person will read, in Polish or English (documentation, README, spec.md, commit and PR text, error and UI messages, emails, reports, offers, posts), and when the user says a text sounds like AI, generic, stiff, bureaucratic or translated, or asks whether Polish wording is correct ("brzmi jak ChatGPT", "brzmi sztucznie", "napisz po ludzku", "popraw styl", "uprość", "usuń slop", "miodkuj", "czy to poprawnie", "humanize", "sounds like AI"). Not for code, quoted text, fiction or chat replies.
---

# Writing Prose

A text reads as machine-written when its writer took the default choice at a
point where they should have known something and said it: a general statement
where a fact belonged, a judgement where information belonged, an announcement
where the statement belonged. Repair the content and the style follows.
Replacing flagged words with other words produces the next set of flagged
words. The goal is a text its reader can use; passing an AI detector is not a
goal, and no rewrite achieves it reliably.

## Which job

| Job | Path | Return |
|---|---|---|
| Drafting your own text | Before the first sentence → Defaults → One pass | the text |
| Revising your own draft | One pass | the text |
| Editing someone else's text | Someone else's text → One pass | the revised text first; a note only for a gap or a risk |
| Audit ("tylko audyt", "wskaż problemy", "what's wrong with this") | One pass, reading only | per finding: the quoted fragment, what it costs the reader, the direction of the fix |

An audit describes the writing. It gives no score and no verdict on who or
what wrote the text: neither detectors nor readers can establish that from
style.

## Before the first sentence

- Say the point to yourself in two sentences. If you cannot, the gap is in
  what you know, and prose will not close it: find out, or ask.
- Name the reader and what they will do with the text. Write for an
  intelligent person who lacks your context: every term is one they know or
  one you define, every step they must take is on the page, and a label you
  coined during the work is replaced by the longer thing it stands for.
- A commit, PR, error or UI message, email, documentation page, post, or a
  legal, official or academic text has conventions of its own: read
  `references/genres.md`.

## Defaults

These are defaults, and each gives way where following it makes the sentence
worse.

- **Conclusion first.** The first sentence carries the answer, the request or
  the result. A reader who stops there still knows what happened.
- **Actor as subject, action as verb.** "We migrated the database", not "The
  migration of the database was performed"; „Zespół wdrożył poprawkę”, not
  „Dokonano wdrożenia poprawki”. Use the passive when the thing acted on is
  the topic, or the actor is unknown or beside the point: "The key is rotated
  every 24 hours."
- **Known first, new last.** Open a sentence with what the reader already
  holds; end it on the new and important part. In Polish the free word order
  makes this cheap.
- **One idea per sentence.** Length then takes care of itself; there is no
  word limit to hit.
- **One word for one thing.** Once it is "the agent", it stays "the agent". A
  second word tells the reader there is a second thing.
- **The literal phrase.** "A parameter worth varying", not "a dial worth
  turning". A metaphor brings connotations you did not choose.
- **Qualify where the doubt is.** One qualifier, on the claim that is
  uncertain, saying what the uncertainty is. Elsewhere, state the claim.
- **Format to the content's shape.** Steps get numbers, parallel items a
  list, a comparison across attributes a table, reasoning stays in
  paragraphs.

## What never changes

Facts, numbers, names, dates, quotations, code, commands, links, citations,
defined terms, the degree of certainty, and who is obliged to do what. An
edit that makes a sentence livelier and a claim different is a failed edit.

When a sentence needs a specific you do not have, take the first of these
that works:

1. Use a fact, mechanism or consequence already in the source or the context.
2. Make the claim as small as what you can support.
3. Cut the sentence.
4. Ask for the missing detail, or mark the gap for the author.

A plausible number, example, customer, cause or quotation that the source
does not contain is an invented one.

## Default choices and what goes in their place

Each row is something you can observe in the text and what to write there.
Examples in both languages and the reasoning: `references/patterns.md`.

| You see | Write instead |
|---|---|
| A sentence that would fit unchanged in a text about a different product, company or person | The fact that makes it true here; if the source has none, the ladder above |
| An opener that announces importance, an era or the text itself ("It's worth noting that", "In today's world", „Warto zauważyć, że”, „W dobie…”, „W tym artykule omówimy”) | The claim it was introducing, as the opening words |
| A judging adjective or intensifier with no evidence beside it ("crucial", "robust", "seamless", „kluczowy”, „kompleksowy”, „innowacyjny”) | The evidence: the number, the consequence, the comparison. None available: the plain noun without the adjective |
| A denial of something nobody in the text or among its readers asserted ("It's not just a tool, it's a philosophy", „To nie koszt. To inwestycja.”) | The positive claim alone |
| A clause hung on the end of a sentence that comments on it (", highlighting the importance of…", „…, podkreślając znaczenie…”, „…, co przekłada się na…”) | Nothing; if it holds a fact, its own sentence with a subject |
| A list of three where you cannot say how the items differ ("fast, efficient and reliable", „szybko, sprawnie i skutecznie”) | The items that are distinct and true, however many |
| A last sentence that restates the paragraph, draws a moral or sounds like a quotation ("Time will tell", „Dane są walutą przyszłości”) | End on the last fact, decision or next step |
| Fragments, a self-answered question or a colon staged as a reveal ("The result? Chaos.", „I tyle. Tak po prostu.”, „Najważniejsze: system uczy się sam.”) | One full sentence that states it |
| A phrase certifying candour, depth or directness ("honestly", "to be clear", "here's the thing", „szczerze mówiąc”, „tak naprawdę”, „prawdziwy problem polega na tym”) | The statement without the certificate |
| A grand verb where *is* or *has* is meant ("serves as", "boasts", „stanowi”, „pełni funkcję”, „posiada”) | "is", "has", „jest”, „ma” |
| An authority with no name ("experts say", "studies show", „badania pokazują”) | The source by name; none known: drop the appeal and keep only what you can state yourself |
| Several words for one thing ("agent… assistant… tool", „firma… organizacja… podmiot”) | The first term, repeated |
| A qualifier on every claim | One, at the uncertain claim |
| Words addressed to a chat partner in a text that is not a chat ("Great question", "Here is the revised version", „Mam nadzieję, że to pomoże”) | Nothing |
| Headings over sections of one or two sentences, bold scattered mid-sentence, emoji as bullets | Paragraphs under the one heading the content needs |
| A dash where a full stop, comma or colon would do the same work | That mark |

Ordinary words are not evidence. One „kluczowy”, one triad, one dash or one
"however" in a text is a writer writing; change it when the row's condition
holds, and look for the patterns in clusters. Two things are worth acting on
at a single occurrence: chat residue, and a specific that has no support.

## Someone else's text

Make the smallest edit that fixes what is wrong, and keep the writer: their
vocabulary, formality, sentence length, humour, digressions and rough edges.
If the user gives a sample of their writing, the sample outranks every
preference in this skill except fidelity.

- A sentence with no defect is copied verbatim. A text with no defect is
  returned verbatim, without a "no changes needed" preamble and without
  cosmetic variation.
- Informal text written by a person (a chat message, a note, a forum post)
  comes back untouched unless two unrelated rows of the table apply to it.
  Its spelling and punctuation are part of the register and stay as well:
  lowercase sentence openings, missing commas, a hyphen used as a dash,
  „tą” for „tę”, "gonna".
- Quotations, titles, code and text that is being discussed rather than used
  stay exact, even when they contain a pattern.
- Do not add texture the writer did not have: no fragments, slang, jokes,
  first-person asides or bluntness to make a text "sound human".

## One pass, in this order

Revise once. A second and third cleaning pass each pull the text toward the
same polished, even register, which is a tell of its own.

1. **Facts.** Compare with the source or the context: every number, name,
   date, quotation, qualification and obligation is still there and still
   says the same thing.
2. **Default choices.** Apply the table.
3. **Rhythm.** Cleaning tends to leave sentences of one length and
   paragraphs that end on a short quotable line. Read the paragraph endings
   and the sentence lengths; where they have become uniform, rejoin or
   restructure, and delete closers that add nothing.
4. **Polish norm**, for every Polish text except a person's private
   informal message or note: the block below. A post, an offer or a blog
   draft is public writing and gets the norm, whoever wrote it.
5. **Facts again**, for the sentences you changed in steps 2–4.

Where a guarantee is needed (no unspaced em dash in a Polish commit message,
straight quotation marks nowhere in a document), check the finished text with
a search instead of trusting the pass.

## Polish: every text

These hold for every Polish text you write, whether or not anyone asked for
editing, and for every Polish text you edit except a person's private
informal message or note. They are the written standard (norma wzorcowa); a
chat message to a colleague follows the colloquial norm and is not corrected
to them. The full norm, the verdict
table and the 2026 reform:
`references/polish.md`. Read it before calling any form an error.

- **Cudzysłów** „tak”, drugiego stopnia «tak»; kropka po cudzysłowie
  zamykającym: „…koniec”.
- **Myślnik** to polski znak. Pisz półpauzę ze spacjami („ – ”), jeden kształt
  w całym dokumencie; nigdy pauzy bez spacji (słowo—słowo) ani dywizu w roli
  myślnika. Zakresy bez spacji: 9.00–17.00.
- **Przecinek** stoi przed „że”, „który”, „bo”, „żeby”, „gdy”, „jeśli” i przed
  całym spójnikiem złożonym („, mimo że”, „, chyba że”, „, zwłaszcza że”).
  Nie stoi przed pojedynczym „i”, „oraz”, „lub”, „albo”, „ani”, chyba że
  zamyka wtrącone zdanie podrzędne. Nie stoi po okoliczniku ani spójniku
  otwierającym zdanie: „W 2024 roku wdrożyliśmy…”, „Dodatkowo wdrożyliśmy…”
  (zbędny przecinek w tym miejscu to udokumentowany błąd modeli).
- **Biernik „tę”**, narzędnik „tą”: „widzę tę zmianę”, „z tą zmianą”.
- **Imiesłów na -ąc** ma ten sam podmiot co zdanie główne. „Analizując logi,
  błąd okazał się…” jest błędem; „Analizując logi, znaleźliśmy…” nie.
- **Zaimki**: polski opuszcza „ja”, „ty”, „my” i dzierżawcze tam, gdzie
  angielski ich wymaga: „Otwórz laptop i uruchom aplikację”, nie „Otwórz swój
  laptop i uruchom swoją aplikację”. Gdy dzierżawczy jest potrzebny, „swój”
  ma pierwszeństwo przed „mój”, „twój”.
- **Nagłówki** bez Title Case i bez kropki na końcu: „Dlaczego audyt to
  pierwszy krok”.
- **Liczby**: 3,5 godziny; 12 500 zł; 40%; 5.12.2026 albo 5 grudnia 2026 r.,
  jeden wzorzec w dokumencie.
- **Pisownia od 1.01.2026**: „Warszawianin”, „Mokotowianin”; „czy by”, „albo
  by”; „nieprzeszkolony”, „niewdrożony”, „nienajlepszy” łącznie, ale
  rozdzielnie w przeciwstawieniu („nie wdrożony, ale zaplanowany”);
  „szekspirowski”; „Plac Zbawiciela”, ale „ulica Piotrkowska” i „jezioro
  Śniardwy”.
- **Nazwiska odmieniaj**: „raport Kowalskiej”, „rozmowa z Nowakiem”.
- **Zostają**: formuły grzecznościowe („Dzień dobry”, „Szanowni Państwo”, „Z
  poważaniem”), forma „Pan/Pani/Państwo”, terminy zawodowe („commit”,
  „deploy”, „endpoint”) i rejestr urzędowy w tekście urzędowym. Angielskie
  listy „zakazanych zwrotów” każą je wycinać i mylą się.
- **Trzy etykiety** dla każdej uwagi do cudzego tekstu: *błąd* (poza normą,
  poprawiasz zawsze), *poniżej normy wzorcowej* (omijasz we własnym tekście
  oficjalnym, w cudzym nie nazywasz błędem), *styl* (zależy od gatunku).
  Bez źródła uwaga jest najwyżej stylem. „W oparciu o”, „odnośnie czegoś”,
  „dedykowany”, „póki co” i „przekonywujący” nie są błędami.

## References

- `references/patterns.md`: the rows of the table with conditions, examples in
  both languages where an example helps, why it reads as a default, and dated
  word lists. Read when a row's condition is unclear for the sentence in front
  of you, or for an audit.
- `references/polish.md`: the Polish norm: verdict table, the 2026 spelling
  reform, punctuation, numbers and dates, calques from English, plain
  language and its limits, sources. Read before labelling a form, and
  whenever a spelling, comma or inflection is in doubt.
- `references/genres.md`: conventions per genre. Read when the text is one
  of the genres listed there.
