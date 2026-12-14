# WI-0001 — coder report (RUN-20261214T160338Z-coder, first run)

## Asked

Implement WI-0001 per `specs/WI-0001/plan.md`: `GET /api/products` sorts by
`name`, then `id` (FR-0004.AC-5, server part), and the operation's OpenAPI
description says so. Tests first.

## Done

1. `ab3a0f2` `test(catalog): add failing tests for WI-0001`
   - `CatalogServiceTest.productsWithTheSameNameAreEachOnOnePage` (integration, H2):
     creates `Zz WI-0001`, four `Same name WI-0001`, then `Aa WI-0001`; pages
     through `search(null, "WI-0001", true, page, 2)` until an empty page;
     asserts every created id exactly once, names ascending, and the
     same-named ids ascending.
   - `CatalogServiceSearchOrderTest.searchSortsByNameThenId` (plain Mockito):
     captures the `Pageable` passed to `ProductRepository.search` and asserts
     its sort equals `Sort.by("name").and(Sort.by("id"))` (and page 0, size 20).
   - Both failed on the unchanged code for the right reason: the unit test saw
     sort `name: ASC` only; the integration test actually reproduced the
     defect on H2 (one same-named product listed twice, another missing),
     so it is not a test that passes by luck as the plan's Risks feared.
2. `aa77602` `feat(catalog): sort product search by name, then id`
   - `CatalogService.search`: `Sort.by("name")` → `Sort.by("name").and(Sort.by("id"))`.
   - `ProductController.search` `@Operation` description:
     "Sorted by name, then id. Only active products unless activeOnly=false."

Files changed are exactly the plan's four Files rows; nothing outside it.

## Criterion → tests

| Criterion | Tests |
|---|---|
| FR-0004.AC-5 (server part) | `CatalogServiceTest#productsWithTheSameNameAreEachOnOnePage`, `CatalogServiceSearchOrderTest#searchSortsByNameThenId` |
| FR-0004.AC-5 (whole, browser) | WI-0002's Feature QA (per plan) |

## Checks run

- No lint/format tool exists in this repo (repo constitution).
- `./mvnw -B test -Dtest=CatalogServiceTest,CatalogServiceSearchOrderTest` before
  the change: 2 failures, both the new tests, as intended.
- Tests of the changed folders (`service/**`, `web/**`) after the change:
  - Plain `./mvnw -B test "-Dtest=com/shopfront/catalog/service/**,com/shopfront/catalog/web/**"`:
    service tests and `CategoryApiTest` passed; all 4 tests of the existing
    `ProductControllerTest` errored while loading the context, because Mockito
    could not mock the class `CatalogService` for `@MockBean`: the local JVM is
    Java 25 and the project's Byte Buddy 1.15.11 supports up to Java 24. This
    is the local machine's JDK, not the change (CI and the Dockerfile use
    Java 17; the change touches neither that test nor mocking).
  - Same command with `-DargLine=-Dnet.bytebuddy.experimental=true` (a
    command-line flag only, no repo change): all 15 tests in the 4 classes
    passed (exit 0).
- `./mvnw -B -Popenapi test` (with the same flag): passed;
  `target/openapi/catalog.json` holds the new description
  "Sorted by name, then id. Only active products unless activeOnly=false."
- Compile of main and test sources is part of the above (no build errors).
- Not run: the whole suite / `./mvnw -B verify` — the task (D-385) limits me
  to the changed folders; the only other test class outside them is
  `model/PriceTest` and the openapi-tagged export test (which I ran).

## Tests reached outside my folders

Searched `rg "Sort.by|Sorted by name" src` and reviewed existing
order-asserting tests (`containsExactly`): `searchFiltersByCategoryAndText`
uses distinct names, so its order is unchanged, and it passed. No response
shape, type or format changed; no global test hook touched.

## Decisions

- Used `Sort.by("name").and(Sort.by("id"))` as the plan's first form, so the
  unit test compares to the same expression.
- Test SKUs `WI1-*` deliberately don't contain `WI-0001`, so the text filter
  matches by name only and the created set is exact.

## Not done / notes

- The local JDK (Java 25) breaks Mockito class mocking for the existing
  `ProductControllerTest` without `-Dnet.bytebuddy.experimental=true`. Not a
  code issue and out of this item's scope; flagged here for whoever runs the
  release check on this machine.
- Knowledge-repo docs that say "sorted by name" (`repos/catalog-service/modules.md:20`,
  `constitution.md:121`) are the maintainer's to update, per the plan.
