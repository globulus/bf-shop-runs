# RUN-20261214T205827Z-kb-synthesizer — fix run, Stage 1 PR #13

## Asked

Address the critic's finding RUN-20261214T205615Z-kb-critic.F-01 on FR-0007
(the brew calculator), question mode `decide`.

## Done

- **F-01 (fixed).** The note says, under "Risks left", "Text input with
  `inputMode="numeric"` was chosen over a number field ([build.md](build.md),
  "Decisions"); on phones it was not tried."
  (`inputs/NOTE-20261214-spk-0005-brew-calculator.md` lines 117–118). AC-7
  checked only the page width at 390 px. I recorded **DEC-0027**: the amount
  field keeps the prototype's choice (`type="text"`, `inputmode="numeric"`),
  so a phone opens a numeric keypad. Its text has a computed font size of at
  least 16 px at every width, so iOS doesn't zoom when the field is focused.
  This matches DEC-0021 for the search field. A `+`, `-` or decimal point
  missing from the keypad can still be pasted, and DEC-0026 says how it is read.
- I added an `And` to FR-0007.AC-7. It checks the field's `inputmode`, its
  type and its computed font size at 390 px and on the desktop, in the
  browser's DOM and computed styles. The `And` cites DEC-0027 and the
  finding's ID. The context quotes the note's line and names DEC-0027.
- Commit `79e8628` on `notes/20261214-spk-0005-brew-calculator`. Git printed a
  warning that it could not create `packed-refs.lock` (permission). The commit
  was still created, and `git log` shows it.

## Decisions

- DEC-0027 (see above).

## Questions filed

None. DEC-0021 already sets the 16 px rule, and the client can still change
DEC-0027.

## Priorities, change proposals, overview changes

- Priorities: unchanged.
- Change proposals: none. FR-0007 is new in this PR, so it has no change
  history yet.
- Overview changes: none.

## Not done

Nothing.
