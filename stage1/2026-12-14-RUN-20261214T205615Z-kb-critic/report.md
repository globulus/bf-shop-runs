# kb-critic report — RUN-20261214T205615Z-kb-critic

## Asked

Critique Stage 1 PR #13 (branch `notes/20261214-spk-0005-brew-calculator`),
question mode `decide`: the note `inputs/NOTE-20261214-spk-0005-brew-calculator.md`
and every synthesizer change (FR-0007, DEC-0022..DEC-0026, Q-0007..Q-0009,
glossary, roles, `prd/modules/web.md`, spike README).

## Done

- Read the note, its sources in `spikes/SPK-0005-brew-calculator/`
  (`notes/` via the note, `questions.md`, `fit.md`, `prototype/src/brew.ts`,
  `prototype/src/BrewCalculator.tsx`), the diff `b344742..HEAD`, the project
  constitution (`standards/constitution.md`), and `repos/web/{modules,system,constitution}.md`.
- Worked every row of FR-0007's three example tables by hand against
  DEC-0024 / DEC-0026 and the prototype's `calculate()`: all 12 rows of the
  first table, all 4 of the second and all 24 of the third match (e.g.
  pour-over 63 → 4.5 → 5 g / 72 g; French press 54 → 4.5 → 5 g / 63 g;
  espresso `250.5` → above range before the decimal check, as `brew.ts:74-76`).
  Checked that the cases with a half value are exact in binary floating point,
  so `Math.round` gives what the tables say.
- Checked the glossary's code-name citations against `brew.ts` line numbers:
  all correct.
- No commits: no question to file or status to change (see Decisions).

## Reading of the note

Every item of the note ends in something the merge carries on:

| Note item | Carried by |
|---|---|
| What was asked: method, millilitres, grams of coffee and water | User story, AC-2, AC-3, DEC-0023 |
| "write it in React and TypeScript like the shop. Keep it small: one component and its sums." | module `web`; AC-6 |
| Assumed 1 (espresso input) | DEC-0023, Q-0007, AC-3 |
| Assumed 2 (ratios and limits) | DEC-0023, DEC-0024, Q-0008, Examples |
| Not checked: ratios, absorption, recipe | Q-0008 (priority high, non-blocking per decide mode) |
| Not checked: localisation | DEC-0025 + project constitution §4 (text in code) |
| Not checked: look, placement, phone width | DEC-0022, AC-7 (390 px) |
| Left out by plan (strength, other methods, units, ...) | DEC-0023, Out of scope |
| Small behaviours (reset on method switch, "250."/"+300") | DEC-0023, DEC-0026, first table `+300` row |
| Risk: rounding mismatch | DEC-0024 ("may differ by a few grams") |
| Risk: text input with `inputMode="numeric"`, untried on phones | AC-7 covers only the width; see F-02 |
| What to decide 1–4 | DEC-0024 / Q-0008, DEC-0023 / Q-0008, DEC-0023, DEC-0022 / Q-0009 |

The quotes in FR-0007's Context match the note word for word. The note is
in English, so it needs no translation. Nothing in the PRD lacks support
from the note, a recorded DEC or the project constitution. The
synthesizer's choice to drop the prototype's "assumed" disclaimer
(DEC-0025) and to keep the text in code against the spike's localisation
suggestion are recorded defaults. No note contradicts them: the spike's
suggestions are evidence, not the client's wish. The spike's "confirm
before launch" lives on in Q-0008, which decide mode keeps non-blocking.

D-697: the screenshots in the spike are explicitly "no design" (note
line 19), and no note gives the screen's look by reference. So no reference
criterion and no `prd/ui/web.md` source entry are required.
D-761: the PR adds no rule telling QA to mark a case not checked.

## FR-0007 Definition of Ready (status `ready`)

- Each Then is observable: yes. AC-6's code-structure part can be checked
  by inspection and its unit tests.
- The example tables add up: yes (above).
- The roles are right: `customer`. The web has no login (constitution §4).
- It extends nothing that exists. The web has no calculator and no product
  pages (`repos/web/system.md`, "What it serves"). The header navigation it
  links from exists (`repos/web/constitution.md`, `src/App.tsx`). It touches
  no contract in `system.md`.

## Findings

- **F-01 (Medium)**: the phone criterion doesn't cover the amount field
  on a phone. The note's risk item about the input on phones ends only
  in a width check.
- **F-02 (Low)**: no example tests the "half rounded up" rule for water.
- **F-03 (Low)**: AC-3 says "picking French press again", but French press
  is never picked earlier in its steps.

Details are in the verdict.

## Glossary languages

The project's only language is English (`en`), but the shared glossary's
header still names `Croatian | English` from the template. The synthesizer
kept that header and left the Croatian cell `—` for every new term. That is
right: there is no client wording or translation file to cite. The header
predates this PR.

## Decisions

- I filed no questions. In decide mode, a gap a default can settle is a
  finding for the synthesizer. Q-0007..Q-0009 already cover what only the
  client can answer, with `blocks: []`, and I found no duplicates.
- I set nothing to `clarifying`. A testable criterion can be written for
  every point.

## Not done

I couldn't list folders with `ls`/`git ls-files` (refused). I used
`git show HEAD:<dir>/` instead. I didn't open the spike's `plan.md`,
`build.md`, `tests.md` and `files.md` directly. Their content reaches the
PRD only through the note, which quotes the report, and the PRD agrees with
the note and the prototype code.
