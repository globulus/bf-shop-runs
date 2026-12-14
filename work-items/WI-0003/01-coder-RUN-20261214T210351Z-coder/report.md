# RUN-20261214T210351Z-coder — WI-0003, first run

## Asked

Implement WI-0003 (brew calculator page at `/brew`) as `specs/WI-0003/plan.md`
says, starting from spike SPK-0005's prototype (commit `308ffdd`): tests
first, then the code, all local checks green.

## Done

Commits on `feature/WI-0003-brew-calculator-page-in-the-web-shop`:

1. `92bba78` test(brew): add failing tests for WI-0003 — `src/lib/brew.test.ts`,
   `src/components/BrewCalculator.test.tsx`, `src/App.test.tsx`.
2. `253deff` feat(brew): finish the spike's sums and calculator component —
   `src/lib/brew.ts`, `src/components/BrewCalculator.tsx`.
3. `b3849b3` feat(brew): add the /brew page, header link and styles —
   `src/pages/BrewPage.tsx`, `src/App.tsx`, `src/index.css`.

Every file is a row of the plan's Files table; no file outside it was
touched. `e2e/brew.spec.ts` is Feature QA's and was not written.

What changed against the prototype:

- `brew.ts`: logic unchanged; restyled to single quotes / no semicolons; the
  `FAKED` comment reworded to "DEC-0024's defaults, pending Q-0008"; short
  comments on the number pattern and DEC-0026's check order.
- `BrewCalculator.tsx`: imports `../lib/brew`; `messages` no longer exported
  and its `title` and `assumedNote` removed (AC-5); own `<h2>` and
  `aria-labelledby` removed, root is `<div className="brew-calculator">`;
  all inline styles replaced by classes; `<fieldset role="radiogroup"
  aria-labelledby={legendId}>`; radio labels `brew-method`; field in
  `<div className="brew-amount">`; result list `brew-result`; refusal
  `<p className="error" data-testid="brew-refusal">`. The `units.filter`
  function lost its unused `_n` parameter, because ESLint's
  `@typescript-eslint/no-unused-vars` flagged it (the plan expected only
  TypeScript's rule to look at it); no rule was disabled.
- Tests: prototype tests kept (restyled; `afterEach(cleanup)` dropped since
  `src/test/setup.ts` does it), plus the rows and cases the plan lists.

## Criteria → tests

| Criterion | Tests |
|---|---|
| FR-0007.AC-1 | `BrewCalculator.test.tsx` "FR-0007.AC-1: the starting state"; `App.test.tsx` "links to the brew calculator from the header", "opens the brew calculator at /brew, with its link marked active" |
| FR-0007.AC-2 | `brew.test.ts` "FR-0007.AC-2: the first table of the Examples" (12 rows, water > drink, `"250."` = 250); C-1 tests |
| FR-0007.AC-3 | `brew.test.ts` "FR-0007.AC-3: the second table" (4 rows); `BrewCalculator.test.tsx` "FR-0007.AC-3: espresso by shots" (label, `2`, no water line, back to French press `500` → 42 g / 583 g; 4 rows in the UI) |
| FR-0007.AC-4 | `brew.test.ts` "FR-0007.AC-4: the third table, as reasons" (pour-over, French press with the pour-over rows, espresso); `BrewCalculator.test.tsx` "FR-0007.AC-4" (each row's exact message only, `.error`, no grams/NaN/Infinity, `aria-invalid` true then false after a valid amount; pasted sentence) |
| FR-0007.AC-5 | `BrewCalculator.test.tsx` "FR-0007.AC-5" (exact lines with hints for pour-over 250, French press 500, espresso 2; no ratio / "assumed" / "Prototype") |
| FR-0007.AC-6 | `BrewCalculator.test.tsx` "FR-0007.AC-6: no back end" (`fetch` spy never called); sums in `src/lib/brew.ts`, one `<BrewCalculator />` in `src/pages/BrewPage.tsx` |
| FR-0007.AC-7 | `BrewCalculator.test.tsx` "FR-0007.AC-7" (radiogroup "Brewing method", field by label with `type="text"`/`inputmode="numeric"`, status with `aria-live="polite"`; Tab → radio, ArrowRight → French press `500`, Tab → field, `350` → 29 g / 408 g). Font size and 390 px width are CSS (`.brew-amount input { font-size: 1rem }`) that jsdom can't measure: left to Feature QA's E2E, as the plan says. |

## Checks

- Tests first: before implementing, `npx vitest run` on the three test
  files failed as expected: the component suite could not import `./brew`
  (prototype path), and both App tests found no "Brew calculator" link or
  heading. The `brew.test.ts` rows passed at once: `brew.ts` came ready from
  the spike and the plan takes its logic as it is.
- After implementing: `npx vitest run src/lib src/components src/App.test.tsx
  src/pages` — all passed (6 files with pages, then all of `src/lib`, 5 files).
- `npm run lint` — clean (after removing `_n`).
- `npm run build` (`tsc -b && vite build`) — succeeded.
- Whole suite and E2E not run (task rules; no stack).

## Reach outside my folders

Searched `rg "getByRole\('link'|navigation|NavLink|app-header|Brew" src e2e`:
no unit or E2E test asserts the header's links, so the fourth link breaks
none. The new CSS is all scoped under `.brew-calculator` / `.brew-amount` /
`.brew-result`; the global `label` and `input` rules are unchanged. Ran
`src/pages` tests too: all passed.

## Decisions

- Restyled the test files to the repo's quotes as well as `brew.ts`, so the
  new files read like the rest of `src/`.
- Dropped the `{" "}` between radio and its text: the `.brew-method` flex
  gap spaces them, and the accessible names are unchanged.
- Added a light fieldset border, legend in the muted label style, and
  `overflow-wrap: anywhere` on result lines so they wrap at 390 px.

## Not done

- `e2e/brew.spec.ts` (Feature QA's).
- Computed font size and no-sideways-scroll at 390 px could not be checked
  without a browser; the E2E rows of AC-7 cover them.
