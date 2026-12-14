# reviewer-correctness — WI-0001 (RUN-20261214T160713Z-reviewer-correctness)

## Asked
Review `feature/WI-0001-catalog-service-lists-products-in-one-st` against
`release-0.1.0` (origin/release-0.1.0 = 4c4319e) for FR-0004.AC-5 (server
part), as the only reviewer (D-212), including the access / data exposure /
data loss / irreversible-effects checks.

## Did
- `git diff origin/release-0.1.0 HEAD -- src`; read the plan, FR-0004
  (AC-5 and its context, DEC-0020), `CatalogService.java`,
  `ProductRepository.java`, both test files.
- `git diff ab3a0f2 HEAD -- src/test`: empty, so the tests in the first
  commit (ab3a0f2) are unchanged by the implementation commit (aa77602).
- I did not run the build or the tests (my allowed commands don't include
  `./mvnw`).

## Findings
None.

- **Criterion (server part).** `CatalogService.java:42` now sorts by
  `Sort.by("name").and(Sort.by("id"))`. The JPQL in
  `ProductRepository.search` has no `order by`, so the `Pageable` sort is the
  only order; `id` is the unique PK, so the order is total and each product
  sits on exactly one page for a stable dataset — what DEC-0020 asks of
  catalog-service. The "product inserted mid-load" case of AC-5 is covered by
  WI-0002's de-duplication, as the plan and FR-0004 say.
- **Description.** `ProductController.java:38` description matches the plan
  word for word; no path, parameter, schema or status change.
- **Tests.** `CatalogServiceSearchOrderTest` pins the sort and page/size and
  fails on the old `Sort.by("name")`. `productsWithTheSameNameAreEachOnOnePage`
  follows the plan's example rows (Zz, 4× same name, Aa; pageSize 2; ids each
  once, names ascending, tied ids ascending); the loop terminates at the first
  empty page. Its `q` "WI-0001" matches only these names (SKUs `WI1-…` don't
  contain it).
- **Plan.** Exactly the four planned files plus the plan; no migration,
  dependency or other contract change.

## Only-reviewer checks
- **Access:** `GET /api/products` is unchanged in access; the product has no
  login, permissions or companies (project constitution §4, plan's Access
  table). ok.
- **Data exposure:** no secrets, no logging, no raw SQL added. ok.
- **Data loss:** read-only change, no migration. ok.
- **Irreversible effects:** none. ok.

## Checklist
No checklist items were listed in the task.

## Decisions
None needed.

## Couldn't do
Did not run the tests or `-Popenapi` export (commands not allowed in this run).
