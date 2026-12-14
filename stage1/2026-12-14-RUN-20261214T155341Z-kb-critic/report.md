# kb-critic re-check — Stage 1 PR #10 (SPK-0004 product search)

Run: RUN-20261214T155341Z-kb-critic · iteration 2 · mode recheck · questions: decide

## Asked

Re-check the five findings of RUN-20261214T154818Z-kb-critic against the
synthesizer's fix commit `5849f13`. Check only the changed text for new
problems.

## Did

Read `git show 5849f13` (decisions.md DEC-0016 amended, DEC-0018..DEC-0021
added; FR-0004, FR-0005, FR-0006, prd/modules/web.md, prd/modules/mobile.md
changed). Re-read the note `inputs/NOTE-20261214-spk-0004-find-a-product.md`
lines 85-169, `questions/Q-0004.md` and `repos/mobile/modules.md` to verify the
new text's claims.

## Earlier findings

| Finding | Response | Why |
|---|---|---|
| F-01 categories request failure | fixed | DEC-0018 decides it; FR-0004.AC-7 and FR-0006.AC-5 gain an observable And (HTTP 500 on `GET /api/categories`, `burr` still found by description, message shown, `brewing` finds nothing). FR-0006 names `CategoriesClient.list`, which `repos/mobile/modules.md:58-59,65-67` confirms is generated and unused. |
| F-02 live region on every keystroke | fixed | DEC-0019 (500 ms pause, role `status`); FR-0004.AC-6 and FR-0006.AC-4 gain an And with typing at 50 ms intervals and one change of the region's text. |
| F-03 exactly-once promise | fixed | DEC-0020 amends DEC-0016 to what the design gives: `name, id` sort plus dedupe by id, never listed twice, and states that an add/deactivation during the load may leave a product missing until reload. Matches note lines 93-94 and 138-140. New And in FR-0004.AC-5 / FR-0006.AC-3 covers the add-during-load case (see new F-01 on its setup). |
| F-04 FR-0006 `should` | fixed | Priority `must` in FR-0006 and prd/modules/mobile.md; the order is kept by `depends_on` and the narrative explains it. |
| F-05 "can be read" | fixed | FR-0005.AC-1 now names the checks (full text, scrollWidth/scrollHeight vs client size, no ellipsis, inside 0..innerWidth, font ≥ 12 px, price no taller than 1.5 line heights), backed by DEC-0021. |

## New findings in the changed text

### F-01 (Medium) — The add-during-load And can't be set up on a build that requests all pages at once

FR-0004.AC-5 (new And) and FR-0006.AC-3 (new And): "a product whose name
sorts before every other is added to catalog-service after the first page
(200 products) is answered and before the second is requested".
The note, line 88-89: "The page asks for pages 1..n all at once, as offset
pages". In the prototype the plan takes over, the second page is requested
together with the first, so the Given's moment never exists: Feature QA can't
make the state, and the And either passes vacuously or ends up marked not
checked. The case the decision is about (the page-2 answer reflecting a
catalog changed after page 1 was read) is still testable, e.g. by a fetch
override / mock that answers page 1 from the catalog before the add and page 2
from the catalog after it. Suggested fix: phrase the Given by the answers, not
the requests ("page 1 is answered from the catalog before the add, page 2 from
the catalog after it"), and name that the stub or fetch override makes it.

### F-02 (Low) — Debounce And has no upper bound

FR-0004.AC-6 / FR-0006.AC-4: the region changes "no sooner than 500 ms after
the last letter". DEC-0019 means at about 500 ms; a build announcing after
several seconds still passes. Suggest "between 500 ms and 1 s after".

### Not findings

- DEC-0021 cites Q-0004 as its source; Q-0004 asks web vs app, not
  readability. Loose citation only; the note's "has to work on a phone"
  supports the decision.
- web.md and the FR-0004 narrative quote the note's cosmetic points
  verbatim (note lines 113-114): checked, faithful.

## Decisions judged

DEC-0018, DEC-0019, DEC-0020, DEC-0021: recorded, sensible, contradict no
note. DEC-0016 is marked amended by DEC-0020 rather than rewritten.

## Questions filed

None. No commits made.

## Glossary languages

Project language is English only; no glossary change in this commit.
