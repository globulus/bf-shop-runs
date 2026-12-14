# RUN-20261214T202024Z-reviewer-correctness — WI-0002 review

## Asked

Review WI-0002 (search the web shop's product list as you type) for
correctness: the diff of `feature/WI-0002-search-the-web-shop-s-product-list-as-yo`
against `release-0.1.0` (`origin/release-0.1.0`, 38105a3; no local branch of that
name exists), the plan `specs/WI-0002/plan.md`, and FR-0004.AC-1 … AC-7.

## Did

- Read the diff (`git diff origin/release-0.1.0...HEAD`) and every touched
  file in full: `src/lib/productSearch.ts`, `src/lib/loadCatalog.ts`,
  `src/pages/ProductListPage.tsx`, `src/index.css`, `src/test/api-mock.ts`,
  and the three test files.
- Read FR-0004 and the plan; checked the commit order (`git show --stat` of
  a5d770e, b907a15, 313d2b4, 132266d).
- Checked the API contract for `page` (0-based), `pageSize`, `activeOnly`
  (default `true`) in `openapi/catalog.json:118-144`.
- Searched the callers of the changed test helpers (`sampleProducts` is still
  used by `OrderFormPage.test.tsx`, which only gains `description`).
- I ran no tests: the commands this run allows don't include `npm`.

## Criteria

- **AC-1**: the catalog loads once on mount (`ProductListPage.tsx:45-63`); the
  list is `searchIndex(index, query)` filtered by category on every change
  (`:72`); submit only prevents the default and blurs (`:82-85`); Escape
  empties the field (`:87-89`); blank text keeps every product
  (`productSearch.ts:91`). Tests: `ProductListPage.test.tsx:129-191, 228-240,
  420-435`.
- **AC-2**: four texts, every word must match (`productSearch.ts:89-111`);
  `activeOnly` left at its default (`loadCatalog.ts:22`). All nine rows of the
  first table as `it.each` (`productSearch.test.ts:185-197`); request asserted
  without `activeOnly` (`ProductListPage.test.tsx:85-92`).
- **AC-3**: case, accent and `đ` folding (`productSearch.ts:17-23`), literal
  `includes`. Every row of the second table (`productSearch.test.ts:208-222`).
- **AC-4**: tiers and worst-then-sum-then-name ordering
  (`productSearch.ts:31-40, 109`). Third table row by row
  (`productSearch.test.ts:241-252`); multi-word ranking (`:134-147`).
- **AC-5**: page 0, then pages 1..n−1 in parallel, n capped at 10; first copy
  of each id kept; `total` from page 0 (`loadCatalog.ts:20-46`). The 437,
  boundary, insertion and 2,500 cases are tested (`loadCatalog.test.ts:35-118`);
  the cap notice and `2,000 products` on the page (`ProductListPage.test.tsx:335-343`).
  Traced the insertion case: page 1 repeats product 200, which is dropped; the
  437th product is still on page 2, so nothing goes missing or comes twice.
- **AC-6**: description span only when present (`ProductListPage.tsx:169`),
  muted, smaller, block (`index.css`); `role="status" aria-live="polite"`
  (`:142`); texts and `en-IE` separators (`:95-104, 187-193`); the count follows
  `settledQuery`, set 500 ms after the last change (`:65-68`), while the rows
  follow `query`. Tests at `ProductListPage.test.tsx:106-113, 195-216, 366-417, 437-445`.
- **AC-7**: field enabled while loading; server message or "Could not load
  products." (`:47-59`); categories failure on an error answer or a rejection
  sets the notice (`:23-43`), which stays while searching. Tests at
  `ProductListPage.test.tsx:94-103, 242-317`.

## Reach

No login or permissions (project constitution §4). The customer (`web-customer`)
reaches `/products` from the existing navigation; the page calls only
`GET /api/products` and `GET /api/categories`, both open. Nothing refuses them.

## Tests and history

The failing tests are in b907a15 (before both feature commits). No test file
changed after it (`git show --stat` 313d2b4, 132266d: product files only). All
of the plan's test rows for unit tests are present. Leaving the E2E tests to
Feature QA is expected: the plan gives `e2e/` to Feature QA, so it is not a
finding.

## Plan

Every changed file is in the plan's Files table, apart from
`openapi/catalog.json` and `src/api/generated/catalog.ts`. The orchestrator
regenerated those two from WI-0001 (487791d), as the plan says. The spike's
phone CSS, `.toolbar-end`, `.search-field` and the table roles are left out
as planned. There is no contract, migration or dependency change.

## Findings

- F-01 (Low): with exactly one product loaded and a search active, the count
  reads "1 of 1 product", where AC-6 gives the form "N of M products".

## Decisions

- The diff base is `origin/release-0.1.0`, because no local `release-0.1.0`
  exists.
- I didn't raise the StrictMode double load as a finding. The `cancelled` flag
  ignores the first response, and it only happens in development builds, so
  the E2E test against the built bundle isn't affected.

## Not done

I didn't run the unit tests, lint or build: `npm` isn't among the allowed
commands.
