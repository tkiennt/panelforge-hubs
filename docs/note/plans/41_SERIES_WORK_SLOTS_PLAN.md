# Plan 41 — Bỏ `series_members`, phân việc theo khe (`series_work_slots`) và chặn xung đột Vẽ/Chữ ↔ Duyệt

> Trạng thái (2026-12-28): **BE, FE đã merge vào `trungkien`** (BE `8eb11590`, FE `d5947112`), migration M1 `AddSeriesWorkSlots` đã chạy, E2E spec 11 xanh 14/14, tài liệu hub đã sửa theo §6 (bước 1, 19). E2E spec 11–16 xanh (2026-12-29). Bước 18 M2 `DropSeriesMembers` xong 2026-12-29 (BE `83b3e438`, merge `85f7f9c3`), Kiên duyệt, đã chạy trên DB dev; bản sao bảng cũ ở `_scratch/backups/series_members_dev_20261229.sql`. SWS-D14..D17 đã chốt nhưng chưa code (plan 43 đợt B). Lập 2026-12-26. Phạm vi: BE `PanelForge_FA26SE251`, FE `panelforge-fe`, hub docs. Mobile không bị ảnh hưởng.
> Kiểm kê chạy trên nhánh `trungkien` của BE và FE, ngày 2026-12-26.

---

## 1. Quyết định (Kiên chốt 2026-12-26)

| Mã | Quyết định |
|---|---|
| SWS-D1 | Studio chỉ còn vai cấp tổ chức: `Producer`, `Publisher`, `Member`. Mời vào Studio chỉ cần email, không chọn vai nghề. |
| SWS-D2 | **Bỏ hẳn bảng `series_members`** (entity `SeriesMember`). Ai được giao việc ở một Series thì tự vào Series đó. Quyền trong Series tính động từ các việc người đó đang giữ: (a) bảng mới `series_work_slots(series_id, user_id, work_type)` cho việc mặc định cấp Series (tiền kỳ, tự điền khi tạo chương); (b) các việc đã giao ở cấp chương, trang, panel. |
| SWS-D3 | `work_type` gồm `Script`, `Artwork`, `Lettering`, `Review` (Duyệt, gồm cả việc của Editor). `Publish` chỉ thêm khi cần. |
| SWS-D4 | **Chặn xung đột theo cả Series.** Người đã nhận Vẽ/Chữ ở bất kỳ đâu trong Series thì không được nhận Duyệt ở Series đó, và ngược lại. API trả `409`. UI làm mờ người đó trong dropdown. |
| SWS-D5 | ~~**Duyệt "dính" vĩnh viễn trong Series.** Ai đã nhận việc Duyệt ở một Series thì từ đó chỉ được nhận việc Duyệt ở Series đó, kể cả khi đã hết việc Duyệt đang mở. ~~ Thay bởi SWS-D14, SWS-D15 (2026-12-27). |
| SWS-D6 | Kịch bản kiêm Vẽ/Chữ được. Kịch bản kiêm Duyệt mặc định được. |
| SWS-D7 | Khác Series thì kiêm thoải mái. |
| SWS-D8 | Giữ chốt runtime `403` (BR-06): không duyệt bài mình đã nộp. Luật SWS-D4 là lớp chặn *lúc giao việc*. BR-06 là lớp chặn *lúc bấm duyệt*. Hai lớp cùng tồn tại. |

Kiên chốt thêm ngày 2026-12-26 (trả lời Q-1, Q-2, Q-4, Q-5):

| Mã | Quyết định |
|---|---|
| SWS-D9 | **Kịch bản chỉ do Producer duyệt** (Gate 1). Khe `Review` không gồm duyệt kịch bản. Vì vậy luật dính Duyệt (SWS-D5) chỉ chặn các việc sản xuất: `Artwork`, `Lettering`, `Translation`. Người giữ `Review` vẫn nhận được `Script`. |
| SWS-D10 | **Thêm `work_type = Translation`** cho người dịch (`ChapterEdition.AssigneeUserId`). `Translation` thuộc nhóm sản xuất, loại trừ với `Review` như `Artwork` và `Lettering`. Duyệt bản dịch và khoá Canon Bible tính là `Review`. |
| SWS-D11 | Người đã làm Vẽ/Chữ/Dịch, khi **không còn việc nào đang mở** ở Series đó, được chuyển sang `Review` nếu Producer phân công. Từ lúc nhận `Review` thì luật dính SWS-D5 áp dụng. Chốt 403 (SWS-D8) vẫn chặn họ duyệt bài chính mình đã nộp. |
| SWS-D12 | ~~Hết việc ở Series thì **vẫn xem Series, xem lịch sử và góp ý** được (mọi người từng giữ việc ở Series).~~ Thao tác ghi đòi việc đang giữ. Phần xem và góp ý thay bởi SWS-D16 (2026-12-27). |
| SWS-D13 | Series AI: người giữ Duyệt (Editor) **không dịch** nữa, vì Dịch thuộc nhóm sản xuất (SWS-D10). Producer giao bản dịch cho người khác, thường là Letterer. Thay `archive/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md` §6.7. Kiên chốt 2026-12-27. |
| SWS-D14 | **Khoá Duyệt tính theo việc duyệt thật.** Người chỉ được gán khe `Review` rồi gỡ, chưa duyệt gì, không bị `REVIEWER_LOCKED`. "Đã duyệt" là có ít nhất một trong: `StageTaskSubmission.DecidedByUserId`, `ChangeRequest.CreatedByUserId`, `BibleEntryRevision.LockedById`, `PageTranslationReview.ReviewedByUserId`. Đang giữ khe `Review` vẫn chặn việc sản xuất như cũ. Thay SWS-D5. Kiên chốt 2026-12-27. |
| SWS-D15 | **Phạm vi khoá Duyệt chọn theo Series** (`Series.ReviewerLockPolicy`): `SeriesScoped` (mặc định, như cũ) hoặc `ChapterScoped` (chỉ khoá việc sản xuất ở chương người đó đã duyệt; khe sản xuất mặc định cấp Series vẫn bị khoá vì phủ mọi chương). Cần migration. Kiên chốt 2026-12-27. |
| SWS-D16 | **Thành viên Active vai `Member` hoặc `Producer` của Studio xem và góp ý được mọi Series của Studio**, kể cả chưa từng giữ việc. `Publisher` giữ quyền như cũ. Ghi vẫn đòi việc đang giữ (SWS-D12). Thay phần xem/góp ý của SWS-D12. Kiên chốt 2026-12-27. |
| SWS-D17 | **Ngưỡng nhắc việc theo nhịp ra chương** (`Series.SlaPreset`): `Weekly`, `BiWeekly`, `Monthly` (mặc định, đúng ngưỡng hiện tại). Trả lời UHC-Q4: chỉnh theo Series bằng preset, không cho nhập tự do. Cần migration. Kiên chốt 2026-12-27. |
| SWS-D18 | **Hạn và nhắc việc tính theo ngày làm việc của Studio** (`StudioWorkspace.TimeZone`, `SkipWeekends`, `StudioHoliday`): hạn mặc định, ngưỡng giờ và cảnh báo dồn hạn bỏ cuối tuần và ngày nghỉ; hạn rơi vào ngày nghỉ lùi về ngày làm việc trước. Trả lời Q43-1. Cần migration. Kiên chốt 2026-12-28. |
| SWS-D19 | **Bản tin đầu ngày** (`StudioWorkspace.DigestHour`, `AttentionDigestEntry`): nhắc việc mức Warning và Info gom thành một thông báo mỗi sáng theo giờ Studio (mặc định 8 giờ); mức Critical vẫn báo ngay; ngày nghỉ không gửi. Trả lời Q43-2. Cần migration. Kiên chốt 2026-12-28. |

Thay cho SWS-D3: `work_type` gồm `Script`, `Artwork`, `Lettering`, `Translation`, `Review`.

---

## 2. Kiểm kê

### 2.1. Backend (`PanelForge_FA26SE251`, chỉ `.cs`, bỏ `bin/`, `obj/`)

Grep `SeriesMember|series_members|SeriesMemberRole|RequireSeriesRole` cho ra **346 file**. Không có `RequireSeriesRole` hay `SeriesMemberRole`: quyền Series đi qua `RequireWorkspaceRole` và `IWorkspaceAuthorizationService`.

| Nhóm | Số file | Đường dẫn tiêu biểu |
|---|---|---|
| Entity, enum | 3 | `Domain/Entities/Content/SeriesMember.cs` (1 dòng = 1 vai/người/Series, có `ChangeRole`), `Series.cs` (navigation), `Domain/Enums/WorkspaceRole.cs` (doc D10) |
| Cấu hình EF, DbContext | 3 | `Infrastructure/Persistence/Configurations/Content/SeriesMemberConfiguration.cs` (unique lọc `(series_id,user_id) WHERE is_deleted=false`), `PanelForgeDbContext.cs`, `Application/Common/Interfaces/Persistence/IPanelForgeDbContext.cs` |
| Migration | 172 | 4 migration có SQL thật: `20261022004500_AddSeriesMembersAndFilteredIndex`, `20261023075951_AddFreezeScriptAndBibleReviewLifecycle`, `20261031090000_BackfillSeriesMembersFromAssignments`, `20261031100000_SyncSeriesMemberRolesWithWorkspace`. 168 file còn lại là `*.Designer.cs`/snapshot sinh tự động, không sửa tay. |
| Quyền truy cập Series | 4 | `Infrastructure/Services/WorkspaceAuthorizationService.cs` (`HasWorkspaceRoleAsync` dòng 63, `IsSeriesMemberAsync`, `HasSeriesRoleAsync`, `GetSeriesMemberRoleAsync`), `IWorkspaceAuthorizationService.cs`, `API/Common/Attributes/RequireWorkspaceRoleAttribute.cs` (dòng 185–227), `Application/Features/SeriesMembers/Common/SeriesRoles.cs` (helper dùng chung) |
| Controller | 1 | `API/Controllers/SeriesMembersController.cs`: `GET candidates`, `GET`, `POST`, `PUT {userId}`, `DELETE {userId}`, `GET {userId}/open-work` |
| Handler CQRS | 89 | Gom theo feature, xem bảng 2.1.1 |
| Seed | 3 | `Seeders/DemoProductionSeeder.cs` (5 chỗ `SeriesMember`), `DemoComicSeeder.cs`, `MasterDataSeeder.cs` (vai nghề ở `workspace_members`) |
| Test | 74 | 58 `test/PanelForge.UnitTests/Application/**`, 5 API, 5 Integration, 4 Ai, 2 Infrastructure. Nặng nhất: `API/SeriesRoleGateFilterTests.cs`, `Application/SeriesMembers/SeriesMembershipRulesTests.cs`, `Infrastructure/Services/WorkspaceAuthorizationServiceTests.cs`, `Application/ScriptLines/ScriptPermissionMatrixTests.cs`, `Application/TaskGrid/TaskGridHandlerTests.cs` |

Cách đếm: tổng `src` là 272 file. Trừ 172 file migration thì còn **100 file nguồn cần sửa tay**, cộng **74 file test**.

Bề mặt rộng hơn, không gọi `SeriesMember` trực tiếp nhưng đổi theo:

| Ký hiệu | Số file |
|---|---|
| `GetSeriesMemberRoleAsync` (trả **một** vai) | 35 |
| `SeriesRoles.` | 33 |
| `HasSeriesRoleAsync` | 14 |
| `IsSeriesMemberAsync` | 5 |
| `WorkspaceRole.Writer/Artist/Letterer/Editor` (có cả `PipelineStage.AllowedRole`, `StageTaskLot.AssignedRole`) | 95 |
| `[RequireWorkspaceRole(...)]` có vai nghề | 159 chỗ trong 19 controller |

#### 2.1.1. Handler theo feature (89 file)

| Feature | Số file | Ghi chú |
|---|---|---|
| `SeriesMembers/` | 10 | Xoá cả thư mục, thay bằng `SeriesWork/` |
| `TaskGrid/` | 12 | `AssignStageTaskLots`, `ConfirmChapterReview`, `RequestStageTaskChanges`, `ReopenStageTask`, `RollbackToPencil`, `ResolveStageTaskImpact`, `TaskGridAutomation`, `TaskGridRules` (dòng 42 kiểm Editor, 212, 258), `GetAutoAssignPlan`, `GetMyWork`, `GetReworkCandidates` |
| `AiAgents/` | 12 | Chủ yếu `GetSeriesMemberRoleAsync` để chọn agent theo vai |
| `AiImages/` | 10 | `AiChapterSubmissionAccess`, `ReviewAiPage`… |
| `Chapters/` | 14 | `Editions/*` (dịch), `FreezeScript`, `ScriptReviewAccess`, `ScriptSubmitRules`, `EditionWorkGuard`, `GetChapterCast`, `GetChapterReadiness` |
| `Bible/` | 6 | `AssignBibleDesign` (dòng 59 đọc Artist từ `SeriesMembers`), `ReviewBibleEntryRevision`, `StartBibleDesign`, `GetBibleDesignQueue`, `GetBibleWorkCells` |
| `MemberWork/` | 3 | `MemberWorkItems`, `MemberWorkReassigner` (dòng 61, 110), `MemberWorkRelease` |
| `Assignments/` | 4 | `AssignmentRules.EnsureSeriesMemberAsync` (dòng 81), `WorkScopeGuard`, `KeepChangeRequest`, `RejectChangeRequest` |
| `Series/` | 3 | `CreateSeriesCommand.cs:137` thêm người tạo làm `SeriesMember(Writer)`, `GetSeriesById` (`currentUserRole`), `GetSeriesList` |
| `Workspaces/` | 2 | `RemoveWorkspaceMember`, `UpdateMemberRole` |
| `SeriesCollaborations/` | 1 | `SeriesImportCommands.cs:223–226` |
| Còn lại | 12 | `Account/GetAccountRoles`, `Attention/*` (3), `Assets/ArtworkWriteRules`, `Consistency/*` (2), `PageComments`, `Pages/TogglePageContentReady`, `Panels/ScriptLayoutLock`, `ScriptComments`, `ScriptLines/ScriptLineRules`, `ScriptPool`, `Story/StoryHistory` |

#### 2.1.2. Chặn tự duyệt (BR-06) đang nằm ở đâu

Giữ nguyên tất cả. Chỉ thêm test hồi quy (§8).

- `TaskGrid/Commands/ApproveStageTask/ApproveStageTaskCommand.cs:56` (`submission.SubmittedByUserId == cmd.UserId` → `403`), `ApproveStageTasks`, `RequestStageTaskChanges` (8 chỗ BR-06), `AcknowledgeAiMarks:51`, `ClearPanelAiMarks`
- `Chapters/Commands/Editions/ReviewEditionCommand.cs:57`, `ReviewPageTranslationCommand.cs:58`
- `AiImages/Commands/ReviewAiPage/ReviewAiPageCommand.cs:75`, `ApproveAllAiPagesCommand.cs:61`
- `Bible/Commands/ConfirmBibleEntryRevision/ConfirmBibleEntryRevisionCommand.cs`, `GetBibleWorkCells:137` (nới theo `Series.AllowSelfReview…`, `Series.cs:38`)
- `Assignments/Common/ChangeRequestRules.cs`, `PageComments/ConvertPageCommentToRework`

#### 2.1.3. Chỗ giao việc, nơi cắm `WorkConflictValidator`

| Lệnh | File | Loại việc |
|---|---|---|
| Giao lô ô lưới | `TaskGrid/Commands/AssignStageTaskLots/AssignStageTaskLotsCommand.cs` (dòng 128, 226–228 gọi `EnsureSeriesMemberAsync`) | Script / Artwork / Lettering / Review theo `stage.AllowedRole` |
| Tự giao (Automation R1) | `TaskGrid/Common/TaskGridAutomation.cs` (gọi `EnsureSeriesMemberAsync`), `TaskGrid/Queries/GetAutoAssignPlan` | như trên |
| Nhận duyệt | `TaskGrid/Commands/ClaimStageTaskReview/ClaimStageTaskReviewCommand.cs` | Review |
| Đặt người duyệt chương | `StageTask.ReviewerUserId` (`StageTask.cs:166`), `ConfirmChapterReview`, `SeriesPipelineFactory.cs:81` (ô Review cấp chương) | Review |
| Giao thiết kế Bible | `Bible/Commands/AssignBibleDesign/AssignBibleDesignCommand.cs` (`BibleEntry.AssignedArtistUserId`) | Artwork |
| Giao bản dịch | `Chapters/Commands/Editions/AssignEditionCommand.cs`, `AssignEditionPagesCommand.cs`, `ReassignDepartedTranslatorCommand.cs` | Lettering (chờ Q-2) |
| Chuyển việc khi gỡ người | `MemberWork/Common/MemberWorkReassigner.cs`, `MemberWork/Commands/ReassignMemberWork` | như việc gốc |
| Tạo Series, nhập hợp tác | `CreateSeriesCommand.cs:137`, `SeriesImportCommands.cs:226` | Script |

Hiện trạng cần biết:
- `EnsureSeriesMemberAsync` tự thêm người nhận vào `series_members` và **ghi đè vai** (`ChangeRole`). Giao một ô Duyệt cho Artist sẽ biến người đó thành Editor của cả Series, nên quyền Artist mất luôn. Khe theo `work_type` sửa luôn lỗi này.
- `IsSeriesMemberAsync` cho **mọi** thành viên Active của Studio vào đọc Series. Thực tế `series_members` không chặn quyền đọc, chỉ chặn quyền nghề.

#### 2.1.4. Hợp tác Writer–Studio (`SeriesCollaborations`)

`SeriesImportCommands.cs:223–226`: khi Producer chấp nhận đề nghị, Writer được thêm vào `workspace_members` với vai **`Writer`**, hoặc được `Reactivate(Writer)`, rồi thêm `SeriesMember(series, writer, Writer)`. Code này đang trái SWS-D1, vì nó gán vai nghề ở cấp Studio. Cần đổi thành `WorkspaceMember(Member)` cộng khe `Script` cho Writer.

### 2.2. Frontend (`panelforge-fe/src`)

Grep `seriesMember|series-members|SeriesCrew|seriesRole|SeriesMembers` cho ra **37 file**, gồm 21 file nguồn và 16 file test. Thêm 24 file đọc `currentUserRole` và 24 file so chuỗi `'Writer'|'Artist'|'Letterer'|'Editor'`.

| Nhóm | File |
|---|---|
| Màn thành viên Series (xoá) | `roles/producer/modals/SeriesMembersModal.tsx`, `shared/features/series-crew/SeriesCrewDialog.tsx`, `SeriesCrewList.tsx`. Được gọi từ `shared/features/series-header/SeriesHeader.tsx:15` và `shared/views/StudioOverviewView.tsx:23` |
| Service | `services/series.service.ts:260–530` (`SeriesMemberDto.seriesRole`, `get/add/updateSeriesMember`, gọi `/series/{id}/members`; mặc định `'Artist'` khi thiếu vai, phải bỏ) |
| Suy vai trong Series | `App.tsx:107, 442–675` (`detail.currentUserRole` → `setCheckedSeries({role})`, **một vai**), `app/AppShell.tsx`, `app/SeriesSwitcher.tsx`, `app/memberLanding.ts`, `app/workspaceRoleGuard.ts` (61 dòng), `app/routes.tsx` (1775 dòng), `shared/features/production/ContributorChapterFrame.tsx` (1010 dòng), `hooks/queries/useWorkspaces.ts` |
| Dropdown giao việc | `shared/features/task-board/TaskAssignForm.tsx`, `shared/lib/taskGridSelection.ts`, `shared/features/series-bible/bibleDesignAssignee.ts`, `shared/features/language-edition/AssignTranslationButton.tsx`, `EditionPageAssignment.tsx`, `ChapterLanguageEditions.tsx`, `shared/features/member-work/RemoveMemberDialog.tsx` |
| Theo vai Editor/Writer | `roles/editor/hooks/useEditorQueue.ts`, `roles/editor/views/studio/EditorReviewQueueView.tsx`, `EditorStudioOverview.tsx`, `roles/writer/views/WriterDashboardView.tsx`, `roles/writer/components/dashboard/WriterSeriesSection.tsx`, `shared/views/studio-overview/ContributorStudioOverview.tsx`, `shared/views/MyWorkHubView.tsx`, `shared/features/my-todos/MyStudiosPanel.tsx`, `RoleCountChips.tsx`, `shared/views/StudioProfile.tsx` |
| Modal mời | `roles/producer/modals/InviteMemberModal.tsx`: **đã chỉ còn `Member`/`Publisher`** (dòng 24–33). Chỉ cần soát lại `StudioMembersView.tsx`, chỗ đổi vai thành viên đang có (`UpdateMemberRole`), để bỏ lựa chọn vai nghề |
| E2E | `e2e/specs/11-v3-p0-flow`, `12-col-flow1-personal`, `13-col-flow2-collab`, `14-writer-v3-flow`, `e2e/audit/ui-audit.spec.ts` |

### 2.3. DB và mobile

- Bảng `series_members` tạo ở `20261022004500` (cột `role varchar(30)`, unique lọc `(series_id,user_id)`, index `user_id`), backfill từ assignment ở `20261031090000`, đồng bộ vai Studio ở `20261031100000`. Migration mới nhất hiện có: `20261225081046_AddSnapshotToExportJobsAndPreviewLinks`.
- Chưa migration nào đổi `workspace_members.role` nghề sang `Member`, nên dữ liệu cũ vẫn còn vai nghề ở cấp Studio.
- Sơ đồ `db/erd_physical_vpascode.puml`, `db/uml_physical_model.puml` có `series_members`.
- **Mobile `panelforge-mobile`: không dùng** (grep `lib/` rỗng). Không có việc `[MO]`.

---

## 3. Thiết kế Backend

### 3.1. `WorkType` và `SeriesWorkSlot` (Domain)

```csharp
public enum WorkType { Script, Artwork, Lettering, Review }   // Publish: thêm khi có việc Publish cấp Series

public class SeriesWorkSlot : BaseEntity
{
    public Guid SeriesId { get; private set; }
    public Guid UserId { get; private set; }
    public WorkType WorkType { get; private set; }
    public bool IsDefault { get; private set; }      // khe mặc định tiền kỳ, Producer đặt ở màn Phân việc
    public DateTime StartedAt { get; private set; }
    public DateTime? EndedAt { get; private set; }   // gỡ khe mặc định: đặt EndedAt, không xoá
    public Guid AssignedById { get; private set; }
}
```

- Bảng `series_work_slots`, unique lọc `(series_id, user_id, work_type) WHERE ended_at IS NULL`, index `(series_id, user_id)`.
- **Luật dính Duyệt lưu tường minh.** Mỗi lần ai đó nhận việc Duyệt ở bất kỳ cấp nào, code upsert một dòng `Review` với `IsDefault=false`. Dòng `Review` không bao giờ xoá. Gỡ khỏi khe mặc định thì chỉ đặt `EndedAt`, dòng vẫn còn để đánh dấu "đã từng Duyệt".
  - Lý do không suy từ lịch sử assignment: việc Duyệt nằm ở 6 nơi (`StageTaskLot` Editor, `StageTask.ReviewerUserId`, xác nhận Canon Bible, duyệt dịch, duyệt trang AI, ô Review chương). Lô có thể `Closed` hoặc xoá mềm, nên suy ra sẽ lệch.
- Ánh xạ `WorkspaceRole` ↔ `WorkType`: `Writer↔Script`, `Artist↔Artwork`, `Letterer↔Lettering`, `Editor↔Review`. Enum `WorkspaceRole` **giữ nguyên** các giá trị nghề, vì `PipelineStage.AllowedRole` và `StageTaskLot.AssignedRole` dùng chúng (95 file). Bước này chỉ không cho chúng xuất hiện ở `workspace_members.role` nữa.

### 3.2. `SeriesCapabilities` (Application, thay mọi chỗ đọc `SeriesMember`)

Đặt ở `Application/Features/SeriesWork/Common/SeriesCapabilities.cs`. File này thay `SeriesRoles.cs` và phần Series của `IWorkspaceAuthorizationService`.

| Hàm | Nguồn |
|---|---|
| `HeldWorkTypesAsync(userId, seriesId)` | khe `IsDefault` còn hiệu lực ∪ `StageTaskLot` `Active` của Series (map `AssignedRole`) ∪ `BibleEntry.AssignedArtistUserId` đang mở → `Artwork` ∪ `ChapterEdition`/`PageTranslationReview` assignee đang mở (theo Q-2) ∪ dòng `Review` bất kỳ |
| `HasEverReviewedAsync(userId, seriesId)` | có dòng `Review` (kể cả `EndedAt`) |
| `HasWorkAsync(userId, seriesId, WorkType[])` | thay `HasSeriesRoleAsync` |
| `HoldersAsync(seriesId, WorkType)` | thay `SeriesRoles.UserIdsWithRoleAsync` (gợi ý người duyệt, thông báo theo vai) |
| `ActiveUserIdsAsync(seriesId)` | thay `SeriesRoles.ActiveUserIdsAsync` (người đang giữ việc ∪ Producer ∪ Owner, trừ tài khoản khoá) |

Lộ trình sửa để diff nhỏ:
1. **Bước chuyển:** giữ chữ ký `HasSeriesRoleAsync(WorkspaceRole[])` và `RequireWorkspaceRole(...)` trên 159 chỗ attribute, chỉ đổi phần ruột: map `WorkspaceRole[]` sang `WorkType[]` rồi gọi `HasWorkAsync`. Như vậy controller không phải sửa.
2. `GetSeriesMemberRoleAsync` (35 file) trả **một** vai, trong khi một người nay có thể giữ nhiều việc (Script + Artwork). Thêm `GetSeriesWorkTypesAsync` trả tập việc, rồi chuyển từng caller sang. Trong lúc chuyển, adapter trả vai ưu tiên `Review > Script > Artwork > Lettering`, và ghi `ponytail:` rằng vai trả về chỉ là tạm.
3. `HasWorkspaceRoleAsync` dòng 63 (API cấp Studio chấp nhận người giữ vai ở ít nhất một Series): đổi sang "giữ `WorkType` tương ứng ở ít nhất một Series của Studio".

### 3.3. `WorkConflictValidator`

- **Luật thuần ở Domain:** `Domain/Rules/WorkConflictRules.cs`, hàm `string? Check(IReadOnlySet<WorkType> held, bool everReviewed, WorkType requested)`.

  | Xin nhận | Bị chặn khi | `blockedReason` |
  |---|---|---|
  | `Review` | `held` có `Artwork` hoặc `Lettering` | `HOLDS_PRODUCTION_WORK` |
  | `Artwork`/`Lettering` | `everReviewed` | `REVIEWER_LOCKED` |
  | `Script` | không bao giờ (SWS-D6) | — |

- **Truy vấn ở Application:** `SeriesWork/Common/WorkConflictValidator.cs`, hàm `EnsureCanTakeAsync(seriesId, userId, workType)`. Hàm này gọi `SeriesCapabilities` rồi `WorkConflictRules`, trả `Result.Failure(..., ResultErrorCodes.WorkConflict, new { blockedReason, userId })` → HTTP `409`. Nếu được nhận việc Duyệt thì upsert dòng `Review`.
- **Chỗ cắm:** thay `AssignmentRules.EnsureSeriesMemberAsync` bằng `EnsureCanTakeAsync`. Như vậy tự phủ `AssignStageTaskLots` và `TaskGridAutomation`. Thêm lời gọi ở `ClaimStageTaskReview`, chỗ đặt `StageTask.ReviewerUserId`, `AssignBibleDesign`, `AssignEdition*` (theo Q-2), `MemberWorkReassigner`, và lệnh đặt khe mặc định.
- Phía đọc: `GetAutoAssignPlan` lọc ứng viên qua `WorkConflictRules`, để Automation không đề xuất người bị chặn.
- Việc đã giao trước migration không bị gỡ. Validator chỉ chạy khi giao mới.

### 3.4. Endpoint

| Method | Route | Quyền | Mô tả |
|---|---|---|---|
| `GET` | `/api/series/{seriesId}/assignable-members?workType=` | Producer | Thay `GET /series/{id}/members/candidates`. Mỗi phần tử: `{ userId, displayName, avatarUrl, heldWorkTypes[], openTaskCount, isEligible, blockedReason }`. Liệt kê mọi thành viên Active của Studio, trừ Publisher. |
| `GET` | `/api/series/{seriesId}/work-slots` | Thành viên Series | Khe mặc định đang hiệu lực, theo 4 `workType` |
| `PUT` | `/api/series/{seriesId}/work-slots/{workType}` | Producer | Body `{ userIds: Guid[] }`. Thay cả khe: thêm mới qua validator, gỡ = đặt `EndedAt`. Người bị chặn → `409 WORK_CONFLICT` |
| `GET` | `/api/series/{seriesId}` | (có sẵn) | Thêm `currentUserWorkTypes: WorkType[]`. Giữ `currentUserRole` một thời gian để FE chuyển dần |
| xoá | `SeriesMembersController` | — | Bỏ cả controller. Chuyển `GET {userId}/open-work` sang `MemberWork` nếu FE còn dùng (`RemoveMemberDialog`) |

### 3.5. Mã lỗi

| Mã | HTTP | Khi nào |
|---|---|---|
| `WORK_CONFLICT` (thêm vào `ResultErrorCodes`) | `409` | Validator chặn. `errorDetails.blockedReason` ∈ `HOLDS_PRODUCTION_WORK`, `REVIEWER_LOCKED` |
| `FORBIDDEN` (có sẵn) | `403` | BR-06 tự duyệt, giữ nguyên |
| `VALIDATION_FAILED` | `400` | Người được giao không phải thành viên Active của Studio, hoặc là Publisher |

---

## 4. Migration

Làm **hai migration tách nhau**, để rollback được trước demo.

**M1 `AddSeriesWorkSlots`** (tạo bảng và chép dữ liệu, chưa xoá gì):
1. Tạo `series_work_slots`.
2. Chép `series_members` (`is_deleted=false`) sang khe `IsDefault=true`: `Writer→Script`, `Artist→Artwork`, `Letterer→Lettering`, `Editor→Review`. `Producer` bỏ qua, vì quyền Producer lấy từ Studio.
3. Upsert dòng `Review` (`IsDefault=false`) cho mọi người từng giữ `StageTaskLot` có `assigned_role='Editor'`, hoặc từng là `StageTask.reviewer_user_id` trong Series. Bước này giữ đúng luật dính Duyệt cho dữ liệu cũ.
4. **Người kiêm Vẽ/Chữ và Duyệt trong cùng Series:** trước khi chạy, lấy danh sách bằng SQL báo cáo (đặt trong `db/`).
   - Đề xuất: **giữ việc sản xuất đang mở, giữ dòng Review** (đúng lịch sử) và **không gỡ việc nào**. Người đó sẽ không nhận thêm được Vẽ/Chữ lẫn Duyệt, trừ những việc đang giữ.
   - In danh sách ra log migration để Producer xử lý tay.
   - Không tự gỡ, vì gỡ sẽ làm mất việc đang làm dở trước demo.
5. `UPDATE workspace_members SET role='Member' WHERE role IN ('Writer','Artist','Letterer','Editor')`.
6. `Down`: xoá bảng `series_work_slots`. `workspace_members.role` cũ **không khôi phục được**, nên trước M1 phải chụp lại `(id, role)` vào bảng tạm `_bak_workspace_member_roles_20261226` để `Down` đọc lại.

**M2 `DropSeriesMembers`** (chạy sau khi code không còn đọc `series_members` và E2E đã xanh):
- `DROP TABLE series_members`. Bỏ `SeriesMember`, cấu hình EF, `DbSet`.
- `Down` tạo lại bảng và chép ngược từ khe theo vai ưu tiên. Chép ngược mất dữ liệu nếu một người giữ nhiều khe, nên ghi rõ trong comment của migration.

Dữ liệu dev cũ: theo quy ước, không sửa tay dòng trong DB local. Chỉ sửa seed.

---

## 5. Thiết kế Frontend

1. **Bỏ màn thành viên Series:** xoá `SeriesMembersModal`, `series-crew/*`, các hàm `get/add/updateSeriesMember` trong `series.service.ts`.
2. **Nút *Phân việc* ở header Series** (`SeriesHeader.tsx`, chỉ Producer). Nút mở `SeriesWorkSlotsDialog` có 4 khe: Kịch bản, Vẽ, Chữ, Duyệt. Mỗi khe chọn được nhiều người. Hộp này dùng lại ở bước cuối modal tạo Series (bỏ qua được).
3. **`AssignableMemberSelect`** (`shared/features/series-work/`): gọi `assignable-members?workType=`.
   - Người có `isEligible=false` hiện mờ, không chọn được, có dòng lý do theo `blockedReason` (i18n vi/en).
   - Gặp `409 WORK_CONFLICT` thì làm mới danh sách và báo lỗi tại chỗ.
4. **Task grid và các ô giao việc khác dùng lại dropdown này:** `TaskAssignForm.tsx`, `taskGridSelection.ts`, `bibleDesignAssignee.ts`, `AssignTranslationButton.tsx`, `EditionPageAssignment.tsx`, `RemoveMemberDialog.tsx`.
5. **Điều hướng theo việc đang giữ:** `App.tsx` và `routes.tsx` đọc `currentUserWorkTypes` thay cho `currentUserRole`. `ContributorChapterFrame.tsx` chọn bàn làm việc theo ô được giao, như hiện nay. Ai giữ nhiều việc thì có bộ chuyển bàn (Kịch bản / Vẽ…). `workspaceRoleGuard.ts` chỉ còn kiểm vai Studio.
6. **Modal mời:** `InviteMemberModal.tsx` đã chỉ có `Member`/`Publisher`. Còn phải soát `StudioMembersView.tsx` (đổi vai), bỏ mọi lựa chọn vai nghề, và kiểm lại có cần cho chọn `Producer` không.

---

## 6. Spec cần sửa (hub)

Nhật ký quyết định (đã làm 2026-12-28, gồm SWS-D1..D17): thêm dòng SWS-D1..D8 vào **V3 §2 "Nhật ký quyết định V3"** (`docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md`, dòng 54). Đánh dấu thay thế ở **bảng Nhật ký quyết định V2.6** (khối `>` từ dòng 15 của `docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md`).

| Tài liệu | Mục | Sửa |
|---|---|---|
| V2.6 | D10 (dòng 58) | Gạch, ghi "thay bởi SWS-D2 (2026-12-26)" |
| V2.6 | Module 1 §1 bước thiết lập ê-kíp (dòng 255–258, `SeriesMembersModal`, `series_members`) | Viết lại theo khe |
| V2.6 | BR-06 (BR-26) (dòng 435) | Thêm lớp chặn lúc giao việc (SWS-D4/D5), giữ `403` lúc duyệt |
| V2.6 | Q44 (Publisher) | Ghi rõ Publisher không nhận khe |
| V2.6 | §5.1 ma trận RBAC (dòng 463) | Cột vai → "giữ việc loại X trong Series" |
| V3 | §3 ma trận | "thành viên Series" → "giữ việc Kịch bản"; dòng "Pipeline, ê-kíp" → "Pipeline, Phân việc" |
| V3 | §12.1 gỡ thành viên (UHC-P3) | Gỡ người = kết thúc khe, chuyển việc; dòng Review vẫn giữ |
| V3 | §15.2 COL-16, COL-17 và §15.1 | Writer nhập vào là `Member` cộng khe `Script` |
| `standards/SYSTEM_DEFINITIONS_AND_COMPONENT_IMMUTABILITY.md` | dòng 50–51, 160 | Bỏ tầng `series_members`/`SeriesRole`, thay bằng `WorkType` và luật xung đột |
| `standards/PanelForge_Ubiquitous_Language_and_State_Glossary.md`, `SECURITY_AND_ROUTE_CHECKS.md`, `MODULE_TEST_EXECUTION_MATRIX.md` | mục nhắc `series_members` | Đổi thuật ngữ, route |
| `spec/DESIGN_RULES.md` | chỗ nhắc `SeriesCrew` | Đổi sang `SeriesWorkSlotsDialog` |
| `architecture/core-flows-sequence-diagrams.md`, `workflow-sequence-diagrams.md` | | Đổi actor, bảng |
| `.agents/CODEBASE_MAP.md`, `CODEBASE_INDEX.json` | dòng 3 `SeriesMembersController`, `SeriesMembers/` | Đổi sang `SeriesWork/` |
| `note/plans/03_ASSIGNMENT_PLAN.md`, `31_…`, `38_…` | | Ghi chú "thay bởi plan 41" |

---

## 7. Việc theo thứ tự

| # | Việc | File chính | Công |
|---|---|---|---|
| 1 | [HUB] Ghi SWS-D1..D8 vào V3 §2, gạch D10, trả lời §10 | V3 spec, V2.6 spec | 0,5 ngày |
| 2 | [BE] `WorkType`, `SeriesWorkSlot`, cấu hình EF, `DbSet` | `Domain/Enums/WorkType.cs`, `Domain/Entities/Content/SeriesWorkSlot.cs`, `Configurations/Content/SeriesWorkSlotConfiguration.cs` | 0,5 ngày |
| 3 | [DB] M1 `AddSeriesWorkSlots` (bảng, chép, dòng Review lịch sử, `Member`, bảng backup) + SQL báo cáo người kiêm | `Migrations/2026122x_AddSeriesWorkSlots.cs`, `db/reports/work_conflicts.sql` | 1 ngày |
| 4 | [BE] `WorkConflictRules` (Domain) + `SeriesCapabilities` + `WorkConflictValidator` | `Domain/Rules/WorkConflictRules.cs`, `Features/SeriesWork/Common/*` | 1 ngày |
| 5 | [BE] Đổi ruột `WorkspaceAuthorizationService` (`HasSeriesRoleAsync`, `IsSeriesMemberAsync`, `GetSeriesMemberRoleAsync`, `HasWorkspaceRoleAsync`) sang `SeriesCapabilities`, giữ chữ ký | `Infrastructure/Services/WorkspaceAuthorizationService.cs` | 0,5 ngày |
| 6 | [BE] Cắm validator ở các lệnh giao việc (§3.3), bỏ `EnsureSeriesMemberAsync` | `AssignmentRules.cs`, `AssignStageTaskLotsCommand.cs`, `TaskGridAutomation.cs`, `ClaimStageTaskReviewCommand.cs`, `AssignBibleDesignCommand.cs`, `AssignEdition*`, `MemberWorkReassigner.cs`, `GetAutoAssignPlanQuery.cs` | 1,5 ngày |
| 7 | [BE] Endpoint `assignable-members`, `work-slots`; `currentUserWorkTypes` ở `GetSeriesById`; xoá `SeriesMembersController` và `Features/SeriesMembers/` | `SeriesWorkController.cs`, `Features/SeriesWork/*`, `GetSeriesByIdQuery.cs` | 1 ngày |
| 8 | [BE] Thay 33 file `SeriesRoles.*` và 35 file `GetSeriesMemberRoleAsync` sang `SeriesCapabilities` | §2.1.1 | 2 ngày |
| 9 | [BE] `CreateSeriesCommand:137`, `SeriesImportCommands:223–226` → `Member` cộng khe `Script` | 2 file | 0,25 ngày |
| 10 | [BE] Seed: `DemoProductionSeeder`, `DemoComicSeeder`, `MasterDataSeeder` dùng khe | 3 file | 0,5 ngày |
| 11 | [QA] xUnit §8.1; sửa 74 file test đang dựng `SeriesMember.Create` (thêm helper `Slot(series, user, WorkType)` vào fixture có sẵn) | `test/PanelForge.UnitTests/**` | 2 ngày |
| 12 | [FE] `series.service.ts`: `getAssignableMembers`, `get/putWorkSlots`; type `WorkType` | `services/series.service.ts`, `api/endpoints.ts` | 0,5 ngày |
| 13 | [FE] `AssignableMemberSelect` + `SeriesWorkSlotsDialog`; gắn vào `SeriesHeader` và bước cuối tạo Series; xoá `SeriesMembersModal`, `series-crew/*`; i18n vi/en | `shared/features/series-work/*`, `SeriesHeader.tsx`, `StudioOverviewView.tsx` | 1,5 ngày |
| 14 | [FE] Task grid và các ô giao việc khác dùng dropdown mới | 6 file §5.4 | 1 ngày |
| 15 | [FE] Điều hướng theo `currentUserWorkTypes` | `App.tsx`, `routes.tsx`, `ContributorChapterFrame.tsx`, `memberLanding.ts`, `AppShell.tsx`, `SeriesSwitcher.tsx`, 10 view Editor/Writer | 1,5 ngày |
| 16 | [FE] Soát `StudioMembersView` bỏ vai nghề; sửa 16 file test FE | | 0,5 ngày |
| 17 | [QA] E2E §8.2; chạy lại 11–14 | `e2e/specs/*` | 1 ngày |
| 18 | [DB] M2 `DropSeriesMembers`, bỏ entity ✅ `83b3e438` | migration, `SeriesMember.cs`, config | 0,25 ngày |
| 19 | [HUB] Sửa các tài liệu ở §6, `CODEBASE_MAP` | §6 | 0,5 ngày |

Tổng ước lượng: khoảng **17 ngày công**, gồm BE và DB khoảng 8,5, QA khoảng 3, FE khoảng 5,5, HUB khoảng 1. Các bước 2–7 làm tuần tự. Các bước 8, 10, 12–14 chạy song song được, mỗi agent một worktree.

---

## 8. Test bắt buộc

### 8.1. xUnit

- `WorkConflictRulesTests`, bảng đủ tổ hợp:
  - Script+Artwork được; Script+Review được.
  - Artwork→Review bị chặn (`HOLDS_PRODUCTION_WORK`); Lettering→Review bị chặn.
  - Review→Artwork bị chặn (`REVIEWER_LOCKED`), kể cả khi đã hết việc Duyệt mở; Review→Script được.
  - Khác Series thì luôn được.
- `AssignStageTaskLots_ReviewToArtist_Returns409WorkConflict`
- `ClaimStageTaskReview_ByLetterer_Returns409`
- `AssignBibleDesign_ToFormerReviewer_Returns409`
- `Reviewer_AfterAllReviewLotsClosed_StillLocked`
- `Approve_GatedStage_SelfApprovalForbidden` (BR-06, đã có): phải còn xanh.
- `RequireWorkspaceRoleFilter` với khe, viết lại `SeriesRoleGateFilterTests`: Writer endpoint chỉ qua khi có khe Script; Producer không có khe vẫn bị chặn ở endpoint không liệt kê Producer (IMP-0.1).
- `GetAssignableMembers_MarksBlockedWithReason`
- `PutWorkSlots_EndsRemovedReviewSlot_KeepsReviewMarker`
- `SeriesImport_AddsWriterAsMemberWithScriptSlot`; `CreateSeries_CreatorGetsScriptSlot`
- Migration (Postgres integration, `AiPageDraftConcurrencyPostgresTests` làm mẫu): chép đúng 4 vai; dòng Review lịch sử; `workspace_members` nghề → `Member`; `Down` khôi phục vai.

### 8.2. E2E (Playwright)

1. Producer tạo Series → bước cuối *Phân việc* → điền 4 khe → tạo chương thì ô tiền kỳ tự điền.
2. Task grid: chọn ô Duyệt, dropdown làm mờ người đang giữ Vẽ và hiện lý do; gọi API ép giao thì nhận `409`.
3. Người đã Duyệt chương 1, sau khi xong việc, vẫn bị làm mờ ở ô Vẽ chương 2.
4. Writer giữ Kịch bản và Duyệt: thấy cả bàn Kịch bản và hàng chờ duyệt, nhưng không duyệt được bản mình nộp (`403`).
5. Hợp tác: E2E 12, 13 chạy lại. Writer vào Studio là `Member` và vào thẳng Bàn viết.
6. Người giữ Script và Artwork chuyển được giữa hai bàn.

---

## 9. Rủi ro cho demo

1. **Một vai thành nhiều việc.** 35 file BE và `App.tsx` (`currentUserRole`) đang giả định mỗi người có một vai. Adapter chọn vai ưu tiên có thể đưa người kiêm Script+Artwork vào sai bàn. Cần chuyển xong bước 15 trước demo.
2. **Mất quyền khi hết việc.** Artist xong hết lô thì không còn `Artwork`, nên các endpoint `[RequireWorkspaceRole(Artist)]` (góp ý trang, xem lịch sử) sẽ trả `403`. Quyền đọc vẫn còn, vì mọi thành viên Studio đọc được Series. Cần soát 159 attribute xem cái nào là *ghi* và cái nào là *đọc hay góp ý* (Q-5).
3. **Dữ liệu cũ kiêm Vẽ và Duyệt.** `EnsureSeriesMemberAsync` đã đổi vai qua lại, nên DB demo có thể có người bị khoá ở cả hai phía sau M1. Chạy SQL báo cáo trên VM test (`:8443`) trước VM chính, rồi reseed.
4. **Migration phải đi cùng code.** M1 đổi `workspace_members.role` sang `Member`. Nếu code cũ còn đọc vai Studio nghề, ví dụ nhánh `allowedRoles.Contains(member.Role)` ở `HasWorkspaceRoleAsync`, người dùng mất quyền ngay. Phải deploy M1 cùng bước 5.
5. **74 file test và 16 test FE đổ cùng lúc,** dễ che lỗi thật. Cần helper fixture và sửa theo module (`run_module_tests.ps1`).
6. **Automation R1 đề xuất người bị chặn.** Nếu sót lọc ở `GetAutoAssignPlan`, thao tác *Tự giao* sẽ trả `409` cho cả lô. Phải test riêng.
7. **Luồng hợp tác vừa xong (E2E 12/13 chưa chạy lại với BE mới)** đụng `SeriesImportCommands`. Làm bước 9 sau khi 12/13 đã xanh trên BE hiện tại.
8. **Chồng việc với các nhánh đang mở** (`p40-*`, `writer-*`) trên `SeriesHeader`, `routes.tsx`, `App.tsx`. Gộp các nhánh đó vào `trungkien` trước khi làm FE bước 13–15.

---

## 10. Câu hỏi còn mở

| Mã | Câu hỏi | Đề xuất mặc định |
|---|---|---|
| Q-1 | ~~Người đã Duyệt có nhận Kịch bản được không?~~ | **Đã chốt SWS-D9:** kịch bản chỉ Producer duyệt; người giữ Review vẫn nhận Script |
| Q-2 | ~~Khoá Canon, duyệt dịch, người dịch thuộc khe nào?~~ | **Đã chốt SWS-D10:** thêm `Translation`; duyệt dịch và khoá Canon là `Review` |
| Q-3 | Writer trong Series do Producer tạo (`OwnershipMode=Studio`) có quyền sửa thiết lập Series không? | Không, giữ COL-16 (`canEditBasics=false`). Khe Script không cho sửa thiết lập |
| Q-4 | ~~Vẽ/Chữ hết việc mở có chuyển sang Duyệt được không?~~ | **Đã chốt SWS-D11:** được khi Producer phân công |
| Q-5 | ~~Hết việc còn xem, góp ý không?~~ | **Đã chốt SWS-D12:** còn xem và góp ý |
| Q-6 | Publisher: có cần `WorkType.Publish` không? | Không. Publisher giữ vai cấp Studio (Q44), không nhận khe, không hiện trong `assignable-members` |
| Q-7 | Producer tự nhận việc (tự duyệt ô Review chương theo Q59) có bị luật dính không? | Có. Producer nhận Duyệt ở Series nào thì cũng không nhận Vẽ/Chữ ở Series đó. Quyền quản lý vẫn còn |
| Q-8 | Gỡ người khỏi Studio rồi mời lại: dòng Review cũ có còn khoá không? | Còn khoá, vì lịch sử theo Series và không xoá |
| Q-9 | Khe mặc định nhiều người (2 Artist) thì tự điền khi tạo chương ra sao? | Ô tiền kỳ chỉ tự điền khe Script và Review. Ô Vẽ/Chữ vẫn do Producer giao hoặc dùng Automation R1 cân tải trong khe |
