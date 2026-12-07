# Test Coverage Matrix — December 2026

The scenario IDs follow the audit brief: PP = pre-production, AR = artwork, LT = original lettering, TR = translation, RV = review/revision, HP = handover/publish, SEC = security. Each scenario below is derived from the target rules in `TARGET_WORKFLOW.md`.

**How the "Executed?" column is filled**
- It refers to the targeted runs made on 2026-12-01 (see `WORKFLOW_AUDIT.md` §6).
- **Yes ✓** means the named test was seen as `Passed` in the run log.
- **Yes ✗** means it ran and failed.
- **No** means the test exists but was not run in this audit.
- **—** means no test exists.

**Paths**
- BE tests live under `PanelForge_FA26SE251/test/PanelForge.UnitTests/`.
- FE tests live under `panelforge-fe/src/`.

**Run totals**
- BE: 324/324 in batch 1, and 123/124 in batch 2 (one failure, below).
- FE: 70/70 across 11 files.

## Pre-production (PP)

| ID | Scenario | Existing test (file → test) | Executed? | Actual result | Missing coverage | Recommended level |
|---|---|---|---|---|---|---|
| PP-01 | Writer submits the script; non-Writer roles get 403 | `Application/Chapters/ScriptLifecycleTests.cs` → `OnlyWriter_CanSubmitOrRecall` | Yes ✓ | Pass | — | Unit (handler) |
| PP-02 | A Producer or Editor comment never blocks Start Production | `Application/Assignments/StartChapterProductionTests.cs:232` → `OpenScriptComments_DoNotBlockStartProduction` | Yes ✓ | Pass | — | Unit |
| PP-03 | No script approval state or endpoint | `ScriptLifecycleTests` → `Domain_RejectsInvalidTransitions`; FE: none | Yes ✓ (BE) | Pass | An FE assertion that there is no approve-script control | Unit + FE component |
| PP-04 | A Crowd entity is exempt from the Canon Lock at Gate 1 | `ChapterReadinessTests`, `SetBibleEntryCrowdTests`, `PreProductionTab.test.tsx` | Yes ✓ | Pass. Writer-only toggle follows BC-06. Producer sees the exempt entries in readiness. | — | Unit + FE component |
| PP-05 | A script with no Bible references (empty set) can start | — | — | — | No test | Unit (`ChapterCastGate`) |
| PP-06 | An implicit binding to a superseded Canon revision blocks Gate 1 | `ChapterCastGateTests` → `StartGate_WhenCanonVersionWasReplaced_OnlyBlocksImplicitBinding`; `PreProductionTab.test.tsx` | Yes ✓ | Pass. The Writer's explicit selection is preserved. | — | Unit + FE component |
| PP-07 | A binding without an Era uses the default variant | `ChapterCastGateTests` → `StartGate_WhenBindingHasNoRevision_UsesDefaultVariantOnly` | Yes ✓ | Pass | — | Unit |
| PP-08 | Start Production requires the current submitted version | `StartChapterProductionTests` → `ExpectedSubmittedVersionMatchesCurrent…`, `ExpectedSubmittedVersionOutdated…`, `MissingExpectedVersion_ReturnsValidation_WithoutStartingProduction` | Yes ✓ | Pass. Missing or empty IDs return validation errors, and outdated IDs return a conflict before writes. | — | Unit |
| PP-09 | Bible changed since submit → 409 with blockers | `StartChapterProductionTests` → `BibleChangedSinceSubmit_Returns409…`, `BibleBlockers_Return409WithStructuredBlockerList` | Yes ✓ | Pass | — | Unit |
| PP-10 | A failure at Gate 1 rolls everything back | `StartChapterProductionTests` → `AssignmentStepFailure_LeavesAllGate1ChangesRolledBack` | Yes ✓ | Pass (InMemory) | A Postgres-level concurrent start | Integration (Postgres) |

## Artwork (AR)

| ID | Scenario | Existing test | Executed? | Actual result | Missing coverage | Level |
|---|---|---|---|---|---|---|
| AR-01 | Pencil is reviewed per page, with a revision loop | `Application/TaskGrid/TaskGridHandlerTests.cs:785` → `RequestChanges_BySelfForbidden_ByEditorReturnsToRework_ThenRestartable` | Yes ✓ | Pass | — | Unit |
| AR-02 | Pencil approval unlocks Ink and Letter in parallel | `TaskGridHandlerTests.cs:617` → `Flow_PencilApproved_OpensInkAndLetteringInParallel_ColorWaitsForInk` | Yes ✓ | Pass | — | Unit |
| AR-03 | Only an Editor approves Pencil (target) | `TaskGridHandlerTests.cs:742` → `Approve_GatedStage_SelfApprovalForbidden_EditorApproves_LotCompletes` | Yes ✓ | Pass, but a Producer is also allowed by the attribute | A test that a Producer is rejected, once BC-02 is decided | API filter + unit |
| AR-04 | Monochrome skips Color | `Domain/StageTaskTests.cs:63` → `Prerequisites_DisabledColor_IsSkipped…`; `:43` `SiblingBranchEnds…SkipsDisabledColor` | Yes ✓ | Pass | `SeriesPipelineFactory` behaviour when the format contains "MANGA" | Unit |
| AR-05 | Ink and Color do not depend on lettering | `Domain/StageTaskTests.cs:26` → `Prerequisites_InkAndLetteringBranchAfterPencil_ReviewWaitsForBothBranchEnds` | Yes ✓ | Pass | — | Unit |
| AR-06 | Approving several cells at once groups the notifications | `TaskGridHandlerTests` → `ApproveMany_ApprovesAll_GroupsApprovedNotification` | Yes ✓ | Pass. The old assertion matched `Color (2 ô)`, and the grouped notification now says `2 trang Color đã duyệt`. Commit `b81e9c07` updated the assertion. | — | Unit |
| AR-07 | Whole-page artwork version numbers are unique | — | — | Not enforced: `AreNullsDistinct` (`AssetConfigurations.cs:52-53`) | Missing | Integration (Postgres unique index) |
| AR-08 | An artwork upload keeps lettering and flags the balloon-fit check | `TaskGridHandlerTests.cs:1008` → `Approve_PageWithPendingBalloonCheck_IsConflict_UntilAcknowledged`; `Infrastructure/Exports/SkiaPageLetteringCompositorTests.cs` | Yes ✓ / No | Pass / not run | An explicit "lettering stream unchanged after upload" test | Unit |

## Original lettering (LT)

| ID | Scenario | Existing test | Executed? | Actual result | Missing coverage | Level |
|---|---|---|---|---|---|---|
| LT-01 | The Letter cell starts only after Pencil is approved | `TaskGridHandlerTests.cs:617` | Yes ✓ | Pass | — | Unit |
| LT-02 | Letter approval waits for the sibling Ink/Color submission | `Domain/StageTaskTests.cs:26` and `TaskGridRules`; `Application/Progress/LetteringGateAndSeriesProgressTests.cs` | Yes ✓ / No | Pass / not run | — | Unit |
| LT-03 | A Lettering-layer change request goes to the Letter cell | `TaskGridHandlerTests.cs:1439` → `RequestChanges_LetteringLayer_RoutesToLetteringCell_AndBlocksApproveUntilLettererResubmits` | Yes ✓ | Pass | — | Unit |
| LT-04 | The Original needs no translation to complete | `Application/Chapters/ChapterPublishFlowTests.cs` (approve and publish without translated editions) | Yes ✓ | Pass | — | Unit |
| LT-05 | Original lettering uses no translation quota | — | — | Not applicable (no quota exists) | Add with IMP-5.2 | Unit |
| LT-06 | A Letterer edits an approved Original page → back to review, with notifications (target) | — | — | Code blocks the edit (`WorkScopeGuard.cs:87-93`) | Missing; depends on BC-03 | Unit |
| LT-07 | A Producer edit after Letter approval invalidates the approval | — | — | Code does not invalidate | Missing | Unit |
| LT-08 | BR-31: an Artist holds the Letter cell | `TaskGridHandlerTests` → `AssignLots_ArtistCanHoldLettering_BR31`, `Submit_ArtistLetteringCell_DoesNotRequireArtwork_BR31` | Yes ✓ | Pass | — | Unit |

## Translation / editions (TR)

| ID | Scenario | Existing test | Executed? | Actual result | Missing coverage | Level |
|---|---|---|---|---|---|---|
| TR-01 | Only a Producer opens an edition; Admin cannot | `Application/Chapters/EditionBranchTests.cs` → `Open_ByNonProducer_IsForbidden`, `PlatformAdmin_CannotOpenEdition_OrChangeAssignee` | Yes ✓ | Pass | Through the real filter | Unit + API |
| TR-02 | An edition is unique by chapter and language | DB `uq_chapter_edition` | — | The unique constraint protects edition identity. | Read-only GET behavior stays optional under IMP-4.4. | Integration |
| TR-03 | An edition opens once Pencil is approved on all pages | `EditionBranchTests` → `Open_NeedsOnlyFirstArtistStageApproved_DetectedByOrderNotName…`, `Open_WhenChapterInPreProduction_IsConflict` | Yes ✓ | Pass | — | Unit |
| TR-04 | Only the assigned translator writes; the Producer is denied | `EditionBranchTests.cs:304` → `Upsert_OnlyAssignee_CanWrite_ProducerAndOtherLettererAreForbidden`; `AssignPages_*` (4) | Yes ✓ | Pass | — | Unit |
| TR-05 | A submission records its page stream version and translation-layer fingerprint | `PageTranslationReviewTests` → `SubmitPage_WhenSourceTextChanged_StillSubmits_BecauseTranslationIsIndependent` | Yes ✓ | Pass. New submissions record both values. Earlier records allow null metadata. | — | Unit |
| TR-06 | A source change warns, and a changed translation layer requires resubmission | `PageTranslationReviewTests` → `Review_RejectsLayerChangedAfterSubmit_ButAllowsOriginalChange` | Yes ✓ | Pass at page review and bulk edition review. The Original warning follows BC-01. | — | Unit |
| TR-07 | Editing an approved page demotes it and notifies Producer and Editor | `PageTranslationReviewTests.cs:814` → `Letterer_EditOnApprovedPage_DemotesToInProgress_AndNotifiesProducerAndEditorOnce`; `:757` version conflict does not demote | Yes ✓ | Pass | — | Unit |
| TR-08 | Machine-translation output is a suggestion that the assigned translator accepts | `PageTranslationReviewTests` → `AutoTranslate_OnlyAssignedLettererCanSuggestAndAccept` | Yes ✓ | Pass | — | Unit |
| TR-09 | Quota is metered per provider unit | `TranslationOrchestratorTests`, `TranslationGovernancePostgresTests` | Yes ✓ | Unit tests pass. TASK-10.13 records the PostgreSQL verification. | — | Unit + integration |
| TR-10 | A provider failure is an explicit error; manual fallback still works | `Infrastructure/Services/LibreTranslateServiceTests.cs:65,84,100`; FE `services/translation.service.test.ts` | Yes ✓ | Pass. The current behaviour returns the source text with `isFallback`. | Explicit error plus a no-charge test | Unit |
| TR-11 | A retry is deduplicated and an invalid batch is rejected before settlement | `TranslationOrchestratorTests` → `TransientPrimaryFailure_RetriesWithSameRequestId`, `DuplicateReservation_NeverCallsProvider`, `InvalidBatch_DoesNotReturnOrChargeAnyElements` | Yes ✓ | Pass | — | Unit |
| TR-12 | Exhausted quota falls back where configured and leaves manual editing available | `TranslationOrchestratorTests` → `ExhaustedTokenQuota_FallsBackToCharactersOrReturnsQuotaExceeded`. TASK-10.11 records the manual editing checks. | Yes ✓ | Pass | — | Unit + FE |

## Review / revision (RV)

| ID | Scenario | Existing test | Executed? | Actual result | Missing coverage | Level |
|---|---|---|---|---|---|---|
| RV-01 | Canon: Editor confirms; the submitter cannot confirm their own work | `Application/Bible/BibleWorkflowSafeguardsTests.cs` (11), `ConfirmBibleEntryRevisionHookTests` (2); `BibleConceptVersioningAndConfirmTests` | Yes ✓ / No | Pass / not run | — | Unit |
| RV-02 | Canon locked → immutable; a new Era does not affect locked ones | `VariantScopedBibleVersioningTests`, `CancelReplacementRevisionTests` | No | — | — | Unit |
| RV-03 | Several active change requests on one page | `TaskGridHandlerTests.cs:1404` → `RequestChanges_TwoPanels_CreatesTwoChangeRequests_ThenResubmitResolves_AndApproveVerifies` | Yes ✓ | Pass | — | Unit |
| RV-04 | Objection and keep flow on a change request | `Application/Assignments/ChangeRequestDisputeTests.cs` (10) | Yes ✓ | Pass | — | Unit |
| RV-05 | Reopen invalidation stays scoped to the page and panel | `TaskGridHandlerTests.cs:1025` → `Reopen_WithPanels_FlagsThosePanels_OnCellAndSamePageDownstream`; `:895` | Yes ✓ | Pass | — | Unit |
| RV-06 | A localized fix never resets the chapter | `PageTranslationReviewTests` (edition rework stays per page) | Yes ✓ | Pass | — | Unit |
| RV-07 | Published snapshots are never overwritten | `ChapterPublishFlowTests.cs:356` → `Approve_ShouldCreateSnapshot_AndReapproveAppendsNewOne_KeepingOldUnchanged`; `:326` `Reopen_AfterPublished_ShouldConflict` | Yes ✓ | Pass | — | Unit |
| RV-08 | Comments are advisory; change requests block | `StartChapterProductionTests:232`; `ChapterPublishFlowTests.cs:195` → `Approve_WhenChangeRequestStillOpen_ShouldConflict` | Yes ✓ | Pass | `ConvertPageCommentToRework` test not run | Unit |
| RV-09 | Two concurrent chapter approvals → one succeeds, the other gets 409 | `Application/Chapters/ContentConcurrencyTests.cs` (5, other content) | Yes ✓ | Pass, but these tests do not cover chapter approve | Missing (INT-1) | Integration (Postgres) |

## Handover / publish (HP)

| ID | Scenario | Existing test | Executed? | Actual result | Missing coverage | Level |
|---|---|---|---|---|---|---|
| HP-01 | Handover requires an approved chapter or edition | `ChapterPublishFlowTests` → `HandOff_*`, `EditionHandoverTests` → `HP01_HandOver_ApprovedTranslation_WithoutOriginalHandoff_NotifiesPublisher` | Yes ✓ | Pass | — | Unit |
| HP-02 | Edition handover is idempotent | `EditionHandoverTests` → `HP02_HandOver_Repeat_IsIdempotent` | Yes ✓ | Pass | — | Unit |
| HP-03 | Producer snapshots the translation layer approved by the Editor | `PageTranslationReviewTests` → `ApproveEdition_OnlySnapshotsTheApprovedTranslation` | Yes ✓ | Pass. A changed translation layer returns a conflict before the snapshot is saved. | — | Unit |
| HP-04 | Producer handover checks edition approval and page completeness | `EditionHandoverTests` → `HP03_HandOver_WhenEditionNotApproved_Conflict`, `HP03_HandOver_WhenPageNotApproved_Conflict`, `HP03_HandOver_AfterReopenChapter_NeedsReapproval` | Yes ✓ | Pass | — | Unit |
| HP-05 | Publisher sends a specific edition back with a reason | `EditionHandoverTests` → `HP05_SendBack_RequiresReason`, `HP05_SendBack_OnlyChosenEdition_NotifiesProducer_AndBlocksPublish` | Yes ✓ | Pass | — | Unit |
| HP-06 | A translated edition requires its own handover before publication | `ChapterPublishFlowTests` → `PublishEditionById_TranslationRequiresItsOwnHandover` | Yes ✓ | Pass | — | Unit |
| HP-07 | Pricing must be configured before publish; publish is per edition | `PublishEditionById_WithoutMonetizationConfigured_ShouldConflict_D4`; `Application/Publisher/*`; FE `PublisherChapterManageView.test.tsx`, `chapterPublish.service.test.ts` | Yes ✓ | Pass | Concurrent publish (no token) | Unit + FE |
| HP-08 | Readers see only published editions | `Application/Catalog/LanguageEditionsAndInsightsTests.cs:91,235` → `TranslationEdition_IsAvailableOnlyWhenPublished`, `UnpublishedTranslationEdition_ReturnsEditionNotPublished_NoFallbackToVi`; FE `UnlockEditionModal.test.tsx` | Yes ✓ | Pass | Mobile fallback language | Unit + mobile widget |

## Security (SEC)

| ID | Scenario | Existing test | Executed? | Actual result | Missing coverage | Level |
|---|---|---|---|---|---|---|
| SEC-01 | Bible endpoints require the declared Series role | `SeriesRoleGateFilterTests` → `ProducerAndOwner_WithoutSeriesRole_AreForbidden_OnEndpointsNotListingProducer` | Yes ✓ | Pass at the filter and authorization service. | — | API filter |
| SEC-02 | Supersede rejects a `ChapterId` from another Series without writing | `BibleHandlerRoleAndChapterGuardTests` → `Supersede_WithChapterOfAnotherSeries_IsNotFound_AndWritesNoBindingOrRevision` | Yes ✓ | Pass | — | Unit |
| SEC-03 | Machine translation requires the assigned translator | `PageTranslationReviewTests` → `AutoTranslate_OnlyAssignedLettererCanSuggestAndAccept` | Yes ✓ | Pass | — | Unit |
| SEC-04 | Publication endpoints require the Publisher grant for the selected Studio | `RequireWorkspaceRoleFilterTests` → `OnActionExecutionAsync_WhenPublisherWithoutStudioGrant_ShouldReturnForbidden`, `StudioPublisherMembershipTests` | Yes ✓ | Pass | — | API filter + unit |
| SEC-05 | Artwork upload rejects foreign pages or pipeline stages | `ArtworkUploadTests` → `Upload_ToAPageOfAnotherChapter_IsNotFound`, `Upload_SeriesWithoutPipeline_IsConflict_AndNeverBorrowsAnotherSeriesStage`, `Upload_ForPanelOfAnotherPage_IsNotFound` | Yes ✓ | Pass | — | Unit |
| SEC-06 | Admin is kept out of studio writes | `API/RequireWorkspaceRoleAdminTests.cs`; `EditionBranchTests` → `PlatformAdmin_CannotOpenEdition_OrChangeAssignee` | No / Yes ✓ | — / Pass | — | API |

## FE tests executed (11 files, 70 tests, all passed)

| Area | Test files |
|---|---|
| Editions | `shared/features/language-edition/languageEdition.test.tsx`, `shared/features/language-edition/EditionPageAssignment.test.tsx` |
| Services | `services/chapter-edition.reviewEdition.test.ts`, `services/chapterPublish.service.test.ts`, `services/translation.service.test.ts` |
| Editor | `roles/editor/views/production/TranslationsTab.test.tsx` |
| Letterer | `roles/letterer/hooks/useTranslationDesk.test.tsx`, `roles/letterer/views/LettererDeskView.test.tsx`, `roles/letterer/views/production/LettererLocTab.test.tsx` |
| Publisher | `roles/publisher/views/PublisherChapterManageView.test.tsx` |
| Reader | `roles/reader/components/UnlockEditionModal.test.tsx` |

## Not run in this audit (deliberately)

- **Postgres integration tests.** `Integration/BibleWorkflowPostgresIntegrationTests.cs` needs a database, and the Postgres MCP connection had failed.
- **Full suites.** Not run in BE, FE or mobile, per project rule.
- **`npm run i18n:check`.** Not run, per instruction.
- **Mobile tests.** Not run (mobile is read-only here; the only finding is the fallback language).
