# RUN-20261214T202024Z-reviewer-risk — WI-0002 risk review

## Asked

Review WI-0002 (`feature/WI-0002-search-the-web-shop-s-product-list-as-yo`
against `release-0.1.0`) for security, performance, reliability and
conformance with the constitutions. Criteria FR-0004.AC-1..AC-7.

## Did

- `git diff origin/release-0.1.0...HEAD --stat`: 11 files. The local
  `release-0.1.0` ref did not exist, so I used `origin/release-0.1.0`.
- Read in full: `src/lib/loadCatalog.ts`, `src/lib/productSearch.ts`,
  `src/pages/ProductListPage.tsx`. Read the diffs of
  `src/pages/ProductListPage.test.tsx`, `src/test/api-mock.ts`,
  `src/index.css`, `openapi/catalog.json`, `src/api/generated/catalog.ts`.
- Read the plan `specs/WI-0002/plan.md`.
- I ran no build, lint or tests, because my allowed commands do not include
  them.

## Found

No findings.

- **Security**: there is no login or permission, as the project
  constitution §4 says, and the plan's Access table matches it. Descriptions
  and the search text are rendered as React text nodes. There is no
  `dangerouslySetInnerHTML` and no new storage. Requests go through
  `catalogApi` with fixed paths, so no URL comes from input. There are no
  new cross-origin loads, so the CSP is not affected. No secrets and no
  personal data were added.
- **Performance**: the loader is bounded at 10 requests of 200 products
  (`loadCatalog.ts:7,28`). Pages after page 0 load in parallel. Products
  are normalized once per catalog or category change (`useMemo`,
  `ProductListPage.tsx:71`). A keystroke runs at most two linear searches
  over at most 2,000 products (`ProductListPage.tsx:72-78`), which is fine
  in the browser. There is no list virtualization, but the repo has no grid
  component, and 2,000 rows is the plan's accepted cap. Load time is left
  to NFR-0001, as the plan's Risks section says.
- **Reliability**: both fetch effects have a `cancelled` guard and a
  `.catch`, so a rejection is never left unhandled (`ProductListPage.tsx:23-63`).
  The settle timer is cleared on every change and on unmount
  (`ProductListPage.tsx:65-68`). Products are de-duplicated by id before
  they become React keys (`loadCatalog.ts:38-46`), so no React key warning
  is logged. The test pins this with a `console.error` spy.
- **Constitutions**: every changed file is in the plan's Files table or is
  the contract copy and generated file the orchestrator regenerated. The
  placeholder change is a planned stop-and-ask item. Text is hard-coded
  English, as §4 requires. No test assertion was weakened: the old
  "searches by `q`" request assertion became an in-browser filtering
  assertion, which follows the planned change of behavior. Nothing in the
  code, comments or test data tries to instruct an agent.

## Decisions

- A product without an `id` passes de-duplication (`loadCatalog.ts:41`).
  The generated type marks `id` optional, but catalog-service always sends
  it, so I raised no finding.

## Not done

- I did not run the build, lint or unit tests, because the run's allowed
  commands don't include them.
