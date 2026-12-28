# 03 · GIAO VIỆC, PIPELINE & KANBAN (`ASG`)

> **Thay bởi [plan 41](41_SERIES_WORK_SLOTS_PLAN.md) (2026-12-26):** Phần phân vai theo Series (`series_members`, `SeriesMembersModal`, `GetSeriesMemberRoleAsync`, Spec D10) đã thay bằng khe việc `WorkType` và luật xung đột Duyệt.

> **Rà ngày 2026-12-25** (đọc mã `trungkien`: BE `8efd29c1`, FE `f88a1d10`; không chạy test). Khối này đúng hơn các ô trạng thái cũ bên dưới.
> - **Đã xong:** ASG-01, 02, 05, 06, 12. Giao theo khoảng trang ở Gate 1 đã thay bằng lưới việc (ASG-09..11).
> - **Bỏ:** ASG-03. `CarvedOut` không còn, ô việc tính theo trang.
> - **Còn làm (PLR-1):** ASG-04. Sau khi Phác thảo được duyệt, dời khung (`UpdatePanelCoordinatesCommand`) không đánh dấu ô Lên mực và Đặt chữ là cũ.
> - Thay người, trả sửa khi người nộp đã rời: xem [31](31_V3_UNHAPPY_CASE_PLAN.md) (UHC-07, UHC-08).

> **Spec:** Phần II (2.1 giao việc theo giai đoạn, 2.2 1..N Artist), Module 2 mục 2, BR-07/23 (ghi theo Page/Panel được giao), BR-19 (phụ thuộc công đoạn), BR-30 (chuyển phạm vi giữa chừng).
> **Thay cho:** plan tổng P1-02 (phần giao Page), P1-03, P5-01; `archive/IMPLEMENTATION_PLAN_V2_5.md` Phase 3.
> **Repo:** `PanelForge_FA26SE251`, `panelforge-fe`.
> **Phụ thuộc:** ASG-01 cần [SCR-10](01_SCRIPT_PLAN.md) (ApproveScript) và [REL-01](06_RELEASE_PLAN.md) (ChapterStatus).

---

## 1. Đã xong

| Hạng mục | Bằng chứng |
|---|---|
| Giao việc theo Chapter / Page / Panel, kế hoạch giao việc, giao hàng loạt | `WorkflowEntityType.{Chapter,Page,Panel}`, `CreateAssignmentPlanCommand`, `CreateBulkAssignmentCommand` (V2.5 3.1 "Default Chapter Assignee" = việc cấp Chapter) |
| Tách phạm vi khỏi việc cả chương | `StageProgressRules.CarvedOutAsync`, `ResolvePanelsAsync` |
| Ghi theo phạm vi việc (403 ngoài phạm vi) | `Assignments/Common/WorkScopeGuard.cs`, dùng trong mọi handler CanvasElements |
| Chuyển phạm vi giữa chừng + chuyển CR (BR-30) | `TransferAssignmentScopeCommand`, `ChangeRequest.TransferTo`, FE `CreateAssignmentModal.tsx:900` |
| Cờ ảnh hưởng ⚑ + Keep/Rework | `StageProgressRules.FlagImpactedWorkAsync`, `ResolveImpactReviewCommand` |
| Phân tầng thành viên 2 cấp & Gán vai trò theo Series (Spec D10) | Studio chỉ mời `Producer`/`Member` (`InviteMemberModal`); Series phân vai độc lập (`series_members`, `SeriesMembersModal`, `GetSeriesMemberRoleAsync`) |
| Cross-Studio My Work Hub (UIQ-11q) | `GET /api/me/work`, view `/my-work` (`MyWorkHubView.tsx`), dải nhiệm vụ cá nhân tại `/workspaces` |
| Miễn gate ảnh cho công đoạn Lettering của Artist (BR-31) | `f433c00` skip artwork gate, chỉ kiểm soát balloon/dialogue |

## 2. Task

#### ASG-01 · Gate 1 một chạm: Approve Script & giao Page — BE + FE · 🟡 · cũ P1-02
- [ ] BE `StartChapterProductionCommand(ChapterId, PageAssignments[{artistId, pageFrom, pageTo}], LettererAssignments?)` trong 1 transaction: `ApproveScriptCommand` (SCR-10) → tạo việc Page (tái dùng `CreateAssignmentPlan`/`CreateBulkAssignment`) → `Chapter.StartProduction()` (REL-01) → audit.
- [ ] Hỗ trợ 1 Artist cho cả chương (việc cấp Chapter) hoặc chia dải trang; kiểm tra dải trang chồng lấn → 409 (V2.5 3.2).
- [ ] FE tab "Gate 1" trong `ChapterReleaseModal` (REL-03 tạo khung): kết quả Bible gate, chọn Artist theo dải trang, Letterer tuỳ chọn, một nút.
- [ ] i18n vi/en; test.
- **DoD:** Producer bấm 1 nút → kịch bản Frozen + Kanban có thẻ Page cho từng Artist. Sau đó làm REL-02 (chặn trang chưa giao ở Gate 3).
- **Rà soát 2026-11-13:** Gate 1 hiện là `FreezeChapterScriptCommand` (D12), **không giao Page** và **không kiểm Bible Gate** (D11). Bước "kết quả Bible gate" ở FE lấy từ `GET /api/chapters/{id}/cast` (`gate.blockers`, [BIB-14](02_BIBLE_PLAN.md)/[BIB-16](02_BIBLE_PLAN.md), Q16); `ApproveScriptCommand` của SCR-10 đã được thay bằng `FreezeChapterScriptCommand`.

#### ASG-02 · Ink ∥ Lettering song song sau Pencil (BR-19) — BE + FE · 🟡 · cũ P1-03
> 2026-11-28: Lưới giao việc V3 (StageTask) đã chạy song song theo `PipelineStage.Track`: nhánh A = Ink → Color (Color tuỳ chọn, Manga tắt Color thì cổng Editor nằm ở Ink), nhánh B = Lettering. Gate 2 chỉ duyệt được khi bước cuối của mọi nhánh của trang đã nộp (`StageDependencies.SiblingBranchEnds`, 409 nếu chưa; hàng đợi duyệt trả `awaitingStageName`). Đường V2 (Assignment) vẫn tuần tự, coi là cũ. Series mới không còn stage Review cấp chương (Kien chốt).
- [ ] Đọc `SubmitAssignmentCommand.cs` (~200–320) và `StageProgressRules.cs`: hiện chạy tuần tự Ink → Letter → Review.
- [ ] Nộp Pencil Page X → mở đồng thời track Ink (Artist trang/Inker) và track Lettering (Letterer nếu được giao, không thì chính Artist).
- [x] Gate 2 chỉ mở khi cả 2 track `Submitted` (lưới V3); kích hoạt ghép composite ([ART-08](04_ARTWORK_PLAN.md)).
- [ ] Pipeline template mặc định: thêm cờ "parallel group" nếu cần.
- [ ] FE Kanban hiển thị 2 track song song mỗi Page.
- [x] Test: Ink xong, Letter chưa xong → chưa vào review (lưới V3).

#### ASG-03 · Xác minh thứ tự ưu tiên Panel > Page > Chapter — BE · ✅ 🔍 · plan tổng M2-06
- [ ] Đọc `WorkScopeGuard` + `CarvedOutAsync`, viết test: việc Panel của B nằm trong trang của A → A bị 403 ở Panel đó, B ghi được.

#### ASG-04 · Cờ ảnh hưởng chéo khi đổi layout — BE · 🔍 · V2.5 3.4
- [ ] Xác minh đổi toạ độ/xoá Panel (`UpdatePanelCoordinatesCommand`, `DeletePanelCommand`) có gắn ⚑ cho việc stage sau đã Approved; nếu chưa, gọi `FlagImpactedWorkAsync`.

#### ASG-05 · SignalR production hub — BE + FE · ❌ · cũ P5-01
- [ ] `ProductionHub` group `chapter:{id}` / `page:{id}`, kiểm tra quyền Workspace khi join.
- [ ] Phát sự kiện: assignment đổi trạng thái, Ink mới, self-rollback, CR tạo/đóng, cờ Check Balloon.
- [ ] FE: invalidate TanStack Query theo sự kiện; `LetteringWorkspace` tự đổi ảnh nền.

#### ASG-06 · Kanban trung thực & tải công việc — FE · ❌ · từ UIQ GĐ5, Lucian #181
- [ ] `WorkflowBoardView.tsx`: gỡ số viết cứng ("99.4% AI Continuity", "3.2 hrs / page", "1.4 hrs avg") và Sparkles không phải AI (phần chung ở UIQ-01).
- [ ] (Tuỳ chọn) Thanh tải công việc Artist trong `CreateAssignmentModal` dùng số việc mở thật từ API.

#### ASG-07 · Chặn việc sản xuất trước Gate 1 — BE + FE · ✅ · lưới V3 (BE 218bc8b6, FE dc4ada53), V2 (BE 830a61f8)
- **Lỗi:** `Chapter.IsContentEditable` gồm cả `PreProduction`; `CreateAssignment`, `CreateAssignmentPlan`, `CreateBulkAssignment`, `StartAssignment` chỉ kiểm `AssignmentRules.ChapterNotEditableReason` (`AssignmentRules.cs:14`) → Producer giao được việc Artist/Letterer/Editor và Artist bắt đầu vẽ khi kịch bản còn `Draft`, bỏ qua Gate 1.
- [x] [BE] Thêm `AssignmentRules.ProductionNotStartedReason(chapter)`: việc vai Artist / Letterer / Editor (stage Layout, Pencil, Ink, Lettering, Review) chỉ tạo và bắt đầu được khi `Status == InProduction` → 409 "Chương chưa qua Gate 1 (Bắt đầu sản xuất)". Áp vào 4 handler trên và `SubmitChapterManuscriptCommand`.
- [x] [BE] Quyết định khi kịch bản bị mở lại (`InProduction` + `ScriptStatus.Draft`): việc đang làm vẫn tiếp tục (không chặn), chỉ cảnh báo; ghi rõ trong comment.
- [x] [BE] Test: chương `PreProduction` → tạo việc Artist 409; sau Bắt đầu sản xuất → 201.
- [x] ~~[FE] `CreateAssignmentModal` / Kanban~~ (FE không còn màn tạo việc V2; nút Bắt đầu nhận 409 từ BE): chương `PreProduction` ẩn nút giao việc sản xuất, hiện gợi ý "Chờ Producer bắt đầu sản xuất".
- **DoD:** không thể có việc sản xuất nào trên chương chưa qua Gate 1. Khi ASG-01 xong, việc Page được tạo ngay trong Gate 1.
- **Chốt 2026-12-03 (A10):** chặn cả đường lưới V3 (`AssignStageTaskLotsCommand`, bảng Phân công, `TaskGridBoard`): chương chưa qua Gate 1 thì lưới chỉ xem, không giao. **Không có kế hoạch nháp.**

#### ASG-08 · Sửa lỗi chọn người và giữ yêu cầu sửa khi đổi người — BE + FE · ✅ · BE bb13f51a, FE 666c80fe
- [x] [FE] Danh sách người nhận lấy theo vai trò Series (người giữ vai trò của Series + Producer của studio), không theo vai trò Workspace: `StartProductionModal`, `TaskGridBoard` (chọn nhiều cột khác vai trò, dropdown đổi người). Bảng Phân công đã đúng (`seriesAssignableMembers`).
- [x] [FE] Bảng Phân công (`TaskAssignForm`) hỏi xác nhận khi đổi người cho ô đang làm hoặc đang sửa, thay vì gửi `confirmStartedWork: true` không hỏi.
- [x] [BE] Đổi người cho ô `ReworkRequired`: chuyển ChangeRequest còn mở sang người mới (`ChangeRequest.TransferTo`), giữ `FlaggedPanelIds` và trạng thái Cần sửa (hiện `StageTask.AssignTo` xoá danh sách panel và đưa ô về Assigned; người mới bấm "Đã sửa" bị 403).
- **DoD:** người không thuộc Series không hiện trong mọi ô chọn; người mới nhận ô đang sửa thấy đúng panel cần sửa và đóng được yêu cầu sửa.

#### ASG-09 · Gate 1 chia việc theo mode — BE + FE · ✅ · BE 2b140c5e, FE eefca18f
- [x] Mode: **Theo trang** (các công đoạn Artist dùng chung người và cách chia), **Theo công đoạn** (mỗi công đoạn một người, cả chương), **Kết hợp** (từng công đoạn tự chọn danh sách người).
- [x] Chia đều tự động theo **số trang**, dải trang **liền nhau**, không đều thì lệch tối đa 1 trang (10 trang / 3 người = 4/3/3); vẫn cho sửa dải tay.
- [x] Xem trước bảng trang × công đoạn × người, số trang và số việc đang mở của từng người; trang chưa có người chỉ **cảnh báo**, không chặn.
- [x] Letter mặc định giao Letterer của Series; Artist được chọn nhận Letter nhưng **không bao giờ nhận việc dịch** (dịch không phải công đoạn lưới, Gate 1 không giao).
- [x] Hạn gợi ý theo ngày phát hành, sửa được; mọi lô tạo ở Gate 1 có hạn.
- [x] Cho chọn giao hết các công đoạn hay chỉ công đoạn đầu (phần sau R1 tự giao); mặc định giao hết.
- [x] Gate 1 chỉ chạy khi kịch bản đã khoá; sau Gate 1 không thêm/xoá trang (kịch bản không đổi nên không có trang mới phải chia lại).
- [x] [BE] `StartChapterProductionCommand` nhận `StageAssignments` (công đoạn, người, dải trang, hạn) thay cho `PageAssignments` chung; đường cũ vẫn chạy. Công đoạn cấp chương bị từ chối.
- **Ghi chú:** FE bắt buộc công đoạn Artist đầu có ít nhất một người; trang khác còn trống chỉ cảnh báo. Hạn gợi ý: cộng dồn số ngày ước tính của công đoạn (mặc định 3), co giãn để công đoạn cuối xong đúng ngày phát hành. Mode chưa lưu vào Series/chương (ASG-10).

> **Thay thế 2026-12-09 (A7):** Gate 1 không còn chia việc. Hộp Gate 1 bỏ phần chọn mode/người/hạn; request chỉ còn `ExpectedSubmittedVersionId`, kết quả bỏ `Lots`. Phần chia đều/hạn gợi ý của ASG-09 nay chỉ còn ở Tự giao trên Bảng việc.

#### ASG-10 · Lưu kế hoạch chia việc và cho R1 theo kế hoạch — BE + FE · ✅ · BE 77a28f1c, FE 145af4da
- [x] Mode và cách chia đặt mặc định ở Series, từng chương được đổi khi qua Gate 1; lưu lại cùng chương.
- [x] R1 (`TaskGridAutomation.AssignNextStagesAsync`) giao công đoạn sau theo kế hoạch của chương; thêm chế độ "giữ người của công đoạn" cho mode Theo công đoạn (hiện chỉ có KeepPageOwner / BalanceOnly theo cài đặt Studio).
- **Ghi chú:** cột mới `series.default_split_mode`, `chapters.split_mode`, `chapters.split_plan` (jsonb), migration `20261203130000_AddChapterSplitPlan` (chưa áp vào DB dev). Mode mặc định của Series lưu từ hộp Gate 1 (tích "Lưu làm mặc định"), không có màn cài đặt riêng. R1 đi theo kế hoạch trước, người trong kế hoạch rời Series thì về chế độ Studio. Chế độ Studio mới `KeepStageHolder`.
- **Thay thế 2026-12-09 (A7):** Gate 1 không còn ghi `chapters.split_plan` hay `series.default_split_mode`. R1 và gợi ý Tự giao vẫn đọc kế hoạch đã lưu của các chương cũ; chương mới không có kế hoạch nên R1 theo chế độ Studio.
- **Gỡ hẳn 2026-12-10 (Kiên chốt, không giữ dữ liệu cũ):** chia việc làm trên Lưới sau Start Production. Bỏ `chapters.split_plan`, `chapters.split_mode`, `series.default_split_mode` (migration `RemoveUnreadAiAndSplitModeColumns`, `RemoveChapterSplitPlan`); R1 và gợi ý Tự giao chỉ còn chế độ Studio và cân tải.

#### ASG-11 · Lưới cho biết việc nào đổi được và quy trình bàn giao — BE + FE · ✅ · BE 3eab5e8f, FE 18c5d68e + 32cc7c66
- [x] Ba nhóm ô trên lưới: **chưa làm** (Chưa giao / Đã giao chưa bắt đầu: đổi tự do), **đang làm** (Đang làm / Cần sửa: đổi qua bàn giao), **khoá** (Đã nộp, Đang duyệt, Đã duyệt, Đầu vào đã đổi: rê chuột thấy lý do và việc cần làm). Lọc "Chỉ ô chưa bắt đầu"; tích cả cột tự bỏ ô khoá và báo số ô bỏ qua.
- [x] Ô đang làm hiện: người, ngày bắt đầu, **hoạt động gần nhất** (sự kiện trang của người đó ở lớp công đoạn), số panel đã có ảnh / tổng, hạn, vòng sửa và số yêu cầu sửa mở. Màu: xanh có hoạt động trong 24 giờ, vàng 2–3 ngày không động, đỏ quá 3 ngày hoặc quá hạn.
- [x] Ngăn chi tiết ô: bản đang làm (chưa nộp), bản nộp gần nhất kèm góp ý, yêu cầu sửa còn mở.
- [x] Hộp **Chuyển giao**: người mới (đúng vai trò Series, kèm số việc đang gánh), lý do bắt buộc (nghỉ / chậm / chất lượng / khác), cách tiếp nhận (**mặc định làm tiếp bản hiện tại**, hoặc làm lại từ bản đã duyệt của công đoạn trước, bản cũ vẫn giữ trong lịch sử), hạn mới, ghi chú bàn giao.
- [x] Sau chuyển giao: người cũ mất quyền ghi ngay (lần lưu canvas kế tiếp bị chặn, báo đã chuyển), cả hai nhận thông báo, ô tách sang lô mới, ghi lịch sử ai chuyển, từ ai sang ai, lý do.
- [x] "Chuyển cả lô": ô chưa bắt đầu chuyển thẳng, ô đang làm xác nhận một lần, ô đã nộp bỏ qua và báo lại.
- [x] Quyền: Producer chuyển mọi ô; **Editor chuyển ô ở công đoạn mình duyệt**, Producer được báo.
- [x] [BE] `dryRun` trả kết quả theo từng ô (đổi / cần xác nhận / khoá + lý do).
- **Ghi chú:** bàn giao đi qua `POST /task-grid/lots` (`reassign` + `reason`, `note`, `takeover`); ô đang làm bắt buộc lý do, Khác cần ghi chú. "Làm lại" thêm phiên bản artwork mới của công đoạn, trỏ cùng Asset với bản mới nhất của công đoạn vẽ tiền đề (bản dở vẫn trong lịch sử); không đụng lớp canvas. Editor = Editor của Series, "công đoạn mình duyệt" = công đoạn có cổng duyệt. Nhật ký `HANDOVER_STAGE_TASKS` / `REASSIGN_STAGE_TASKS`. Hoạt động gần nhất lấy max(bắt đầu, đổi trạng thái ô, lần tải ảnh của công đoạn trên trang), **chưa tính sửa element canvas**. Lọc "Chỉ ô chưa bắt đầu" là làm mờ ô khác. Bỏ ô khoá + báo số ô bỏ qua làm ở "Chuyển cả lô"; nút "Chọn cột" vẫn chỉ chọn ô chưa giao. Ngăn chi tiết ô ghép ảnh bản đang làm từ artwork của công đoạn tải sau lần nộp gần nhất (chưa vẽ lớp chữ) và liệt kê yêu cầu sửa Open/Resolved của ô (`GET .../change-requests?stageTaskId=`).

#### ASG-12 · Cải thiện luồng sửa bài — BE + FE · ✅ · BE 12d63966 + 22061964, FE 547ce5ef
- [x] Người trả sửa **chọn hạn sửa** khi gửi yêu cầu sửa (gợi ý +2 ngày), lưu vào hạn của ChangeRequest, không đổi hạn lô.
- [x] Từ vòng sửa thứ 3 (`ReworkRound` ≥ 3) báo Producer.
- [x] Impact Review: Editor quyết Giữ / Làm lại ở công đoạn mình duyệt; Producer vẫn quyết mọi ô; lưu ai quyết.
- [x] Thẻ trên bảng hiện "Sửa lần N · số yêu cầu mở · hạn sửa".
- [ ] (Sau) Mở lại vài panel thì chỉ gắn cờ đầu vào đã đổi cho ô sau có chứa các panel đó, không cả trang.
- **Ghi chú:** hạn sửa gửi qua `reworkDueDate` của `POST .../request-changes`, lưu vào `ChangeRequest.DueDate`; lưới và danh sách việc của Series trả hạn sớm nhất của yêu cầu còn mở (`reworkDueDate`) và `reworkRound`. Mở lại ô đã duyệt chưa nhận hạn sửa (không tạo yêu cầu sửa). Báo Producer từ vòng 3 đã có sẵn (BR-40). Impact Review: `resolve-impact` mở cho Editor ở công đoạn có cổng duyệt, Producer được báo, nhật ký `RESOLVE_IMPACT_REVIEW`; gợi ý AI Smart Ripple vẫn chỉ Producer.

## 2B. Quyết định chia việc (chốt 2026-12-03)

| # | Câu hỏi | Chốt |
|---|---|---|
| A1 | Mode lưu ở đâu | Series đặt mặc định, từng chương được đổi |
| A2 | Chia đều theo gì | Số trang; không đều thì lệch tối đa 1 trang |
| A3 | Kiểu dải trang | Liền nhau |
| A4 | Mode Kết hợp | Có |
| A5 | Sót trang ở Gate 1 | Chỉ cảnh báo |
| A6 | Letter | Mặc định Letterer; Artist được nhận Letter, không được nhận việc dịch |
| A7 | Gate 1 giao gì | ~~Cho chọn hết / công đoạn đầu; mặc định hết~~ → **Không giao gì** (Kiên chốt 2026-12-09): Gate 1 chỉ đóng băng kịch bản, sinh lưới và chuyển chương sang InProduction; Producer giao người và hạn trên Lưới V3 |
| A8 | Hạn ở Gate 1 | Gợi ý theo ngày phát hành, sửa được |
| A9 | Trang thêm sau khi chia | Không xảy ra: chia sau khi khoá kịch bản, không đổi kịch bản |
| A10 | Giao trước Gate 1 | Chặn, không có nháp |
| B1 | Đổi người khi đang làm | Được, qua quy trình bàn giao (ASG-11) |
| B2 | Ai được đổi | Producer; Editor ở công đoạn mình duyệt |
| B3 | Bài dở dang | Mặc định làm tiếp; cho chọn làm lại từ đầu |
| C1 | Yêu cầu sửa khi đổi người | Chuyển sang người mới, giữ panel cần sửa |
| C2 | Hạn sửa | Người trả sửa chọn, gợi ý +2 ngày |
| C3 | Sửa nhiều lần | Báo Producer từ vòng 3 |
| C4 | Impact Review | Editor quyết ở công đoạn mình duyệt; Producer quyết tất cả |
| C5 | Phạm vi cờ ảnh hưởng | Theo panel, làm sau |

Đã có sẵn, không cần làm: ô công đoạn sau chỉ bắt đầu được khi ô công đoạn trước cùng trang đã duyệt (`TaskGridRules.PrerequisitesApproved`).

## 3. Changelog

| Ngày | Task | Trạng thái | Nhánh / Commit | Ghi chú |
|---|---|---|---|---|
| 2026-11-12 | — | Lập kế hoạch | — | Từ plan tổng P1-02/P1-03/P5-01 và V2.5 Phase 3 |
| 2026-12-03 | ASG-07..12 | Lập kế hoạch | — | Kiên chốt mode chia việc, bàn giao, sửa bài (mục 2B); backlog TASK-22 (.1 ASG-08, .2 ASG-07, .3 ASG-09, .4 ASG-10, .5 ASG-11, .6 ASG-12) |
| 2026-12-03 | ASG-08 | ✅ | trungkien · BE `bb13f51a`, FE `666c80fe` | Người nhận theo vai trò Series; xác nhận đổi người việc đang làm; yêu cầu sửa và panel cần sửa đi theo người mới |
| 2026-12-03 | ASG-07 | 🟡 | trungkien · BE `218bc8b6`, FE `dc4ada53` | Lưới V3 chặn giao lô trước Gate 1 (409, kể cả dryRun), lưới chỉ xem; đường V2 (`CreateAssignment`…) chưa chặn |
| 2026-12-03 | ASG-09 | ✅ | trungkien · BE `2b140c5e`, FE `eefca18f` | Gate 1 nhận `StageAssignments`; modal 3 mode (Theo trang / Theo công đoạn / Kết hợp), chia đều dải liền nhau, hạn theo ngày phát hành, xem trước và cảnh báo trang trống; TASK-22.3 |
| 2026-12-03 | ASG-10 | ✅ | trungkien · BE `77a28f1c`, FE `145af4da` | Lưu mode + kế hoạch ở chương, mặc định ở Series; R1 theo kế hoạch kèm hạn; chế độ Giữ người của công đoạn; TASK-22.4 |
| 2026-12-03 | ASG-11 | ✅ | trungkien · BE `3eab5e8f`, FE `18c5d68e`, `32cc7c66` | Bàn giao có lý do + cách tiếp nhận, Editor ở công đoạn có cổng duyệt, dryRun từng ô, chuyển cả lô, màu hoạt động, ngăn chi tiết hiện bản đang làm + yêu cầu sửa mở; TASK-22.5 |
| 2026-12-03 | ASG-12 | ✅ | trungkien · BE `12d63966`, `22061964`, FE `547ce5ef` | Hạn sửa trên yêu cầu sửa, Editor xử lý Impact Review, thẻ bảng việc hiện vòng sửa · yêu cầu mở · hạn sửa; TASK-22.6 |
| 2026-12-03 | ASG-V2 | ✅ | trungkien · BE `f8d473b9`, FE `17bd1b14`, `12fe912d`, `8931d55a`, `892df43e` | Gỡ luồng giao việc V2 (Assignment/Submission): bỏ endpoint tạo/kế hoạch/nộp/duyệt/chuyển giao và màn FE tương ứng; luật dùng chung (quyền, cổng AI, khoá chương, tiến độ, bộ đếm, nhắc hạn) chỉ đọc lưới. Bảng `assignments` giữ làm lịch sử; TASK-22.7 |
| 2026-12-03 | ASG-07/11/12 | 🔧 | trungkien · BE `4159eda8`, FE `26955ddc`, `19b9568d` | Kiểm tra luồng trên trình duyệt: form giao việc ở Bảng việc hỏi lý do bàn giao và bỏ ô khoá; đổi hạn ô đang làm cùng người không còn bị coi là bàn giao và không mất trạng thái Đang làm; màn duyệt trang của Editor chọn hạn sửa, BE mặc định +2 ngày; mục Phân công trước Gate 1 không còn báo đủ công đoạn theo check trang |
| 2026-12-03 | ASG-07 | ✅ | trungkien · BE `830a61f8` | Đường V2 chặn việc sản xuất trước Gate 1: `CreateAssignment`, `CreateAssignmentPlan`, `CreateBulkAssignment` (qua `AssignmentBatchPlanner`), `StartAssignment` trả 409 cho công đoạn Artist / Letterer / Editor khi chương còn `PreProduction`; `SubmitChapterManuscript` chặn luôn. Việc kịch bản của Writer không bị chặn. FE không cần đổi |
| 2026-12-03 | ASG-09/10/12 | 🔧 | trungkien · BE `efbcb767`, FE `e150e8bb` | Rà modal giao việc theo luồng: Gate 1 luôn gửi đủ kế hoạch mọi công đoạn kể cả khi "Chỉ giao công đoạn đầu" (trước đây kế hoạch các công đoạn sau bị mất) và bắt buộc có hạn từng dải (FE + BE 400); hạn gợi ý theo ngày địa phương; Tự giao trên Bảng việc theo kế hoạch của chương, luôn gợi ý hạn (mặc định 3 ngày/công đoạn, ảnh hưởng cả hạn R1), chặn xác nhận khi thiếu hạn, Artist nhận được Letter (A6); hạn sửa ở mọi chỗ trả sửa (duyệt chương, duyệt trang, thẻ việc); quyền lưới theo vai trò Series |
| 2026-12-03 | ASG-07 | 🔧 | trungkien · FE `d15756fa` | `GridTab` chỉ còn xem (bỏ khung chọn ô + giao việc cũ, giao việc qua Bảng việc); xoá `AutoAssignScriptLinesModal` và `pageService.autoAssignScriptLines` không còn dùng; màn đọc chương của Writer gửi hạn sửa |
| 2026-12-09 | A7 / ASG-09 / ASG-10 | ✅ | trungkien · BE `158e01cc`, FE `64d77672` | Kiên chốt: Gate 1 không giao việc. `StartChapterProductionCommand` chỉ kiểm Bible, bản kịch bản (Q26) và manifest (D2), đóng băng kịch bản, sinh lưới (trừ Series AI, Q45), chuyển InProduction; request chỉ còn `ExpectedSubmittedVersionId`, kết quả bỏ `Lots`. FE bỏ bộ chia việc Gate 1, hộp nhắc giao trên lưới, sau khi bắt đầu mở tab Lưới; TASK-22.9 |
