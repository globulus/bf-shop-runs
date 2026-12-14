# RUN-20261214T205139Z-kb-synthesizer — report

## Asked

Process the new note of Stage 1 PR #13,
`inputs/NOTE-20261214-spk-0005-brew-calculator.md`, in question mode
`decide`, on branch `notes/20261214-spk-0005-brew-calculator`.

## Did

I read the note in full. It is in English. I also read the spike files it
points to: `report.md`, `plan.md`, `fit.md`, `questions.md`, `files.md`,
`tests.md`, `README.md`, `notes/`, `prototype/src/brew.ts` and
`prototype/src/BrewCalculator.tsx`. On the knowledge side I read the PRD
(FR-0004, FR-0006, the web module, the overview), `decisions.md`, the
glossary, roles, stakeholders, the question template and Q-0003,
`repos/web/{modules,system,constitution}.md` and the project constitution.
The note has no attachments.

Everything is in one commit, `ffeb24b`. Git printed an error that it could
not lock `packed-refs` in the main repo. The commit was still made, and
`git log` shows it on the branch.

## Per note: what was extracted and where it went

NOTE-20261214-spk-0005-brew-calculator:

| Statement (where in the note) | Placed |
|---|---|
| Customers who buy a dripper or a French press keep asking how much coffee to use; they want a calculator: pick a method (pour-over, French press, espresso), type millilitres, get grams of coffee and water ("What was asked", `notes/brew.md`) | New **FR-0007**: user story, AC-1 to AC-5 |
| "Later it could sit on the web shop's pages", in React and TypeScript ("What was asked", `notes/note-1.md`) | FR-0007 module `web`; placement settled by DEC-0022 (AC-1) |
| "Keep it small: one component and its sums." | FR-0007.AC-6 |
| Assumed: espresso takes shots (1–4) | DEC-0023, Q-0007; AC-3 |
| Assumed: 1:16 / 1:14 ratios and 50–1500 ml | DEC-0023, DEC-0024, Q-0008; AC-2, Examples |
| Found: 2 g absorption and 18 g → 36 g per shot are assumed defaults ("What was not") | DEC-0024, Q-0008 |
| Found: the prototype's result wording and bad-input messages (C-3, C-5; `tests.md`) | DEC-0025, DEC-0026; AC-4, AC-5 |
| Found: dose and water are rounded separately ("Risks left") | Kept as the prototype does it, stated in DEC-0024 |
| Found: no phone width tried; inline styles; English `messages` object | AC-7 (project constitution §4); the text stays in the code (constitution §4) |
| What to decide 2: stronger / weaker | Out of scope (DEC-0023); asked in Q-0008 |
| What to decide 3: methods and units | The three methods the client named; ml and shots (DEC-0023) |
| What to decide 4: where it sits | DEC-0022, Q-0009 |
| What can be taken over (`files.md`) | FR-0007 context |
| Domain terms | Glossary: Absorption, Brew calculator, Brew ratio, Brewing method, Coffee dose, Cup yield, Espresso shot, Water to pour |
| Role | `roles.md`: web / customer row for FR-0007 |
| Module | `prd/modules/web.md`: a document row, a "Brew calculator" process paragraph, a requirement row, open questions |

I checked every worked example and bad-input row in FR-0007 with `node`
against the prototype's sums and refusal order. All of them match.

## Judged irrelevant

- The 404 for `/favicon.ico` the spike saw. The prototype page logged it, not
  the calculator, and the web shop has its own `public/favicon.svg`.
- The prototype's toolchain, page and smoke script, which `files.md` marks
  throwaway.
- The production bundle not being tried in a real browser. This is a
  verification gap of the spike, not a need. FR-0007's tests run in the web
  shop.
- The spike's judgement that "no real home brewer read it". This is evidence
  about the spike, not a requirement. The readability criterion is AC-5.
- `questions.md` records "the suggestion, taken by globulus". The note itself
  says to treat the Assumed items as open gaps, so I did, with decisions and
  client questions.

## Decisions recorded (decide mode)

| ID | Settles |
|---|---|
| DEC-0022 | Where the calculator sits (Q-0009) |
| DEC-0023 | Methods, inputs, ranges, starting amounts, what is left out (Q-0007, Q-0008) |
| DEC-0024 | Recipe values, formula and rounding (Q-0008) |
| DEC-0025 | Result wording and labels, live region, English text in the code |
| DEC-0026 | What input is accepted and what each refusal says |

## Questions filed

All three are for the client, with `blocks: []`. None blocks a requirement.

| ID | Priority |
|---|---|
| Q-0007 | medium |
| Q-0008 | high |
| Q-0009 | medium |

## Priority proposed

FR-0007: **should**. The client asked for it plainly, but it is a help to
customers, not something buying or ordering depends on. The note frames it
as small, and its placement as "later it could". The maintainer confirms the
priority.

## Status

FR-0007 is `ready`. Every criterion traces to the note or to a decision, the
calculations have a worked example table, the open points are decided, and
the client questions block nothing.

## Change proposals

None. No requirement that is `ready` or later was changed.

## Proposed overview changes

None needed. The calculator fits the web module and the shop's vision
("coffee gear: grinders, brewers…").

## Notes for the maintainer

- The glossary's header still names a Croatian column, but the project's only
  language is English (`en`). I kept the existing columns, put `—` in the
  Croatian cell of each new row, and didn't touch the header. Dropping the
  column would rewrite every row.
- The glossary table is not sorted. I put the new rows where alphabetical
  order allows: six before "delivery note" and "Espresso shot" before "My
  orders". "Water to pour" sorts after every existing term, so it is the last
  row.
- The note suggests moving the text into a localisation mechanism. The
  project constitution §4 forbids adding one without an issue, so the text
  stays English in the code. This is no conflict, and FR-0007's context says
  so.

## Couldn't do

Nothing is left undone.
