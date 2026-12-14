# kb-critic re-check — RUN-20261214T205911Z-kb-critic

## What I was asked to do

Re-check Stage 1 PR #13 (branch `notes/20261214-spk-0005-brew-calculator`,
note `inputs/NOTE-20261214-spk-0005-brew-calculator.md`), question mode
`decide`: give each earlier finding a response, and check only the changed
text for new problems.

## What I did

I read the synthesizer's fix commit `79e8628` ("docs(prd): brew amount field
numeric keypad, 16 px (fr-0007)"). It touches `decisions.md` (new DEC-0027)
and `prd/requirements/FR-0007.md` (narrative and AC-7). I compared it with the
note (lines 110–118, "Risks left") and with DEC-0021 (`decisions.md` line 28).

## Earlier findings

| Finding | Response | Evidence |
|---|---|---|
| RUN-20261214T205615Z-kb-critic.F-01 (Medium, FR-0007.AC-7 left out the amount field's keyboard and font size on a phone) | fixed | DEC-0027 makes the field `type="text"` with `inputmode="numeric"`, with a computed font size of at least 16 px at every width, following DEC-0021. FR-0007.AC-7 now has an **And**: "the amount field is a text field with `inputmode="numeric"` and its text has a computed font size of at least 16 px at 390 px and on the desktop, checked in the browser's DOM and computed styles". |

## The changed text

- **The narrative's quote.** The narrative quotes the note: "Text input with
  `inputMode="numeric"` was chosen over a number field ... on phones it was
  not tried." This matches note lines 117–118. The `...` stands for the
  dropped link "([build.md](build.md), "Decisions")", and the quote is
  correctly placed under "Risks left".
- **DEC-0027.** The default is sensible and matches the prototype's choice in
  the note. It is consistent with DEC-0021, which sets the 16 px minimum for
  the search field. It is also consistent with DEC-0026: pasted `+`, `-` and
  `.` are still read as DEC-0026 says. No note contradicts it.
- **The new And in AC-7.** It is observable through the DOM attribute and the
  computed style, and it names the evidence that passes it (D-761). It tells
  no one to mark a case as not checked.

I found no new problems.

## Questions filed

None.

## Decisions

None needed. I made no commits.
