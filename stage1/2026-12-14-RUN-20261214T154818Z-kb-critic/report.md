# kb-critic report — RUN-20261214T154818Z-kb-critic

## What I was asked to do

Critique Stage 1 PR #10 on branch `spike/SPK-0004`, question mode `decide`:
the new note `inputs/NOTE-20261214-spk-0004-find-a-product.md` (commit
54d8b15) and the synthesizer's changes (commit a0eaa74): FR-0004, FR-0005,
FR-0006, NFR-0001, DEC-0010 to DEC-0017, Q-0003 to Q-0006, glossary, roles,
`prd/modules/web.md` and `prd/modules/mobile.md`.

## What I did

- Read the note line by line, along with the spike files it rests on: `notes/note-1.md`,
  `questions.md`, `review.md` and the seed mirror in `prototype.patch`
  (`src/lib/productSearch.test.ts`). Traced each item of the note to where
  the PR carries it on (D-371).
- Checked every Example table of FR-0004 against DEC-0013/DEC-0014 by hand
  (all three tables add up, including the ranking order and the `pour glass`
  / `%` / `_` rows). I also checked FR-0004.AC-6 against the seed: none of the
  seed's "Coffee" products has `hand` in its name, SKU, category or description, so
  the "no product in Coffee matches hand" case holds.
- Checked the Definition of Ready for the four `ready` requirements
  (observable Thens, tables, roles), and whether the decisions are sensible
  and agree with the note.
- Checked `repos/web/modules.md` and `repos/mobile/modules.md`. FR-0004 and
  FR-0006 extend the existing Products page and Products tab, and say so.
- The project's checklists folder has only a README, so there were no
  project checklists to apply.

## Note reading

- The note is in English, and the client's words are quoted verbatim in
  FR-0004, FR-0005, FR-0006 and NFR-0001. No translation was needed.
- The note's "Assumed" items are suggestions taken by our own person, not by the
  client (`spikes/SPK-0004-find-a-product/questions.md:11,21,31,41`). The
  synthesizer treated them correctly as gaps: decided by DEC-0010 to DEC-0013,
  and asked of the client in Q-0003 to Q-0006 with `blocks: []`. The spike
  report quoted in the note calls them "the client's" answers (note lines
  56-58, 105, 175). The PR doesn't repeat that framing.
- Coverage of the note's items is complete, apart from F-01 and F-02. C-1 to C-8 →
  FR-0004.AC-1..7 and FR-0005; mobile app → FR-0006; load cost → NFR-0001;
  review F-01 → FR-0004.AC-5 / FR-0006.AC-3 / DEC-0016; real phone →
  FR-0005.AC-3/AC-4; real descriptions → Q-0006; thousands separator and
  category in the no-match text → FR-0004.AC-6; clear button → FR-0004.AC-1;
  order form, URL, highlighting, suggestions, option A → Out of scope /
  DEC-0011 / DEC-0012; dev-env nightly → FR-0004 Context; What to decide
  1-4 → FR-0006, FR-0004, DEC-0011, DEC-0010.

## Findings

| ID | Sev | Where | What |
|---|---|---|---|
| F-01 | High | FR-0004 (AC-7) | The note's defect "If the categories request fails, category words silently find nothing" (note line 113, listed as left to do at line 142) changes no criterion or decision. |
| F-02 | High | FR-0004.AC-6 / DEC-0015 | The note's point "The live region speaks on every keystroke" (note line 114, left to do at line 142) changes no criterion. DEC-0015 and AC-6 keep the prototype's behaviour. |
| F-03 | Medium | DEC-0016, FR-0004.AC-5, FR-0006.AC-3 | DEC-0016 promises that every product that stays active is listed exactly once, even while products are added during the load. The note's suggested fix (sort by `name, id`) doesn't give that with parallel offset pages, and no criterion checks it. |
| F-04 | Medium | FR-0006 frontmatter | `priority: should`, although the client said "It has to work on a phone too" and DEC-0011 reads "phone" as including the app. The spike's suggestion is about order, which `depends_on` already expresses. NFR-0001 (`must`) sets bars for the app. |
| F-05 | Medium | FR-0005.AC-1 | "every product's name, description, SKU, category and price can be read" can't be checked as written. |
| F-06 | Low | Q-0006 | It says DEC-0013 decided that descriptions are filled in, in mixed Croatian and English. DEC-0013 records only the matching rules. |
| F-07 | Low | NFR-0001.AC-2 | "for each of `g`, `gr`, `gri`, `brew` and a Backspace that brings back the whole list" doesn't say which text the Backspace starts from. |
| F-08 | Low | Q-0005 (Croatian) | "pretražuje prvih 2.000 i to napiše" reads as a literal translation. "…i o tome prikaže obavijest" would read naturally. |

### F-01 — categories request failure ends in nothing (D-371)

- Note, line 113: "If the categories request fails, category words silently find nothing."
  Line 142: "The cosmetic wording points above" are left to do.
- PRD: FR-0004.AC-7 covers only the *products* request (HTTP 500, network
  failure). DEC-0016 says "when the list can't be loaded, the error is shown".
  No criterion or decision says what happens when `GET /api/categories`
  fails.
- Failure scenario: `GET /api/categories` returns 500 while products load. A
  customer types `brewing`. The page says no product matches, with no
  error, and every AC passes. The planner plans only changed criteria, so
  this defect is never fixed.
- Fix: a decision and a Then. For example, show a message that category
  names can't be searched and keep searching the other three texts, or retry.
  Alternatively, state in the synthesizer's report why it was left out.
- I can't see the synthesizer's report. If it explains why this was left
  out, the finding falls away. Confidence: medium.

### F-02 — live region on every keystroke (D-371)

- Note, line 114: "The live region speaks on every keystroke." `review.md:51-54`
  suggests that "a real build might debounce the status text". Line 142 lists it as left to do.
- PRD: DEC-0015 says the count line "is announced politely to screen
  readers". FR-0004.AC-6 asks for a `status` polite live region that "says how
  many products are shown". Neither says anything about how often it is announced.
- Failure scenario: a screen-reader user types `grinder` quickly. Seven
  announcements are queued and read one after another. The prototype as it is
  passes every AC.
- Fix: decide whether the count is announced only once typing pauses
  (for example after a set delay) and add that to AC-6 and FR-0006.AC-4. Alternatively,
  state why it is left as is. Confidence: medium. The same caveat as F-01
  applies.

### F-03 — DEC-0016's exactly-once promise

- Note, lines 93-94: "A product added or deactivated during the load can do
  the same" (skip or repeat). Line 138-140: sorting by `name, id` "fixes
  skipping as well".
- DEC-0016: "Every product that stays active through the load is listed exactly
  once … a product added or deactivated during the load may be missing but is
  never listed twice."
- Failure scenario: the page loads 437 products as pages 0-2 of 200, with
  catalog-service sorting by `name, id`. A product whose name sorts first is added
  after page 0 arrives and before page 1 is asked for. Page 1 then starts
  one product earlier, and the 200th product (which stays active) is listed twice.
  That breaks DEC-0016, and React warns about a duplicate key. AC-5 tests only
  ties in names, so a build with the note's fix alone passes AC-5 and still
  breaks the decision.
- Fix: make the decision match a design that can be built, such as de-duplicating by `id`
  on the client plus a stable server sort, or keyset paging. Add a
  criterion for the add-during-load case, or loosen the promise.
  Confidence: medium.

### F-04 — FR-0006 priority

- Note line 26: "It has to work on a phone too." DEC-0011 reads this as both the web shop and the app.
  Note line 166-167 (spike suggestion): "plan it as a separate requirement and
  work item … after the web part". That is about order, not importance.
- FR-0006: `priority: should`, with the Context line "The note's suggestion is to build this
  after the web part; hence `should`". It also has `depends_on: [FR-0004]`.
- Failure scenario: a release planned by priority leaves out FR-0006 as a
  `should`, so under DEC-0011 the client's "has to" isn't met. Meanwhile
  NFR-0001 (`must`, AC-3/AC-4 for the app) depends on it.
- Fix: `must`, with the order kept in `depends_on`. Alternatively, a decision that
  says why the app part is a `should`.

### F-05 — FR-0005.AC-1 "can be read"

- "Can be read" names no check that Feature QA can make in device mode.
- Failure scenario: a 58-character SKU is clipped with `text-overflow:
  ellipsis`, or the price is wrapped one letter per line. `scrollWidth` still
  equals `innerWidth`, and whether the text "can be read" is a matter of opinion.
- Fix: name the check. For example, each of the five values is shown in full
  (not truncated, `scrollWidth` of each cell no larger than its `clientWidth`),
  inside the viewport, at a font size of at least N px.

### F-06, F-07, F-08

Low; see the table.

## Decisions (decide mode)

- DEC-0010 to DEC-0015 and DEC-0017 are recorded, sensible, and contradict
  no note. DEC-0010 adds SKU, which keeps today's "Name or SKU" search
  (`repos/web/modules.md:16-18`). DEC-0014 matches the prototype's ranking
  (`review.md:75-77`). DEC-0016: see F-03.

## Other observations (no finding)

- The glossary's header still has a Croatian column (`glossary.md:6`), and
  the module term tables have "Naziv (HR)", although the project's only
  language is English (`en`). This comes from the template and predates the PR. The new rows put `—`
  there, which is right.
- The note says the new text is hard-coded English because neither client
  has a localization mechanism (`repos/web/constitution.md:107-110`). That is
  a matter for the project constitution and the planner, not the PRD.
- `stakeholders.md` lists no one, and the note names no client person
  (`client_people: []`). The note comes from a spike that Globuli promoted
  (D-1000), so I didn't treat it as resting on someone without authority.
- FR-0005's Out of scope says the criteria are checked in a desktop browser's
  device mode "by the checks each names". That names evidence and tells
  nobody to mark a case not checked, so D-761 is satisfied.

## Questions filed

None. In decide mode the gaps above are for the synthesizer to decide, and
Q-0003 to Q-0006 already cover what only the client can answer.

## What I couldn't do

- I couldn't see the synthesizer's report, so F-01 and F-02 may already be
  explained there.
- I couldn't read the dev-env seed or catalog-service. I checked the seed
  through its mirror in the prototype's `productSearch.test.ts`.

## Commits

None. No questions, links or status changes were needed.
