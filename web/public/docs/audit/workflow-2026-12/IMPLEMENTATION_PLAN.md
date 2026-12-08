# Implementation Plan — Workflow Alignment (December 2026)

> This plan comes from the audit (see `WORKFLOW_GAP_MATRIX.md`). It does not cover existing backlog tasks: TASK-10.x (translation) already holds the TRN work. Link each task here to the matching backlog entry before coding, and do not create duplicate tasks.
>
> Phases are ordered by real dependencies, not by number alone. Security comes first. Phase 5 (quota) depends on Phase 0.3, and Phase 6 (handover) depends on the BC-10 decision.
>
> Each task is marked **[M]** (mandatory for the target workflow) or **[O]** (optional / polish).
>
> BE paths are relative to `PanelForge_FA26SE251/`. FE paths are relative to `panelforge-fe/src/`.

## Dependency overview

```mermaid
flowchart LR
    P0["Phase 0 Security"] --> P1["Phase 1 Pre-production"]
    P0 --> P5["Phase 5 Provider & quota"]
    P0 --> P6["Phase 6 Handover & publish"]
    P1 --> P2["Phase 2 Artwork integrity"]
    P2 --> P3["Phase 3 Revisions & original lettering"]
    P3 --> P4["Phase 4 Editions & translation"]
    P4 --> P6
    P5 --> P4
    P6 --> P7["Phase 7 Reader & mobile"]
    P4 --> P8["Phase 8 UI consolidation"]
    P6 --> P8
    P8 --> P9["Phase 9 QA & docs"]
    BC["Business confirmations BC-01..12"] -.-> P3
    BC -.-> P4
    BC -.-> P6
```

---

## Phase 0 — Security & authorization (P0)

### IMP-0.1 [M] Make series role gates exact
- **Priority:** P0
- **Objective:** Endpoints that list specific roles accept only those roles. The Owner/Producer superuser applies only where Producer is listed.
- **Reason:** `HasSeriesRoleAsync` returns true for Owner/Producer regardless of the roles listed (`src/PanelForge.Infrastructure/Services/WorkspaceAuthorizationService.cs:185-186`). As a result, the Producer can lock canon (`ConfirmBibleEntryRevisionCommand.cs`), author the Bible and submit concepts (ROLE-01, BIB-02/03).
- **Files:** `WorkspaceAuthorizationService.cs`, `RequireWorkspaceRoleAttribute.cs:198-207`, and these Bible handlers: `ConfirmBibleEntryRevisionCommand.cs`, `CreateBibleEntryCommand.cs`, `AddBibleEntryRevisionCommand.cs`, `SetBibleEntryCrowdCommand.cs`, `SubmitBibleConceptCommand.cs`.
- **BE:**
  - Owner/Producer passes only when `allowedRoles` contains Producer.
  - Add role re-checks in the handlers listed above (defence in depth).
  - Decide ROLE-04: should an Owner who also holds a series role (for example Writer) resolve to that series role?
- **FE:** None. Optionally hide the actions.
- **DB:** None.
- **Depends on:** none.
- **Risks:** Producers lose shortcuts they relied on. Audit every `[RequireWorkspaceRole(...)]` attribute that omits Producer, and add Producer explicitly where it is intended.
- **Acceptance criteria:**
  - A Producer calling `/revisions/{id}/confirm` gets 403.
  - A Producer calling the Writer-only create/variant endpoints gets 403.
  - The Producer still passes every endpoint that lists Producer.
- **Tests:** API filter tests that run the real filter and the real service (not attribute reflection) for each Bible endpoint (SEC-01). Update `BibleControllerPermissionTests`.

### IMP-0.2 [M] Validate `ChapterId` on supersede
- **Priority:** P0
- **Reason:** A cross-series binding write is possible (`AddBibleEntryRevisionCommand.cs:365-378`, `BibleController.cs:396`).
- **BE:** Require that the chapter belongs to `SeriesId` and is not Frozen. Otherwise return 404 or 409.
- **FE / DB:** None.
- **Depends on:** none.
- **Risk:** Low.
- **Acceptance criteria:** A supersede that passes another series' `chapterId` returns 404 and creates no binding.
- **Tests:** Unit test in `Application/Bible` (SEC-02).

### IMP-0.3 [M] Lock down machine translation
- **Priority:** P0
- **Reason:** `POST api/translations/translate` is protected only by `[Authorize]`. Readers can call it, and calls are not rate limited or audited (`TranslationsController.cs:11,28`).
- **BE:**
  - Move the endpoint under `api/chapters/{chapterId}/editions/{lang}/pages/{pageId}/translate` (or similar).
  - Require the caller to be the page translator (`EditionWorkGuard.ForWriteAsync`).
  - Add a rate-limit policy.
  - Write an audit entry for each call.
  - Keep the old route returning 410 for one release.
- **FE:** `services/translation.service.ts:35-49` calls the new route with chapter, page and language.
- **DB:** None until Phase 5.
- **Depends on:** none.
- **Risk:** The FE desk must pass context with each call.
- **Acceptance criteria:**
  - A Reader or non-translator gets 403.
  - The assigned Letterer gets 200.
- **Tests:** Update `TranslationsControllerTests` (SEC-03).

### IMP-0.4 [M] Scope Publisher actions
- **Priority:** P1
- **Reason:** Any system Publisher can price or publish any studio's edition (`ChaptersController.cs:537-553`, `PublisherMonetizationController.cs:46-54`, `RequireWorkspaceRoleAttribute.cs:177-188`). Any Publisher can also `PUT chapters/{id}` (`ChaptersController.cs:204`).
- **BE:** Check the Publisher grant on the owning Studio for handover, send-back, monetization and publish. The grant covers all Series in that Studio.
- **FE:** None.
- **DB:** None. The existing `SeriesMember` link is used (ASSUMED sufficient; confirm with BC-11).
- **Depends on:** BC-11.
- **Acceptance criteria:** A Publisher without the owning Studio's grant gets 403, and a Studio Publisher can act on any of its Series without a separate Series grant.
- **Tests:** SEC-04.

### IMP-0.5 [M] Remove the cross-tenant stage fallback in artwork upload
- **Priority:** P1
- **Reason:** `UploadArtworkCommand.cs:102-108` falls back to a pipeline stage from any series.
- **BE:** Return 409 "series has no pipeline" instead.
- **Acceptance criteria:** No `AssetReference` is ever created with a stage from another series.
- **Tests:** SEC-05.

---

## Phase 1 — Pre-production correctness

### IMP-1.1 [M] Tighten the Gate 1 Era resolution
- **Priority:** P1
- **Reason:** A superseded-but-locked revision passes, and a null binding falls back to a locked revision from any Era (`ChapterCastGate.cs:168-177,213`).
- **BE:**
  - Block when the bound revision has been superseded by a newer *locked* revision and `ChosenByWriter` is false. Show an actionable reason such as "update to v{n}".
  - The null-binding fallback uses only the default variant.
  - Keep crowd exemptions as they are.
- **Depends on:** BC-05 (text categories).
- **Risks:** Chapters that start today could become blocked. Ship together with a clear reason code.
- **Acceptance criteria:** See PP-06 and PP-07 in `TEST_COVERAGE_MATRIX.md`.
- **Tests:** Extend `ChapterCastGateTests`.

### IMP-1.2 [O] Text categories require a lock?
- **Priority:** P2
- **Depends on:** BC-05.
- **Action:** Only if the business requires it, extend the lock requirement in `ChapterCastGate.cs:213-233`.

### IMP-1.3 [M] Make `ExpectedSubmittedVersionId` mandatory
- **Priority:** P2
- **Reason:** A null value silently skips the check against a stale view (`StartChapterProductionCommand.cs:86-101`).
- **BE:** Return 400 when it is missing (FE already sends it, ASSUMED). Remove the legacy test, or change it to assert 400.
- **FE:** Check `StartProductionModal`.
- **Tests:** PP-08.

### IMP-1.4 [O] Remove stale "Refreeze" texts
- **Priority:** P3
- **Files:** `StartChapterProductionCommand.cs:82`, `ScriptStatus.cs:6`.

### IMP-1.5 [M] Crowd rules
- **Priority:** P2
- **Depends on:** BC-06.
- **BE:** Align the `SetBibleEntryCrowdCommand` attribute with its summary: decide which roles may set Crowd and whether a category guard applies.
- **FE:** A Producer readiness panel that lists the crowd-exempt entities, not only a count (`BibleSummaryCard.tsx:52,133`).
- **Tests:** PP-04.

---

## Phase 2 — Artwork & data integrity

### IMP-2.1 [M] Settle the Editor gates
- **Priority:** P1
- **Depends on:** BC-02.
- **Background:** Today Producers may approve Pencil and Letter cells (`TaskGridController.cs:94,101,108`), and the Letter page gate (`TaskGridRules.cs:53-67`) works as an extra Editor gate.
- **Recommended option:**
  - Keep Editor and Producer approval for Pencil and Original pages, subject to BR-06. Producer retains final acceptance.
  - Review Original artwork and Letter in one action labelled “Duyệt trang”.
- **Tests:** Update AR-03 and RV-08 to reflect the retained Producer permission and the single page review.

### IMP-2.2 [M] Unique whole-page artwork versions
- **Priority:** P1
- **DB:** Add a migration so the index uses `AreNullsDistinct(false)` (PostgreSQL 15+ `NULLS NOT DISTINCT`), or add a partial unique index where `panel_id IS NULL` (`AssetConfigurations.cs:52-53`). Run a data check for duplicates first.
- **BE:** Map a 23505 violation to 409 in `UploadArtworkCommand`.
- **Tests:** AR-07.

### IMP-2.3 [M] Concurrency on chapter and edition transitions
- **Priority:** P1
- **BE:**
  - `ApproveChapterCommand` implements `ITransactionalCommand` and calls `LockChapterAsync` (`ApproveChapterCommand.cs:17`).
  - `Chapter.Approve` bumps `VersionVector`.
  - Grid handlers re-read the chapter status after taking the lock.
  - `ChapterSnapshotBuilder` must not swallow exceptions (`:65-72,98-101`).
- **DB:** Add an xmin concurrency token to `ChapterEdition` (`ChapterEditionConfiguration.cs:97-101`).
- **Tests:** HP-07, RV-09.

### IMP-2.4 [O] Retire V2 Assignment, StageProgress and FSM
- **Priority:** P2
- **Reason:** Two state machines coexist (`TaskGridController.cs:35`).
- **Depends on:** Migration of all chapters to the grid (`MigrateAssignmentsToGridCommand`).
- **Risk:** Large. Plan it as its own epic.

---

## Phase 3 — Revisions & original lettering

### IMP-3.1 [M] Fix the failing test
- **Priority:** P2
- **Test:** `TaskGridHandlerTests.ApproveMany_ApprovesAll_GroupsApprovedNotification` (`:370`).
- **Action:** Find out whether the grouped `"Color (2 ô)"` notification is a regression or an outdated expectation.

### IMP-3.2 [M] Approved-original edit policy
- **Priority:** P1
- **Depends on:** BC-03.
- **Problem:**
  - A Producer can edit lettering on a Letter-approved page with no invalidation (`WorkScopeGuard.cs:38-39`, `ElementsController.cs:87-88`).
  - A Letterer is blocked outright (`WorkScopeGuard.cs:87-93`).
- **Option A (mirror translations):**
  - Allow the Letterer's edit, then `Reopen` the Letter cell and notify the Producer and Editor.
  - A Producer edit also reopens the cell.
- **Option B:** Block Producer edits too.
- **Tests:** LT-06, LT-07.

### IMP-3.3 [O] Revision targets
- **Priority:** P2
- **BE:** Add `ElementId` (bubble) and an optional `EditionPageId` to `ChangeRequest`. That lets edition rework produce a ChangeRequest even when the assignee has no Assignment (`ReviewEditionCommand.cs:98-117`).
- **DB:** Two nullable columns.
- **Tests:** RV-03, RV-04.

---

## Phase 4 — Editions & translation

### IMP-4.1 [M] Source version reference
- **Priority:** P2
- **Reason:** The edition keeps only a `SourceText` snapshot (`ElementState.cs:42-44`), with no version.
- **BE:** Store the source element's stream version (or a text hash) when branching or translating. Expose `sourceVersion` and `currentSourceVersion`.
- **Page readiness (TASK-16.8.1):** Producer may open and assign the edition upfront. Unlock a page for its assigned Letterer when the Editor has approved its Pencil and the Original Letterer has submitted it. Apply the same condition to the read and write paths. A localized bubble may be derived from Original or created independently.
- **DB:** None (Marten event payload). The change must be compatible with the existing event schema.
- **Depends on:** BC-01.
- **Tests:** TR-05.

### IMP-4.2 [M] Tie page approval to content
- **Priority:** P1
- **BE:**
  - Store the translation-layer stream version, plus the source hash, on `PageTranslationReview` at submit and at approve.
  - `ApproveEdition` checks that the current version equals the approved one.
  - Ordinary Original edits are warning-only. An explicit review requirement from reopening the chapter blocks handover until resolved.
- **DB:** Add a column to `page_translation_reviews`.
- **Tests:** TR-06, TR-07, HP-03.

### IMP-4.3 [O] Retire the legacy whole-edition submit and review
- **Priority:** P2
- **Reason:** `SubmitEditionTranslationCommand.cs:43-46` requires the chapter to be ChapterApproved, which contradicts rolling translation. Page-level submit and review supersede it.
- **FE:** Remove the dead Artist-desk caller (IMP-8.6).

### IMP-4.4 [O] No row creation on GET
- **Priority:** P2
- **BE:** `GetChapterEditionsQuery.cs:25-51` returns virtual Draft entries instead of saving rows.
- **Tests:** TR-02.

---

## Phase 5 — Translation provider & quota (aligns with backlog TASK-10.2..10.5, 10.10, 10.13)

### IMP-5.1 [M] Provider abstraction and admin configuration
- **Priority:** P1
- **BE:**
  - Target Azure, Gemini and ChatGPT/OpenAI (OpenAI model and metering to be confirmed). Remove LibreTranslate from the runtime and eligible fallback chain.
  - Add admin endpoints to enable or disable providers and to store keys encrypted, following the existing `AiProvider` key handling in `adminService`.
- **FE:** Add a translation section to `/admin` AI configuration.
- **Depends on:** IMP-0.3.

### IMP-5.2 [M] Meter and ledger
- **Priority:** P1
- **BE / DB:**
  - Add `QuotaResourceType.TranslationCharacters` and `TranslationTokens`. Do not change existing enum numbers (`QuotaResourceType.cs:3`).
  - Add a usage ledger keyed by workspace, provider and period, recording reservation then settlement.
  - Monthly reset in Asia/Ho_Chi_Minh, with timestamps stored in UTC.
  - Exhausted state (decisions 1-3, 8).
  - Lettering and existing translations are never touched by exhaustion.
- **Depends on:** IMP-5.1 and BC-07..09.
- **Tests:** TR-09..TR-12.

### IMP-5.3 [M] Machine translation as an AiSuggestion
- **Priority:** P1
- **BE:** Add `AiSuggestionKind.Translation`. Persist the provider output linked to the page, element and language. Add accept and reject endpoints; accept writes the text through `UpsertTranslationElement` (decision 16).
- **FE:** The desk shows suggestions with Accept and Reject.
- **Tests:** TR-08.

### IMP-5.4 [M] Error paths
- **Priority:** P2
- **BE:**
  - Return an explicit error when no provider produces a valid suggestion. Release the reservation instead of returning source text as a translation.
  - Add an idempotency key for retries.
  - Batch requests report partial results.
  - Manual translation is always available.
- **Tests:** TR-10, TR-11.

---

## Phase 6 — Handover & publish

### IMP-6.1 [M] Handover per edition
- **Priority:** P1
- **Depends on:** BC-10.
- **BE:**
  - Add `ReadyForHandover` and `HandedOver` to the edition model (STATE_MACHINE SM-1).
  - The Producer completeness check covers: Editor approval current, no stale pages (if BC-01 is blocking), pricing optional.
  - Handover is idempotent: a repeat call returns 200 with the same result.
  - The Original keeps the chapter's `IsHandedOff` as a derived value.
- **DB:** `handed_over_at` and `handed_over_by` on `chapter_editions`.
- **FE:** Per-edition handover in `PostProductionTab` and `LanguagesTab`.
- **Tests:** HP-01..HP-04.

### IMP-6.2 [M] Publisher send-back
- **Priority:** P2
- **BE:** A Publisher action returns an edition from HandedOver to Approved with a reason, and the Producer is notified.
- **FE:** A button in `PublisherChapterManageView`.
- **Tests:** HP-05.

### IMP-6.3 [M] Translated publish requires handover
- **Priority:** P0
- **BE:** `PublishEditionCommand.cs:37-40` requires the edition to be handed over (or `chapter.IsHandedOff` until IMP-6.1 lands).
- **Tests:** HP-06.

### IMP-6.4 [O] Schedule translated editions
- **Priority:** P3
- **Reason:** Scheduling is currently rejected (`PublishEditionByIdCommand.cs:51-56`).

### IMP-6.5 [O] Localized export
- **Priority:** P2
- **BE:** Add `ExportJob.Language` and pass it to `PageImageBuilder` (`ProcessNextExportJobCommand.cs:101`).

---

## Phase 7 — Reader & mobile

### IMP-7.1 [M] Visibility regression tests
- **Priority:** P2
- **Action:** Keep the backend filtering (`ChapterReadAccess.cs:67-96`) and add HP-08.

### IMP-7.2 [M] Mobile fallback language
- **Priority:** P2
- **MO:** `lib/screens/reader/comic_reader_page.dart:344-347` uses the series' original language (or the first published language) instead of `'vi'`.

---

## Phase 8 — UI consolidation (FE)

### IMP-8.1 [M] Guards
- **Priority:** P2
- **FE:**
  - Remove the `'PRODUCER'` default (`workspaceRoleGuard.ts:56`).
  - Stop trusting `localStorage` for admin (`routes.tsx:600-605`).
  - Guard the `W/overview` fallback.

### IMP-8.2 [M] One Producer chapter hub
- **Priority:** P2
- **FE:**
  - Merge `S/chapters` and `S/workspace` into `S/production`.
  - Delete the client readiness synthesizer (`ProducerChapterManagementView.tsx:239-407`).
  - Enable Start only when the server says `canStartProduction` (`PreProductionTab.tsx:211-212`).
  - Keep a single `StartProductionModal` entry.

### IMP-8.3 [M] Producer quota panel
- **Priority:** P2
- **Depends on:** IMP-5.2.

### IMP-8.4 [O] Relabel the script chip
- **Priority:** P3
- **Change:** "Editor đã duyệt" becomes "Đã nộp" / "Đã khoá" (`chapterProduction.ts:496-509`).

### IMP-8.5 [M] Send regions with edition change requests
- **Priority:** P2
- **Location:** `ReviewView.tsx:566-586`.
- **Depends on:** IMP-3.3.

### IMP-8.6 [M] Artist/Letterer separation
- **Priority:** P2
- **FE:**
  - Remove the edition-submit code and the dead `activeLang` path from `ArtistDeskView` (`:282,726-731,3202-3313,3710`).
  - Drop EDITOR from `artist/desk`, and ARTIST/EDITOR from `S/letterer`.
  - Under BR-31, send an Artist who holds a Letter cell to `letterer/desk`.

### IMP-8.7 [M] Pencil review kind
- **Priority:** P2
- **FE:** Add a `'Pencil'` queue kind, derived from the first gated art stage rather than a regex. Make it reachable for Editors.

### IMP-8.8 [M] Query keys
- **Priority:** P2
- **FE:**
  - One readiness key and one task-grid key family.
  - Edition mutations invalidate `['chapter-editions',id]` and `['letterer-edition-tasks']`.
  - `ExportView` stops duplicating approve and hand-off.

### IMP-8.9 [O] Remove mock and dead UI
- **Priority:** P3
- **Items:**
  - `routes.tsx:712,959-971`
  - `NewPageCardModal`
  - `ProducerReaderStatsView` lazy import
  - `chapterEditionService.publishEdition`
  - Duplicate `ReviewView` route
  - Duplicate bank settings route

---

## Phase 9 — QA & documentation

### IMP-9.1 [M] Fill the test gaps
- **Priority:** P1
- **Action:** Add the tests marked MISSING in `TEST_COVERAGE_MATRIX.md`, starting with the SEC and HP rows. Use the real filter and service for SEC.

### IMP-9.2 [M] Update the documentation
- **Priority:** P2
- **Action:**
  - Update `CODEBASE_MAP.md` (it still lists `ProjectDetailView`).
  - Update the spec's decision log (BR-34 changes from TASK-10.1).
  - Update the glossary mapping for the state names.

### IMP-9.3 [O] Postgres integration run
- **Priority:** P2
- **Action:** Run `Integration/BibleWorkflowPostgresIntegrationTests` once a database is available.

## Mandatory vs optional

| Mandatory [M] | Optional [O] |
|---|---|
| 0.1-0.5, 1.1, 1.3, 1.5, 2.1-2.3, 3.1, 3.2, 4.1, 4.2, 5.1-5.4, 6.1-6.3, 7.1, 7.2, 8.1-8.3, 8.5-8.8, 9.1, 9.2 | 1.2, 1.4, 2.4, 3.3, 4.3, 4.4, 6.4, 6.5, 8.4, 8.9, 9.3 |
