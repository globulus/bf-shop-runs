# RUN-20261214T155131Z-kb-synthesizer — fix run, Stage 1 PR #10

## What I was asked to do

Address the five findings of RUN-20261214T154818Z-kb-critic on the product
search requirements drawn from NOTE-20261214-spk-0004-find-a-product.
Question mode: `decide`.

## What I did

Commit `5849f13` on `spike/SPK-0004`:

| Finding | Response | Change |
|---|---|---|
| F-01 categories request fails | fixed | DEC-0018. An `And` in FR-0004.AC-7 and FR-0006.AC-5: when `/api/categories` gives HTTP 500, products still load and are searched by name, SKU and description, a message says category names can't be searched, and `brewing` finds nothing while that message is shown. Note line 113. |
| F-02 live region speaks on every keystroke | fixed | DEC-0019: the `status` region's text changes only after a 500 ms pause in typing. An `And` in FR-0004.AC-6 and FR-0006.AC-4: typing `grinder` with 50 ms between letters gives one change, to the final count, at least 500 ms after the last letter. Note line 114; review.md:51-54. |
| F-03 DEC-0016 promised exactly-once | fixed | DEC-0020 amends DEC-0016, which only gets `*Amended by DEC-0020.*` added at its end. It takes both fixes the note names (lines 138-140): catalog-service sorts by `name, id`, and clients drop duplicates by `id`. It loosens the promise: never twice; exactly once when nothing changes during the load; a concurrent add or deactivation may leave a product out until the list reloads. An `And` for an add during the load is in FR-0004.AC-5 and FR-0006.AC-3. |
| F-04 FR-0006 `should` | fixed | Priority `must`, because note line 26 says "It has to work on a phone too" and DEC-0011 reads that as including the app. The build order stays in `depends_on: [FR-0004]`. Context and the mobile module table are updated. |
| F-05 "can be read" | fixed | DEC-0021. FR-0005.AC-1 now names the checks: the full value is in the element's text; `scrollWidth ≤ clientWidth` and `scrollHeight ≤ clientHeight`; no `text-overflow: ellipsis`; the bounding box is inside `innerWidth`; the font is at least 12 px; the price element is no taller than 1.5 × its line height; the SKU may wrap. |

I also updated the narrative in `prd/modules/web.md` to name DEC-0018, DEC-0019 and DEC-0020.

## Decisions recorded (decide mode)

- DEC-0018: what happens when the categories request fails.
- DEC-0019: the count is announced after a 500 ms pause in typing.
- DEC-0020: `name, id` server sort plus dropping duplicates by id. Amends DEC-0016.
- DEC-0021: what readable on a phone means: the full value is shown, text is at least 12 px, the field is at least 16 px, and the price stays on one line.

All four are defaults the client may still change. I filed no new questions:
none of these points needs the client before a criterion can be written, and
Q-0004 already covers the phone question.

## Priorities

FR-0006 goes from `should` to `must` (see F-04). The others are unchanged.

## Change proposals

None. FR-0004, FR-0005 and FR-0006 are first written in this PR, so they are
not yet ready on `main`.

## Proposed overview changes

None.

## Notes for the planner

- DEC-0020 needs catalog-service to sort by `name, id`. That is a change in another repo, and the plan should name it.
- DEC-0018 needs the app to start calling `CategoriesClient.list`.

## Not done

Nothing left open. I ran no repo checks beyond `git`.
