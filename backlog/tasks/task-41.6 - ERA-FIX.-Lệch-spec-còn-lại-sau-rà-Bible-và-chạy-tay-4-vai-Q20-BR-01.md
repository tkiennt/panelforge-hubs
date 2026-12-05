---
id: TASK-41.6
title: ERA-FIX. Lệch spec còn lại sau rà Bible và chạy tay 4 vai (Q20, BR-01)
status: To Do
assignee: []
created_date: '2026-12-05T08:00:22Z'
updated_date: '2026-12-05T08:56:52Z'
labels:
  - bible
  - era
  - qa
dependencies: []
parent_task_id: TASK-41
priority: medium
type: bug
ordinal: 333000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Found on 2026-12-05 while auditing the Series Bible against the V2.6 spec and running TASK-41.5 AC #6 by hand on local (Dragonball, Ch2). Small bugs were fixed in the same session: the supersede message, Age/ArtistNotes in BibleEntryRevisionDto, and the readiness blockers in PreProductionTab. These items are left: some need a business decision, others are too large to fix as part of the audit.

1. [FE] Writer soft endorsement (Q20 step 2): BE has `POST .../revisions/{id}/endorse`, but the FE never calls `bibleService.endorseRevision`. Writer has no way to endorse a concept. Medium.
2. [BE] The Artist can change Name/Description when submitting a concept (SubmitBibleConcept → AddBibleEntryRevision with ArtistUserId). The spec says the Writer defines the entry and the Artist only draws. Decision needed: block it, or allow it and record it. Medium.
3. [BE] `DELETE /bible/.../revisions/{id}` allows the Producer, but the spec says the Producer is read-only on the Bible. Low.
4. [BE] SubmitConcept accepts a second submit while the revision is already ConceptSubmitted, which creates a new conceptEventId. Decision: allow it (replacing the image while it waits) or return 409. Low.
5. [FE] vi `production.json` contains English strings "+ Era" and "{count} era". Low.
6. [BE] The speaker "NARRATION" is auto-created as a Character stub, so it blocks Gate 1 until the Writer marks it crowd. It should be skipped like SFX/caption. Low.
7. [FE] In the Gate panel, the "Đổi bản" select shows "-- Chọn bản --" even when the chapter is inheriting a locked revision. Also, the old "Mặc định v1 Draft" still shows under a locked v2. Low.
8. [Data] DetailsJson of YAMCHA (Dragonball) was already corrupted by the old Age/ArtistNotes DTO bug: the notes contain nested "artistNotes: - artistNotes: ...". It needs cleaning on dev/test, and the deploy DB should be checked.
9. [Docs] CODEBASE_MAP lists `roles/editor/views/BibleReviewView.tsx`, which does not exist. The Editor locks Canon in `shared/features/series-bible/SeriesBibleView.tsx`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writer can endorse a concept from the FE (Q20) and the endorsement shows to the Editor
- [ ] #2 Kiên has decided items 2 and 4; BE follows the decision and has a narrow test
- [ ] #3 Producer gets 403 on DELETE revision
- [ ] #4 NARRATION/caption speakers do not create Character stubs that block Gate 1
- [ ] #5 vi production.json has no English strings for era; the Gate select shows the inherited revision correctly
- [ ] #6 YAMCHA's DetailsJson is cleaned on dev, and the deploy DB has been checked
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 artist desk Ch2 (InProduction): the per-panel model sheet is correct (GOKU — Thiếu niên QA v1, age 15). Two more issues: (a) the left-rail "Hồ sơ" lookup panel still shows GOKU "Mặc định (v2)" for frame 1 and does not follow the chapter's bound era (FE, low); (b) KRILLIN's notes are also corrupted (the notes contain the whole snapshot "- Id: ... - Name: KRILLIN - Description ..."), on top of YAMCHA. Item 8 covers both entries.

2026-12-05 items 5 and 9 fixed. #9: hub df47247 docs(notes): fix bible paths in codebase map and index - drop the missing BibleReviewView from CODEBASE_MAP (Editor locks Canon in SeriesBibleView) and replace the stale /api/bible/* endpoints in CODEBASE_INDEX.json with real BibleController routes (codex checked the paths but its sandbox cannot write .agents/, so Claude applied it). #5: FE f376d1cb fix(bible): translate era labels to vietnamese in production locale (codex) - every English 'era' value in vi production.json now says 'thời kỳ', keys unchanged; JSON parse + typecheck OK. AC #5 stays open: its second half (Gate select showing the inherited revision, item 7) is not done.
<!-- SECTION:NOTES:END -->
