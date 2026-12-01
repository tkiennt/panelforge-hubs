# PanelForge Workflow Audit — December 2026

> **Kind:** read-only, evidence-based audit and plan. No production code, migration or dependency was changed.
> **Audit date:** 2026-12-01
> **Branches audited (working trees):**
> - BE `PanelForge_FA26SE251@trungkien` (HEAD `7cd14631`)
> - FE `panelforge-fe@trungkien` (HEAD `f9a0c6bc`)
> - Mobile `panelforge-mobile@trungkien` (HEAD `40ef456`)
>
> **Uncommitted changes noted but not touched:** `panelforge-fe/package.json`, plus several hub docs edits made by other sessions.
>
> **Companion files:**
> - [WORKFLOW_GAP_MATRIX.md](WORKFLOW_GAP_MATRIX.md)
> - [CURRENT_WORKFLOW.md](CURRENT_WORKFLOW.md)
> - [TARGET_WORKFLOW.md](TARGET_WORKFLOW.md)
> - [STATE_MACHINE_AUDIT.md](STATE_MACHINE_AUDIT.md)
> - [UI_ROUTE_AUDIT.md](UI_ROUTE_AUDIT.md)
> - [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md)
> - [TEST_COVERAGE_MATRIX.md](TEST_COVERAGE_MATRIX.md)

## 0. Method and conventions

- **Code is the evidence; docs are treated as possibly stale.** Each finding cites `path:line` plus a symbol.
- **Path prefixes:**
  - BE paths are relative to `PanelForge_FA26SE251/`.
  - FE paths are relative to `panelforge-fe/src/`.
  - Mobile paths are relative to `panelforge-mobile/`.
- **DB facts** come only from EF configurations and migrations. The local Postgres MCP failed to connect, so no live database was queried.
- **Branch state differs from the brief.** `trungkien-letterer-api` (BE) and `trungkien-editor-improve` (FE) are already merged into `trungkien`:
  - `git branch --no-merged trungkien` returns nothing in either repo.
  - The merges are BE `ec83df8c` and FE `2efb46f6`.
  - The newest work is the edition page assignment: BE `7cd14631` and FE `f9a0c6bc`.
- **Labels used throughout:**
  - **CONFIRMED** — read in code.
  - **ASSUMED** — inferred but not traced end to end.
  - **UNVERIFIED** — not checked.
- **Tests:** only targeted tests were executed (§6). The full suite and `i18n:check` were not run.

### Business decisions newer than the brief (from backlog `TASK-10.1`, notes dated 2026-12-01)

- **Edition opening.** The edition may open once **Pencil (the first Artist stage) is approved on every page**. This replaces the older "all art stages approved" rule (QĐ 14), and the code follows the new rule.
- **Translation independence.** A translation is independent of the source:
  - Stale source text **no longer blocks submit**.
  - Editing the Original does **not** invalidate translations (BE `8332557d`, FE `fd7eee02`).
  - This **conflicts with** both the target statement "stale translations must be resolved before approval/handover" and the older TASK-10.1 decision 6 ("IsStale blocks Submit and Approve"). See C-01.
- **Writer and dialogue.** After production starts, the Writer cannot edit dialogue.

## 1. Executive summary

### 1.1 What works (CONFIRMED)

- **Script has no approval gate.**
  - `ScriptStatus` is `Draft / InReview / Frozen` only (`src/PanelForge.Domain/Enums/ScriptStatus.cs:8-13`).
  - Producer and Editor comments are non-blocking: Gate 1 does not read them (`src/PanelForge.Application/Features/Assignments/Commands/StartChapterProduction/StartChapterProductionCommand.cs:103`) and readiness reports them as warnings only (`GetChapterReadinessQuery.cs:479-489`).
  - No script-approval UI exists in FE.
- **Gate 1 (Start Production) is enforced in the backend.**
  - The command runs in a transaction and takes a `FOR UPDATE` chapter lock (`StartChapterProductionCommand.cs:70-72`, `PanelForgeDbContext.cs:124-127`).
  - It re-checks the frozen hash, the Bible manifest and the cast gate (`ChapterCastGate.EvaluateStartAsync`, `src/PanelForge.Application/Features/Chapters/Services/ChapterCastGate.cs:86-272`).
  - Blockers are structured and actionable; Crowd entries are skipped (`:155`).
- **Canon review loop with lock protection.**
  - The loop runs `ConceptSubmitted → ReworkRequired → ConceptSubmitted → CanonLocked` (`BibleEntryRevision.cs:107-249`).
  - Locked revisions cannot be mutated and there is no unlock. Changes go through supersede (`BibleEntryRevision.cs:197,230,267,284`).
  - A stale concept is rejected (`ConfirmBibleEntryRevisionCommand.cs:86-96`).
  - Adding a new Era/variant does not touch locked ones.
- **Per-page artwork pipeline (V3 task grid).**
  - Pencil is gated per page.
  - Pencil approval unlocks Ink (track A) **and** Letter (track B) in parallel (`src/PanelForge.Domain/Entities/Workflow/StageDependencies.cs:9-36`).
  - Revisions are scoped to the page and its panels; there is no chapter-wide reset (`RequestStageTaskChangesCommand.cs:140-145,209-261`, `ReopenStageTaskCommand.cs:58-68`).
- **Mandatory revisions are separate from advisory comments.**
  - `ChangeRequest` blocks approval.
  - `PageComment` and `ScriptComment` are advisory, with an explicit convert-to-rework path (`src/PanelForge.Domain/Entities/Preview/PageComment.cs:6-28`).
- **Localized editions.**
  - Only the Producer can open an edition, enforced by both the route attribute and the handler (`ChapterEditionsController.cs:62-66`, `OpenEditionCommand.cs:37-38`).
  - The database enforces one edition per chapter + language: unique index `uq_chapter_edition` (`ChapterEditionConfiguration.cs:30-32`).
  - The translation layer is per language, and each language has its own geometry and style (`src/PanelForge.Domain/Entities/Content/Page.cs:34-39,335-380`).
  - The artwork is read-only from an edition.
  - Editing an approved translated page demotes it and notifies Producer and Editor (`UpsertTranslationElementCommand.cs:97-107`).
- **Final page composition.**
  - The final page is built **server-side and dynamically** with Skia: shared final artwork plus the edition's lettering, at the canvas version pinned in the snapshot (`PageImageBuilder.cs:48-192`, `SkiaPageLetteringCompositor.cs`).
  - Snapshots are append-only and enforced in `PanelForgeDbContext.cs:228-274`.
- **Publish is per edition.**
  - It requires the edition to be Producer-approved and its pricing configured (`PublishEditionCommand.cs:64-71`, `EditionMonetizationGate`).
  - The reader sees only published editions (`ChapterReadAccess.cs:67-96`).
  - Purchases are per (chapter, language).

### 1.2 What is partial

- **"Era" is not a first-class entity.**
  - An Era is the variant label `BibleEntryRevision.StageName` (`BibleEntryRevision.cs:23-24`).
  - Canon is locked per revision (version) inside an Era, not per Era.
- **The readiness rule is broader in one place and narrower in another.**
  - Broader: text-category entries need only a definition, not a lock (`ChapterCastGate.cs:213-233`).
  - Narrower: superseded-but-locked revisions pass, and a null binding falls back to a locked revision from any Era (`:168-177`).
- **Pipeline shape differs from the target.**
  - There is no explicit Final stage; the final artwork is the highest approved stage (`FinalArtwork.cs`).
  - Monochrome is a heuristic: the series format contains "MANGA" (`SeriesPipelineFactory.cs:68-73`).
  - Ink and Color auto-approve on submit (`StageTask.cs:131`).
- **Editor gates.** The code has more gates than the target's three:
  - Bible confirm.
  - Pencil.
  - **Letter (a composite page gate).**
  - An optional Review stage.
  - Edition page/edition review.
  - Producer can also approve Pencil and Letter cells (`TaskGridController.cs:94,101,108`).
- **Stale-source detection is text-only.**
  - It compares the current text with a `SourceText` snapshot (`EditionWorkGuard.cs:112-115`); there is no source version.
  - By decision it is informational only.
- **Edition review state.** It is tracked per page, but `PageTranslationReview` has no content hash or version, so approval is not tied to a revision.

### 1.3 What conflicts (needs business confirmation)

| ID | Conflict |
|---|---|
| C-01 | **Stale translations.** Target: they block approval and handover. Code and the latest decision: they never block (`EditionWorkGuard.cs:425`; tests `PageTranslationReviewTests.cs:208,433,458,482,680`). |
| C-02 | **Editor gates.** Target: exactly three. Code: Letter page is a fourth Editor gate (`TaskGridRules.AwaitingSiblingBranch` `TaskGridRules.cs:53-67`), and Producer can approve Pencil and Letter. |
| C-03 | **Edition open condition.** Target: "all art stages Editor-approved". Code and the latest decision: Pencil approved on all pages (`EditionWorkGuard.cs:234-238,282-302`). |
| C-04 | **Editing an approved Original page.** Target: Letterer may edit an approved page; it returns to review and notifies. Code: **only for translation layers**. Original pages are write-locked once approved (`WorkScopeGuard.cs:87-93`). |
| C-05 | **Demoted page state.** Target: awaiting review. Code: `InProgress`, and the page must be resubmitted (`PageTranslationReview.DemoteToInProgress` `:351-359`). |
| C-06 | **Who triggers machine translation.** Target: Letterer only (TASK-10.1 decision 4). Code: any authenticated user can call `POST api/translations/translate` (`TranslationsController.cs:11,28`). |

### 1.4 What is missing

- **Translation quota.** There is no quota unit, ledger, reservation, reset or exhaustion handling (`QuotaResourceType.cs:4-14` has only Storage, AiTokens, AiImages and AiRequests).
- **Translation providers and suggestions.**
  - There is no provider abstraction beyond self-hosted LibreTranslate (en/vi only, no key) (`LibreTranslateService.cs`, `src/PanelForge.Infrastructure/DependencyInjection.cs:207-213`).
  - There is no Admin provider config.
  - There is no `AiSuggestion` kind for translation, so machine-translation output is never persisted for a human to accept.
- **Per-edition handover.**
  - Handover is chapter-level only (`HandOffChapterCommand.cs:23-69`).
  - It has no completeness check, no Publisher send-back, and it is not idempotent (a repeat call returns 409).
- **Handover check before publishing a translated edition.** `PublishEditionCommand.cs:37-40` checks only `ChapterApproved`, not `IsHandedOff`.
- **Publisher scoping.** Any system Publisher can price and publish editions of any studio (`ChaptersController.cs:537-553`, `RequireWorkspaceRoleAttribute.cs:177-188`).
- **Localized exports.** Export renders only the original language (`ProcessNextExportJobCommand.cs:101`).
- **Crowd exemption management in the Producer UI.** It shows a count only (FE `roles/producer/components/chapter-overview/BibleSummaryCard.tsx:52,133`).

### 1.5 Security findings (CONFIRMED in code, P0)

- **SEC-A — Role-specific series gates are bypassed by Owner/Producer.**
  - `WorkspaceAuthorizationService.HasSeriesRoleAsync` returns `true` for Owner/Producer whatever `allowedRoles` holds (`src/PanelForge.Infrastructure/Services/WorkspaceAuthorizationService.cs:185-186`).
  - Handlers that do not re-check the role are therefore open to Producers. These include:
    - Canon lock: `ConfirmBibleEntryRevisionCommandHandler`, with no role check in `ConfirmBibleEntryRevisionCommand.cs`.
    - Bible create, variant, supersede and crowd (Writer-only on paper).
    - Concept submit (Artist-only on paper).
  - The existing test reflects over the attribute only and cannot catch this (`test/PanelForge.UnitTests/API/BibleControllerPermissionTests.cs:30-41`).
- **SEC-B — Cross-series write through `body.ChapterId` on supersede.**
  - `BibleController.cs:396` passes `body.ChapterId` to the handler.
  - The handler upserts a `ChapterBibleBinding` without checking that the chapter belongs to the series or is not Frozen (`AddBibleEntryRevisionCommand.cs:365-378`).
- **SEC-C — The machine-translation endpoint has only `[Authorize]`.** It has no role, rate limit, quota or audit, so readers can call it (`TranslationsController.cs:11,28`).
- **SEC-D — Publisher actions are not scoped.** Edition publish and monetization are open to any system Publisher.
- **SEC-E — Cross-tenant fallback in artwork upload (P1).** When a series has no pipeline, artwork upload picks the first `PipelineStage` of **any** series (`UploadArtworkCommand.cs:102-108`).
- **SEC-F — FE route guards are client-side and permissive (P2: UX only, BE re-checks).**
  - The resolved role defaults to `PRODUCER` (`app/workspaceRoleGuard.ts:56`).
  - The role is read from `localStorage` (`:23`).
  - Producer passes all guards (`:90`).
  - `AdminRoute` trusts `localStorage.userRole` (`app/routes.tsx:600-605`).

### 1.6 Integrity findings

| ID | Severity | Finding |
|---|---|---|
| INT-1 | P1 | `ApproveChapterCommand` is not transactional and takes no chapter lock (`ApproveChapterCommand.cs:17`). `Chapter.Approve` does not bump `VersionVector`, so two concurrent approvals collide on the unique snapshot number. The suspected result is a 500 (ASSUMED). |
| INT-2 | P1 | `AssetReference` uses a unique index with `AreNullsDistinct()` (`AssetConfigurations.cs:52-53`). For whole-page artwork (`PanelId` NULL), duplicate version numbers are not prevented, despite the handler comment at `UploadArtworkCommand.cs:163-167`. |
| INT-3 | P1 | `ChapterEdition` has no concurrency token (`ChapterEditionConfiguration.cs:97-101`), so concurrent approve, publish or reopen is last-writer-wins. |
| INT-4 | P2 | `GET` editions persists rows (`GetChapterEditionsQuery.cs:25-51`). |
| INT-5 | P2 | A Producer can edit lettering on a Letter-approved page without invalidating the approval (`WorkScopeGuard.cs:38-39`, `ElementsController.cs:87-88`). |
| INT-6 | P2 | Two work models coexist: V2 Assignment/StageProgress and the V3 grid (`TaskGridController.cs:35`, `WorkScopeGuard.cs:74-76`). That means two state machines to keep consistent. |

## 2. Answers to the eight open questions

| # | Question | Evidence (CONFIRMED) | Recommended option |
|---|---|---|---|
| 1 | Pencil review per page or per chapter? | Per **page**: Artist stages use page granularity (`PipelineStage.cs:83-84`), there is one cell per page (`GenerateStageTasksCommand.cs:46-48`), and approve acts on one cell (`ApproveStageTaskCommand.cs:35-37`). Pencil approval per page unlocks Ink and Letter on that page (`TaskGridRules.PrerequisitesApproved` `:33-46`). | **Keep page-level Pencil.** It already gives the page-level unlock the target recommends. Retire V2 Assignment review once the grid cutover is done. |
| 2 | Final review per page or per edition? | Original: the Letter gate is a per-page composite review (`TaskGridRules.cs:53-67`), and the chapter gate is the Producer `ApproveChapter`. Localized: Editor reviews per page (`ReviewPageTranslationCommand.cs:37-129`), and the edition becomes EditorApproved at 100% (`:87-95`). A legacy whole-edition review also exists (`ReviewEditionCommand.cs:31-126`). | **Review per page, gate per edition.** Make the Original use the same "edition review" concept as localized editions so the Editor has one Edition Review gate. Decide whether the Letter page gate *is* that Original Edition Review (C-02). Keep handover per edition. |
| 3 | When is source dialogue ready to translate? | The edition opens once Pencil is approved on all pages (`EditionWorkGuard.cs:234-238`). Opening branches the original balloons into the language layer (`Page.BranchTranslationLayer` `:312-329`). If no balloon exists yet, the layer is branched lazily (`EnsurePageTranslationLayerAsync` `:312-336`). Dialogue text itself is frozen at Gate 1, and the Writer cannot edit it after Start Production (TASK-10.1 01/12(a), `Chapter.ScriptLockReason` `Chapter.cs:99-103`). | **Source is ready when the script is Frozen (Gate 1) and the page's Pencil cell is Approved.** Both facts already exist, so no new gate is needed. Expose a per-page `sourceReady` flag in the edition pages DTO. |
| 4 | Merge: dynamic or rendered? | **Dynamic server-side compositing** on read and export (`PageImageBuilder.BuildAsync` `:48-116`, `WithLetteringAsync` `:152-192`). It is pinned by `CanvasStreamVersion` in the snapshot (`ChapterSnapshotBuilder.cs:14-35`, `PublicReaderQueries.cs:298-328`). No flattened image is stored (ASSUMED for export: `ProcessNextExportJobCommand` was not fully read). | **Keep it.** It is correct and immutable through snapshot pinning. Gaps: exports must accept a language (`ProcessNextExportJobCommand.cs:101`), and the snapshot builder must not swallow stream-version errors (`ChapterSnapshotBuilder.cs:65-72,98-101` `catch {}` → -1). |
| 5 | Script changes after Start Production | The script is Frozen and read-only. Reopen/refreeze was removed by migration `20261128135558_RemoveScriptReopenAndImpactFlags.cs:22-35`. `Chapter.Reopen` keeps the script Frozen (`Chapter.cs:172-180`). Stale message strings still mention "Refreeze" (`StartChapterProductionCommand.cs:82`, `ScriptStatus.cs:6`). | **Keep "Frozen is final" for this release.** If a later change is needed, add an explicit "script amendment" that creates a new `ScriptVersion`, flags affected cells with `MarkInputOutdated`, and flags dependent translations. That is a business decision (BC-04). |
| 6 | Canon changes after use | Locked revisions are immutable, and change happens only by supersede (`AddBibleEntryRevisionCommand.cs:227-268`). The old revision stays CanonLocked until its replacement locks (`BibleEntryRevision.cs:76-80`). Frozen chapters keep their bindings (`ChapterCastInheritanceResolver.cs:69-79`), and snapshots record the cast (`ChapterSnapshotBuilder.cs`). | **Keep supersede-only versioning.** Fix: Gate 1 must reject a binding whose locked revision has been superseded by a newer *locked* revision (unless the Writer chose it on purpose), and must validate `ChapterId` on supersede (SEC-B). |
| 7 | Translation quota: computation, reset, errors per provider | **Not implemented.** There is no translation meter (`QuotaResourceType.cs`, `QuotaPolicy.cs:11-20`). LibreTranslate failure returns the source text with `IsFallback = true` (`LibreTranslateService.cs:65-104`). | Follow the TASK-10.1 decisions: characters for Azure/Libre, tokens for Gemini; calendar month in Asia/Ho_Chi_Minh; lowering the limit below usage gives `Exhausted`; reservation then settlement. **Do not invent new units.** Open items: whether a fallback/failed request is charged, retry dedupe keys, and whether Producer "Test Providers" draws from the studio quota (BC-07..09). |
| 8 | Pricing conditions before Publish | `EditionMonetizationGate.PublishBlocker` requires monetization configured; a paid edition needs price > 0 and preview pages < page count (`PublishEditionCommand.cs:69-71,97-110`). Price range is 1,000–1,000,000 VND (`ChapterManage.cs:153-232`), with DB checks (`ChapterEditionConfiguration.cs:70-75`). The Original requires `IsHandedOff` (`PublishChapterCommand.cs:40-41`); translations do not. | **Keep the gate** (it matches decisions 7 and 10: VND only, derived configuration). **Add the `IsHandedOff` check** (or the per-edition handover check) to translated publish, and add Publisher scoping. |

## 3. Fix first (ordered)

1. **SEC-A** — Make role gates exact: Editor-only canon lock, Writer-only Bible authoring, Artist-only concept. Add filter-level tests. *(P0)*
2. **SEC-B** — Validate `ChapterId` on supersede: the chapter must be in the series and not Frozen. *(P0)*
3. **SEC-C** — Restrict machine translation to the edition/page translator. Add rate limiting. *(P0, prerequisite for any quota)*
4. **SEC-D / HP** — Publish of a translated edition must require handover. Scope Publisher actions to studios or series that handed off to them. *(P0/P1)*
5. **INT-1 / INT-3** — Make `ApproveChapter` transactional with a lock. Add an xmin token on `ChapterEdition`. *(P1)*
6. **C-01 / C-02 / C-04** — Get business confirmation before changing the stale, gate or edit-approved rules.

## 4. Preserve (do not rewrite)

- Gate 1 transaction, chapter lock, hash and manifest checks, and structured blockers.
- The Canon revision model: immutable locks, supersede, stale-concept guard, BR-06 four-eyes.
- The V3 task grid:
  - per-page cells,
  - `StageDependencies` DAG,
  - scoped reopen and impact review,
  - `xmin` + `FOR UPDATE`,
  - re-filtering by route chapter (anti-IDOR).
- The `ChangeRequest` vs `PageComment` split, the objection/keep flow, and support for multiple active requests.
- The per-language translation layer in Marten, per-language geometry and style, and demote-and-notify.
- Server-side dynamic compositing pinned by append-only `ChapterSnapshot`.
- `EditionMonetizationGate` and per-(chapter, language) entitlements.

## 5. Needs business confirmation

| ID | Question |
|---|---|
| BC-01 | Stale translation: informational only (current) or blocking before Editor approval / handover (target)? (C-01) |
| BC-02 | Is the Letter page composite review the Original Edition Review gate, or a fourth gate to remove or merge? May a Producer approve Pencil and Letter cells? (C-02) |
| BC-03 | May an approved Original page be edited by the Letterer with demote-and-notify, as for translations? (C-04, C-05) |
| BC-04 | Is there any post-Gate-1 script amendment path? |
| BC-05 | Must text-category Bible entries (Terminology / StyleRule / PlotFact) be Canon Locked for readiness, or only defined (current)? |
| BC-06 | Should Crowd be per entry (current) or per Era? Which roles may toggle it (code: Writer, Producer and Editor; summary says Writer)? |
| BC-07 | Is a failed or fallback MT call charged? Is a retry deduplicated? |
| BC-08 | Does the Producer's provider test draw from the studio quota? |
| BC-09 | Is quota allocation per workspace only, or per package as well? |
| BC-10 | Should handover be per edition, or chapter-level plus per-edition readiness? Must the Original be handed over before translations? |
| BC-11 | Should a Publisher be scoped per studio (invited) or platform-wide? |
| BC-12 | Should there be an explicit "Final" artwork stage and an explicit monochrome flag? |

## 6. Tests executed (exact results)

| Run | Command (targeted) | Result |
|---|---|---|
| BE batch 1 | `dotnet test … --filter` for `Application.Chapters`, `StartChapterProductionTests`, `ChangeRequestDisputeTests`, `SourceChangeReworkTests`, `ReturnWorkFromReviewTests`, `AssignmentTests.ChapterGate`, `SetBibleEntryCrowdTests`, `BibleWorkflowSafeguardsTests`, `Application.Quotas`, `Application.Publisher`, `Application.Catalog`, `WorkflowStateMachineTests` | **324 / 324 passed** |
| BE batch 2 | `--filter` for `Application.TaskGrid`, `Domain.StageTaskTests`, `AssignmentTests.ChangeRequests`, `BibleControllerPermissionTests`, `TranslationsControllerTests`, `LibreTranslateServiceTests`, `ConfirmBibleEntryRevisionHookTests` | **123 / 124 passed, 1 failed** — see below |
| FE | `npx vitest run` on 11 files: `shared/features/language-edition/*`, `services/chapter-edition.reviewEdition.test.ts`, `services/chapterPublish.service.test.ts`, `services/translation.service.test.ts`, `roles/editor/views/production/TranslationsTab.test.tsx`, `roles/letterer/hooks/useTranslationDesk.test.tsx`, `roles/letterer/views/LettererDeskView.test.tsx`, `roles/letterer/views/production/LettererLocTab.test.tsx`, `roles/publisher/views/PublisherChapterManageView.test.tsx`, `roles/reader/components/UnlockEditionModal.test.tsx` | **11 files, 70 / 70 passed** |

**The batch-2 failure:**

- Test: `TaskGridHandlerTests.ApproveMany_ApprovesAll_GroupsApprovedNotification` (`test/PanelForge.UnitTests/Application/TaskGrid/TaskGridHandlerTests.cs:370`).
- Failing assertion: it expects one grouped `AssignmentApproved` notification whose message starts with `"Color"`, but the collection is empty.
- The approvals themselves succeeded (the assertions above line 370 passed).
- The cause is **UNVERIFIED**. A likely explanation is drift after Ink/Color were un-gated on 2026-11-29 (`MasterDataSeeder.cs:82-91`), but the root cause was not traced. This is a pre-existing failure on `trungkien`.

**Filter caveat:** `AssignmentTests.ChangeRequests` and `AssignmentTests.ChapterGate` are *files* of the partial class `AssignmentTests`, so those filter terms matched only 2 methods. Their change-request tests (for example `ChangeRequestOfAnotherChapter_IsNotFound…`) were **not** executed.

**Note on the Pencil approval behind edition opening:** opening a translation needs only Pencil approved (`EditionWorkGuard.cs:234-238`), so whether that approval came from an Editor is decided by the Pencil gate roles. Today the Producer may approve that gate too (`TaskGridController.cs:94`).

Not run: the Postgres integration tests (`Integration/*`, which need a database), the full suites and `i18n:check`.
