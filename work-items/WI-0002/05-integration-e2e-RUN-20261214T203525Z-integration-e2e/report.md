# RUN-20261214T203525Z-integration-e2e — WI-0002 gate

## What I was asked
Run the pre-merge gate (mode `gate`, D-261) for WI-0002 on
`feature/WI-0002-search-the-web-shop-s-product-list-as-yo` (release-0.1.0 merged in).
The task listed: type check, lint, unit tests and integration tests;
the E2E specs tagged `@FR-0004`; the changed specs (`e2e/product-search-catalogs.spec.ts`,
`e2e/products.spec.ts`); the smoke suite; the build last. If a test kept failing,
I was to compare it on the release head.

## What I did, in order
| Step | Command | Result |
|---|---|---|
| Type check | `npx tsc -b` | pass (no output) |
| Lint | `npm run lint` | pass (no output) |
| Unit | `npm test -- --reporter=default --reporter=json --outputFile=<out>/test-results/unit.json` | 7 files, 107 passed, 0 failed → `unit.json` |
| Integration | — | web has none (no integration script or suite in `package.json`) |
| Stack | `docker compose --project-directory <stack-1> -f <stack-1>/compose.yaml down -v`, then `up -d --build --wait` | `shopfront-slot1`: fresh volume, migrations from scratch, all 4 containers healthy |
| Seed | the steps of `seed.sh`, one by one (my shell refuses `./seed.sh`): `docker compose … exec -T postgres psql … -U catalog -d catalog < seed/catalog.sql`, then the 6 seed orders POSTed to `orders-service:8080/api/v1/orders` by `wget` in the web container | catalog loaded (sequences at 4/12/12); orders 1–6 placed (3 each for `demo-customer` and `web-customer`) |
| E2E part 1 | `npx playwright test --grep "@FR-0004\b" --reporter=list,json,<keep>` | 20 passed, 0 failed → `e2e-1.json` |
| E2E part 2 | `npx playwright test e2e/product-search-catalogs.spec.ts e2e/products.spec.ts --reporter=…` | 22 passed, 0 failed → `e2e-2.json` |
| E2E part 3 (smoke) | `npx playwright test --grep "@smoke" --reporter=…` | 5 passed, 0 failed → `e2e-3.json` |
| Stack down | `docker compose … down -v` | removed |
| Build (last) | `npm run build` | pass (`tsc -b && vite build`, built in 458 ms) |

Playwright defines one project only (`chromium`), so "every project" means that one project.
The build ran after every E2E test. The only earlier build was the web image's own build
inside Docker during `up`, which serves its own copy of `dist`, not the worktree's.

## What I found
None: nothing failed, so nothing needed a re-run or a release-head comparison.
The release-head workspace was not used and no release-head stack was started.
`git status --porcelain` was empty after the run, so no test wrote under `specs/`.

## Decisions
- The knowledge repo has no `running.md` files at the paths the task gave
  (`knowledge-main/repos/*/running.md` do not exist). I used dev-env's `README.md`,
  `compose.yaml` and `seed.sh` instead.
- I seeded through `docker compose exec` rather than `./seed.sh`, because my shell refuses
  `./seed.sh`. The steps match `seed.sh` exactly.
- "Smoke suite" = tests tagged `@smoke`. Today all 5 of them are FR-0004 tests;
  `e2e/orders.spec.ts` has no `@smoke` test.

## What I couldn't do
Nothing left undone.
