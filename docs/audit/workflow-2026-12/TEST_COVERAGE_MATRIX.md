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
| PP-04 | A Crowd entity is exempt from the Canon Lock at Gate 1 | `Application/Chapters/ChapterReadinessTests.cs` → `GetChapterReadiness_NonVisualAndCrowdEntries_DoNotBlockGate1`; `ChapterCastGateTests` → `SubmitScript_WhenDraftStubMarkedAsCrowd_Passes`; `Application/Bible/SetBibleEntryCrowdTests.cs` | Yes ✓ | Pass | Which roles may toggle Crowd (BC-06) | Unit |
| PP-05 | A script with no Bible references (empty set) can start | — | — | — | No test | Unit (`ChapterCastGate`) |
| PP-06 | A binding to a superseded-but-locked revision is blocked (target) | — | — | Code passes it (`ChapterCastGate.cs:213`) | Missing; add with IMP-1.1 | Unit |
| PP-07 | A null binding does not fall back to an Era that was not chosen | — | — | Code falls back (`:168-177`) | Missing | Unit |
| PP-08 | Start Production rejects a stale submitted version | `StartChapterProductionTests` → `ExpectedSubmittedVersionOutdated…`, `NullExpectedVersion_KeepsLegacyBehaviour…` | Yes ✓ | Pass. A null version skips the check, which is the legacy path. | A required-field test once IMP-1.3 lands | Unit |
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
| AR-06 | Approving several cells at once groups the notifications | `TaskGridHandlerTests.cs:370` → `ApproveMany_ApprovesAll_GroupsApprovedNotification` | **Yes ✗** | **Fails.** The approvals succeed, but no grouped `"Color…"` `AssignmentApproved` notification is produced. Cause not established. | Fix or update (IMP-3.1) | Unit |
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
| TR-02 | No duplicate edition; nothing auto-opened | DB `uq_chapter_edition`; no test | — | — | A test that a GET does not create rows (IMP-4.4) | Integration |
| TR-03 | An edition opens once Pencil is approved on all pages | `EditionBranchTests` → `Open_NeedsOnlyFirstArtistStageApproved_DetectedByOrderNotName…`, `Open_WhenChapterInPreProduction_IsConflict` | Yes ✓ | Pass | — | Unit |
| TR-04 | Only the assigned translator writes; the Producer is denied | `EditionBranchTests.cs:304` → `Upsert_OnlyAssignee_CanWrite_ProducerAndOtherLettererAreForbidden`; `AssignPages_*` (4) | Yes ✓ | Pass | — | Unit |
| TR-05 | The translation references the source version | — | — | No version exists | Missing (IMP-4.1) | Unit |
| TR-06 | A source change flags translations as stale | `PageTranslationReviewTests.cs:208` → `SubmitPage_WhenSourceTextChanged_StillSubmits_BecauseTranslationIsIndependent`; `:433` `UpdateElementText_WhenPageApproved_KeepsTranslationApproved_200` | Yes ✓ | Pass. The tests assert the **non-blocking** rule, which conflicts with the target (BC-01). | A blocking test, if BC-01 decides stale must block | Unit |
| TR-07 | Editing an approved page demotes it and notifies Producer and Editor | `PageTranslationReviewTests.cs:814` → `Letterer_EditOnApprovedPage_DemotesToInProgress_AndNotifiesProducerAndEditorOnce`; `:757` version conflict does not demote | Yes ✓ | Pass | — | Unit |
| TR-08 | Machine-translation output is an AiSuggestion that must be accepted | — | — | Not implemented | Missing (IMP-5.3) | Unit + FE |
| TR-09 | Quota is metered per provider unit | — | — | Not implemented | Missing (IMP-5.2) | Unit |
| TR-10 | A provider failure is an explicit error; manual fallback still works | `Infrastructure/Services/LibreTranslateServiceTests.cs:65,84,100`; FE `services/translation.service.test.ts` | Yes ✓ | Pass. The current behaviour returns the source text with `isFallback`. | Explicit error plus a no-charge test | Unit |
| TR-11 | A retry is deduplicated and partial failure is reported | — | — | — | Missing | Unit |
| TR-12 | Exhaustion keeps existing translations and still allows original lettering | — | — | — | Missing | Integration |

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
| HP-01 | Handover requires an approved chapter or edition | `ChapterPublishFlowTests` → `HandOff_*` (5) | Yes ✓ | Pass (chapter-level) | Per-edition handover (IMP-6.1) | Unit |
| HP-02 | Handover is idempotent | `HandOff_*` (a repeat call → 409) | Yes ✓ | Pass, asserting 409. Target: idempotent. | Change the assertion when IMP-6.1 lands | Unit |
| HP-03 | Approval matches the current revision | — | — | — | Missing (IMP-4.2) | Unit |
| HP-04 | Producer completeness check before handover | — | — | — | Missing | Unit |
| HP-05 | Publisher sends an incomplete handover back | `ChapterPublishFlowTests.cs:306` → `Reopen_ByPublisher_ShouldReturnForbidden` | Yes ✓ | Pass (no send-back exists) | Missing (IMP-6.2) | Unit |
| HP-06 | A translated edition cannot be published before handover | `ChapterPublishFlowTests` → `Publish_BeforeHandOff_ShouldConflict` (original only) | Yes ✓ | Pass for the Original. **No test for translations, and the code allows it.** | Missing (IMP-6.3) | Unit |
| HP-07 | Pricing must be configured before publish; publish is per edition | `PublishEditionById_WithoutMonetizationConfigured_ShouldConflict_D4`; `Application/Publisher/*`; FE `PublisherChapterManageView.test.tsx`, `chapterPublish.service.test.ts` | Yes ✓ | Pass | Concurrent publish (no token) | Unit + FE |
| HP-08 | Readers see only published editions | `Application/Catalog/LanguageEditionsAndInsightsTests.cs:91,235` → `TranslationEdition_IsAvailableOnlyWhenPublished`, `UnpublishedTranslationEdition_ReturnsEditionNotPublished_NoFallbackToVi`; FE `UnlockEditionModal.test.tsx` | Yes ✓ | Pass | Mobile fallback language | Unit + mobile widget |

## Security (SEC)

| ID | Scenario | Existing test | Executed? | Actual result | Missing coverage | Level |
|---|---|---|---|---|---|---|
| SEC-01 | A Producer cannot call Editor-only or Writer-only Bible endpoints | `API/BibleControllerPermissionTests.cs:30` (13 tests) | Yes ✓ | Pass, but these tests **only reflect over the attribute**. The runtime bypass is not covered (`HasSeriesRoleAsync:185-186`). | A filter + service test with a real Producer | API integration |
| SEC-02 | Supersede `ChapterId` from another series → 404 | — | — | Code writes the binding | Missing (IMP-0.2) | Unit |
| SEC-03 | Machine translation is denied to readers and non-translators | `API/TranslationsControllerTests.cs` (validation only) | Yes ✓ | Pass. No role test exists, because the endpoint has no role check. | Missing (IMP-0.3) | API |
| SEC-04 | A Publisher from another studio cannot publish or price | `ChapterPublishFlowTests` → `EditionPublishAndScheduleEndpoints_MustBePublisherOnly` | Yes ✓ | Pass (role only, no scope) | Missing scope test (IMP-0.4) | API |
| SEC-05 | Tampered ids from another chapter or series are rejected | `AssignmentTests.ChangeRequests.cs:472` → `ChangeRequestOfAnotherChapter_IsNotFound…`; `Application/Bible/BibleEntryScopeTests`; `ChapterPublishFlowTests.cs:407` → `GetSnapshot_FromAnotherChapter_ShouldBeNotFound` | No / No / Yes ✓ | — / — / Pass | The upload-stage fallback (`UploadArtworkCommand.cs:102-108`) | Unit |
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
