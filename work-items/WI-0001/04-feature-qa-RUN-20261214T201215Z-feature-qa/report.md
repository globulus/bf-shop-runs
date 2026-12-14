# Feature QA — WI-0001, pass 1 (RUN-20261214T201215Z-feature-qa, resuming RUN-20261214T160747Z-feature-qa)

## Asked

Check FR-0004.AC-5 (scope: part) against the running catalog-service on stack slot 1. The part is the server side WI-0001 builds: `GET /api/products` lists every product exactly once across pages, in the order `name` then `id`, so two products that share a name are never both on one page, never both missing, and never swapped between pages. The browser cases are WI-0002's.

## Done

- Started `postgres` and `catalog-service` of slot 1 (`docker compose -f stack-1/compose.yaml --project-directory stack-1 up -d --build --wait postgres catalog-service`). The image was built from this branch at aa77602. No `running.md` exists in the knowledge repo, so I followed dev-env's `README.md` and `compose.yaml`. I could not run `seed.sh` (not an allowed command), and the case needs its own data anyway.
- **Data made through the API** (`POST /api/products`): 437 active products, "QA Product 0001".."QA Product 0437". Positions #200 and #201 both have the name "QA Product 0200" (ids 1 and 2). They were created first, and id 1 was then updated by `PUT` so its Postgres row moves. The rest were created in descending name order, so the table order is not the name order.
- Paged through the whole catalog at pageSize 200, 1, 2 and 7, with every case recorded in `FR-0004.AC-5-api-paging.txt`.
- Searched `q=QA Product 0437` and `q=QA Product 0200`.
- Probed edge inputs and checked the published spec description (`FR-0004.AC-5-api-edges.txt`).
- Ran the project checks (`FR-0004.AC-5-tests.txt`) and read the new tests' assertions.

## Results

| Criterion | Case | Result | Evidence |
|---|---|---|---|
| FR-0004.AC-5 (part) | 437 products with a shared name at #200/#201: the 200-size pages list each product once, and none is missing | pass: 437 listed, 437 distinct; id 1 is #200 (last of page 0), id 2 is #201 (first of page 1) | `specs/WI-0001/qa/pass-1/FR-0004.AC-5-api-paging.txt` |
| | The order is name, then id, on every page size (200/1/2/7) | pass: the order equals (name asc, id asc) at every page size | same, and `FR-0004.AC-5-api-boundary-199-201.png` |
| | The 437th product is found by its name | pass: id 3, "QA Product 0437", total=1 | same |
| | The shared name finds both, each once | pass: ids 1 and 2, total=2 | same |
| | The published API description states the order | pass: "Sorted by name, then id. …" in `/v3/api-docs` | `FR-0004.AC-5-api-edges.txt` |
| | Browser: `/products` search, count 437, no product twice, the 2,000-of-2,500 notice | not-checked, covered_by WI-0002 | — |
| | A product added between page 1 and page 2 is not listed twice (the web drops duplicate ids, DEC-0020) | not-checked, covered_by WI-0002 | — |

**Tests read (D-763):**
- `CatalogServiceSearchOrderTest.searchSortsByNameThenId` asserts the sort is `name` then `id`.
- `CatalogServiceTest.productsWithTheSameNameAreEachOnOnePage` asserts each id appears once, with ids ascending among products of the same name, on 6 products at pageSize 2.

Neither test asserts the 437/#200/#201 shape, so I checked that shape on the stack. There are no E2E tests in this repo.

## Edge cases checked

All requests were against `/api/products`:

- **`pageSize`:** 0 and -5 are clamped to 1, and 500 is clamped to 200.
- **`page`:** -1 is clamped to 0. `page=abc` returns 400 with Spring's default error body. That code is unchanged on this branch, so it is not this item's.
- **Out of range:** a page past the end returns `items=[]` with total 437.
- **Text:** `q` of only spaces returns the whole list. `%` and `đ` were probed; their matching is FR-0004.AC-3 (web) and is not judged here.

No role, company, phone width or Croatian UI applies: the service has no screen and no login.

## Findings

**F-01 (Medium): `./mvnw -B verify` is red on this machine.**
- `ProductControllerTest` fails 4 of 4 with "Failed to load ApplicationContext".
- The cause is "Java 25 (69) is not supported by the current version of Byte Buddy", when Mockito mocks `CatalogService` via `@MockBean` on the host's JDK 25.0.4.1.
- With `-DargLine=-Dnet.bytebuddy.experimental=true`, all 4 pass.
- This branch changes neither that test nor `pom.xml`. I could not run the check on the base commit 4c4319e without checking its files out over the worktree, so this is reported, not marked as pre-existing.
- `-Popenapi test` passes.

## Decisions

- Built the criterion's own shape (437 products, shared name at #200/#201) rather than a smaller one, and forced the tie order: the shared pair was created first and one row was moved by an update.
- Left the browser and duplicate-dropping cases to WI-0002, which covers FR-0004.AC-5 too.

## Not done

- The slot-1 stack was down when this run resumed (curl exit 7). All stack evidence was taken before the stop, at 2026-12-14 ~16:09 UTC, and I did not restart the stack.
- No files were left outside `specs/WI-0001/qa/`. The evidence commit holds only that folder.
