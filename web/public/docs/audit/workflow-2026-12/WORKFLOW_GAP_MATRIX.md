# Workflow Gap Matrix — December 2026

How to read this table:
- **Status** is one of MATCHED, PARTIAL, MISMATCHED, MISSING or UNVERIFIED.
- **Severity:**
  - P0: security hole, or an approval gate that can be bypassed.
  - P1: data integrity, or a missing gate on a core path.
  - P2: workflow correctness or UX.
  - P3: cleanup.
- **Paths:**
  - BE paths are relative to `PanelForge_FA26SE251/`.
  - FE paths are relative to `panelforge-fe/src/`.
  - DB facts come from EF configurations and migrations.
- **Tests:**
  - "ran ✓" means the test ran in this audit and passed (see [TEST_COVERAGE_MATRIX.md](TEST_COVERAGE_MATRIX.md)).
  - "listed" means it exists but was not run.

## 1. Roles & authorization

| Req ID | Stage | Expected | Actual | Status | BE / FE / DB evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| ROLE-01 | All | Role-specific series endpoints accept only the listed roles. | **Workspace Owner and Producer pass every series role check.** Handlers without their own role re-check are open to them: canon confirm, Bible create/variant/supersede/crowd, and concept submit. | MISMATCHED | BE `src/PanelForge.Infrastructure/Services/WorkspaceAuthorizationService.cs:185-186` `HasSeriesRoleAsync`; `ConfirmBibleEntryRevisionCommand.cs` (no role check); `CreateBibleEntryCommand.cs:52`; `SetBibleEntryCrowdCommand.cs:26-29` | `API/BibleControllerPermissionTests.cs:30` ran ✓ (inspects attributes only, so it does not catch this) | P0 | IMP-0.1 |
| ROLE-02 | All | Admin is kept out of studio approvals. | Blocked twice: route filter returns 403 except on GET oversight endpoints, and the authorization service returns false for Admin. Admin also cannot open editions. | MATCHED | BE `RequireWorkspaceRoleAttribute.cs:153-173`; `WorkspaceAuthorizationService.cs:230-231`; `EditionBranchTests.PlatformAdmin_CannotOpenEdition_OrChangeAssignee` | `RequireWorkspaceRoleAdminTests` listed; EditionBranchTests ran ✓ | — | Keep |
| ROLE-03 | All | SystemRole and WorkspaceRole boundaries are clear. | SystemRole = User, Admin, Publisher. WorkspaceRole = Producer, Writer, Artist, Letterer, Editor, Member, plus Publisher marked `[Obsolete]`. A system Publisher passes any endpoint that lists `WorkspaceRole.Publisher`, in any studio. | PARTIAL | BE `SystemRole.cs:13-18`; `WorkspaceRole.cs:5-22`; `RequireWorkspaceRoleAttribute.cs:177-195`; `ChaptersController.cs:204` | `RequireWorkspaceRoleFilterTests` listed | P1 | IMP-0.4 |
| ROLE-04 | Script | An Owner who is also the series Writer can write the script. | `GetSeriesMemberRoleAsync` resolves the Owner to Producer first, so the Owner gets 403 on the script. | MISMATCHED | BE `WorkspaceAuthorizationService.cs:208-212` | none | P2 | BC; IMP-0.1 |
| ROLE-05 | UI | UI guards mirror the backend and never escalate. | Role defaults to PRODUCER. Role is read from localStorage. Producer passes every guard. AdminRoute trusts `localStorage.userRole`. | MISMATCHED (UX only) | FE `app/workspaceRoleGuard.ts:23,56,90`; `app/routes.tsx:600-605` | `app/RequireWorkspaceRole.test.tsx` listed | P2 | IMP-8.1 |

## 2. Script

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| SCR-01 | Script | Writer submits the script. | The Writer-only submit is re-checked in the handler and runs in a transaction. Resubmitting while InReview is allowed. | MATCHED | BE `Chapter.cs:106-121` `SubmitScript`; `SubmitChapterScriptCommand.cs:45-82`; `FreezeScriptCommands.cs:189` | `ScriptLifecycleTests` ran ✓ | — | Keep |
| SCR-02 | Script | Producer and Editor comments are non-blocking. | Gate 1 does not read comments; readiness shows them as a warning only. | MATCHED | BE `StartChapterProductionCommand.cs:103`; `GetChapterReadinessQuery.cs:479-489` | `StartChapterProductionTests.OpenScriptComments_DoNotBlockStartProduction` (:232) ran ✓ | — | Keep |
| SCR-03 | Script | No mandatory script approval, rejection or "revision required". | `ScriptStatus` is Draft, InReview or Frozen. There is no approve/reject endpoint or UI. However, the FE chip "Editor đã duyệt" implies an approval that does not exist. | PARTIAL | BE `ScriptStatus.cs:8-13`; FE `roles/producer/lib/chapterProduction.ts:496-509` | `ScriptLifecycleTests` ran ✓ | P3 | IMP-8.4 relabel chip |
| SCR-04 | Script | Script behaviour after Start Production is defined. | The script is Frozen and final; reopen/refreeze was removed. The "Refreeze" error message and the `ScriptStatus` doc comment are stale. | PARTIAL | BE migration `20261128135558_RemoveScriptReopenAndImpactFlags.cs:22-35`; `StartChapterProductionCommand.cs:82`; `ScriptStatus.cs:6` | `FrozenScript_CannotBeReturnedToDraft_ByAnyAction` ran ✓ | P3 | IMP-1.4; BC-04 |
| SCR-05 | Gate 1 | Producer starts from the latest submitted version. | The `ExpectedSubmittedVersionId` check is skipped when the client omits it. | PARTIAL | BE `StartChapterProductionCommand.cs:86-101` | `NullExpectedVersion_KeepsLegacyBehaviour` ran ✓ | P2 | IMP-1.3 |

## 3. Bible / Era / Crowd

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| BIB-01 | Bible | Writer defines entities and Eras. | An Era is `BibleEntryRevision.StageName` (a variant), not an entity. The rule "one active label per entry" is enforced. | PARTIAL | BE `BibleEntryRevision.cs:23-24`; `AddBibleEntryRevisionCommand.cs:201-226`; DB unique (`bible_entry_id, stage_name, version_number`) `BibleEntryRevisionConfiguration.cs:32-33` | `VariantScopedBibleVersioningTests` listed | P2 | Keep model; document mapping |
| BIB-02 | Bible | Artist submits the Era design for Canon Review. | Present. However, the Producer passes the Artist-only route through ROLE-01. | PARTIAL | BE `SubmitBibleConceptCommand.cs:23,56-128`; `BibleEntryRevision.SubmitConcept` `:195-222` | `BibleConceptVersioningAndConfirmTests` listed | P0 (via ROLE-01) | IMP-0.1 |
| BIB-03 | Bible | Editor reviews; outcome is revision required or Canon Locked. | The loop is present, with stale-concept and self-approval guards. The handler has no Editor role check. | PARTIAL | BE `ConfirmBibleEntryRevisionCommand.cs:43-169`; `ReviewBibleEntryRevisionCommands.cs:38-105` | `BibleWorkflowSafeguardsTests` ran ✓ | P0 | IMP-0.1 |
| BIB-04 | Bible | Lock is scoped to an Era; a new Era does not invalidate locked ones. | The lock is per revision (version) inside an Era. A new variant starts as Draft and other Eras are untouched. | PARTIAL | BE `BibleEntryRevision.cs:32,71-73`; `AddBibleEntryRevisionCommand.cs:319-321` | `VariantScopedBibleVersioningTests` listed | P3 | Keep (per-version is stricter) |
| BIB-05 | Bible | Writer comments are non-blocking. | Endorsements and concept comments are never read by `ConfirmCanon`. | MATCHED | BE `BibleEntryRevision.cs:150-188`; `ConceptCommentCommands.cs` | `ReplyConceptComment_DoesNotChangeRevisionReviewStatus` (:297) listed | — | Keep |
| BIB-06 | Bible | Locked designs are protected from silent overwrite. | Every mutator throws when the revision is locked; there is no unlock. Changes go only through supersede. Entities have xmin tokens. | MATCHED | BE `BibleEntryRevision.cs:152,197,230,267,284`; `BibleEntry.cs:139-142,216-217`; `BibleEntryRevisionConfiguration.cs:13` | `CancelReplacementRevisionTests`, `BibleRevisionCurrentStateTests` listed | — | Keep |
| BIB-07 | Bible | Supersede cannot write outside its series. | `body.ChapterId` is upserted into `ChapterBibleBinding` with no check that the chapter belongs to the series, and no Frozen check. | MISMATCHED | BE `BibleController.cs:396`; `AddBibleEntryRevisionCommand.cs:365-378` | none | P0 | IMP-0.2 |
| CRW-01 | Bible | Crowd entities are exempt from Canon Lock for readiness. | `IsCrowdAtBind` is skipped at Gate 1, including stubs. | MATCHED | BE `ChapterCastGate.cs:155`; `FreezeScriptCommands.cs:79-87` | `ChapterReadiness...NonVisualAndCrowdEntries_DoNotBlockGate1`, `SetBibleEntryCrowdTests` ran ✓ | — | Keep |
| CRW-02 | Bible | Writer marks Crowd/Extra; Crowd may optionally have a design. | Crowd is a per-entry flag with no category guard. The attribute allows Writer, Producer and Editor; the summary says Writer only. A design is optional because the concept flow is independent of the flag. | PARTIAL | BE `BibleEntry.cs:24`; `BibleController.cs:515-528`; `SetBibleEntryCrowdCommand.cs:13,31-78` | `SetBibleEntryCrowdTests` ran ✓ | P2 | BC-06; IMP-1.5 |

## 4. Readiness / Start Production

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| RDY-01 | Gate 1 | `CanStartProduction` requires the script to be submitted. | Requires InReview and the live hash to equal the pushed version hash. | MATCHED | BE `FreezeScriptCommands.cs:45-67` | `StartProduction_RequiresSubmittedScript` ran ✓ | — | Keep |
| RDY-02 | Gate 1 | Only entities referenced in **that** script are checked. | Bindings are recomputed from the current script, which equals the submitted script at freeze. The manifest hash must match the one taken at submit. | MATCHED | BE `ChapterCastService.cs:52-141`; `StartChapterProductionCommand.cs:113-129` | `BibleChangedSinceSubmit_Returns409` ran ✓ | — | Keep |
| RDY-03 | Gate 1 | Every non-Crowd entity resolves to a valid Era that is Canon Locked. | Locks are required only for visual entities (Character, Location, Prop). Text categories need only a definition. A superseded-but-locked revision passes. A null binding falls back to a locked revision from **any** Era. | PARTIAL | BE `ChapterCastGate.cs:168-177,180-233` | `ChapterCastGateTests` ran ✓; no test for superseded or cross-Era fallback | P1 | IMP-1.1; BC-05 |
| RDY-04 | Gate 1 | Unrelated entities and Eras are ignored; an empty set passes. | Only bound entities are evaluated (ASSUMED that an empty set passes, since there are no blockers). | MATCHED (empty: ASSUMED) | BE `ChapterCastGate.cs:86-272` | none for empty set | P3 | add test TC PP-05 |
| RDY-05 | Gate 1 | Blocking reasons are actionable. | Structured blockers name the Era, version, page or panel, and the resolution target. | MATCHED | BE `GetChapterReadinessQuery.cs:345-476`; `ChaptersController.cs:453-455` | `BibleBlockers_Return409WithStructuredBlockerList` ran ✓ | — | Keep |
| RDY-06 | Gate 1 | Enforcement is in the backend, with concurrency safety. | Transaction plus `FOR UPDATE` plus `VersionVector`. Bible rows are read without locks, a small time-of-check/time-of-use window narrowed by the manifest hash. | MATCHED | BE `StartChapterProductionCommand.cs:70-72,254-258`; `PanelForgeDbContext.cs:124-127` | `AssignmentStepFailure_LeavesAllGate1ChangesRolledBack` ran ✓ | P3 | Keep |
| RDY-07 | UI | Readiness shows blockers and Crowd exemptions. | Server blockers and warnings are shown. Crowd appears only as a count. `ProducerChapterManagementView` builds its own readiness fallback on the client. The Start button can be enabled before readiness loads. | PARTIAL | FE `PreProductionTab.tsx:42-45,211-212`; `ProducerChapterManagementView.tsx:239-407`; `BibleSummaryCard.tsx:52,133` | `PreProductionTab.test.tsx` listed | P2 | IMP-8.2 |

## 5. Artwork pipeline

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| ART-01 | Pencil | Pencil goes to Editor review, with a revision loop. | Pencil is gated per page. The approve/request-changes/resubmit loop exists. **Producer may also approve.** | PARTIAL | BE `TaskGridController.cs:93-111`; `ApproveStageTaskCommand.cs:29-79`; `RequestStageTaskChangesCommand.cs:84-204` | `TaskGridHandlerTests` (123/124) ran | P1 | BC-02; IMP-2.1 |
| ART-02 | Pencil | Pencil approval unlocks Ink **and** Original Lettering. | Ink (track A) and Letter (track B) both depend on Pencil. | MATCHED | BE `StageDependencies.cs:9-36`; `TaskGridRules.cs:33-46` | `Flow_PencilApproved_OpensInkAndLetteringInParallel_ColorWaitsForInk` (:617) ran ✓ | — | Keep |
| ART-03 | Ink/Color | Ink → optional Color → Final. | Ink → Color in track A. There is no Final stage; the final page uses the highest approved stage's artwork. Ink and Color auto-approve on submit. | PARTIAL | BE `SeriesPipelineFactory.cs:48-78`; `StageTask.cs:131`; `FinalArtwork.cs:18-72` | `Submit_WithoutApprovalGate_IsSelfApproved` ran ✓ | P2 | BC-12 |
| ART-04 | Color | Monochrome skips Color. | Color is disabled when the series format contains "MANGA", and the DAG skips disabled stages. There is no explicit flag. | PARTIAL | BE `SeriesPipelineFactory.cs:68-73`; `StageDependencies.cs:16` | `Prerequisites_DisabledColor_IsSkipped...` ran ✓ | P3 | BC-12 |
| ART-05 | Ink/Color | Ink and Color do not depend on lettering. | Starting them does not. **Letter approval waits for the Ink/Color submission on that page** (the composite page gate). | PARTIAL | BE `TaskGridRules.AwaitingSiblingBranch` `:53-67`; `ApproveStageTaskCommand.cs:48-49` | `Prerequisites_InkAndLetteringBranchAfterPencil...` ran ✓ | P2 | BC-02 |
| ART-06 | Artwork | Pipeline is page-level. | It is page-level (V3), but V2 per-panel `StageProgress` still coexists with it. | PARTIAL | BE `PipelineStage.cs:83-84`; `TaskGridController.cs:35`; `WorkScopeGuard.cs:74-76` | — | P2 | IMP-2.4 retire V2 |
| ART-07 | Artwork | Artwork version integrity is protected. | Whole-page `AssetReference` versions are not unique: the index treats NULLs as distinct. | MISMATCHED | DB `AssetConfigurations.cs:52-53`; BE `UploadArtworkCommand.cs:163-167` | none | P1 | IMP-2.2 |
| ART-08 | Artwork | No cross-tenant fallback. | When a series has no pipeline, upload picks the first stage of any series. | MISMATCHED | BE `UploadArtworkCommand.cs:102-108` | none | P1 | IMP-0.5 |

## 6. Original edition / lettering

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| ORG-01 | Edition | The Original Edition exists by default, with no Producer activation. | An explicit `ChapterEdition` row (language = original) is auto-created and then approved at chapter approval. Lettering is a pipeline stage, not an edition activation. | MATCHED | BE `CreateChapterCommand.cs:76-84`; `ApproveChapterCommand.cs:52-65` | `ChapterPublishFlowTests` ran ✓ | — | Keep |
| ORG-02 | Lettering | Lettering starts after Pencil approval and syncs with Final Artwork later. | The Letter cell starts after Pencil. Artwork uploads keep the Marten lettering stream and flag Balloon Fit. | MATCHED | BE `UploadArtworkCommand.cs:148-158`; `StageDependencies.cs:22-26` | `Approve_PageWithPendingBalloonCheck...` (:1008) ran ✓ | — | Keep |
| ORG-03 | Lettering | Original lettering consumes no translation quota. | No translation quota exists at all. | MATCHED (trivially) | BE `QuotaResourceType.cs:4-14` | — | — | Preserve when adding quota |
| ORG-04 | Lettering | Artwork updates never destroy lettering. | Artwork and lettering are stored separately. | MATCHED | BE `AddElementCommand.cs:6-9`; `UploadArtworkCommand.cs:148-158` | `SkiaPageLetteringCompositorTests` listed | — | Keep |
| ORG-05 | Review | The Original is reviewed independently of translations. | The Letter page gate (Editor) plus Producer `ApproveChapter`. No translation is needed. | MATCHED | BE `ChapterLockGate.cs:26-69`; `ApproveChapterCommand.cs:33-88` | `ChapterPublishFlowTests` ran ✓ | — | Keep |
| ORG-06 | Lettering | A Letterer may edit an approved page; it returns to review and notifies. | For the Original, edits are **blocked** once the page is approved. A Producer *can* edit with no invalidation (INT-5). | MISMATCHED | BE `WorkScopeGuard.cs:38-39,87-93`; `ElementsController.cs:87-88` | none | P1 | BC-03; IMP-3.2 |

## 7. Localized editions & translation

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| LOC-01 | Edition | Only the Producer opens an edition, enforced in the API. | Enforced by both the route attribute and the handler. The assignee must be a Letterer. | MATCHED | BE `ChapterEditionsController.cs:62-66`; `OpenEditionCommand.cs:37-38`; `EditionWorkGuard.cs:126-133,178-194` | `Open_ByNonProducer_IsForbidden` ran ✓ | — | Keep |
| LOC-02 | Edition | No duplicate active edition per chapter + language. | Unique index. | MATCHED | DB `ChapterEditionConfiguration.cs:30-32` `uq_chapter_edition`; migration `20261114140325_AddBr34LanguageEditions.cs:109` | — | — | Keep |
| LOC-03 | Edition | Nothing is auto-created. | Draft rows are auto-created, including from a **GET**. "Opened" is a separate flag (`OpenedAt`). | PARTIAL | BE `GetChapterEditionsQuery.cs:25-51`; `ChapterEdition.cs:38-41,53` | — | P2 | IMP-4.4 |
| LOC-04 | Edition | Producer may prepare editions early. | Can open once Pencil is approved on every page, before the chapter is approved or published. | MATCHED (latest decision) / MISMATCHED vs "all art stages" | BE `EditionWorkGuard.cs:204-305` | `Open_NeedsOnlyFirstArtistStageApproved...` ran ✓ | — | C-03 confirm |
| LOC-05 | Edition | Producer assigns translators (per page). | Edition and page assignment exist (Producer only, Letterer only). | MATCHED | BE `AssignEditionPagesCommand.cs:26-98`; `PageTranslationReview.cs:28` | `AssignPages_*` ran ✓ | — | Keep |
| TRN-01 | Translate | Translation does not require Original publication or final approval. | Correct for page translation. **But the legacy whole-edition submit requires ChapterApproved.** | PARTIAL | BE `SubmitEditionTranslationCommand.cs:43-46` vs `SubmitPageTranslationCommand.cs:45-53` | ran ✓ | P2 | IMP-4.3 retire legacy submit |
| TRN-02 | Translate | An edition references the source dialogue **and its version**. | It references `SourceElementId` plus a `SourceText` snapshot. There is no version. | PARTIAL | BE `ElementState.cs:42-44`; `Page.BranchTranslationLayer` `:312-329` | — | P2 | IMP-4.1 |
| TRN-03 | Translate | A source change flags stale translations, which must be resolved before approval or handover. | Detection is text-diff only (`IsSourceChanged`) and is **informational**. It never blocks, by decision dated 2026-12-01. | MISMATCHED (business conflict) | BE `EditionWorkGuard.cs:112-115,425`; tests `PageTranslationReviewTests.cs:208,433,458,482,680` | ran ✓ | P1 | BC-01 |
| TRN-04 | Translate | Independent dialogue, layout, review, handover and publish state per edition. | Dialogue, layout, review and publish are independent. **Handover is not** (it is chapter-level). | PARTIAL | BE `Page.cs:34-39`; `HandOffChapterCommand.cs:23-69` | — | P1 | IMP-6.1 |
| TRN-05 | Translate | Localized edits never mutate the Original or other editions. | Only translation-layer events are written. The legacy `Page.UpdateElementTranslation` has no caller. | MATCHED | BE `Page.cs:277-298,373,388` | `EditionBranchTests` ran ✓ | P3 | remove dead method |
| TRN-06 | Translate | Machine/AI output is an AiSuggestion a human must accept. | Machine translation is a stateless response that is not persisted. There is no `AiSuggestionKind` for translation. | MISSING | BE `TranslationsController.cs:28-68`; `AiSuggestionKind` (1..10) | `TranslationsControllerTests` ran ✓ | P1 | IMP-5.3 |
| TRN-07 | Translate | Each language has its own balloon position, angle and style. | `UpsertTranslationElement` carries x, y, width, height, rotation, zIndex and style per language. | MATCHED | BE `Page.cs:335-380` | `EditionBranchTests` ran ✓ | — | Keep |
| TRN-08 | Translate | Editing an approved page sends it back to review and notifies Producer and Editor. | The page is demoted to **InProgress** (resubmit needed), the edition loses EditorApproved, and a notification is sent. | PARTIAL | BE `UpsertTranslationElementCommand.cs:97-107`; `PageTranslationReview.cs:140-148`; `ChapterEdition.cs:135-142` | `Letterer_EditOnApprovedPage_DemotesToInProgress...` (:814) ran ✓ | P3 | C-05 confirm |
| TRN-09 | Translate | Only the assigned translator writes. | `ForWriteAsync` checks the page translator; the Producer is denied. Comments in the code claim the Producer is allowed. | MATCHED (doc drift) | BE `EditionWorkGuard.cs:73-82` | `Upsert_OnlyAssignee_CanWrite...` (:304) ran ✓ | P3 | fix comments |

## 8. Provider & quota

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| QTA-01 | Admin | Admin configures translation providers. | Missing. LibreTranslate is fixed in DI with no key; FE hardcodes it. | MISSING | BE `src/PanelForge.Infrastructure/DependencyInjection.cs:207-213`; FE `services/translation.service.ts:3,35-49` | — | P1 | IMP-5.1 |
| QTA-02 | Admin | Admin configures quota. | Quota covers Storage, AiTokens, AiImages and AiRequests only. | MISSING | BE `QuotaResourceType.cs:4-14`; `QuotaPolicy.cs:11-20` | `Application.Quotas` ran ✓ | P1 | IMP-5.2 |
| QTA-03 | Producer | Producer monitors quota. | Generic usage meters plus a request modal only; no translation quota. | MISSING | FE `shared/views/StudioOverviewView.tsx:40,370,951` | — | P2 | IMP-8.3 |
| QTA-04 | Letterer | Only the Letterer uses machine translation, and calls are metered. | Any authenticated user can call it. No metering, no audit, no rate limit. | MISMATCHED | BE `TranslationsController.cs:11,28`; `src/PanelForge.API/Program.cs:212-219` | — | P0 | IMP-0.3 |
| QTA-05 | Errors | Failures are handled explicitly (retry, dedupe, partial failure, manual fallback). | Failure returns the source text with `isFallback`. The client may save untranslated text. No retry or dedupe. | PARTIAL | BE `LibreTranslateService.cs:65-104` | `LibreTranslateServiceTests:65,84,100` ran ✓ | P2 | IMP-5.4 |
| QTA-06 | Exhaustion | Exhaustion never erases translations or blocks original lettering. | Nothing to exhaust yet. The translation layer and original lettering are separate stores. | UNVERIFIED (no quota) | BE `Page.cs:34-39` | — | P1 | IMP-5.2 acceptance |

## 9. Artwork sharing & merge

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| MRG-01 | Merge | One artwork pipeline is shared by all editions. | The grid belongs to the chapter, and the edition art is read-only. | MATCHED | BE `ChapterEditionsController.cs:84-93` | — | — | Keep |
| MRG-02 | Merge | Final page = shared Final Artwork + the edition's lettering. | Built dynamically on the server with Skia, pinned to the snapshot canvas version. | MATCHED | BE `PageImageBuilder.cs:48-192`; `SkiaPageLetteringCompositor.cs:8-38`; `PublicReaderQueries.cs:298-328` | `PageImagePinLanguageTests` ran ✓ | — | Keep |
| MRG-03 | Merge | No stale approval stays attached to changed content. | Snapshots pin content for readers. **Editor page approvals survive source edits (TRN-03), and a Producer's edits to original lettering do not invalidate the Letter approval (ORG-06).** `PageTranslationReview` has no content hash. | PARTIAL | BE `PageTranslationReview.cs:13-33`; `WorkScopeGuard.cs:38-39` | — | P1 | IMP-3.2, IMP-4.2 |
| MRG-04 | Export | Exports per edition. | Original only. | MISSING | BE `ProcessNextExportJobCommand.cs:101` | — | P2 | IMP-6.5 |
| MRG-05 | Snapshot | Snapshot capture is reliable. | Stream-version lookup swallows exceptions and falls back to -1. | PARTIAL | BE `ChapterSnapshotBuilder.cs:65-72,98-101` | — | P2 | IMP-2.3 |

## 10. Revisions

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| REV-01 | Revision | Mandatory revision requests are distinct from advisory comments. | `ChangeRequest` (blocking) vs `PageComment`/`ScriptComment` (advisory). Comments can be converted to rework. | MATCHED | BE `ChangeRequest.cs`; `PageComment.cs:6-28`; `ConvertPageCommentToRework` | `ChangeRequestDisputeTests` ran ✓ | — | Keep |
| REV-02 | Revision | Lifecycle Submitted → In Review → Revision Required → In Progress → Resubmitted → Approved. | Submitted → UnderReview → ReworkRequired → InProgress → Submitted (attempt n+1) → Approved. A resubmission is an attempt number, not a distinct state. | PARTIAL (naming) | BE `StageTaskStatus.cs:6-13`; `SubmitStageTasksCommand.cs:96-115` | `StageTaskTests` ran ✓ | P3 | map in glossary |
| REV-03 | Revision | Each request routes to the right target (Era, Pencil, Ink, Color, bubble, dialogue, translation). | Layers are Artwork and Lettering, plus scene/line and language. No Era, bubble or translation-page target. Era rework uses the Bible flow. Edition rework uses `PageTranslationReview` (ChangeRequest only if the assignee has an Assignment). | PARTIAL | BE `ChangeRequest.cs:14-41`; `ReviewEditionCommand.cs:98-117` | `RequestChanges_LetteringLayer_RoutesToLetteringCell...` (:1439) ran ✓ | P2 | IMP-3.3 |
| REV-04 | Revision | Invalidation is scoped; never reset the whole chapter for a localized fix. | Scoped to the page and panel; downstream cells are only flagged. | MATCHED | BE `ReopenStageTaskCommand.cs:58-68`; `TaskGridRules.cs:73-90` | `Reopen_WithPanels_FlagsThosePanels...` (:1025) ran ✓ | — | Keep |
| REV-05 | Revision | Published snapshots are never silently overwritten. | Append-only snapshots enforced in the DbContext. A Published chapter or edition cannot be reopened. | MATCHED | BE `PanelForgeDbContext.cs:228-274`; `Chapter.cs:172-180`; `ChapterEdition.cs:180-187` | `Approve_ShouldCreateSnapshot_AndReapproveAppendsNewOne...` (:356), `Reopen_AfterPublished_ShouldConflict` ran ✓ | — | Keep |
| REV-06 | Revision | Multiple active requests are supported. | One ChangeRequest per item, indexed by (StageTaskId, Status). | MATCHED | BE `RequestStageTaskChangesCommand.cs:140-174`; `ChangeRequestConfiguration.cs:30` | `RequestChanges_TwoPanels_CreatesTwoChangeRequests...` (:1404) ran ✓ | — | Keep |
| REV-07 | Revision | Editor's localized revision request carries regions. | FE builds region drafts but sends only `{action, comment}`. | MISMATCHED | FE `roles/editor/views/ReviewView.tsx:566-586` | — | P2 | IMP-8.5 |
| REV-08 | Revision | Reopening an approved cell creates a traceable request. | Only `ReopenReason` is recorded. | PARTIAL | BE `StageTask.cs:200-211` | — | P3 | optional |

## 11. Handover & publish

| Req ID | Stage | Expected | Actual | Status | Evidence | Tests | Sev | Action |
|---|---|---|---|---|---|---|---|---|
| HND-01 | Handover | Editor approval → Ready for Handover → Producer completeness check → handover, **per edition**. | Handover is chapter-level `HandOff` (requires ChapterApproved). No per-edition state, no completeness check. | MISMATCHED | BE `HandOffChapterCommand.cs:23-69`; `Chapter.cs:162-169` | `HandOff_*` ran ✓ | P1 | IMP-6.1; BC-10 |
| HND-02 | Handover | Handover is idempotent. | A repeat call returns 409. | MISMATCHED | BE `HandOffChapterCommand.cs:31-32` | ran ✓ | P3 | IMP-6.1 |
| HND-03 | Handover | Approval matches the current revision. | Producer approval creates a snapshot; editor page approval is not tied to a version (MRG-03). | PARTIAL | BE `ApproveEditionCommand.cs:78-82` | ran ✓ | P1 | IMP-4.2 |
| HND-04 | Handover | Publisher sends incomplete handovers back to the Producer. | Missing; Reopen is Producer only. | MISSING | BE `ReopenChapterCommand.cs:13-14,39-40` | `Reopen_ByPublisher_ShouldReturnForbidden` (:306) ran ✓ | P2 | IMP-6.2 |
| PUB-01 | Publish | Only an authorized Publisher publishes. | Any system Publisher; no studio or series scope. | MISMATCHED | BE `ChaptersController.cs:537-553`; `PublisherMonetizationController.cs:46-54`; `RequireWorkspaceRoleAttribute.cs:177-188` | `EditionPublishAndScheduleEndpoints_MustBePublisherOnly` ran ✓ | P1 | IMP-0.4 |
| PUB-02 | Publish | Only handed-over editions can be published. | The Original requires `IsHandedOff`; **translations do not**. | MISMATCHED | BE `PublishChapterCommand.cs:40-41` vs `PublishEditionCommand.cs:37-40` | — | P0 | IMP-6.3 |
| PUB-03 | Publish | Required configuration is complete; pricing is per edition. | `EditionMonetizationGate`; price range and DB checks. | MATCHED | BE `PublishEditionCommand.cs:69-71,97-110`; `ChapterManage.cs:153-232`; `ChapterEditionConfiguration.cs:70-75` | `PublishEditionById_WithoutMonetizationConfigured_ShouldConflict_D4` ran ✓ | — | Keep |
| PUB-04 | Publish | Publisher never bypasses editorial approval. | Requires edition status Approved. | MATCHED | BE `PublishEditionCommand.cs:64-67` | ran ✓ | — | Keep |
| PUB-05 | Reader | Reader shows only eligible editions; unpublished localized editions stay hidden. | Only Published editions are listed; requests for others return `EDITION_NOT_PUBLISHED`. Mobile falls back to a hardcoded `vi`. | PARTIAL | BE `ChapterReadAccess.cs:67-96`; `PublicReaderQueries.cs:93-95`; MO `lib/screens/reader/comic_reader_page.dart:344-347` | `UnpublishedTranslationEdition_ReturnsEditionNotPublished...` (:235) ran ✓ | P2 | IMP-7.2 |
| PUB-06 | Publish | Concurrency-safe edition state. | No concurrency token on `ChapterEdition`. | MISMATCHED | DB `ChapterEditionConfiguration.cs:97-101` | — | P1 | IMP-2.3 |
| PUB-07 | Publish | Translated editions can be scheduled. | Rejected (GAP-01). | MISSING | BE `PublishEditionByIdCommand.cs:51-56` | `PublishEditionById_TranslatedEdition...RejectScheduleWithConflict` ran ✓ | P3 | optional |

## 12. UI (summary — details in UI_ROUTE_AUDIT.md)

| Req ID | Expected | Actual | Status | Evidence | Sev | Action |
|---|---|---|---|---|---|---|
| UI-01 | Artist and Letterer workspaces are separated. | Separate routes and shells. The Artist desk still contains lettering tabs and dead edition-submit code. Guards let Editors into `artist/desk`, and Artists/Editors into the letterer picker. | PARTIAL | FE `roles/artist/views/ArtistDeskView.tsx:282,301-302,3202-3313,3710`; `app/routes.tsx:1396,1425,1785` | P2 | IMP-8.6 |
| UI-02 | Editor distinguishes Canon, Pencil, Original and Localized review. | Canon (Bible/era), Original (`review` tab) and Localized (`translations` tab) exist. **Pencil is not its own review kind.** | PARTIAL | FE `types/editorDashboard.ts:6-7`; `useEditorQueue.ts:426-427` | P2 | IMP-8.7 |
| UI-03 | No Script Approval UI. | None (only a misleading chip). | MATCHED | FE `roles/producer/lib/chapterProduction.ts:496-509` | P3 | IMP-8.4 |
| UI-04 | Producer has Readiness, Monitoring, Editions, Quota and Handover. | Readiness, editions and handover present (duplicated across three hubs). Quota and per-edition handover missing. | PARTIAL | FE §1 of UI audit | P2 | IMP-8.2/8.3 |
| UI-05 | Publisher works per edition. | Per-edition price and publish; a loop publishes translations with partial-failure toasts. | MATCHED | FE `PublisherChapterManageView.tsx:354,375`; `PublishScheduleModal.tsx:153-180` | — | Keep |
| UI-06 | No stale cache. | Readiness lives under three query keys; task grid under two key families; editions are refreshed only in local state. | MISMATCHED | FE `PreProductionTab.tsx:43,305-306`; `PostProductionTab.tsx:52,90-94`; `ChapterLanguageEditions.tsx:64-133` | P2 | IMP-8.8 |
| UI-07 | No mock data in production screens. | Placeholder project fields; fallback name `'Tatsuki F.'`; a dead `NewPageCardModal` with fake assignees. | MISMATCHED | FE `app/routes.tsx:712,959-971`; `roles/artist/modals/NewPageCardModal.tsx:155-159` | P3 | IMP-8.9 |
