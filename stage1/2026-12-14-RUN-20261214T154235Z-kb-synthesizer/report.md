# kb-synthesizer report — RUN-20261214T154235Z-kb-synthesizer

## What I was asked to do

Process the new note of Stage 1 PR #10, `inputs/NOTE-20261214-spk-0004-find-a-product.md`
(research spike SPK-0004, "Find a product"), into the PRD, in question mode
`decide`, on branch `spike/SPK-0004`.

## What I did

Read the note in full, and the spike files it rests on: `notes/note-1.md`,
`questions.md`, `fit.md`, `plan.md`, `tests.md`, `review.md`, `files.md` and
the matcher and E2E parts of `prototype.patch`. Read the PRD (FR-0001 to
FR-0003, the web and mobile module pages, overview), `decisions.md`,
`glossary.md`, `roles.md`, the open questions, and `repos/web/*`,
`repos/mobile/modules.md`, `repos/catalog-service/system.md`.

One commit, `a0eaa74` `docs(prd): product search from spk-0004 note`
(13 files). git printed `Unable to create '…/packed-refs.lock': Operation not
permitted` on commit; the commit was made anyway (`git log` shows it on
`spike/SPK-0004`, `git status` clean).

## Per note: what was extracted and where it went

`NOTE-20261214-spk-0004-find-a-product` (English, no translation needed):

| Statement | Where it went |
|---|---|
| "What was asked" (`note:26`): long product list; type a few letters, see only matching products, by name or by what the product is for | FR-0004 (web), FR-0006 (app), user stories and Context |
| "It has to work on a phone too" (`note:26`) | FR-0005 (web in a phone's browser), FR-0006 (app); DEC-0011 |
| Assumed 1 (`note:34`): "what it is for" = description and category | DEC-0010, Q-0003; FR-0004.AC-2 |
| Assumed 2 (`note:35`): phone = web on a phone and the app | DEC-0011, Q-0004; FR-0005, FR-0006 |
| Assumed 3 (`note:36`): under 1,000 products | DEC-0012, Q-0005; FR-0004.AC-5, FR-0006.AC-3, NFR-0001 |
| Assumed 4 (`note:37`): descriptions filled in, mixed HR/EN; ignore accents | DEC-0013, Q-0006; FR-0004.AC-3 |
| Found C-2: as you type, name matches first, no request while typing | DEC-0014, DEC-0015; FR-0004.AC-1, AC-4 |
| Found C-1/C-7: description under the name; status line live region | DEC-0015; FR-0004.AC-6, FR-0006.AC-4 |
| Found C-4: empty, `%`/`_`, slow and failed loads | DEC-0013, DEC-0016; FR-0004.AC-3, AC-7 |
| Found C-6 and review F-01 (paging can skip or repeat a product with duplicate names) | DEC-0016; FR-0004.AC-5, FR-0006.AC-3 (each product exactly once, duplicate names across the 200/201 boundary) |
| Found C-8: category filter combines with the text; old Search button stays | DEC-0015; FR-0004.AC-1 |
| Not checked: iOS zoom under 16 px, keyboard open after Enter | FR-0005.AC-3 (computed font size ≥ 16 px), AC-4 (field loses focus) |
| Cosmetic: count without thousands separator; no-match message ignores category | DEC-0015; FR-0004.AC-6 |
| Not measured: load cost of a real catalog (N+1 price query); repaint at the cap | NFR-0001 with DEC-0017 thresholds |
| Mobile: no search, loads 50, no stale-load guard; port matcher to Dart | FR-0006 (AC-1 to AC-6, AC-5 for stale loads), Context |
| Left out by the plan: order form list, search text in URL, highlighting, suggestions | Out of scope of FR-0004/FR-0006; order form in DEC-0011 |
| Option A (server search) and growth past ~2,000 | Out of scope, DEC-0012 |
| Dev-env nightly finds the field by "Name or SKU" | FR-0004 Context (for the planner) |
| What to keep from the prototype (`files.md`) | FR-0004 Context; the note stays in every requirement's `sources` |
| Domain terms | glossary: "Product description", "Product search" |
| Roles | `roles.md`: customer may search on web and mobile |
| Module narratives | `prd/modules/web.md`, `prd/modules/mobile.md`: Product search paragraph, records, requirements, open questions |

## Statements judged irrelevant (not placed)

- The spike's run metadata (run IDs, commits, slot-1 stack, test counts E2E
  20/20, unit 54/54): evidence, not product need.
- "The live region speaks on every keystroke" (`note:114`): a polite live
  region is the decided behavior; debouncing it is not asked for. Not a
  criterion.
- "If the categories request fails, category words silently find nothing"
  (`note:113`): the plan chose it; no criterion either way.
- "The field's own × button was not clicked" (`note:115`): covered by FR-0004.AC-1,
  which names the clear button.
- Localization (`note:123-124`): the web and mobile repos have no mechanism; this
  is open from onboarding (`repos/web/constitution.md:107-110`) and for the
  project constitution, not new here. No criterion added; see "Couldn't do".
- The prototype's look (CSS grid, 13.6 px muted text, colours): the note says
  its look is no design. Only the parts a decision takes (description under the
  name, smaller and muted) are in criteria. No UI sources page: no note names a
  design reference for these screens.

## Decisions recorded (decide mode)

DEC-0010 to DEC-0017, all `kb-synthesizer (default)`, source the note:
DEC-0010 (fields; Q-0003), DEC-0011 (phone = web and app, scope; Q-0004),
DEC-0012 (catalog size and 2,000 cap; Q-0005), DEC-0013 (matching rules;
Q-0006), DEC-0014 (ranking), DEC-0015 (as-you-type behavior and display),
DEC-0016 (loading, exactly-once listing), DEC-0017 (speed thresholds). No
existing row changed.

## Questions filed

Q-0003, Q-0004, Q-0005, Q-0006: all `client`, `blocks: []`; the matching
decisions stand meanwhile. No maintainer question: every criterion could be
written. The note's "Assumed" answers were taken by our side, not the client,
so the note itself says to treat them as open gaps; the questions ask the
client to confirm them.

## Priorities proposed

- FR-0004 `must`: the note's whole ask ("Customers should be able to…").
- FR-0005 `must`: "It has to work on a phone too" is explicit.
- FR-0006 `should`: covered only by the decided reading of "phone"
  (DEC-0011, unconfirmed), and the note suggests building it after the web.
- NFR-0001 `must`: without it, loading the whole catalog (the risk the spike
  left unmeasured) has no bar.

All four set `ready` (decide mode): user story, sourced context, testable
Given/When/Then criteria (≤ 7 each), worked example tables for matching and
ranking (made-up and seed-like test products, no personal data), out of scope,
no blocking question.

## Change proposals

None. No `ready` or later requirement was amended (FR-0001 to FR-0003 are
untouched).

## Proposed overview changes

- Modules table: the catalog module has no page in `prd/modules/`; FR-0004 may
  touch catalog-service (sort by `name, id` to fix review F-01). Consider a
  `catalog` module page once a requirement lands there.

## Other notes for the maintainer

- Glossary header: the project's languages are English only (D-434), but
  `glossary.md`'s header still has a Croatian column first, from the template.
  I left the header and existing rows unchanged (removing the column would
  drop existing content) and wrote `—` in the Croatian cell of the two new
  rows. Proposed: drop the Croatian column in a maintainer PR.
- Glossary rows are placed between "Product" (catalog-service) and "SKU"; the
  table as a whole is not in alphabetical order, so this is the closest place.
- `productSearch` as a code name comes from the prototype
  (`src/lib/productSearch.ts`); once the code uses it, it can't change.
- Localization: new user-facing text (placeholder, count, no-match message,
  cap notice) has no mechanism in web or mobile; the coder will hit the
  common constitution's rule. This needs the project constitution to settle,
  as onboarding already flagged.

## What I couldn't do

- Couldn't list files with `git ls-files` (refused); used `git show HEAD:<dir>`
  instead.
- Did not read `research.md`, `build.md`, `research-questions.md` or the whole
  `prototype.patch` (page and test parts); the note, plan, tests, review, fit and
  matcher code covered every statement placed.
