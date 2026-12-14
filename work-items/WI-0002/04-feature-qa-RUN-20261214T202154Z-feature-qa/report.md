# Feature QA pass 1: WI-0002 (FR-0004.AC-1 … AC-7)

Run RUN-20261214T202154Z-feature-qa, branch
`feature/WI-0002-search-the-web-shop-s-product-list-as-yo`, stack slot 1
(http://localhost:7080).

## What I was asked to do

Check FR-0004.AC-1 to AC-7 against the running feature (AC-5 is a `part`:
the web's loading, de-duplication and cap). Also check two AC-5 cases
WI-0001 left to this item. Write the E2E tests the plan gives to Feature QA:
`e2e/products.spec.ts`, `e2e/product-search-catalogs.spec.ts` and
`e2e/support/catalog-route.ts`.

## What the stack looked like, and what I did about it

1. **The catalog was not the seed.** Slot 1's database held 437 active
   products named "QA Product 0001"–"0437", left by an earlier run. The
   seed's ids 1–12 had been renamed into them, and ids 1 and 2 share the
   name "QA Product 0200".
2. **The catalog-service image was stale.** It was built 8 hours before the
   run (`docker compose images`). Its own OpenAPI says "Sorted by name.",
   while the checkout says "Sorted by name, then id"
   (`CatalogService.java:42`). Because of that it returned id 2 at both
   place 200 and place 201, and never returned id 1.
   - On that data the page showed "436 products". It dropped the repeated
     id 2, as it should. "QA Product 0200" found one product.
   - That case is WI-0001's server sort missing from the image, not this
     branch. Evidence: `FR-0004.AC-5-stack-catalog-service.txt` and
     `FR-0004.AC-5-stale-catalog-service-shared-name.png`. I asked the
     maintainer about it (non-blocking).
3. **I put the seed back through catalog-service's API**, as D-769 says
   (no SQL):
   - `PUT /api/products/{id}`: ids 1–12 back to the seed's name,
     description, category and active flag; ids 13–437 set inactive.
   - PUT cannot change SKUs, so ids 1–12 keep "QA1-…" SKUs. No seed case
     searches by SKU; SKU matching was checked on served catalogs.
   - Result: 11 active products with the seed's prices.
   - Later runs on slot 1 will find this data. The 437 rows still exist,
     inactive.
4. **AC-2 to AC-5 were checked on made-up catalogs** of the Examples'
   shape. In the browser they were served by a `fetch` override in an init
   script; in E2E by `page.route`. Both sort by name then id and page with
   a total, as catalog-service with WI-0001 does.

## Results

| Criterion | Scope | Result | Evidence (specs/WI-0002/qa/pass-1/) |
|---|---|---|---|
| FR-0004.AC-1 | whole | pass | FR-0004.AC-1-typed-gri.png, FR-0004.AC-1-category-and-text.png, browser-checks.txt |
| FR-0004.AC-2 | whole | pass | FR-0004.AC-2-grinder-no-inactive.png, FR-0004.AC-2-brewing-category-only.png, browser-checks.txt |
| FR-0004.AC-3 | whole | pass | FR-0004.AC-3-duvec-uppercase.png, FR-0004.AC-3-percent-literal.png, browser-checks.txt |
| FR-0004.AC-4 | whole | pass | FR-0004.AC-4-tea-order.png, browser-checks.txt |
| FR-0004.AC-5 | part | pass | FR-0004.AC-5-437-shared-name.png, FR-0004.AC-5-2500-cap-notice.png, FR-0004.AC-5-insertion-no-duplicate.png, FR-0004.AC-5-stack-catalog-service.txt |
| FR-0004.AC-6 | whole | pass | FR-0004.AC-6-whole-list-descriptions.png, -brewing-count.png, -no-match-xyz.png, -coffee-hand.png, browser-checks.txt |
| FR-0004.AC-7 | whole | pass | FR-0004.AC-7-typed-while-loading.png, -burr-on-arrival.png, -http-500.png, -network-failure.png, -categories-500-burr.png, -categories-500-brewing.png |

Values seen are listed per case in `browser-checks.txt`. In short:

- **AC-1:**
  - `g` showed 10 rows; `gr` and `gri` showed Electric grinder and Hand
    grinder.
  - No products request went out while typing, on Enter or on Search.
  - Escape, an emptied field and `   ` each showed all 11.
  - Grinders + `hand` showed Hand grinder only.
- **AC-2:** every row of the first table showed exactly its "Shown" list, in
  order. The inactive product never showed.
- **AC-3:** every row of the second table matched.
- **AC-4:** `tea` listed the seven products in the "Position" order. The
  two-word ranking (worst word, then sum) was checked in E2E.
- **AC-5:**
  - 437 products: the 437th was found; the shared name found both, each
    once; with the text cleared, "437 products".
  - 2,500 products: "2,000 products" and "Only the first 2,000 of 2,500
    products are searched."
  - Insertion after page 0: 438 items served, 437 listed, none twice.
- **AC-6:**
  - Descriptions sit under the names, at 13.6px against 16px, in grey
    (107,107,107). Tamper 58mm has no description line.
  - The counts read "11 products", "3 of 11 products",
    `No product matches “xyz”.` and `No product in “Coffee” matches “hand”.`
  - "1,250 products" shows with a thousands separator (E2E).
  - Typing `grinder` changed the status once, to "2 of 11 products", 501 ms
    after the last letter. The rows narrowed after every letter.
- **AC-7:**
  - Typing `burr` while loading (on a held request and on Slow 3G) gave
    the two grinders on arrival.
  - HTTP 500 showed "Database unavailable"; a network failure showed
    "Could not load products."; the field stayed both times.
  - With categories failing (500): all 11 rows, the notice, `burr` found
    both grinders, `brewing` found none, and the notice stayed.
  - No console error in any of them.

The cases WI-0001 left to this item:

- "Browser /products: 437th and shared name found, count says 437, no
  product twice; 2,500 products show the 2,000-of-2,500 notice": pass, on
  /products in the browser against served catalogs. On slot 1's stale
  catalog-service the shared name broke because the server did; see above.
- "Product sorting first added between page 1 and page 2: no product listed
  twice (web drops duplicate ids)": pass.

## Edge cases checked

- Empty and spaces-only text; no-match text; `%` and `_`.
- Croatian letters (č, ć, đ, š), accented input, upper case.
- Search and Enter; Escape.
- Category combined with text; a category with no match.
- HTTP 500 and network failure on products; 500 on categories.
- Slow network (held request, Slow 3G).
- Console errors: none, only a Chrome "issue" that form fields lack id or
  name.
- Thousands separators; the 2,000 cap; duplicate ids at a page boundary.

Not probed: a phone-width screen, which is FR-0005 and out of this plan's
scope. Roles and other companies' data don't apply: the product has no
login.

## Tests written

- `e2e/support/catalog-route.ts`: `serveCatalog()`.
- `e2e/products.spec.ts`, against the seed:
  - the placeholder is updated in "search narrows the list";
  - AC-1: 3 tests;
  - AC-6: 2 tests, including a MutationObserver timing check;
  - AC-7: 4 tests, with no console errors and no page errors in each.
- `e2e/product-search-catalogs.spec.ts`:
  - AC-2: 1 test; AC-3: 4 tests; AC-4: 2 tests;
  - AC-5: 3 tests; AC-6: 1,250 products.
- `@smoke` is on the main flow of AC-1, AC-2, AC-5, AC-6 and AC-7.

Runs (`e2e-runs.txt`):

- `npm run e2e -- --repeat-each=3 --retries=0 e2e/products.spec.ts e2e/product-search-catalogs.spec.ts`:
  66 passed. The project defines one Playwright project, chromium.
- `npm run e2e -- --retries=0`, the whole suite once: 24 passed.
- `npx tsc -p tsconfig.node.json --noEmit` and `npx eslint e2e`: clean.
  The project has no unused-code check.

Searches for E2E files the change reaches:

- `rg "Name or SKU|/api/products|product-row|toHaveValue|toHaveText" e2e`:
  only the plan's files and `orders.spec.ts`, which passed in the full run.

The products.spec seed tests assume the seed's 11 active products, as the
plan's test plan says.

Commits:

- 8a932d7 `test(e2e): cover FR-0004.AC-1 to AC-7 for WI-0002`
- 20930e3 `test(qa): add Feature QA pass 1 evidence for WI-0002`

## Decisions

- **No evidence helper.** The project has none (no `e2e/support/evidence.ts`),
  and the plan doesn't list one. So the tests take no screenshots; I took
  them by hand in Chrome DevTools into the evidence folder.
- **AC-5 is passed on served catalogs.** Its part here is the web's loading,
  de-duplication and cap. The stale catalog-service image is an environment
  problem outside this branch, so it is a maintainer question, not a finding.
- **The failures in AC-7 tests come from a `fetch` override.** The plan's
  Risks settle this: Chrome logs its own console error for a real failed
  request.

## What I couldn't do

- The real catalog-service on slot 1 lacks WI-0001's sort, so I couldn't see
  AC-5's shared name against the server itself. A rebuilt image would show
  it.
- I made no throwaway files.
