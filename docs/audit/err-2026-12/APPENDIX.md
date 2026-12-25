# Phụ lục ERR: danh sách vị trí ở FE

Quét bằng script trên `panelforge-fe` nhánh `trungkien`, commit `f88a1d10`, bỏ file test. Đường dẫn tính từ `src/`, số là dòng. Danh sách là kết quả quét thô: vị trí nào đã đọc mã và coi là lỗi thì nằm trong [REPORT.md](REPORT.md). Phần còn lại chưa được phân loại từng dòng.

## A. Chỗ đọc `err.message` trực tiếp (362)

**Chung: account** (6)

- `shared/features/account/ChangePasswordModal.tsx`: 74, 127
- `shared/features/account/TwoFactorSetupModal.tsx`: 148, 204, 228, 275

**Chung: ai-agents** (6)

- `shared/features/ai-agents/AiAssistPanel.tsx`: 1050
- `shared/features/ai-agents/AiImageUsagePanel.tsx`: 151
- `shared/features/ai-agents/AiVersionGraphModal.tsx`: 200, 221
- `shared/features/ai-agents/PublisherMetadataModal.tsx`: 25, 25

**Chung: chapter-reader** (3)

- `shared/features/chapter-reader/ChapterReaderView.tsx`: 121, 287, 335

**Chung: collaboration** (3)

- `shared/features/collaboration/BibleReferenceDrawer.tsx`: 86, 118
- `shared/features/collaboration/collaborationRules.ts`: 245

**Chung: components** (2)

- `shared/components/ErrorBoundary.tsx`: 60
- `shared/components/WorkspaceCoverPickerDialog.tsx`: 115

**Chung: language-edition** (11)

- `shared/features/language-edition/AssignTranslationButton.tsx`: 120
- `shared/features/language-edition/ChapterLanguageEditions.tsx`: 99, 137, 151, 209
- `shared/features/language-edition/EditionPageAssignment.tsx`: 115
- `shared/features/language-edition/TranslationDeskView.tsx`: 303, 438, 458, 472, 483

**Chung: lettering** (23)

- `shared/features/lettering/LetteringAiShorten.tsx`: 71, 103
- `shared/features/lettering/LetteringScriptPanel.tsx`: 215, 248, 331
- `shared/features/lettering/useKeepOutZones.ts`: 199
- `shared/features/lettering/useLetteringBalloons.ts`: 305, 314, 322, 322, 322, 434, 667, 675, 742, 827, 864, 917, 960, 1277, 1410, 1451
- `shared/features/lettering/useLetteringDesk.ts`: 275

**Chung: modals** (9)

- `shared/modals/ChapterReaderModal.tsx`: 139
- `shared/modals/ChapterReviewsModal.tsx`: 53
- `shared/modals/PreviewLinksModal.tsx`: 99, 99, 114, 114, 288
- `shared/modals/StartProductionModal.tsx`: 165, 320

**Chung: needs-you** (1)

- `shared/features/needs-you/NeedsYouPanel.tsx`: 404

**Chung: production** (5)

- `shared/features/production/ChapterReviewBar.tsx`: 130
- `shared/features/production/ContributorChapterFrame.tsx`: 52
- `shared/features/production/ReadTab.tsx`: 459, 500
- `shared/features/production/stageTaskSubmit.ts`: 36

**Chung: production-workspace** (1)

- `shared/features/production-workspace/useChapterProductionHub.ts`: 164

**Chung: provenance** (7)

- `shared/features/provenance/ChapterProvenanceModal.tsx`: 196, 210, 237, 460
- `shared/features/provenance/PageHistoryPanel.tsx`: 70, 85, 120

**Chung: script-list** (2)

- `shared/features/script-list/CreateChapterModal.tsx`: 89
- `shared/features/script-list/RenumberChapterModal.tsx`: 88

**Chung: script-pool** (1)

- `shared/features/script-pool/ScriptPoolView.tsx`: 111

**Chung: script-review** (3)

- `shared/features/script-review/SubmittedScriptReview.tsx`: 73, 73, 705

**Chung: script-versions** (3)

- `shared/features/script-versions/ScriptVersionDiff.tsx`: 81, 100, 113

**Chung: series-bible** (34)

- `shared/features/series-bible/AddEntityModal.tsx`: 111
- `shared/features/series-bible/BibleArtistAssignments.tsx`: 40
- `shared/features/series-bible/BibleDesignAssignment.tsx`: 210
- `shared/features/series-bible/BibleEntityDetailModal.tsx`: 183, 914, 940, 967, 1333
- `shared/features/series-bible/BibleGlossaryPanel.tsx`: 95, 161, 167, 195
- `shared/features/series-bible/BibleStubAiDraftSection.tsx`: 50, 86
- `shared/features/series-bible/PanelModelSheetBlock.tsx`: 48, 81
- `shared/features/series-bible/SeriesBibleView.tsx`: 570, 606, 688, 911, 912, 913, 914, 915, 922, 927, 955, 997, 1085, 1128, 1172, 1195, 1211, 2561

**Chung: series-collaboration** (7)

- `shared/features/series-collaboration/CollaborationInboxPanel.tsx`: 100, 195, 215
- `shared/features/series-collaboration/MyCollaborationsPanel.tsx`: 44
- `shared/features/series-collaboration/ProposeCollaborationDialog.tsx`: 96
- `shared/features/series-collaboration/StudioChaptersTable.tsx`: 33, 58

**Chung: series-header** (2)

- `shared/features/series-header/EditSeriesBasicsDialog.tsx`: 54, 68

**Chung: series-identity** (1)

- `shared/features/series-identity/SeriesImagePickerDialog.tsx`: 352

**Chung: series-reader** (7)

- `shared/features/series-reader/SeriesReaderView.tsx`: 246, 661, 675, 689, 723, 751
- `shared/features/series-reader/useChapterPagesLoader.ts`: 390

**Chung: story** (1)

- `shared/features/story/SummaryDialog.tsx`: 70

**Chung: task-board** (5)

- `shared/features/task-board/TaskAssignForm.tsx`: 184, 187
- `shared/features/task-board/TaskBoard.tsx`: 173, 583
- `shared/features/task-board/useTaskBoardData.ts`: 43

**Chung: views** (25)

- `shared/views/MyWorkHubView.tsx`: 395, 401
- `shared/views/NotificationCenterView.tsx`: 574
- `shared/views/StudioOverviewView.tsx`: 394, 456, 485, 503, 587, 620, 651, 668, 716, 749
- `shared/views/StudioResourcesView.tsx`: 102, 267, 376
- `shared/views/TopUpPlansCard.tsx`: 44
- `shared/views/UserProfileView.tsx`: 82, 82
- `shared/views/WorkspaceListView.tsx`: 178, 199, 501
- `shared/views/studio-overview/ChapterDueDateForm.tsx`: 42
- `shared/views/studio-overview/ContributorStudioOverview.tsx`: 216
- `shared/views/studio-overview/CreatePersonalSeriesModal.tsx`: 39

**Vai admin** (51)

- `roles/admin/views/AdminAuditLogView.tsx`: 202
- `roles/admin/views/AdminDashboardView.tsx`: 122
- `roles/admin/views/AdminSalesView.tsx`: 119, 131, 143, 180, 193, 219, 237
- `roles/admin/views/AdminStorageUsageView.tsx`: 37, 54, 73
- `roles/admin/views/AdminStudioRevenueView.tsx`: 146, 207
- `roles/admin/views/AdminUserManagementView.tsx`: 97
- `roles/admin/views/components/AdminCreateUserModal.tsx`: 177
- `roles/admin/views/components/SalesCharts.tsx`: 102
- `roles/admin/views/components/StudioPlansCard.tsx`: 92, 184
- `roles/admin/views/modules/EmailDeliveryLogCard.tsx`: 249
- `roles/admin/views/modules/EmailSettingsHistoryCard.tsx`: 36, 48
- `roles/admin/views/modules/EmailSettingsView.tsx`: 89, 99, 151
- `roles/admin/views/modules/EmailTemplatesCard.tsx`: 104, 112, 364
- `roles/admin/views/modules/SessionPolicySettings.tsx`: 151, 224
- `roles/admin/views/modules/StorageReconcileCard.tsx`: 38, 53
- `roles/admin/views/modules/ai-config/AiProvidersPanel.tsx`: 211, 224, 241
- `roles/admin/views/modules/ai-config/AiRoutesPanel.tsx`: 98, 121
- `roles/admin/views/modules/ai-config/AiUsageReportsPanel.tsx`: 144
- `roles/admin/views/modules/details/AdminStudioDetailView.tsx`: 47
- `roles/admin/views/modules/details/AdminUserDetailView.tsx`: 77, 110, 123, 151
- `roles/admin/views/modules/details/EmailVerificationCard.tsx`: 30, 40
- `roles/admin/views/modules/details/SystemHealthView.tsx`: 134
- `roles/admin/views/modules/resources/ResourcePolicyPanel.tsx`: 49, 124
- `roles/admin/views/modules/resources/ResourcesView.tsx`: 55
- `roles/admin/views/modules/resources/UploadLimitsPanel.tsx`: 42, 105

**Vai artist** (15)

- `roles/artist/components/BibleModelSheetStudio.tsx`: 144, 144
- `roles/artist/components/artistAiPageMessages.ts`: 594, 606
- `roles/artist/components/desk/ArtworkVersionStrip.tsx`: 205
- `roles/artist/views/ArtistChapterSelectionView.tsx`: 90
- `roles/artist/views/ArtistDeskView.tsx`: 939, 960, 1014, 1563, 2498, 2753, 2917, 3057, 3837

**Vai editor** (9)

- `roles/editor/views/production/TranslationsTab.tsx`: 48, 48
- `roles/editor/views/scroll-review/ChapterAiMarksModal.tsx`: 25, 74, 100, 121
- `roles/editor/views/series/BibleEntryReviewPanel.tsx`: 164, 165
- `roles/editor/views/series/BibleProductionTable.tsx`: 101

**Vai guest** (9)

- `roles/guest/views/LoginPage.tsx`: 158, 196, 221, 269, 291
- `roles/guest/views/RegisterPage.tsx`: 217, 244, 263, 285

**Vai letterer** (12)

- `roles/letterer/components/LettererChangeRequestList.tsx`: 70, 71
- `roles/letterer/components/SfxAiSuggest.tsx`: 30
- `roles/letterer/hooks/useTranslationDesk.ts`: 105, 107
- `roles/letterer/views/LettererChapterSelectionView.tsx`: 70
- `roles/letterer/views/LettererDeskView.tsx`: 57
- `roles/letterer/views/LettererTranslationMode.tsx`: 95, 714
- `roles/letterer/views/production/LettererLetterTab.tsx`: 25
- `roles/letterer/views/production/LettererLocTab.tsx`: 52
- `roles/letterer/views/production/LettererScriptTab.tsx`: 56

**Vai producer** (17)

- `roles/producer/components/ChapterExportPanel.tsx`: 48
- `roles/producer/modals/CreateWorkspaceModal.tsx`: 114
- `roles/producer/modals/InviteMemberModal.tsx`: 102
- `roles/producer/modals/SeriesMembersModal.tsx`: 174, 205, 291, 358
- `roles/producer/views/ChapterProductionView.tsx`: 616
- `roles/producer/views/SeriesOverviewView.tsx`: 238
- `roles/producer/views/StudioMembersView.tsx`: 266, 267, 321, 321
- `roles/producer/views/StudioSettingsView.tsx`: 151
- `roles/producer/views/chapter-production/PostProductionTab.tsx`: 118, 167
- `roles/producer/views/chapter-production/ScriptTab.tsx`: 46

**Vai publisher** (3)

- `roles/publisher/modals/PublishScheduleModal.tsx`: 205
- `roles/publisher/views/PublisherSeriesDetailView.tsx`: 169, 186

**Vai reader** (15)

- `roles/reader/components/UnlockEditionModal.tsx`: 55, 87
- `roles/reader/views/ReaderLibraryView.tsx`: 70, 84
- `roles/reader/views/ReaderNotificationsView.tsx`: 31, 51, 76
- `roles/reader/views/ReaderPricingView.tsx`: 82, 134
- `roles/reader/views/ReaderWalletView.tsx`: 145, 188, 242
- `roles/reader/views/SeriesDetailView.tsx`: 88, 117, 129

**Vai writer** (46)

- `roles/writer/components/script/NewEraForm.tsx`: 41
- `roles/writer/components/script/flow/ScreenplayFlowEditor.tsx`: 868
- `roles/writer/components/script/versions/ScriptVersionsDrawer.tsx`: 77, 87, 131, 137
- `roles/writer/views/ScriptChapterSelectionView.tsx`: 77
- `roles/writer/views/WriterPersonalSeriesView.tsx`: 256, 354
- `roles/writer/views/script-editor/PanelBeatControls.tsx`: 62
- `roles/writer/views/script-editor/ScriptStoryStrip.tsx`: 155, 178
- `roles/writer/views/script-editor/SubmitDraftEntries.tsx`: 65
- `roles/writer/views/script-editor/useChapterScriptInfo.ts`: 188
- `roles/writer/views/script-editor/useScriptCast.ts`: 125, 154
- `roles/writer/views/script-editor/useScriptComments.ts`: 121, 137, 199
- `roles/writer/views/script-editor/useScriptConsistency.ts`: 51, 68
- `roles/writer/views/script-editor/useScriptCopilot.ts`: 92, 142, 213
- `roles/writer/views/script-editor/useScriptSeries.ts`: 79
- `roles/writer/views/script-editor/useScriptVersions.ts`: 63
- `roles/writer/views/script-editor/useScriptWorkingCopy.ts`: 105, 261, 262, 274, 285, 286, 294, 384, 389, 405, 405, 458, 496, 609, 610, 612, 635, 636, 644, 675

**api** (2)

- `api/axiosClient.ts`: 191, 192

**lib** (2)

- `lib/api-error.ts`: 76, 77

**services** (13)

- `services/admin.service.ts`: 567, 638
- `services/aiAgents.service.ts`: 627
- `services/artwork.service.ts`: 93, 150
- `services/assignment.service.ts`: 102, 134
- `services/chapter-edition.service.ts`: 325
- `services/cookieHubConnection.ts`: 11
- `services/element.service.ts`: 259
- `services/offlineQueue.service.ts`: 190
- `services/page.service.ts`: 114, 134

## B. Khối catch rỗng (105)

Phần lớn là localStorage, clipboard, popover: bỏ qua được.

**App** (8)

- `App.tsx`: 297, 368, 393, 614, 645, 680, 1043, 1109

**Chung: account** (3)

- `shared/features/account/RecoveryCodesPanel.tsx`: 28
- `shared/features/account/TwoFactorSetupModal.tsx`: 191, 267

**Chung: ai-agents** (5)

- `shared/features/ai-agents/AiAssistPanel.tsx`: 319, 326, 404, 410, 481

**Chung: collaboration** (1)

- `shared/features/collaboration/NotificationBell.tsx`: 118

**Chung: lettering** (3)

- `shared/features/lettering/LetteringBalloonOverlay.tsx`: 106
- `shared/features/lettering/pageArtworks.ts`: 124
- `shared/features/lettering/useLetteringDesk.ts`: 97

**Chung: modals** (6)

- `shared/modals/AuditLogModal.tsx`: 72, 86
- `shared/modals/ChapterReaderModal.tsx`: 105
- `shared/modals/CommandPaletteModal.tsx`: 72, 84
- `shared/modals/ReviewHandoffModal.tsx`: 27

**Chung: script-review** (2)

- `shared/features/script-review/ScriptCommentCard.tsx`: 29
- `shared/features/script-review/reviewModel.ts`: 93

**Chung: series-bible** (12)

- `shared/features/series-bible/BibleEntityDetailModal.tsx`: 541, 553, 839, 995, 1049, 1058, 1375, 3373
- `shared/features/series-bible/SeriesBibleView.tsx`: 130, 196, 207
- `shared/features/series-bible/bibleRevisionPreview.ts`: 14

**Chung: ui** (4)

- `shared/ui/Toast.tsx`: 137, 145
- `shared/ui/dashboard/format.ts`: 169
- `shared/ui/dashboard/statusTokens.ts`: 460

**Chung: utils** (3)

- `shared/utils/compositePageRenderer.ts`: 461
- `shared/utils/tempBibleCodes.ts`: 109, 121

**Chung: views** (4)

- `shared/views/ReaderStatsView.tsx`: 46
- `shared/views/StudioOverviewView.tsx`: 369
- `shared/views/studio-overview/popoverMenu.ts`: 37, 48

**Vai artist** (13)

- `roles/artist/components/ArtistAiPageDrawer.tsx`: 192, 619
- `roles/artist/components/desk/ArtistCanvaSidebar.tsx`: 265
- `roles/artist/components/desk/ArtistScriptReader.tsx`: 266
- `roles/artist/utils/changeRequestLocation.ts`: 45
- `roles/artist/utils/splitPanel.ts`: 52
- `roles/artist/views/ArtistDeskView.tsx`: 488, 655, 737, 842, 860, 882, 2147

**Vai editor** (6)

- `roles/editor/hooks/stageTaskClaimSession.ts`: 197, 265
- `roles/editor/views/ChapterReviewView.tsx`: 250, 496
- `roles/editor/views/ReviewView.tsx`: 534
- `roles/editor/views/chapterReviewViewUtils.ts`: 137

**Vai guest** (2)

- `roles/guest/landing/pendingAction.ts`: 38, 57

**Vai producer** (4)

- `roles/producer/lib/chapterRead.ts`: 217
- `roles/producer/modals/SeriesMembersModal.tsx`: 78, 98
- `roles/producer/views/ProducerStudioOverview.tsx`: 166

**Vai publisher** (1)

- `roles/publisher/modals/PublishScheduleModal.tsx`: 86

**Vai reader** (4)

- `roles/reader/readerLanguage.ts`: 16
- `roles/reader/views/PublicPreviewView.tsx`: 108
- `roles/reader/views/ReaderWalletView.tsx`: 71
- `roles/reader/views/readerReadingState.ts`: 30

**Vai writer** (4)

- `roles/writer/components/script/flow/ScreenplayFlowEditor.tsx`: 735, 779, 835
- `roles/writer/views/script-editor/useChapterScriptInfo.ts`: 69

**app** (9)

- `app/AppShell.tsx`: 624, 722
- `app/AppShellSidebar.tsx`: 165, 176
- `app/FocusWorkspaceLayout.tsx`: 713
- `app/routes.tsx`: 693
- `app/studioSidebarArtwork.ts`: 30
- `app/useColorMode.ts`: 62
- `app/useSidebarTheme.ts`: 37

**lib** (4)

- `lib/i18n.tsx`: 93, 238
- `lib/localDraft.ts`: 14, 32

**services** (4)

- `services/aiImageDrafts.service.ts`: 352
- `services/auth.service.ts`: 237
- `services/notificationHub.service.ts`: 154
- `services/offlineQueue.service.ts`: 54

**types** (3)

- `types/pipeline.ts`: 1144
- `types/workspace.ts`: 97, 141

## C. Khối catch chỉ ghi console (25)

**App** (2)

- `App.tsx`: 217, 334

**Chung: lettering** (1)

- `shared/features/lettering/useLetteringBalloons.ts`: 178

**Chung: modals** (1)

- `shared/modals/CommandPaletteModal.tsx`: 108

**Chung: series-bible** (3)

- `shared/features/series-bible/SeriesBibleView.tsx`: 379, 797, 947

**Chung: views** (4)

- `shared/views/NotificationCenterView.tsx`: 290, 338
- `shared/views/UserProfileView.tsx`: 514, 559

**Vai admin** (1)

- `roles/admin/views/modules/ai-config/AiUsageReportsPanel.tsx`: 86

**Vai artist** (2)

- `roles/artist/views/ArtistDeskView.tsx`: 3587, 3728

**Vai editor** (2)

- `roles/editor/hooks/useStageTaskPageReview.ts`: 901, 1172

**Vai writer** (7)

- `roles/writer/views/script-editor/useChapterScriptInfo.ts`: 126, 154
- `roles/writer/views/script-editor/useScriptCast.ts`: 83, 320
- `roles/writer/views/script-editor/useScriptWorkingCopy.ts`: 101, 253, 603

**services** (2)

- `services/offlineQueue.service.ts`: 103, 285

## D. `.catch(() => null / [] / {})` (120)

**App** (2)

- `App.tsx`: 179, 580

**Chung: ai-agents** (1)

- `shared/features/ai-agents/AiVersionGraphModal.tsx`: 398

**Chung: chapter-reader** (10)

- `shared/features/chapter-reader/ChapterReaderView.tsx`: 78, 80, 85, 89, 100, 101
- `shared/features/chapter-reader/letteredPage.ts`: 17, 20, 21, 25

**Chung: collaboration** (8)

- `shared/features/collaboration/MyWorkView.tsx`: 201, 202, 223, 292
- `shared/features/collaboration/TaskGridWorkCards.tsx`: 129
- `shared/features/collaboration/notificationBadge.ts`: 212, 216, 319

**Chung: modals** (12)

- `shared/modals/ChapterReaderModal.tsx`: 108, 166, 194, 230, 233
- `shared/modals/PreviewLinksModal.tsx`: 274
- `shared/modals/StartProductionModal.tsx`: 144, 145, 146, 147, 268, 293

**Chung: series-bible** (1)

- `shared/features/series-bible/ProducerBibleLayout.tsx`: 224

**Chung: series-reader** (7)

- `shared/features/series-reader/SeriesReaderView.tsx`: 199, 205
- `shared/features/series-reader/useChapterPagesLoader.ts`: 278, 313, 332, 344, 410

**Chung: utils** (4)

- `shared/utils/compositePageRenderer.ts`: 333
- `shared/utils/stageArtworks.ts`: 130, 162, 189

**Chung: views** (2)

- `shared/views/MyWorkHubView.tsx`: 195
- `shared/views/NotificationCenterView.tsx`: 550

**Vai admin** (5)

- `roles/admin/views/AdminDashboardView.tsx`: 98, 99, 100, 101, 102

**Vai artist** (17)

- `roles/artist/components/ArtistAiPageDrawer.tsx`: 618
- `roles/artist/components/desk/ArtistDeskDialogs.tsx`: 129
- `roles/artist/views/ArtistChapterSelectionView.tsx`: 57
- `roles/artist/views/ArtistDeskView.tsx`: 175, 300, 309, 618, 782, 1076, 1300, 1413, 1436, 1467, 1528, 1545, 1691, 1731

**Vai editor** (15)

- `roles/editor/hooks/stageTaskClaimSession.ts`: 285
- `roles/editor/views/ChapterReviewView.tsx`: 302, 316, 332, 429, 534, 1344
- `roles/editor/views/ReviewView.tsx`: 211, 213, 263, 286, 300, 549
- `roles/editor/views/artwork-review/useSubmissionArtworks.ts`: 125, 238

**Vai letterer** (3)

- `roles/letterer/hooks/useTranslationDesk.ts`: 265
- `roles/letterer/views/LettererChapterSelectionView.tsx`: 52, 64

**Vai producer** (1)

- `roles/producer/modals/SeriesMembersModal.tsx`: 109

**Vai publisher** (4)

- `roles/publisher/modals/PublishScheduleModal.tsx`: 77
- `roles/publisher/views/PublisherDeskView.tsx`: 153
- `roles/publisher/views/PublisherSeriesDetailView.tsx`: 130, 156

**Vai reader** (10)

- `roles/reader/components/CreatorPlansBanner.tsx`: 24
- `roles/reader/views/PublicPreviewView.tsx`: 210, 213
- `roles/reader/views/ReaderChapterView.tsx`: 216, 282, 311, 412, 559
- `roles/reader/views/ReaderWalletView.tsx`: 116, 265

**Vai writer** (11)

- `roles/writer/views/ScriptChapterSelectionView.tsx`: 66, 67
- `roles/writer/views/script-editor/useScriptComments.ts`: 76
- `roles/writer/views/script-editor/useScriptHeader.ts`: 97
- `roles/writer/views/script-editor/useScriptPages.ts`: 22
- `roles/writer/views/script-editor/useScriptReload.ts`: 226, 228, 265
- `roles/writer/views/script-editor/useScriptSeries.ts`: 34, 35, 42

**app** (1)

- `app/FocusWorkspaceLayout.tsx`: 750

**hooks** (2)

- `hooks/useReadHeartbeat.ts`: 68
- `hooks/useUploadLimit.ts`: 27

**services** (4)

- `services/artwork.service.ts`: 175
- `services/cookieHubConnection.ts`: 126, 174
- `services/notificationHub.service.ts`: 79

## E. Nơi dùng từng kiểu thông báo

### Alert dùng chung (359)

**Chung: account** (11)

- `shared/features/account/ChangePasswordModal.tsx`: 157, 163
- `shared/features/account/SecurityHistoryDialog.tsx`: 79
- `shared/features/account/SessionsDialog.tsx`: 79, 81, 87
- `shared/features/account/TwoFactorSetupModal.tsx`: 302, 436, 441, 600, 759

**Chung: ai-agents** (15)

- `shared/features/ai-agents/AgentOutputViews.tsx`: 223
- `shared/features/ai-agents/AiAssistPanel.tsx`: 1005, 1055, 1070, 1114, 1120, 1132, 1162, 1412, 1520, 1538
- `shared/features/ai-agents/AiImageUsagePanel.tsx`: 244
- `shared/features/ai-agents/AiVersionGraphModal.tsx`: 509, 516
- `shared/features/ai-agents/StepOutputView.tsx`: 226

**Chung: chapter-reader** (2)

- `shared/features/chapter-reader/ChapterReaderView.tsx`: 410, 762

**Chung: collaboration** (9)

- `shared/features/collaboration/ArtworkPanel.tsx`: 1037
- `shared/features/collaboration/BibleReferenceDrawer.tsx`: 261
- `shared/features/collaboration/ChangeRequestPanel.tsx`: 155
- `shared/features/collaboration/MyWorkView.tsx`: 789, 1442, 1512
- `shared/features/collaboration/ReopenStageTaskForm.tsx`: 248
- `shared/features/collaboration/TaskGridWorkCards.tsx`: 403, 865

**Chung: components** (2)

- `shared/components/WorkspaceCoverPickerDialog.tsx`: 270, 275

**Chung: contributor-series** (1)

- `shared/features/contributor-series/ContributorSeriesOverview.tsx`: 367

**Chung: language-edition** (10)

- `shared/features/language-edition/ChapterLanguageEditions.tsx`: 265, 483, 491, 551
- `shared/features/language-edition/EditionPageAssignment.tsx`: 152
- `shared/features/language-edition/TranslationDeskView.tsx`: 579, 582, 757, 899, 1021

**Chung: lettering** (1)

- `shared/features/lettering/LetteringPropertyPanel.tsx`: 202

**Chung: modals** (15)

- `shared/modals/ChapterReviewsModal.tsx`: 151
- `shared/modals/ElementConflictModal.tsx`: 72
- `shared/modals/PreviewLinksModal.tsx`: 397, 533, 710, 822, 903
- `shared/modals/ReviewHandoffModal.tsx`: 81
- `shared/modals/StartProductionModal.tsx`: 450, 456, 504, 514, 570, 617, 665

**Chung: page-comments** (1)

- `shared/features/page-comments/PageNotesSection.tsx`: 237

**Chung: payments** (2)

- `shared/features/payments/PaymentLedger.tsx`: 248, 250

**Chung: production** (14)

- `shared/features/production/ChapterHistoryDrawer.tsx`: 301
- `shared/features/production/ContributorChapterFrame.tsx`: 306, 444, 463, 477, 742
- `shared/features/production/ReadTab.tsx`: 627, 942, 1028, 1050, 1069, 1164, 1177, 1192

**Chung: provenance** (4)

- `shared/features/provenance/ChapterProvenanceModal.tsx`: 153, 762
- `shared/features/provenance/PageHistoryPanel.tsx`: 168, 173

**Chung: script-list** (2)

- `shared/features/script-list/RenumberChapterModal.tsx`: 131, 145

**Chung: script-pool** (3)

- `shared/features/script-pool/ScriptPoolView.tsx`: 93, 97, 111

**Chung: script-review** (8)

- `shared/features/script-review/ScriptCommentCard.tsx`: 354, 495
- `shared/features/script-review/SubmittedScriptReview.tsx`: 575, 585, 631, 703, 722, 867

**Chung: series-bible** (19)

- `shared/features/series-bible/AddEntityModal.tsx`: 318
- `shared/features/series-bible/AddRevisionModal.tsx`: 425, 429, 738, 889
- `shared/features/series-bible/BibleArtistAssignments.tsx`: 50
- `shared/features/series-bible/BibleDesignAssignment.tsx`: 242
- `shared/features/series-bible/BibleEntityDetailModal.tsx`: 303, 2242, 2248, 2252
- `shared/features/series-bible/BibleGlossaryPanel.tsx`: 312, 323
- `shared/features/series-bible/BibleOverviewToolbar.tsx`: 120
- `shared/features/series-bible/PanelModelSheetBlock.tsx`: 123, 334
- `shared/features/series-bible/ProducerBibleLayout.tsx`: 569, 668
- `shared/features/series-bible/SeriesBibleView.tsx`: 1468

**Chung: series-collaboration** (8)

- `shared/features/series-collaboration/CollaborationInboxPanel.tsx`: 100, 363, 364, 414
- `shared/features/series-collaboration/MyCollaborationsPanel.tsx`: 60
- `shared/features/series-collaboration/ProposeCollaborationDialog.tsx`: 135
- `shared/features/series-collaboration/StudioChaptersTable.tsx`: 49, 66

**Chung: series-crew** (1)

- `shared/features/series-crew/SeriesCrewList.tsx`: 70

**Chung: series-header** (1)

- `shared/features/series-header/EditSeriesBasicsDialog.tsx`: 104

**Chung: series-identity** (1)

- `shared/features/series-identity/SeriesImagePickerDialog.tsx`: 655

**Chung: series-reader** (2)

- `shared/features/series-reader/ReworkFromCommentModal.tsx`: 135
- `shared/features/series-reader/SeriesReaderView.tsx`: 880

**Chung: story** (22)

- `shared/features/story/ChapterStoryboardBoard.tsx`: 102, 115
- `shared/features/story/DueThreadsDialog.tsx`: 113
- `shared/features/story/LinkBoard.tsx`: 145, 157
- `shared/features/story/StoryActivity.tsx`: 251, 255, 256, 303, 304
- `shared/features/story/StoryDialog.tsx`: 122
- `shared/features/story/StoryFacts.tsx`: 161, 163, 165, 291
- `shared/features/story/StoryOutlineView.tsx`: 179, 185, 218, 231, 395
- `shared/features/story/SummaryDialog.tsx`: 124
- `shared/features/story/ThreadDialog.tsx`: 196

**Chung: task-board** (3)

- `shared/features/task-board/TaskBoard.tsx`: 527, 569
- `shared/features/task-board/TaskDetailDrawer.tsx`: 203

**Chung: ui** (2)

- `shared/ui/charts/TrendCard.tsx`: 43
- `shared/ui/dashboard/DashboardErrorState.tsx`: 102

**Chung: views** (29)

- `shared/views/AdminProfileDashboard.tsx`: 129, 207
- `shared/views/NotificationCenterView.tsx`: 766
- `shared/views/NotificationDetailCard.tsx`: 490, 495
- `shared/views/ReaderStatsView.tsx`: 245
- `shared/views/StudioOverviewView.tsx`: 873, 962
- `shared/views/StudioProfile.tsx`: 316, 458
- `shared/views/StudioResourcesView.tsx`: 102, 116, 326, 388, 486
- `shared/views/TopUpPlansCard.tsx`: 130
- `shared/views/UserProfileView.tsx`: 234, 381, 584, 909
- `shared/views/WorkspaceListView.tsx`: 861, 884, 928, 992, 997
- `shared/views/WorkspaceShelfSections.tsx`: 42
- `shared/views/studio-overview/ChapterDueDateForm.tsx`: 72
- `shared/views/studio-overview/StudioModals.tsx`: 190
- `shared/views/studio-overview/StudioScheduleTab.tsx`: 288

**Vai admin** (11)

- `roles/admin/views/AdminStorageUsageView.tsx`: 163
- `roles/admin/views/modules/EmailHealthAlert.tsx`: 37
- `roles/admin/views/modules/EmailSettingsView.tsx`: 138
- `roles/admin/views/modules/StorageReconcileCard.tsx`: 113, 119
- `roles/admin/views/modules/ai-config/AiProvidersPanel.tsx`: 471
- `roles/admin/views/modules/ai-config/AiRoutesPanel.tsx`: 310
- `roles/admin/views/modules/resources/ResourcePolicyPanel.tsx`: 133, 250
- `roles/admin/views/modules/resources/UploadLimitsPanel.tsx`: 138, 148

**Vai artist** (16)

- `roles/artist/components/ArtistAiPageDraftCard.tsx`: 56, 411
- `roles/artist/components/ArtistAiPageDrawer.tsx`: 803, 933, 972
- `roles/artist/components/ArtistAiPatchPanelSection.tsx`: 102
- `roles/artist/components/BibleModelSheetStudio.tsx`: 326, 331, 336, 341
- `roles/artist/components/desk/ArtistVisualConsistencyPanel.tsx`: 153
- `roles/artist/modals/PageDetailModal.tsx`: 142
- `roles/artist/views/ArtistDeskView.tsx`: 4133, 4160, 4199, 4244

**Vai editor** (53)

- `roles/editor/views/ChapterReviewView.tsx`: 2632, 2733, 2893, 2988
- `roles/editor/views/ReviewView.tsx`: 1203, 1224, 1261, 1287, 1311, 1323, 1348
- `roles/editor/views/artwork-review/VisualChecksTab.tsx`: 82
- `roles/editor/views/production/ChapterReviewTab.tsx`: 1085, 1345, 1421, 1497
- `roles/editor/views/production/EditorChapterProductionView.tsx`: 594, 638, 740
- `roles/editor/views/production/PageReviewPanel.tsx`: 554, 566, 591, 610, 619, 626, 938, 954, 1010
- `roles/editor/views/production/ScriptBibleSubTab.tsx`: 109
- `roles/editor/views/production/TranslationsTab.tsx`: 166, 424, 649, 850, 865
- `roles/editor/views/review-shared/CanvasChangedConfirmModal.tsx`: 105
- `roles/editor/views/script-review/ChecksTab.tsx`: 136, 183
- `roles/editor/views/scroll-review/ChapterAiMarksModal.tsx`: 141
- `roles/editor/views/series/BibleEntryReviewPanel.tsx`: 75, 253, 296
- `roles/editor/views/series/BibleProductionTable.tsx`: 111, 321
- `roles/editor/views/series/EditorSeriesBibleView.tsx`: 400, 630
- `roles/editor/views/series/EditorSeriesOverview.tsx`: 494, 525, 643, 694
- `roles/editor/views/studio/EditorReviewQueueView.tsx`: 498
- `roles/editor/views/studio/EditorStudioOverview.tsx`: 476, 510, 638

**Vai guest** (4)

- `roles/guest/views/LoginPage.tsx`: 349, 355
- `roles/guest/views/RegisterPage.tsx`: 327, 333

**Vai letterer** (21)

- `roles/letterer/components/TranslationCellList.tsx`: 886, 1137
- `roles/letterer/views/LettererDeskView.tsx`: 616, 645, 662, 691, 798
- `roles/letterer/views/LettererTranslationMode.tsx`: 999, 1002, 1006, 1008, 1011
- `roles/letterer/views/production/LettererLetterTab.tsx`: 197, 384
- `roles/letterer/views/production/LettererLocTab.tsx`: 223, 231, 236, 440
- `roles/letterer/views/production/LettererScriptTab.tsx`: 221, 317, 416

**Vai producer** (20)

- `roles/producer/modals/CreateWorkspaceModal.tsx`: 132, 135, 214
- `roles/producer/modals/InviteMemberModal.tsx`: 163
- `roles/producer/modals/InviteResultModal.tsx`: 90, 98
- `roles/producer/modals/SeriesMembersModal.tsx`: 385, 400
- `roles/producer/views/ChapterProductionView.tsx`: 599
- `roles/producer/views/SeriesRevenueView.tsx`: 293, 309
- `roles/producer/views/StudioBoardView.tsx`: 207, 250
- `roles/producer/views/StudioRevenueView.tsx`: 862
- `roles/producer/views/StudioSettingsView.tsx`: 302
- `roles/producer/views/chapter-production/PostProductionTab.tsx`: 527, 561, 580
- `roles/producer/views/chapter-production/ScriptBibleSubTab.tsx`: 327, 337

**Vai publisher** (4)

- `roles/publisher/views/PublisherRevenueView.tsx`: 148
- `roles/publisher/views/PublisherSeriesDetailView.tsx`: 262, 698
- `roles/publisher/views/PublisherSeriesInsightsView.tsx`: 134

**Vai reader** (15)

- `roles/reader/components/StudioInvitationList.tsx`: 87, 228
- `roles/reader/components/UnlockEditionModal.tsx`: 172, 177
- `roles/reader/views/ReaderLibraryView.tsx`: 154
- `roles/reader/views/ReaderPricingView.tsx`: 259, 265, 481
- `roles/reader/views/ReaderWalletView.tsx`: 416, 439, 505, 590, 597, 609
- `roles/reader/views/SeriesDetailView.tsx`: 412

**Vai writer** (24)

- `roles/writer/components/script/ChapterCastEntityCard.tsx`: 312, 346
- `roles/writer/components/script/EntityEraPickerModal.tsx`: 191
- `roles/writer/components/script/NewEraForm.tsx`: 66
- `roles/writer/views/WriterPersonalSeriesView.tsx`: 347
- `roles/writer/views/script-editor/PanelBeatControls.tsx`: 61, 67
- `roles/writer/views/script-editor/PanelLinksColumn.tsx`: 174, 264, 269
- `roles/writer/views/script-editor/ScriptPanelMode.tsx`: 91, 186
- `roles/writer/views/script-editor/ScriptSaveAlerts.tsx`: 50, 63, 78, 98, 119, 143
- `roles/writer/views/script-editor/ScriptStatusBanners.tsx`: 18, 30, 49
- `roles/writer/views/script-editor/ScriptStoryStrip.tsx`: 330
- `roles/writer/views/script-editor/SubmitDraftEntries.tsx`: 23, 72

**app** (3)

- `app/RequireWorkspaceRole.tsx`: 40
- `app/dev/UiGalleryView.tsx`: 283
- `app/routes.tsx`: 71

### showToast / onShowToast (240)

**App** (5)

- `App.tsx`: 780, 898, 1096, 1115, 1133

**Chung: chapter-reader** (6)

- `shared/features/chapter-reader/ChapterReaderView.tsx`: 280, 285, 306, 320, 327, 333

**Chung: context** (2)

- `shared/context/ToastContext.tsx`: 83, 92

**Chung: contributor-series** (1)

- `shared/features/contributor-series/ContributorSeriesOverview.tsx`: 677

**Chung: language-edition** (14)

- `shared/features/language-edition/AssignTranslationButton.tsx`: 108, 120
- `shared/features/language-edition/ChapterLanguageEditions.tsx`: 145, 149, 200, 207
- `shared/features/language-edition/EditionPageAssignment.tsx`: 109, 115
- `shared/features/language-edition/TranslationDeskView.tsx`: 436, 458, 469, 472, 480, 483

**Chung: modals** (13)

- `shared/modals/AuditLogModal.tsx`: 231
- `shared/modals/PreviewLinksModal.tsx`: 171, 181, 194, 215, 221, 233, 247, 254, 275, 284
- `shared/modals/StartProductionModal.tsx`: 218, 325

**Chung: payments** (4)

- `shared/features/payments/PaymentLedger.tsx`: 128, 138, 148, 158

**Chung: production** (2)

- `shared/features/production/ReadTab.tsx`: 455, 497

**Chung: script-list** (3)

- `shared/features/script-list/CreateChapterModal.tsx`: 87, 89
- `shared/features/script-list/ScriptChapterList.tsx`: 109

**Chung: series-bible** (50)

- `shared/features/series-bible/AddEntityModal.tsx`: 78, 86, 96, 104, 109
- `shared/features/series-bible/BibleEntityDetailModal.tsx`: 174, 186, 707, 711, 718, 910, 912, 936, 938, 958, 965, 1323, 1331
- `shared/features/series-bible/BibleGlossaryPanel.tsx`: 153, 164, 169, 189, 197
- `shared/features/series-bible/SeriesBibleView.tsx`: 508, 519, 552, 568, 592, 604, 657, 686, 860, 917, 955, 1029, 1066, 1083, 1113, 1124, 1160, 1170, 1183, 1193, 1205, 1211, 1805, 2223, 2542, 2553, 2559

**Chung: series-reader** (10)

- `shared/features/series-reader/SeriesReaderView.tsx`: 656, 662, 673, 676, 687, 690, 717, 729, 744, 752

**Chung: views** (14)

- `shared/views/StudioOverviewView.tsx`: 414, 451, 456, 482, 485, 498, 503, 582, 587, 672, 709, 716, 741
- `shared/views/UserProfileView.tsx`: 433

**Vai admin** (61)

- `roles/admin/views/AdminAuditLogView.tsx`: 187, 194, 202
- `roles/admin/views/AdminPlansView.tsx`: 15, 16
- `roles/admin/views/AdminSalesView.tsx`: 178, 180, 190, 193, 204, 215, 219, 229, 237
- `roles/admin/views/AdminStorageUsageView.tsx`: 52, 54, 64, 73
- `roles/admin/views/AdminStudioRevenueView.tsx`: 205, 207
- `roles/admin/views/AdminUserManagementView.tsx`: 88, 97, 276
- `roles/admin/views/modules/EmailSettingsView.tsx`: 87, 89, 97, 99, 292, 294, 298, 299
- `roles/admin/views/modules/PaymentSettings.tsx`: 82, 87
- `roles/admin/views/modules/SessionPolicySettings.tsx`: 150, 222, 224
- `roles/admin/views/modules/ai-config/AiProvidersPanel.tsx`: 192, 207, 222, 224, 237, 241
- `roles/admin/views/modules/ai-config/AiRoutesPanel.tsx`: 87, 94, 114, 117
- `roles/admin/views/modules/ai-config/AiUsageReportsPanel.tsx`: 137, 144
- `roles/admin/views/modules/details/AdminUserDetailView.tsx`: 103, 110, 120, 123, 134, 144, 151
- `roles/admin/views/modules/details/EmailVerificationCard.tsx`: 27, 30, 37, 40
- `roles/admin/views/modules/resources/ResourcesView.tsx`: 170, 171

**Vai artist** (3)

- `roles/artist/modals/PageDetailModal.tsx`: 59, 90
- `roles/artist/views/ArtistChapterSelectionView.tsx`: 146

**Vai editor** (13)

- `roles/editor/views/ChapterReviewView.tsx`: 287
- `roles/editor/views/ReviewView.tsx`: 258, 513, 575, 641, 668, 718, 720, 793, 807
- `roles/editor/views/production/EditorChapterProductionView.tsx`: 930
- `roles/editor/views/scroll-review/ChapterAiMarksModal.tsx`: 94, 113

**Vai letterer** (1)

- `roles/letterer/views/LettererChapterSelectionView.tsx`: 122

**Vai producer** (23)

- `roles/producer/components/ChapterExportPanel.tsx`: 48, 57, 63
- `roles/producer/modals/CreateWorkspaceModal.tsx`: 89
- `roles/producer/modals/InviteMemberModal.tsx`: 88, 94
- `roles/producer/views/StudioMembersView.tsx`: 256, 264, 277, 282, 312, 319
- `roles/producer/views/StudioSettingsView.tsx`: 145, 155, 157
- `roles/producer/views/chapter-production/PostProductionTab.tsx`: 118, 125, 134, 142, 153, 163, 167
- `roles/producer/views/chapter-production/PreProductionTab.tsx`: 328

**Vai publisher** (3)

- `roles/publisher/modals/PublishScheduleModal.tsx`: 183, 185, 190

**Vai writer** (11)

- `roles/writer/components/script/flow/ScreenplayFlowEditor.tsx`: 344, 868, 1007
- `roles/writer/components/script/flow/converter/ScriptImportModal.tsx`: 184, 189, 199, 208
- `roles/writer/views/ScriptChapterSelectionView.tsx`: 55
- `roles/writer/views/WriterPersonalSeriesView.tsx`: 554
- `roles/writer/views/script-editor/useChapterScriptInfo.ts`: 142, 143

**app** (1)

- `app/GlobalModals.tsx`: 74

### ConfirmDialog (16)

**Chung: context** (1)

- `shared/context/ConfirmContext.tsx`: 55

**Chung: language-edition** (1)

- `shared/features/language-edition/ChapterLanguageEditions.tsx`: 595

**Chung: script-pool** (1)

- `shared/features/script-pool/ScriptPoolView.tsx`: 152

**Chung: series-reader** (1)

- `shared/features/series-reader/SeriesReaderView.tsx`: 1509

**Vai admin** (5)

- `roles/admin/views/AdminStorageUsageView.tsx`: 221
- `roles/admin/views/modules/StorageReconcileCard.tsx`: 258, 275
- `roles/admin/views/modules/ai-config/AiProvidersPanel.tsx`: 711
- `roles/admin/views/modules/details/EmailVerificationCard.tsx`: 88

**Vai artist** (1)

- `roles/artist/components/desk/ArtistLayoutToolbar.tsx`: 277

**Vai editor** (1)

- `roles/editor/views/production/EditorChapterProductionView.tsx`: 934

**Vai letterer** (3)

- `roles/letterer/views/LettererDeskView.tsx`: 865
- `roles/letterer/views/LettererTranslationMode.tsx`: 1222, 1232

**Vai writer** (1)

- `roles/writer/views/script-editor/ScriptEditorModals.tsx`: 52

**app** (1)

- `app/dev/GalleryOverlays.tsx`: 52

### confirm({...}) qua ConfirmContext (35)

**Chung: modals** (1)

- `shared/modals/PreviewLinksModal.tsx`: 203

**Chung: provenance** (1)

- `shared/features/provenance/PageHistoryPanel.tsx`: 94

**Chung: series-bible** (3)

- `shared/features/series-bible/BibleEntityDetailModal.tsx`: 526
- `shared/features/series-bible/SeriesBibleView.tsx`: 529, 2572

**Chung: story** (2)

- `shared/features/story/StoryActivity.tsx`: 150
- `shared/features/story/StoryFacts.tsx`: 393

**Chung: task-board** (1)

- `shared/features/task-board/TaskAssignForm.tsx`: 136

**Chung: views** (6)

- `shared/views/NotificationCenterView.tsx`: 557
- `shared/views/StudioOverviewView.tsx`: 597, 628
- `shared/views/WorkspaceListView.tsx`: 185, 274, 284

**Vai artist** (11)

- `roles/artist/components/ArtistAiPageDrawer.tsx`: 543, 559, 594, 681
- `roles/artist/views/ArtistDeskView.tsx`: 3005, 3166, 3234, 3294, 3436, 3691, 3796

**Vai producer** (6)

- `roles/producer/modals/SeriesMembersModal.tsx`: 324
- `roles/producer/views/StudioMembersView.tsx`: 243, 293
- `roles/producer/views/chapter-production/PostProductionTab.tsx`: 171, 180, 189

**Vai reader** (1)

- `roles/reader/views/ReaderNotificationsView.tsx`: 62

**Vai writer** (3)

- `roles/writer/views/script-editor/useScriptReload.ts`: 400
- `roles/writer/views/script-editor/useScriptWorkingCopy.ts`: 529, 656

### window.confirm (1)

**Chung: context** (1)

- `shared/context/ConfirmContext.tsx`: 85

### window.alert (0)



### Khung tự dựng: role='alert' ngoài shared/ui (52)

**Chung: account** (1)

- `shared/features/account/TwoFactorSetupModal.tsx`: 302

**Chung: ai-agents** (1)

- `shared/features/ai-agents/PublisherMetadataModal.tsx`: 115

**Chung: collaboration** (1)

- `shared/features/collaboration/ReopenStageTaskForm.tsx`: 218

**Chung: components** (1)

- `shared/components/AuthenticatedImage.tsx`: 160

**Chung: language-edition** (1)

- `shared/features/language-edition/AssignTranslationButton.tsx`: 233

**Chung: lettering** (1)

- `shared/features/lettering/LetteringAiShorten.tsx`: 165

**Chung: needs-you** (1)

- `shared/features/needs-you/InlineRetry.tsx`: 28

**Chung: production** (3)

- `shared/features/production/ChapterReviewBar.tsx`: 129
- `shared/features/production/ReadTab.tsx`: 828, 1260

**Chung: series-bible** (1)

- `shared/features/series-bible/BibleStubAiDraftSection.tsx`: 115

**Chung: views** (2)

- `shared/views/StudioChapterProgress.tsx`: 70
- `shared/views/studio-overview/SeriesModals.tsx`: 838

**Vai admin** (14)

- `roles/admin/views/AdminAuditLogView.tsx`: 355
- `roles/admin/views/components/AdminCreateUserModal.tsx`: 176
- `roles/admin/views/components/AdminOverviewCharts.tsx`: 37
- `roles/admin/views/components/OperationsInsights.tsx`: 171, 173
- `roles/admin/views/modules/EmailSettingsHistoryCard.tsx`: 47
- `roles/admin/views/modules/EmailSettingsView.tsx`: 150
- `roles/admin/views/modules/EmailTemplatesCard.tsx`: 196, 300
- `roles/admin/views/modules/PaymentSettings.tsx`: 116
- `roles/admin/views/modules/SessionPolicySettings.tsx`: 77
- `roles/admin/views/modules/ai-config/AiRoutesPanel.tsx`: 241
- `roles/admin/views/modules/resources/ResourcePolicyPanel.tsx`: 61
- `roles/admin/views/modules/resources/UploadLimitsPanel.tsx`: 54

**Vai artist** (4)

- `roles/artist/components/BibleModelSheetStudio.tsx`: 268, 336
- `roles/artist/components/desk/ArtistCanvasViewport.tsx`: 230
- `roles/artist/components/desk/ArtworkVersionStrip.tsx`: 265

**Vai editor** (3)

- `roles/editor/views/production/ChapterReviewTab.tsx`: 1589
- `roles/editor/views/production/TranslationsTab.tsx`: 859
- `roles/editor/views/series/BibleEntryReviewPanel.tsx`: 423

**Vai guest** (6)

- `roles/guest/landing/home/HomePage.tsx`: 284, 291, 296
- `roles/guest/landing/homepage/HomePage.tsx`: 293, 300, 305

**Vai letterer** (2)

- `roles/letterer/components/LettererCellStatus.tsx`: 143
- `roles/letterer/components/SfxAiSuggest.tsx`: 62

**Vai reader** (7)

- `roles/reader/components/CatalogUpdates.tsx`: 356
- `roles/reader/components/RankingBoard.tsx`: 329, 533
- `roles/reader/views/PublicCatalogView.tsx`: 686, 834
- `roles/reader/views/ReaderChapterView.tsx`: 610, 809

**Vai writer** (3)

- `roles/writer/components/script/versions/ScriptVersionsDrawer.tsx`: 217
- `roles/writer/views/script-editor/ScreenplayBody.tsx`: 213
- `roles/writer/views/script-editor/ScriptConsistencyDrawer.tsx`: 84
