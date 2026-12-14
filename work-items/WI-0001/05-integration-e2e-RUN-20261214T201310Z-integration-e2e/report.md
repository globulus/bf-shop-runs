# RUN-20261214T201310Z-integration-e2e — gate, WI-0001

## Asked

Pre-merge gate (mode `gate`) for WI-0001 (`FR-0004.AC-5`, server part) on
`feature/WI-0001-catalog-service-lists-products-in-one-st` with
`release-0.1.0` merged in. The task: run the build, type check, lint, unit and
integration tests, plus the smoke suite, once each. Triage every failure,
including a comparison against the release head.

## Environment

- Maven 3.10.0, **Java 25.0.4.1** (JetBrains JBR from Android Studio), per `mvn -v`.
  The project targets Java 17 and Spring Boot 3.4.13.
- catalog-service's tests boot on H2 and need no database (`README.md:10`).
  The repo has no E2E tests. So I started no Docker stack in slot 1, and there
  was nothing to take down before or after the release-head run.
- Lint: the repo has none. Type check: `javac` runs as part of `test` and `package`.
- I ran Maven as `mvn`, as the task asks, and `./mvnw` only for the release-head run.

## What ran

| # | Command | Result | Kept |
|---|---|---|---|
| 1 | `mvn -B test` (unit and integration tests, smoke suite) | 17 tests: 13 passed, 4 errors (all `ProductControllerTest`) | `maven-1/` |
| 2 | `mvn -B -q test -Dtest=ProductControllerTest` (the one re-run) | 4 tests: 4 errors, same cause | `maven-2/` |
| 3 | `./mvnw -B -q -f …/WI-0001-release-head/pom.xml test -Dtest=ProductControllerTest` (release head) | 4 errors, same cause | not kept (other head) |
| 4 | `mvn -B -q -Popenapi test -Dtest=OpenApiSpecExportTest` (CI's spec export step) | 1 passed. `target/openapi/catalog.json` has "Sorted by name, then id. Only active products unless activeOnly=false." | `maven-3/` |
| 5 | `mvn -B -q -DskipTests package` (build, run last) | success | — |

All of WI-0001's own tests passed in run 1:
- `CatalogServiceSearchOrderTest` (1/1)
- `CatalogServiceTest` (8/8, including `productsWithTheSameNameAreEachOnOnePage`)

`CategoryApiTest` (2/2) and `PriceTest` (2/2) also passed.

## Failures

### F-01 — `ProductControllerTest` can't load its context on Java 25 (pre-existing)

All 4 tests error:
- `getReturnsProductWithCurrentPrice`
- `unknownProductIs404WithErrorBody`
- `searchPassesFiltersThrough`
- `createRejectsLowercaseCurrency`

The error:

```
org.mockito.exceptions.base.MockitoException:
Mockito cannot mock this class: class com.shopfront.catalog.service.CatalogService.
...
Underlying exception : org.mockito.exceptions.base.MockitoException: Could not modify all classes [class java.lang.Object, class com.shopfront.catalog.service.CatalogService]
Caused by: java.lang.IllegalArgumentException: Java 25 (69) is not supported by the current version of Byte Buddy which officially supports Java 24 (68) - update Byte Buddy or set net.bytebuddy.experimental as a VM property
	at org.springframework.boot.test.mock.mockito.MockDefinition.createMock(MockDefinition.java:161)
```

- **Cause:** `@MockBean CatalogService` (`ProductControllerTest.java:33`) needs
  Mockito's inline mock maker to redefine a concrete class. The Byte Buddy
  that Spring Boot 3.4.13 manages can't handle Java 25 class files. The
  JVM on this host is Java 25. `CatalogServiceSearchOrderTest` also uses
  Mockito but passes.
- **Classification:** pre-existing. It failed the same way on the re-run
  (run 2) and on the release head without WI-0001 (run 3). WI-0001 doesn't
  touch this test, the controller's mocking, or any dependency.
- **Likely fix:** an environment/toolchain fix, outside WI-0001. Either run
  the tests on JDK 17 or 21 (the project targets 17), or raise Byte Buddy /
  set `-Dnet.bytebuddy.experimental=true`. The second option is a
  build-config change that needs a plan.
- **Severity:** High. The gate can't verify the product controller's 4 tests
  on this host.

## Decisions

- No Docker stack was started, because this repo's tests run on H2 and it has
  no E2E tests.
- I added the OpenAPI export test (CI's second step). WI-0001 changes the
  `@Operation` description, and plain `test` skips that test.

## Not done

Nothing left out. I didn't change or commit anything (`git status` is clean).
