# Plan 43: Hoàn thiện luồng phân việc theo khe (sau plan 41)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Đóng các chỗ hở còn lại của luồng phân việc: nhắc hạn oan, hạn tính sai khi có nhánh song song, gỡ khoá duyệt không ghi lý do, khoá Duyệt oan, người sau bị nén hạn khi khâu trước nộp muộn. Đồng thời áp các quyết định SWS-D14 đến SWS-D17.

**Architecture:** Sửa tại chỗ trong code plan 41 (`Features/SeriesWork`, `Features/Attention`, `Features/TaskGrid`), không thêm tầng dịch vụ mới. Sóng A không có migration và xong trước demo 30/12. Sóng B có 1 migration, chờ Kiên duyệt. Sóng C là tính năng P2 của plan 38 mục #4.

**Tech Stack:** .NET 9, EF Core + PostgreSQL, MediatR, xUnit + FluentAssertions. React 19 + TS, TanStack Query, Vitest.

**Spec:** bản nháp `SEP490/plan_41_slot_assignment_optimization_ui_design_guide.md` (Kiên đưa 2026-12-27) cùng phần bổ sung về người rời Studio và trễ dây chuyền. Quyết định: `41_SERIES_WORK_SLOTS_PLAN.md` (SWS-D1 đến SWS-D17). Nhắc hạn: `38_ASSIGNMENT_UNHAPPY_CASE_RESEARCH.md`.

## Global Constraints

- V3-D2: hệ thống chỉ nhắc, báo, cảnh báo. Không tự gỡ việc, không tự dời hạn. Mọi đổi hạn do Producer bấm.
- BR-06 (`403` khi tự duyệt bài mình nộp), BR-11 (`xmin` → `409`), BR-40 (vòng sửa 3 báo Producer), ASG-09 (lô việc luôn có hạn) giữ nguyên.
- Migration mới: báo Kiên và chờ duyệt trước khi chạy. API tự áp migration lúc khởi động.
- UI: theo `docs/spec/DESIGN_RULES.md`. Màu chỉ qua token `studio-*` (`studio-mint`, `studio-amber`, `studio-danger`, tone info của `Badge`/`Alert`). Không mã hex, không class `stone-*`. Icon Lucide, không emoji. Chữ nhỏ nhất `text-xs`. Dùng primitive `shared/ui` (`Alert`, `Drawer`, `ConfirmDialog`, `Field`, `MemberSelect`, `Tabs`).
- Chữ hiển thị: song ngữ `locales/vi` và `locales/en`, lấy đúng câu ở mục *Chữ giao diện*. Không hiện mã lỗi thô. Không "vui lòng". Ngày định dạng qua `Intl.DateTimeFormat`.
- Test: chỉ `dotnet test --filter`, chỉ thư mục vitest cụ thể. Không chạy cả bộ test.
- Git: worktree riêng theo task, gộp `--no-ff` vào `trungkien` ở máy, không push. Commit theo Conventional Commits, tối đa 72 ký tự.

## Thuật ngữ (tên trong bản nháp → tên trong code)

| Bản nháp | Code | Tiếng Việt trên UI |
|---|---|---|
| `Assignment` | `StageTaskLot` (lô việc) + `StageTask` (ô việc); ngoài ra `ChangeRequest`, `ChapterEdition`, `PageTranslationReview`, `BibleEntryRevision` | Lô việc, ô việc |
| `Assignment.Status` `Assigned/InProgress/ReworkRequired/Submitted/UnderReview/Approved` | `StageTaskStatus` (cùng tên) | — |
| `BlockedByUpstream` | `StageTask.Status == Assigned && ReadyAt == null` | Chờ khâu trước |
| `UnlockedAt` | `StageTask.ReadyAt` | — |
| `RevokedAt` | `SeriesWorkSlot.EndedAt` | — |
| `AiGenerationJob` | `AiImageDraft` | Bản AI |
| `pipeline_stages.estimated_days` | `PipelineStage.EstimatedDurationDays` (đã có) | — |
| `/assignment-eligibility` | `GET .../assignable-members?workType=` (đã có, trả `IsEligible`, `BlockedReason`) | — |
| `POST /review-sessions/{id}/release-lock` | `POST .../tasks/{taskId}/release-review` (đã có) | Thu hồi khoá duyệt |
| `series_sla_policies` | cột `series.sla_preset` (SWS-D17) | Nhịp nhắc việc |
| `IWorkWriteGuard` | `HasSeriesRoleAsync` (ghi) + kiểm "ô thuộc lô của mình" sẵn trong từng handler | — |

Bảng thuật ngữ chung đã cập nhật ở `docs/standards/PanelForge_Ubiquitous_Language_and_State_Glossary.md` §2.1, §2.2, §3.4.

## Chữ giao diện

Luật: `panelforge-hub/.agents/skills/ux-microcopy/SKILL.md` (sổ nhãn §12, công thức lỗi §7, xác nhận §7, badge §5). Thêm vài luật tiếng Việt tham khảo từ [longhang2004/vietnamese-humanizer](https://github.com/longhang2004/vietnamese-humanizer) (MIT) và [hungv47/marketing-skills `vn-tone`](https://github.com/hungv47/marketing-skills/blob/main/skills/vn-tone/SKILL.md) (MIT), chỉ lấy phần hợp với chữ giao diện:

- **Câu chủ động, có người làm.** Viết "Lan đã thu hồi khoá", không "Khoá đã được thu hồi bởi Lan".
- **Động từ thật đứng đầu.** Bỏ "thực hiện việc", "tiến hành", "sự", "việc" mở câu. Viết "Dời hạn", không "Thực hiện việc dời hạn".
- **Bỏ chữ thừa kiểu dịch máy:** "một cách", "rằng" sau "cho thấy", "của … của …" lồng nhau.
- **Một kiểu xưng hô:** "bạn" xuyên suốt. Không "quý khách", không trộn "người dùng".
- **Không trợ từ** (nhé, nha, ạ) trên màn làm việc. Nút giữ mệnh lệnh ngắn.
- **Không gạch dài "—"** trong câu tiếng Việt. Ngày qua `Intl.DateTimeFormat` (vi ra `20/01/2027`).
- **Thuật ngữ sản xuất giữ như studio đang gọi:** Pencil, Inking, Canon, Series Bible. Không dịch gượng.
- **Tên người và khâu cụ thể thay cho chữ chung chung:** "Inking của Hà", không "công đoạn tiếp theo của thành viên".

| Mã | Chỗ hiện | vi | en |
|---|---|---|---|
| C-01 | Lỗi 409 `REVIEWER_LOCKED` (`errors.json`) | Người này đã duyệt bài ở Series này nên không nhận Vẽ, Chữ hoặc Dịch được nữa. | This person has reviewed work in this series, so they can't take art, lettering or translation here. |
| C-02 | Dòng lý do dưới tên trong ô chọn người | Đã duyệt bài ở Series này | Has reviewed in this series |
| C-02b | Lỗi `REVIEWER_LOCKED_CHAPTER` (B2) | Người này đã duyệt chương {chapter} nên không nhận Vẽ, Chữ hoặc Dịch ở chương này. Chương khác vẫn nhận được. | This person reviewed {chapter}, so they can't take art, lettering or translation there. Other chapters are fine. |
| C-02c | Dòng lý do, B2 | Đã duyệt chương này | Reviewed this chapter |
| C-03 | Tiêu đề hộp thu hồi (A6) | Thu hồi khoá duyệt của {name}? | Release {name}'s review lock? |
| C-04 | Thân hộp | Trang {page} về lại hàng chờ duyệt. {name} nhận thông báo kèm lý do. | Page {page} goes back to the review queue. {name} gets a notice with your reason. |
| C-05 | Nhãn ô lý do | Lý do | Reason |
| C-05b | Placeholder | vd: Lan nghỉ ốm từ hôm qua | e.g. Lan has been off sick since yesterday |
| C-06 | Lỗi dưới ô | Lý do cần ít nhất 10 ký tự | Reason needs at least 10 characters |
| C-07 | Hai nút | Thu hồi khoá · Để nguyên | Release lock · Keep it |
| C-08 | Lỗi 400 từ BE | Cần ghi lý do khi thu hồi khoá duyệt của người khác. | Add a reason to release someone else's review lock. |
| C-09 | Thông báo cho người bị thu hồi | {actor} đã thu hồi khoá duyệt trang {page}, {chapter}. Lý do: {reason} | {actor} released your review lock on page {page}, {chapter}. Reason: {reason} |
| C-10 | Banner chỉ xem, không có việc (A7) | Bạn chỉ xem và góp ý được. Chương này không có việc nào của bạn. | You can view and comment here. You have no work in this chapter. |
| C-11 | Banner chỉ xem, lô đã chuyển người | Lô này đã chuyển cho {name}. Bạn vẫn xem và góp ý được. | This lot now belongs to {name}. You can still view and comment. |
| C-12 | Nhãn chọn nhịp (B4) | Nhịp nhắc việc | Reminder cadence |
| C-13 | Lựa chọn | Hằng tuần · Hai tuần · Hằng tháng | Weekly · Every two weeks · Monthly |
| C-14 | Mô tả Hằng tuần | Bài chờ 12 giờ chưa ai mở duyệt thì nhắc Editor. | Remind the editor when a submission waits 12 hours unopened. |
| C-15 | Mô tả Hai tuần | Bài chờ 24 giờ chưa ai mở duyệt thì nhắc Editor. | Remind the editor when a submission waits 24 hours unopened. |
| C-16 | Mô tả Hằng tháng | Bài chờ 48 giờ chưa ai mở duyệt thì nhắc Editor. | Remind the editor when a submission waits 48 hours unopened. |
| C-17 | Nhãn chọn phạm vi khoá | Người đã duyệt | After someone reviews |
| C-18 | Lựa chọn | Không nhận việc sản xuất ở cả bộ · Chỉ không nhận ở chương đã duyệt | No production work in the series · No production work in chapters they reviewed |
| C-19 | Mô tả lựa chọn 1 | Ai đã duyệt một chương thì không vẽ, làm chữ hay dịch ở bộ này nữa. | Anyone who reviews a chapter stops doing art, lettering or translation in this series. |
| C-20 | Mô tả lựa chọn 2 | Hợp với studio ít người: duyệt Ch.01 xong vẫn vẽ được Ch.02. | Suits small studios: review chapter 1, still draw chapter 2. |
| C-21 | Badge ô việc (C2) | Trễ do khâu trước | Late upstream |
| C-22 | Tooltip badge | {stage} nộp muộn {days} ngày. | {stage} came in {days} days late. |
| C-23 | Thông báo Producer, bị nén (C1) | {name} nộp {stage} muộn {late} ngày. {nextStage} của {nextName} chỉ còn {left}/{need} ngày. | {name} delivered {stage} {late} days late. {nextName}'s {nextStage} now has {left} of {need} days. |
| C-24 | Thông báo Producer, đã quá hạn | {nextStage} của {nextName} đã quá hạn dù chưa bắt đầu được. | {nextName}'s {nextStage} is overdue before it could start. |
| C-25 | Thông báo người làm sau (C2) | {stage} trang {pages} đang trễ. {nextStage} của bạn có thể bắt đầu muộn hơn dự kiến. | {stage} for pages {pages} is running late. Your {nextStage} may start later than planned. |
| C-26 | Tiêu đề khối xem trước (C3) | Khâu sau bị ảnh hưởng | Later stages affected |
| C-27 | Một dòng | {stage} · Trang {pages} · còn {left}/{need} ngày | {stage} · Pages {pages} · {left} of {need} days left |
| C-28 | Ô tick | Dời hạn các khâu sau thêm {days} ngày | Move later stages by {days} days too |
| C-29 | Alert quá ngày phát hành | Chương sẽ xong sau ngày phát hành {date}. | The chapter will finish after its release date, {date}. |

Số nhiều tiếng Anh dùng `_one`/`_other` (`1 day`, `2 days`). Thêm key thì chạy `npm run i18n:check` (gồm `copy:check`).

## Phần bản nháp không làm (lý do)

| Mục bản nháp | Lý do |
|---|---|
| Dịch vụ `IWorkWriteGuard` 3 khoá | Khoá 1 đã xong ở BE `47301f95`. Khoá 2 nằm trong handler Start/Submit. Khoá 3 là `xmin`. |
| Redis huỷ quyền tức thời | Mỗi request đã đọc `WorkspaceMembers` từ DB, nên người bị gỡ bị chặn ngay ở request kế tiếp. |
| Trạng thái mới `UnassignedNeedsHandoff`, `OrphanedLock`, `Orphaned` cho AI | `RemoveWorkspaceMemberCommand` đã trả việc về chưa giao và báo Producer (UHC-07). Bộ quét có `OrphanWork`, `ReviewLockHeld`. Bản AI của người cũ không Accept được vì Accept đòi quyền ghi. |
| `409 MEMBER_HAS_ACTIVE_WORK` chặn gỡ | Trái UHC-07, nơi Producer giao lại ngay trong cùng transaction. |
| Người Producer cuối cùng rời | Owner không gỡ được, nên Studio luôn còn người quản lý. |
| Bỏ qua cuối tuần, đệm ngày phát hành, bản tin 08:30 | Studio chưa có múi giờ và lịch nghỉ. Ghi lại thành câu hỏi mở Q43-1. |
| Tách trang khi bàn giao, `workload-summary` | Để sau, sau sóng C. |

## Review Focus

1. Ô chờ khâu trước (`ReadyAt == null`) không được sinh nhắc sắp hạn, quá hạn, hay leo thang lên Producer.
2. Pipeline có 2 nhánh song song (Ink ∥ Lettering) tính hạn theo nhánh dài nhất, không cộng cả hai.
3. Người chỉ được gán khe `Review` rồi gỡ ngay, chưa duyệt gì, vẫn nhận được Vẽ.
4. Thành viên chưa từng giữ việc ở Series mở được trang đọc và gửi được góp ý, nhưng `PUT`/`POST` ghi trả `403`.
5. Producer gỡ khoá duyệt của người khác mà không ghi lý do thì bị chặn (`400`). Người đang duyệt tự trả khoá thì không cần lý do.

---

## Sóng A — trước demo 30/12, không migration

### Task A1: Bộ quét bỏ qua ô chờ khâu trước

**Files:**
- Modify: `PanelForge_FA26SE251/src/PanelForge.Application/Features/Attention/LotDetector.cs`
- Test: `PanelForge_FA26SE251/test/PanelForge.UnitTests/Attention/LotDetectorTests.cs` (tạo nếu chưa có, theo mẫu test detector có sẵn trong thư mục)

**Interfaces:** không đổi chữ ký.

- [ ] **Step 1: Viết test hỏng** `LotDue_AllCellsWaitingUpstream_RaisesNothing`: lô Active, hạn đã qua, 3 ô `Assigned` với `ReadyAt == null` → `DetectAsync` trả rỗng. Thêm `LotDue_OneReadyCell_RaisesOverdue`: 1 trong 3 ô có `ReadyAt` → trả 1 mục `AttentionKind.LotOverdue`.
- [ ] **Step 2: Chạy** `dotnet test test/PanelForge.UnitTests --filter "FullyQualifiedName~LotDetectorTests"`. Mong đợi: test đầu FAIL.
- [ ] **Step 3: Sửa phép đếm** trong `LotDetector.DetectAsync`: chỉ đếm ô có `t.ReadyAt != null` (Assigned, InProgress) hoặc `ReworkRequired`.
- [ ] **Step 4: Chạy lại**, mong đợi PASS.
- [ ] **Step 5: Commit** `fix(assignment): skip upstream-blocked cells in lot due scan`

### Task A2: Hàng chờ duyệt Gate 2 tính giờ từ nhánh nộp sau cùng

**Files:**
- Modify: `PanelForge_FA26SE251/src/PanelForge.Application/Features/Attention/ReviewQueueDetector.cs`
- Test: `PanelForge_FA26SE251/test/PanelForge.UnitTests/Attention/ReviewQueueDetectorTests.cs`

**Interfaces:**
- Consumes: `TaskGridRules.AwaitingSiblingBranch`, `StageDependencies.SiblingBranchEnds(stage, pipeline)`.

- [ ] **Step 1: Viết test hỏng** `ReviewQueue_BranchesMerge_ClockStartsAtLastSubmission`: trang 1, Ink nộp lúc `now-60h`, Lettering nộp lúc `now-10h`, `ReviewQueueHours = 48` → không có mục nào. Đổi Lettering sang `now-50h` → có 1 mục `ReviewQueueStale`.
- [ ] **Step 2: Chạy** `--filter "FullyQualifiedName~ReviewQueueDetectorTests"`, mong đợi FAIL.
- [ ] **Step 3: Sửa** để mốc chờ của một ô là `max(SubmittedAt)` của các ô cuối nhánh cùng trang (`SiblingBranchEnds`). Ngưỡng 48h và 96h so với mốc đó.
- [ ] **Step 4: Chạy lại**, mong đợi PASS.
- [ ] **Step 5: Commit** `fix(assignment): start gate 2 review clock at last branch submit`

### Task A3: Hạn ASG-09 theo đường găng

**Files:**
- Modify: `PanelForge_FA26SE251/src/PanelForge.Application/Features/TaskGrid/Queries/GetAutoAssignPlan/GetAutoAssignPlanQuery.cs` (`SuggestedDueDate`, `PlanDueDate`)
- Test: `PanelForge_FA26SE251/test/PanelForge.UnitTests/TaskGrid/AutoAssignDueDateTests.cs`

**Interfaces:**
- Consumes: `StageDependencies.DirectPrerequisites(stage, pipeline)`.
- Produces: `internal static int DaysAfter(PipelineStage stage, IReadOnlyList<PipelineStage> generated)` = R(s), số ngày dài nhất từ sau `stage` tới công đoạn cuối. `internal static int DaysThrough(PipelineStage stage, IReadOnlyList<PipelineStage> generated)` = C(s), số ngày dài nhất từ đầu tới hết `stage`. Ngày của một công đoạn là `EstimatedDurationDays ?? DefaultStageDays` (3).

- [ ] **Step 1: Viết test hỏng.** Pipeline Pencil(3) → Ink(2) ∥ Lettering(4) → Review(1):
  - `DaysAfter(Pencil) == 5` (max(2,4) + 1), không phải 7.
  - `DaysThrough(Review) == 8` (3 + 4 + 1).
  - `SuggestedDueDate(release 2027-01-20, Pencil)` = 2027-01-15 23:59 UTC.
  - Pipeline tuyến tính 3 công đoạn cho kết quả như cũ.
- [ ] **Step 2: Chạy** `--filter "FullyQualifiedName~AutoAssignDueDateTests"`, mong đợi FAIL.
- [ ] **Step 3: Viết `DaysAfter`, `DaysThrough`** bằng đệ quy có nhớ trên `DirectPrerequisites`. `SuggestedDueDate` dùng `DaysAfter`, `PlanDueDate` dùng `DaysThrough`. Sửa comment "nhánh song song cũng cộng dồn".
- [ ] **Step 4: Chạy lại** cùng bộ lọc cộng `GetAutoAssignPlan`, mong đợi PASS.
- [ ] **Step 5: Commit** `fix(assignment): compute default due dates on the critical path`

### Task A4: Khoá Duyệt theo việc duyệt thật (SWS-D14)

**Files:**
- Modify: `PanelForge_FA26SE251/src/PanelForge.Application/Features/SeriesWork/Common/SeriesCapabilities.cs` (`HasEverReviewedAsync`)
- Test: `PanelForge_FA26SE251/test/PanelForge.UnitTests/SeriesWork/SeriesWorkSlotTests.cs`

**Interfaces:**
- Produces: `HasEverReviewedAsync(db, seriesId, userId, ct)` giữ chữ ký, đổi nghĩa: `true` khi trong Series có `StageTaskSubmission.DecidedByUserId == userId`, hoặc `ChangeRequest.CreatedByUserId == userId`, hoặc `BibleEntryRevision.LockedById == userId`, hoặc `PageTranslationReview.ReviewedByUserId == userId`. Ba caller (`WorkConflictValidator` 2 chỗ, `GetAssignableMembersQuery`) không đổi.

- [ ] **Step 1: Viết test hỏng** `ReviewSlotEndedWithoutDecision_CanTakeArtwork` (gán khe Review, gỡ, giao Artwork → thành công). Giữ test có sẵn: đã có quyết định duyệt rồi gỡ khe → `409 REVIEWER_LOCKED`. Thêm `ActiveReviewSlot_StillBlocksArtwork`.
- [ ] **Step 2: Chạy** `--filter "FullyQualifiedName~SeriesWorkSlot|FullyQualifiedName~WorkConflict"`, mong đợi test mới FAIL.
- [ ] **Step 3: Viết lại `HasEverReviewedAsync`** bằng 4 truy vấn `AnyAsync` lọc theo `SeriesId` của chương hoặc Bible.
- [ ] **Step 4: Chạy lại**, mong đợi PASS.
- [ ] **Step 5: Sửa chữ FE** cho khớp nghĩa mới, theo bảng *Chữ giao diện* (C-01, C-02): `errors.json` `WORK_CONFLICT_REVIEWER_LOCKED` và `production.json` `REVIEWER_LOCKED`. Chữ cũ "Đã nhận Duyệt" sai nghĩa sau SWS-D14.
- [ ] **Step 6: Commit** `feat(assignment): lock reviewers only after a real review action`

### Task A5: Thành viên Studio xem và góp ý mọi Series (SWS-D16)

**Files:**
- Modify: `PanelForge_FA26SE251/src/PanelForge.Infrastructure/Services/WorkspaceAuthorizationService.cs` (`HasSeriesReadRoleAsync`)
- Test: `PanelForge_FA26SE251/test/PanelForge.UnitTests/Authorization/SeriesRoleGateFilterTests.cs`

**Interfaces:**
- Produces: `HasSeriesReadRoleAsync` trả `true` cho thành viên Active vai `Member` hoặc `Producer` của Studio chứa Series, không cần khe. `Publisher` theo luật cũ (khe đã có). `HasSeriesRoleAsync` (ghi) không đổi.

- [ ] **Step 1: Viết test hỏng** `MemberWithoutSlot_CanReadAndComment_ButCannotWrite`: GET một endpoint đọc → 200; POST `script-comments` (có `AllowFormerHolders`) → 200; PUT lưu canvas → 403.
- [ ] **Step 2: Chạy** `--filter "FullyQualifiedName~SeriesRoleGateFilterTests"`, mong đợi FAIL.
- [ ] **Step 3: Sửa** `HasSeriesReadRoleAsync`, cập nhật comment SWS-D12 thành SWS-D16. Đổi tên cờ `AllowFormerHolders` thành `AllowStudioReaders` và sửa 6 chỗ dùng.
- [ ] **Step 4: Chạy lại** cùng bộ lọc cộng `SeriesCapabilityAuthTests`, `Story`, mong đợi PASS. Test cũ `EndedArtworkSlot_CanRead_ButCannotWrite` vẫn đúng.
- [ ] **Step 5: Commit** `feat(api): let every studio member read and comment on series`

### Task A6: Lý do khi thu hồi khoá duyệt

**Files:**
- Modify: `PanelForge_FA26SE251/src/PanelForge.API/Controllers/TaskGridController.cs` (`ReleaseReview` nhận body)
- Modify: `PanelForge_FA26SE251/src/PanelForge.Application/Features/TaskGrid/Commands/ClaimStageTaskReview/ClaimStageTaskReviewCommand.cs`
- Modify: `panelforge-fe/src/services/` (hàm gọi `release-review`, tìm bằng grep `release-review`), nút gỡ khoá trong màn duyệt (tìm bằng grep tên hàm service đó)
- Test BE: `PanelForge_FA26SE251/test/PanelForge.UnitTests/TaskGrid/ClaimStageTaskReviewTests.cs`. Test FE: file `.test.tsx` cạnh component nút gỡ khoá.

**Interfaces:**
- Produces: `record ReleaseReviewRequest(string? Reason)`. `ClaimStageTaskReviewCommand(Guid ChapterId, Guid TaskId, Guid ActorId, bool Open, string? Reason = null)`. Người gỡ khác người đang giữ khoá mà `Reason` rỗng hoặc ngắn hơn 10 ký tự → `Result.Failure(..., ResultErrorCodes.Validation)` (400), câu lỗi C-08. Có lý do thì ghi `AuditLog` (action `REVIEW_LOCK_RELEASED`, kèm lý do) và gửi thông báo C-09 cho người giữ khoá cũ.

- [ ] **Step 1: Viết test hỏng BE**: `ProducerReleasesOthersLock_WithoutReason_Is400`, `ProducerReleasesOthersLock_WithReason_NotifiesHolder`, `HolderReleasesOwnLock_NoReasonNeeded`.
- [ ] **Step 2: Chạy** `--filter "FullyQualifiedName~ClaimStageTaskReview"`, mong đợi FAIL.
- [ ] **Step 3: Sửa command và controller** như Interfaces.
- [ ] **Step 4: Chạy lại**, mong đợi PASS.
- [ ] **Step 5: FE**: khi người bấm không phải người giữ khoá, mở `ConfirmDialog` có `Field` lý do (bắt buộc, tối thiểu 10 ký tự), gửi `{ reason }`. Chữ lấy từ C-03 đến C-07. Test: không cho gửi khi lý do dưới 10 ký tự, nút huỷ ghi "Để nguyên".
- [ ] **Step 6: Chạy** `npx vitest run <thư mục component>` và `npm run typecheck`, mong đợi PASS.
- [ ] **Step 7: Commit** `feat(assignment): require a reason to release another review lock`

### Task A7: Banner chỉ xem trên bàn làm việc

**Files:**
- Modify: `panelforge-fe/src/shared/features/production/ContributorChapterFrame.tsx`
- Create: `panelforge-fe/src/shared/features/production/useWriteAccess.ts`
- Test: `panelforge-fe/src/shared/features/production/useWriteAccess.test.ts`

**Interfaces:**
- Produces: `useWriteAccess(): { readOnly: boolean; markForbidden: () => void }`. `readOnly` bật khi frame biết người dùng không giữ ô nào ở chương (dữ liệu ô đã có trong frame), hoặc khi một mutation ghi trả 403 và gọi `markForbidden`. Bàn Artist, Letterer, Writer đọc `readOnly` để tắt nút ghi.

- [ ] **Step 1: Viết test hỏng**: `readOnly` false mặc định; gọi `markForbidden` → true.
- [ ] **Step 2: Chạy** `npx vitest run src/shared/features/production/useWriteAccess.test.ts`, mong đợi FAIL.
- [ ] **Step 3: Viết hook**. Trong frame, khi `readOnly`, đặt `Alert` tone info ngay dưới thanh đầu của `Workbench`, icon Lucide `Lock`. Câu C-10 khi người dùng không có việc ở chương, C-11 khi lô vừa chuyển sang người khác (nhận `{name}` từ dữ liệu lô). Khung góp ý và lịch sử vẫn mở.
- [ ] **Step 4: Nối `markForbidden`** vào `onError` (status 403) của các mutation lưu canvas, tải ảnh, nộp bài trên 3 bàn. Không văng trang lỗi.
- [ ] **Step 5: Chạy** `npx vitest run src/shared/features/production`, `npm run typecheck`, `npm run i18n:check`, `npm run ui:debt`, mong đợi PASS.
- [ ] **Step 6: Commit** `feat(ui): show read-only banner when user holds no work`

---

## Sóng B — sau demo, 1 migration (chờ Kiên duyệt)

### Task B1: Migration `AddSeriesSchedulePolicy`

**Files:**
- Modify: `PanelForge_FA26SE251/src/PanelForge.Domain/Entities/Content/Series.cs`
- Create: `PanelForge_FA26SE251/src/PanelForge.Domain/Enums/ReviewerLockPolicy.cs`, `SlaPreset.cs`
- Modify: cấu hình EF của `Series`; tạo migration bằng `dotnet ef migrations add AddSeriesSchedulePolicy`

**Interfaces:**
- Produces: `enum ReviewerLockPolicy { SeriesScoped, ChapterScoped }`, `enum SlaPreset { Weekly, BiWeekly, Monthly }`. `Series.ReviewerLockPolicy` (mặc định `SeriesScoped`), `Series.SlaPreset` (mặc định `Monthly`), `Series.SetSchedulePolicy(ReviewerLockPolicy, SlaPreset)`. Cột `reviewer_lock_policy varchar(24)`, `sla_preset varchar(16)`, lưu dạng chuỗi, `NOT NULL DEFAULT`.

- [ ] **Step 1:** thêm enum, property, cấu hình; tạo migration. Kiểm `Up` chỉ có 2 `AddColumn`, `Down` chỉ có 2 `DropColumn`.
- [ ] **Step 2:** báo Kiên tên migration và SQL, dừng chờ duyệt.
- [ ] **Step 3:** `dotnet build PanelForge.slnx`, mong đợi thành công.
- [ ] **Step 4: Commit** `feat(assignment): add series reviewer lock and sla preset columns`

### Task B2: Khoá Duyệt theo chương (SWS-D15)

**Files:**
- Modify: `PanelForge.Domain/Rules/WorkConflictRules.cs`, `Features/SeriesWork/Common/WorkConflictValidator.cs`, `SeriesCapabilities.cs`, `Queries/GetAssignableMembers/GetAssignableMembersQuery.cs`
- Test: `test/PanelForge.UnitTests/SeriesWork/ReviewerLockPolicyTests.cs`

**Interfaces:**
- Consumes: `Series.ReviewerLockPolicy` (B1), `HasEverReviewedAsync` (A4).
- Produces: `SeriesCapabilities.ReviewedChapterIdsAsync(db, seriesId, userId, ct) -> Task<HashSet<Guid>>`. `WorkConflictValidator.EnsureCanTakeAsync` nhận thêm `Guid? chapterId`. Mã lỗi mới `REVIEWER_LOCKED_CHAPTER` (409, `errorDetails.chapterId`), chữ FE C-02b và C-02c. `GetAssignableMembersQuery` nhận `chapterId` tuỳ chọn.

- [ ] **Step 1: Viết test hỏng**: `ChapterScoped_ReviewedCh1_CanTakeArtworkOnCh2`; `ChapterScoped_ReviewedCh1_CannotTakeArtworkOnCh1` (409 `REVIEWER_LOCKED_CHAPTER`); `ChapterScoped_ReviewedAny_CannotTakeDefaultArtworkSlot` (409 `REVIEWER_LOCKED`); `SeriesScoped_BehavesAsBefore`.
- [ ] **Step 2: Chạy** `--filter "FullyQualifiedName~ReviewerLockPolicy|FullyQualifiedName~SeriesWork"`, mong đợi FAIL.
- [ ] **Step 3: Sửa** như Interfaces. Khe mặc định (không có `chapterId`) luôn xét toàn Series.
- [ ] **Step 4: Chạy lại**, mong đợi PASS.
- [ ] **Step 5: Commit** `feat(assignment): support chapter-scoped reviewer locks`

### Task B3: Ngưỡng nhắc việc theo preset (SWS-D17)

**Files:**
- Modify: `Features/Attention/AttentionOptions.cs`, các detector dùng ngưỡng giờ (`ReviewLockDetector`, `ReviewQueueDetector`, `PreProductionIdleDetector`, kho kịch bản)
- Create: `Features/Attention/AttentionThresholds.cs`
- Test: `test/PanelForge.UnitTests/Attention/AttentionThresholdsTests.cs`

**Interfaces:**
- Produces: `record AttentionThresholds(int ReviewLockHours, int ReviewQueueHours, int PreProductionIdleDays, int ScriptPoolDays)`, `static AttentionThresholds For(SlaPreset preset, AttentionOptions defaults)`. Giá trị: `Weekly` (8, 12, 5, 5), `BiWeekly` (16, 24, 7, 7), `Monthly` = giá trị trong `AttentionOptions` (24, 48, 7, cấu hình kho hiện tại). Mức báo Producer vẫn là gấp đôi mức đầu. Nhắc trước hạn 24h, leo thang 24h, BR-40 vòng 3 không đổi theo preset.

- [ ] **Step 1: Viết test hỏng**: `For(Weekly)` trả đúng 4 số trên; `ReviewLock_WeeklySeries_NotifiesAt8h`.
- [ ] **Step 2: Chạy** `--filter "FullyQualifiedName~Attention"`, mong đợi FAIL.
- [ ] **Step 3: Sửa** detector đọc `SlaPreset` của Series từ chương đang quét rồi lấy `AttentionThresholds.For`.
- [ ] **Step 4: Chạy lại**, mong đợi PASS.
- [ ] **Step 5: Commit** `feat(assignment): apply sla preset thresholds per series`

### Task B4: Cài đặt Series trên FE

**Files:**
- Modify: `panelforge-fe/src/roles/producer/views/SeriesSettingsView.tsx`, `services/series.service.ts`
- Modify BE: lệnh cập nhật cài đặt Series nhận `reviewerLockPolicy`, `slaPreset` (Producer/Owner)
- Test: test có sẵn cạnh `SeriesSettingsView`

- [ ] **Step 1:** hai `SelectMenu` theo C-12 đến C-20. Mỗi lựa chọn có một dòng mô tả `text-xs` nêu con số thật, không nêu tên preset lần nữa.
- [ ] **Step 2:** test lưu gửi đúng 2 giá trị enum; chạy vitest thư mục producer views, `typecheck`, `i18n:check`.
- [ ] **Step 3: Commit** `feat(producer): add reviewer lock and reminder cadence settings`

---

## Sóng C — trễ dây chuyền (plan 38 mục #4, P2)

### Task C1: Cảnh báo người sau bị nén hạn

**Files:**
- Create: `Features/Attention/DownstreamSqueezeDetector.cs`; Modify: `Domain/Enums/AttentionKind.cs` (thêm `DownstreamSqueezed`, `DownstreamOverdue`), nơi đăng ký detector
- Test: `test/PanelForge.UnitTests/Attention/DownstreamSqueezeDetectorTests.cs`

**Interfaces:**
- Produces: với mỗi lô việc có ô chờ khâu trước, `AvailableDays = (lô.DueDate - max(now, hạn lô khâu trước)).Days`. `<= 0` → `DownstreamOverdue`; `0 < AvailableDays < EstimatedDurationDays` → `DownstreamSqueezed`. Gửi Producer (Warning) câu C-23 hoặc C-24, không đổi hạn.

- [ ] **Step 1:** kiểm `AttentionItem.Kind` lưu dạng chuỗi hay số. Lưu số thì chỉ thêm giá trị vào cuối enum. Không cần migration.
- [ ] **Step 2: Viết test hỏng**: Pencil hạn ngày 10 quá hạn, hôm nay ngày 12, Ink hạn ngày 13, ước tính 3 ngày → 1 mục `DownstreamSqueezed`. Hôm nay ngày 14 → `DownstreamOverdue`. Khâu trước chưa quá hạn → không có gì.
- [ ] **Step 3:** chạy `--filter "FullyQualifiedName~DownstreamSqueeze"`, FAIL; viết detector; chạy lại, PASS.
- [ ] **Step 4: Commit** `feat(assignment): warn producer when upstream delay squeezes next stage`

### Task C2: Nhãn "Trễ từ khâu trước" và báo người sau

**Files:**
- Modify: DTO ô việc trong `Features/TaskGrid` (thêm `int? UpstreamDelayDays`), `LotDetector` (thông báo C-25 cho người giữ lô phía sau khi lô khâu trước quá hạn)
- Modify FE: thẻ ô việc trên lưới tiến độ hiện `Badge` amber C-21, số ngày nằm trong `Tooltip` C-22 (badge tối đa 3 từ)
- Test: BE test DTO; FE test thẻ ô

**Interfaces:**
- Produces: `UpstreamDelayDays = max(0, (ReadyAt - hạn lô khâu trước).Days)`, null khi chưa sẵn sàng.

- [ ] **Step 1:** viết test BE hỏng (ReadyAt trễ hơn hạn khâu trước 2 ngày → 2), sửa, PASS.
- [ ] **Step 2:** FE hiện badge khi `UpstreamDelayDays > 0`; i18n; test; vitest thư mục lưới tiến độ.
- [ ] **Step 3: Commit** `feat(assignment): flag cells delayed by an upstream stage`

### Task C3: Xem trước tác động khi Producer dời hạn

**Files:**
- Modify: `Features/TaskGrid/Commands/UpdateStageTaskLot/UpdateStageTaskLotCommand.cs` (thêm `bool ShiftDownstream = false`)
- Create: `Features/TaskGrid/Queries/PreviewLotDueChange/PreviewLotDueChangeQuery.cs`; endpoint `GET .../lots/{lotId}/due-change-preview?newDueDate=`
- Modify FE: hộp sửa hạn lô việc
- Test: BE `PreviewLotDueChangeTests`, `UpdateStageTaskLotTests`; FE test hộp sửa hạn

**Interfaces:**
- Produces: `record LotDueImpactDto(Guid LotId, string StageName, DateTime CurrentDue, int AvailableDaysAfter, bool Squeezed)` và `record LotDueChangePreviewDto(IReadOnlyList<LotDueImpactDto> Downstream, DateOnly? ProjectedFinish, bool PassesRelease)`. `ShiftDownstream = true` dời mọi lô phía sau cùng số ngày, trong một transaction, mỗi lô ghi audit.

- [ ] **Step 1:** test hỏng: dời Pencil +2 ngày → preview liệt kê lô Ink với `Squeezed = true`; `ShiftDownstream = true` → hạn Ink +2; `false` → hạn Ink giữ nguyên.
- [ ] **Step 2:** chạy, FAIL; viết; chạy lại, PASS.
- [ ] **Step 3:** FE: dưới ô ngày, khối C-26 liệt kê lô phía sau bị ảnh hưởng (mỗi dòng C-27), checkbox không tích sẵn C-28. Khi `PassesRelease = false`, hiện `Alert` tone danger C-29. i18n; test; typecheck.
- [ ] **Step 4: Commit** `feat(assignment): preview and opt-in cascade when moving a lot due date`

---

## Câu hỏi mở

| Mã | Câu hỏi |
|---|---|
| Q43-1 | Có tính hạn theo ngày làm việc (bỏ thứ 7, chủ nhật, Tết) không? Cần thêm múi giờ và lịch nghỉ cho Studio. |
| Q43-2 | Có gom thông báo không gấp thành bản tin đầu ngày không? Cần múi giờ Studio. |

## Thứ tự và người làm

- Sóng A: A1, A2, A3, A4, A5 là BE, độc lập, mỗi task một worktree. A6, A7 có phần FE. A7 làm sau A5 để test đúng luật đọc.
- Sóng B: B1 trước, B2 và B3 song song, B4 cuối.
- Sóng C: C1 trước, C2 và C3 sau.
