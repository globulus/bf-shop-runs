# Planner report — RUN-20261214T210008Z-planner

## Asked

Plan FR-0007 (Brew calculator in the web shop) for `release-0.1.0`, with work
items numbered from WI-0003. Start from spike SPK-0005's prototype wherever
it does what a criterion asks.

## Done

Wrote and committed one plan, `specs/WI-0003/plan.md` (commit `36e27d4`):
**WI-0003 — Brew calculator page in the web shop**. It is in the `web` repo,
kind `feature`, covers `FR-0007.AC-1` to `AC-7`, depends on nothing, changes
nothing shared, and is estimated at ~255 changed lines outside tests and
`e2e/`.

## How it is split and why

- **One work item.** FR-0007 touches only the web app. The calculator calls
  no service (DEC-0022), and no API contract, seed or other repo changes.
  The seven criteria are one page that can be tested as one, well under the
  size and criteria limits. So no producer or consumer items, and no chain.
- **What the spike gives** (all four marked files, each to one place):
  `src/brew.ts` → `src/lib/brew.ts` and `src/brew.test.ts` →
  `src/lib/brew.test.ts` are taken as they are, with tests added for every
  row of the Examples. `src/BrewCalculator.tsx` →
  `src/components/BrewCalculator.tsx` and its test needs work:
  - the "values are assumed" note is removed (AC-5)
  - the component's own `h2` is dropped, because the new `src/pages/BrewPage.tsx` holds the `h1`
  - inline styles become classes in `src/index.css`
  - the fieldset becomes a named `radiogroup` (AC-7)
  - `messages` is no longer exported, to satisfy react-refresh lint
- I checked by hand that `brew.ts` meets FR-0007's three Examples tables:
  - the DEC-0024 formulas
  - `Math.round` rounding a half up (63 ml → 4.5 → 5 g)
  - the DEC-0026 check order (espresso `250.5` gets "at most 4 shots")
  - `\d` without the `u` flag, so Arabic-Indic digits are refused

## Decisions

- **New `src/components/` folder.** `src/pages/` holds one default-export
  screen per file. AC-6 asks for "one component that the page mounts", so
  the component and the page are separate files.
- **No header CSS change.** At 390 px the header's flex items shrink to
  about 265 px of min-content, so the fourth link wraps instead of making
  the page scroll sideways. The reasoning is in Risks.
- **Field font size 16 px.** The global `input { font: inherit }` would give
  the field the label's 0.85rem. The plan sets
  `.brew-amount input { font-size: 1rem }` (16 px, because the root font
  size isn't changed).
- **No release map and no module maps.** The session plans one work item
  for one requirement, not a release's worth, and `specs/release-0.1.0/map.md`
  wasn't on the branch.
- **No formatter run.** dev-env has no `package.json` or formatter, so there
  was nothing to run on the plan.

## Risks

- The recipe values are DEC-0024's defaults, waiting on Q-0008. A change
  touches only `RECIPES` and the test tables.
- The screen reader announcement can be checked automatically only through
  the role and `aria-live` attributes. Feature QA listens to it by hand
  where a screen reader is available.
- FR-0005, the product list on a phone, is ready but planned by no one here.
  It may also change `src/index.css`, but WI-0003 adds only a separate
  `.brew-calculator` block.

## Not done

Nothing left undone.
