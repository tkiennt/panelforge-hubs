# 38 · NGHIÊN CỨU LUỒNG CHIA VIỆC VÀ TÌNH HUỐNG HỎNG (assignment × UHC)

> **Thay bởi [plan 41](41_SERIES_WORK_SLOTS_PLAN.md) (2026-12-26):** Các dòng nói về `RemoveSeriesMemberCommand`, `SeriesMembershipRulesTests` và đổi vai Series là hiện trạng trước plan 41; bảng `series_members` đã thay bằng khe việc `WorkType`.

> **Loại:** Báo cáo nghiên cứu, chỉ đề xuất. Không đổi state machine, không thêm vai trò, không tạo task Backlog.
> **Lập ngày:** 2026-12-25.
> **Đo trên:** BE `trungkien` `8efd29c1` · FE `trungkien` · nhánh `feature/uhc-02-be` `00456cd6` (worktree `panelforge-agent-uhc-02`).
> **Nguồn trong repo:** [Master Spec V3](../../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md) §4, §12 · [03](03_ASSIGNMENT_PLAN.md) · [31](31_V3_UNHAPPY_CASE_PLAN.md) · [State Machine Standards](../../standards/PanelForge_State_Machine_Naming_Standards.md) §5.4 · Backlog TASK-88, 88.1–88.6.
> **Giới hạn:** Không build, không chạy test (máy thiếu RAM). Mọi nhận định về code là đọc tĩnh. Đường dẫn BE viết tắt `App/` = `PanelForge_FA26SE251/src/PanelForge.Application/Features/`, `Dom/` = `PanelForge_FA26SE251/src/PanelForge.Domain/`.

---

## 0. Tóm tắt

1. **Đơn vị giao việc là ô (Trang × Công đoạn)** trên Lưới V3 (`StageTask`), gom theo **lô** (`StageTaskLot`, một người + một công đoạn + một hạn). Gate 1 không giao gì (A7, 2026-12-09); Producer giao trên Lưới sau Gate 1. Luồng V2 (`Assignment`) đã gỡ, bảng giữ làm lịch sử.
2. **Plan 31 và backlog đang lệch code.** UHC-00 (bảng `attention_items`, `AttentionScanWorker`) đã xong; UHC-01 đã có 8 detector trên `trungkien` (`cc65f784`) dù TASK-88.2 vẫn ghi *To Do*; UHC-03 đã xong C1–C3, C5. Phần còn hở lớn nhất là **người rời Studio/Series** (UHC-02) và **màn "Cần xử lý"** (UHC-05: BE chưa có endpoint đọc, FE chưa gọi).
3. **`feature/uhc-02-be` nên gộp, không viết lại**, nhưng phải sửa 2 lỗi trước khi gộp: **số enum `NotificationType` 70–72 trùng** với `WalletTopupExpired`/`WalletRefunded`/`SystemAnnouncement` đã có trên `trungkien`, và phiếu sửa "để Producer giao" dùng `Guid.Empty` làm người chịu trách nhiệm. 6 file xung đột đều là xung đột cộng dồn (hai bên cùng thêm dòng).
4. **Ưu tiên demo:** (1) gộp UHC-02 đã sửa; (2) endpoint + khối "Cần xử lý" cho Producer; (3) lưu trữ chương đang sản xuất không để lô treo; (4) các ca còn lại để sau demo.

---

## 1. Luồng chia việc hiện tại

### 1.1. Ai giao, giao gì

| Khía cạnh | Hiện trạng | Bằng chứng |
|---|---|---|
| Thời điểm | Chỉ sau Gate 1 (`InProduction`). Trước đó lưới chỉ xem, giao trả 409 | Plan 03 ASG-07, A10; `App/Assignments/Common/AssignmentRules.cs:23` `ProductionNotStartedReason` |
| Gate 1 | Đóng băng kịch bản, sinh lưới, chuyển `InProduction`. Không giao người, không hạn | Plan 03 A7; `App/Assignments/Commands/StartChapterProduction/StartChapterProductionCommand.cs` |
| Đơn vị | Ô `StageTask` = (Trang, Công đoạn); ô cấp chương khi `PageId` null (Review cấp chương) | `Dom/Entities/Workflow/StageTask.cs:15-19` |
| Gom nhóm | Lô `StageTaskLot`: một `AssigneeUserId`, một `AssignedRole`, một `PipelineStageId`, `DueDate`, `Brief` | `Dom/Entities/Workflow/StageTaskLot.cs:13-25` |
| Ai giao | Producer (mọi ô); Editor của Series ở công đoạn có cổng duyệt; Producer được báo | Plan 03 ASG-11, B2 |
| Người nhận | Thành viên đúng vai trò Series (+ Producer Studio) | Plan 03 ASG-08; `PipelineStage.CanBeHeldBy` `Dom/Entities/Workflow/PipelineStage.cs:41` |
| Tự giao (R1) | Khi ô trước được duyệt, giao công đoạn sau theo chế độ Studio (`KeepPageOwner`/`BalanceOnly`/`KeepStageHolder`) | `App/TaskGrid/Common/TaskGridAutomation.cs:74` `AssignNextStagesAsync` |
| Gợi ý người duyệt (R2) | Editor Series ít ô chờ nhất, khác người nộp; không có thì Producer/Owner | `App/TaskGrid/Common/TaskGridRules.cs:251` `SuggestReviewersAsync` |
| Lệnh giao/bàn giao | `POST /task-grid/lots` (`AssignStageTaskLotsCommand`): `reassign`, `reason` (Absent/Slow/Quality/Other), `note`, `takeover` (Continue/Restart), `dryRun` | `App/TaskGrid/Commands/AssignStageTaskLots/AssignStageTaskLotsCommand.cs:28, 120, 192-212` |

### 1.2. Trạng thái ô (`StageTaskStatus`)

`Unassigned(0) · Assigned(1) · InProgress(2) · Submitted(3) · UnderReview(4) · Approved(5) · ReworkRequired(6) · Cancelled(7)` (`Dom/Enums/StageTaskStatus.cs`). Lô: `Active · Completed · Closed`, suy ra từ ô (`StageTaskLot.RefreshStatus`, `StageTaskLot.cs:60`). Cờ phụ trên ô: `IsInputOutdated` + `OutdatedReason` (Impact Review), `FlaggedPanelIds`, `ReviewerUserId` + `ReviewClaimedAt`, `ReworkRound`, `ReadyAt`.

```mermaid
stateDiagram-v2
    [*] --> Unassigned: Gate 1 sinh lưới
    Unassigned --> Assigned: AssignTo (Producer/Editor, R1)
    Assigned --> InProgress: Start [tiền đề đã duyệt, đầu vào không lỗi thời]
    Assigned --> Unassigned: Unassign / người rời Studio
    InProgress --> Unassigned: Unassign / người rời Studio
    InProgress --> Assigned: ReturnToWaiting (BR-27.1 tự lùi Pencil)
    InProgress --> Submitted: Submit [công đoạn có cổng duyệt]
    InProgress --> Approved: Submit [không có cổng duyệt]
    Submitted --> InProgress: Withdraw (người làm rút bài)
    Submitted --> Submitted: Submit lại (BR-27, bản cũ Superseded)
    Submitted --> UnderReview: OpenReview (Editor nhận khoá)
    UnderReview --> Submitted: ReleaseReview (nhả khoá)
    UnderReview --> Approved: Approve [đúng SubmissionId, canvas chưa đổi]
    UnderReview --> ReworkRequired: RequestChanges (ReworkRound++)
    Approved --> ReworkRequired: Reopen (mở lại ô đã duyệt)
    ReworkRequired --> InProgress: Start
    ReworkRequired --> Unassigned: Unassign / người rời
    Assigned --> Cancelled: Cancel (trang bị bỏ)
    Cancelled --> Unassigned: Revive
```

Nguồn: `Dom/Entities/Workflow/StageTask.cs:65-345`. Mọi ô có `RowVersion` (`StageTask.cs:44`) cho optimistic concurrency (BR-11).

### 1.3. Luồng đầu cuối của một trang

```mermaid
flowchart TD
  G1{"Gate 1<br/>Frozen · InProduction · sinh lưới"} --> U["Ô Unassigned<br/>Lưới V3"]
  U -->|"Producer / Editor giao lô<br/>(người, công đoạn, hạn)"| A["Assigned"]
  A -->|"Start: tiền đề Approved<br/>TaskGridRules.PrerequisitesApproved"| IP["InProgress<br/>WorkScopeGuard: chỉ người giữ ô ghi được"]
  IP -->|Submit, công đoạn không cổng| AP["Approved"]
  IP -->|Submit, cổng duyệt| S["Submitted<br/>R2 gợi ý Editor"]
  S -->|Withdraw| IP
  S -->|"OpenReview<br/>ReviewClaimedAt"| UR["UnderReview<br/>trang khoá ghi mọi vai (UHC-Q1)"]
  UR -->|ReleaseReview| S
  UR -->|"RequestChanges theo lớp Tranh/Chữ<br/>ChangeRequest + hạn sửa"| RW["ReworkRequired<br/>ReworkRound++, ≥3 báo Producer"]
  RW -->|Start| IP
  UR -->|"Approve<br/>so SubmissionId + canvas"| AP
  AP -->|"R1 tự giao công đoạn sau"| NEXT["Ô công đoạn sau Assigned"]
  AP -->|"Reopen kèm lý do"| RW
  AP -.->|"Mở lại tiền đề → ô sau đã bắt đầu<br/>MarkInputOutdated"| IR{"Impact Review<br/>Keep / Rework"}
  IR -->|Keep| NEXT
  IR -->|Rework| RW
  AP -->|"Mọi nhánh (Ink∥Letter) xong<br/>StageDependencies.SiblingBranchEnds"| G2{"Gate 2 · Duyệt Final"}
  G2 -->|100% trang| G3{"Gate 3 · Producer khoá snapshot"}
  subgraph BG["Job nền AttentionScanWorker, 15 phút, chỉ báo"]
    D1["Lô sắp/quá hạn · phiếu sửa quá hạn<br/>khoá duyệt treo · hàng đợi duyệt lâu<br/>chương nguy cơ trễ · ấn bản, Bible đến hạn"]
  end
  BG -.-> NOTI["Notification + attention_items<br/>(chưa có màn đọc)"]
```

### 1.4. Phụ thuộc, hạn, nộp, duyệt, trả lại

- **Phụ thuộc:** ô chỉ `Start` khi mọi tiền đề trực tiếp cùng trang `Approved` và không lỗi thời (`TaskGridRules.cs:59` `PrerequisitesApproved`). Sau Pencil chạy song song nhánh A (Ink → Color) và nhánh B (Lettering) theo `PipelineStage.Track`; Gate 2 chờ bước cuối mọi nhánh (`TaskGridRules.cs:113` `AwaitingSiblingBranch`).
- **Hạn:** hạn ở lô (`StageTaskLot.DueDate`, `IsOverdue` `StageTaskLot.cs:97`); hạn sửa ở `ChangeRequest.DueDate`, người trả sửa chọn, mặc định +2 ngày (ASG-12). Không có hạn riêng từng ô.
- **Nộp:** chỉ người giữ lô; nộp lại khi còn `Submitted` thay bản chờ; `UnderReview` thì không nộp chồng được (`StageTask.cs:126-140`).
- **Duyệt:** Editor khác người làm (BR-06); bắt buộc `SubmissionId`, canvas đổi sau khi nộp trả 409 `SUBMISSION_CANVAS_CHANGED` (TASK-88.4 ghi chú 2026-12-18).
- **Trả lại:** theo lớp Tranh/Chữ, mỗi mục một `ChangeRequest` gắn panel (Q35/BR-39), giao cho `HolderOf(target)` (`App/TaskGrid/Commands/RequestStageTaskChanges/RequestStageTaskChangesCommand.cs:143, 185-186`). Vòng sửa ≥ 3 báo Producer (`RequestStageTaskChangesCommand.cs:212`, `ReopenStageTaskCommand.cs:104`).

---

## 2. Hiện trạng theo plan 31 (đối chiếu code)

| Task | Backlog ghi | Code `trungkien` | Ghi chú |
|---|---|---|---|
| UHC-00 | TASK-88.1 Done | Có: `Dom/Entities/Workflow/AttentionItem.cs`, `API/Common/AttentionScanWorker.cs`, migration `20261218104113_AddAttentionItems` | Khớp |
| UHC-01 | TASK-88.2 **To Do** | **Đã có phần lớn** (`cc65f784`): `ReviewLockDetector`, `ReviewQueueDetector`, `LotDetector` (leo thang), `ChangeRequestDetector` (leo thang), `ReleaseRiskDetector`, `EditionDueDetector`, `BibleDesignDueDetector`, `PreProductionIdleDetector`; cột `ReviewClaimedAt` (migration `20261218163322`). Ngưỡng ở `App/Attention/AttentionOptions.cs:7-12` (khoá 24h, hàng đợi 48h, nhắc lại 24h) | Backlog lệch code. Chưa rà S10 (nhánh chỉ ghi phiếu đã có `ClaimedByOther`, `RequestStageTaskChangesCommand.cs:177`) |
| UHC-02 | TASK-88.3 To Do | **Chưa gộp**, nằm trên `feature/uhc-02-be` | §4 |
| UHC-03 | TASK-88.4 In Progress | C1, C2, C3, C5 BE xong; C4 chờ cuối (UHC-Q2) | FE C1/C2 đang chạy theo ghi chú backlog |
| UHC-04 | TASK-88.5 In Progress | M1, M2 phần lớn, `WalletDriftDetector`, `SepayReconciliationDetector` | Ngoài phạm vi báo cáo này |
| UHC-05 | TASK-88.6 To Do | **BE không có query đọc `attention_items`**; `NotificationsController.cs:87-92` chỉ có nút quét. FE không gọi API attention nào | Detector đang sinh dữ liệu nhưng người dùng chỉ thấy qua chuông thông báo |

---

## 3. Bảng unhappy case

Ký hiệu hiện trạng: ✅ có · 🟡 một phần · ❌ không. Cột "Bên ngoài" tóm tắt §5. Cột "Đề xuất" ghi repo và có cần migration không. Ưu tiên: **P0** ảnh hưởng demo trực tiếp, **P1** nên có trước bảo vệ, **P2** sau.

| # | Tình huống | Hiện trạng PanelForge (`trungkien`) | Bên ngoài làm gì | Đề xuất cho PanelForge | Ưu tiên |
|---|---|---|---|---|---|
| 1 | **Người nhận rời Studio** | 🟡 `RemoveWorkspaceMemberCommand.cs:65-67` gọi `ReleaseMemberCellsAsync` (`TaskGridRules.cs:198-226`): ô Assigned/InProgress/ReworkRequired về Unassigned, nhả khoá duyệt, báo Producer/Owner/Editor. **Không** xử lý phiếu sửa Open, ấn bản dịch, trang dịch, thiết kế Bible; không có hộp xem trước | Asana: gỡ thành viên thì việc thành *unassigned* và gom vào một project riêng cho người được chọn. Jira: lọc `assignee in (inactiveUsers())` rồi bulk reassign | Gộp `feature/uhc-02-be` (hộp xem trước 4 nhóm, giao tại chỗ, `OrphanWorkDetector`, thẻ Việc chưa giao). **BE + FE, không migration** | **P0** |
| 2 | **Người nhận bị gỡ khỏi Series** | ❌ chặn cứng: `RemoveSeriesMemberCommand.cs:64-72` trả 409 nếu còn ô chưa xong. Không nhả khoá duyệt của Editor (UHC-P1) | Như trên: không chặn, chuyển về chưa giao | Nhánh UHC-02 đã đổi sang giống gỡ Studio. **BE + FE, không migration** | **P0** |
| 3 | **Admin vô hiệu hoá tài khoản** | ❌ `DeactivateUserCommand.cs:31` chỉ `user.Deactivate()`; ô, khoá duyệt, phiếu sửa vẫn đứng tên | Oracle Unifier có màn "Inactive User Tasks" để admin giao lại; Productboard để nguyên, admin tự giao | Nhánh UHC-02 sửa (`DeactivateUserCommand` +19 dòng): nhả việc ở mọi Studio, hiện ở thẻ Việc chưa giao. **BE** | P1 |
| 4 | **Trễ hạn** | ✅ `LotDetector`, `ChangeRequestDetector`: nhắc trước hạn (`LeadHours` 24), quá hạn báo người giao, quá `EscalationHours` báo Producer, nhắc lại theo `RenotifyHours`. Chỉ đếm ô chưa nộp (`LotDetector.cs:16-18`) | JSM: trigger "SLA will breach / breached" → đổi trạng thái, giao nhóm dự phòng. ShotGrid: đổi hạn sinh `dependency_violation` trên task phụ thuộc | Giữ. Thiếu: ô sau bị dồn hạn khi ô trước trễ (không có lan truyền hạn). Chỉ cần **cảnh báo** trên ô hạ nguồn, không tự dời hạn (V3-D2). **BE, không migration** | P2 |
| 5 | **Bỏ việc giữa chừng (im lặng, vẫn là thành viên)** | 🟡 Lưới tô màu theo hoạt động gần nhất (xanh/vàng/đỏ, ASG-11); có `CellsStaleDetector`. Producer phải tự mở Bàn giao | JSM: reassign ticket "idle / not responding" sang nhóm dự phòng trước khi vi phạm SLA | Đủ cho demo. Sau: nút "Bàn giao" ngay trên dòng attention `CellsStale`. **FE** (cần UHC-05) | P1 |
| 6 | **Người nhận từ chối nhận việc** | ❌ Không có trạng thái/lệnh từ chối. Người nhận chỉ có thể không bấm Start | Kitsu/ShotGrid/ftrack: không có "decline" mặc định; studio tự thêm trạng thái (vd. *On Hold*) hoặc nhắn người giao. Asana/Linear: người nhận tự bỏ assign | **Không thêm trạng thái** (giữ state machine). Đề xuất lệnh "Trả lại việc chưa bắt đầu": ô `Assigned` → `Unassigned` qua `StageTask.Unassign()` có sẵn, kèm lý do, báo người giao, ghi Audit. Chỉ cho ô chưa `Start`. **BE + FE, không migration** | P2 |
| 7 | **Giao lại cho người khác** | ✅ ASG-11: lý do bắt buộc với ô đang làm, Continue/Restart, dryRun từng ô, chuyển cả lô, phiếu sửa đi theo (ASG-08), người cũ mất quyền ghi ngay | ShotGrid/ftrack/Kitsu: đổi assignee trên task, lịch sử giữ ở activity | Giữ. Ô `Submitted`/`UnderReview` không đổi người được: hợp lý (BR-01) | — |
| 8 | **Hai người cùng sửa** | ✅ `WorkScopeGuard` chỉ cho người giữ ô; trang chờ duyệt khoá ghi mọi vai (409 `PAGE_AWAITING_REVIEW`, UHC-Q1); `RowVersion` trên ô/lô; version canvas xung đột luôn 409 | Frame.io/Workfront: bản mới làm rút (*Withdrawn*) duyệt bản cũ | Giữ. Thiếu báo thời gian thực (ASG-05 SignalR chưa làm) — không cần cho demo | — |
| 9 | **Công đoạn trước bị mở lại sau khi công đoạn sau đã làm** | ✅ `Reopen` + `MarkInputOutdated` cho ô sau đã bắt đầu, `ClearReady` cho ô chưa bắt đầu; Impact Review Keep/Rework, Editor quyết ở công đoạn mình duyệt (ASG-12). Cờ theo cả trang | ShotGrid "retake": ghi note trạng thái retake, cập nhật các task bị ảnh hưởng; dependency tự động thường là script riêng (event daemon) | Giữ. C5 trong plan 03 (cờ theo panel) để sau | P2 |
| 10 | **Editor trả lại nhiều lần** | ✅ `ReworkRound`; vòng ≥ 3 báo Producer (BR-40); thẻ hiện "Sửa lần N" | Kitsu: đếm *retake count* mỗi lần chuyển sang Retake; studio đặt trần retake trong hợp đồng | Giữ. Có thể thêm loại attention `ReworkLoop` để Producer thấy trong "Cần xử lý" thay vì chỉ thông báo. **BE, không migration** (thêm giá trị enum lưu dạng chuỗi) | P2 |
| 11 | **Kịch bản đã đóng băng cần sửa** | ❌ theo chủ đích: Q32, `Frozen` vĩnh viễn; chỉ có mở lại ô | — (ngoài phạm vi các công cụ quản lý việc) | Đã chốt UHC-Q2: làm luồng đề xuất sửa sau cùng (C4). Không đề xuất thêm | P2 |
| 12 | **Người duyệt vắng mặt** | ✅ `ReviewLockDetector` (khoá > 24h báo Editor, > 48h báo Producer), `ReviewQueueDetector` (chờ > 48h). Gỡ khoá vẫn bằng tay — đúng V3-D2. Editor rời/đổi vai Studio: nhả khoá (`UpdateMemberRoleCommand.cs:76-77`). Đổi vai **Series**: chưa nhả (`UpdateSeriesMemberRoleCommand.cs`) | JSM: hết SLA → giao nhóm L2. Kitsu: supervisor lọc hàng loạt `wfa` để duyệt dồn | Nhánh UHC-02 thêm nhả khoá khi đổi vai Series. Cần màn "Cần xử lý" để nút "Gỡ khoá" có chỗ bấm. **BE (nhánh) + FE** | P1 |
| 13 | **Xoá / lưu trữ / khôi phục chương** | 🟡 Xoá chỉ khi chương `PreProduction` và trống (`DeleteChapterCommand.cs:39, 57`). **Lưu trữ được chương đang `InProduction`** (`ArchiveChapterCommand.cs:24-33`, `Chapter.cs:161-171`): lô và ô không đổi, người làm vẫn thấy việc, detector bỏ qua vì chỉ quét chương sản xuất. Khôi phục trả về trạng thái cũ (`Chapter.cs:174-181`) | Asana/Jira: lưu trữ project giữ nguyên task, task ẩn khỏi "My Tasks" | Chặn lưu trữ khi còn ô `Submitted`/`UnderReview`, hoặc hỏi xác nhận kèm số ô đang mở; "Việc của tôi" ẩn ô của chương Archived. **BE + FE, không migration** | P1 |
| 14 | **Đổi vai trò khi đang có việc** | 🟡 Studio: hạ Producer có việc mở thì 409 (`UpdateMemberRoleCommand.cs:62-67`); Editor → vai khác thì nhả khoá. Series: 409 nếu còn ô chưa xong theo vai cũ (`UpdateSeriesMemberRoleCommand.cs:66-70`). `OpenWorkCountAsync` chỉ đếm ô lưới (UHC-P8) | Hầu hết công cụ cho đổi vai tự do, việc vẫn đứng tên | Giữ chặn (đơn giản, an toàn). Nhánh UHC-02 sửa phần nhả khoá Series. P8 (đếm cả ấn bản, Bible, phiếu sửa) để sau | P2 |
| 15 | **Quota / gói Studio hết** | 🟡 Không có khái niệm hết hạn gói Studio (không có trường `ExpiresAt` ở `StudioResourcePool`, `QuotaPolicy`). Có trần dung lượng/token/request (`QuotaPolicy.cs:11-18`); hết dung lượng thì tải ảnh bị chặn → Artist không nộp được, không ai được báo theo luồng việc | — | Thêm detector `QuotaNearLimit` báo Producer/Owner khi dung lượng ≥ `WarningThresholdPercent` (trường đã có), để Producer xử lý trước khi Artist kẹt. **BE, không migration** | P2 |
| 16 | **Trả sửa khi người nộp đã rời** (UHC-P2/08) | ❌ phiếu sửa giao cho người đã rời (`RequestStageTaskChangesCommand.cs:185-186`) | — | Nhánh UHC-02: gợi ý người nhận, giao và trả sửa một lệnh, hoặc "Để Producer giao". **BE + FE** | **P0** |
| 17 | **Nhắc việc gửi người đã rời** (UHC-P5) | ❌ `ChangeRequestDetector.cs:21` gửi `ResponsibleUserId` không kiểm còn là thành viên | Jira: lọc người inactive trước khi xử lý | Nhánh UHC-02 thêm `ActiveUsersAsync`. **BE** | P1 |

---

## 4. Nhánh `feature/uhc-02-be`

### 4.1. Làm gì

Một commit `00456cd6` (2026-12-18), 50 file, +1812/−167, **không có migration**. Tách từ `780de09c` (2026-12-18 17:59); `trungkien` đã đi thêm 130 commit.

- **Module mới `App/MemberWork/`:** `MemberWorkItems` (gom 4 nhóm việc: ô, phiếu sửa, ấn bản/trang dịch, thiết kế Bible), `MemberWorkRelease` (nhả về chưa giao), `MemberWorkReassigner` (giao lại từng dòng), `GetMemberOpenWorkQuery` (xem trước cho hộp gỡ), `GetUnassignedMemberWorkQuery` (thẻ Việc chưa giao), `ReassignMemberWorkCommand`.
- **Gỡ thành viên Studio/Series:** không chặn nữa, nhận danh sách giao tại chỗ, một transaction (spec V3 §12.1). `RemoveSeriesMemberCommand` bỏ luật 409; test luật cũ trong `SeriesMembershipRulesTests.cs` bị xoá (−32 dòng).
- **Vô hiệu hoá tài khoản:** nhả việc ở mọi Studio (UHC-P4).
- **Đổi vai Series:** nhả khoá duyệt (UHC-P1).
- **Trả sửa khi người nộp đã rời** (UHC-08): `ReassignToUserId`, `LeaveForProducer` trong `RequestStageTaskChangesCommand`; `StageTask.DetachHolder()` và `AwaitsAssignee` (ô `ReworkRequired` không lô); `GetReworkCandidatesQuery` gợi ý người sửa.
- **Dịch:** `ChapterEdition.TakeOver`, `PageTranslationReview.TakeOver`, `ReassignDepartedTranslatorCommand` (UHC-P6).
- **Attention:** `OrphanWorkDetector`, `AttentionKind.OrphanWork`; `ChangeRequestDetector`, `LotDetector`, `ThreadOverdueDetector` bỏ người đã rời khỏi danh sách nhận.
- **Test:** `MemberWorkTests.cs` 548 dòng.

### 4.2. Xung đột với `trungkien` (`git merge-tree --write-tree`)

| File | Bản chất | Cách gộp |
|---|---|---|
| `Dom/Enums/AttentionKind.cs` | Hai bên cùng nối đuôi enum (`trungkien` thêm 9 loại UHC-01/04, nhánh thêm `OrphanWork`) | Ghép cả hai, `OrphanWork` đặt cuối. Cột `kind` lưu chuỗi (`AttentionItemConfiguration.cs:19`) nên thứ tự không ảnh hưởng dữ liệu |
| `Dom/Enums/NotificationType.cs` | Cùng nối đuôi sau `PaymentExceptionRecorded = 59` | **Lỗi thật:** nhánh dùng `MemberWorkUnassigned = 70`, `ReviewLockReleased = 71`, `ReworkNeedsAssignee = 72`; `trungkien` đã có `WalletTopupExpired = 70`, `WalletRefunded = 71`, `SystemAnnouncement = 72` (`NotificationType.cs:140-146`). Phải đánh số lại 73–75. C# cho phép hai tên cùng một số nên vẫn **biên dịch được**: hai tên thành bí danh của nhau, `ToString()` có thể trả tên kia. Cột lưu chuỗi (`ToString()`/`Enum.Parse` trong `NotificationConfiguration`) nên thông báo có thể bị ghi sai loại, ví dụ "việc chưa giao" lưu thành `WalletTopupExpired`. Build và test xanh vẫn không bắt được |
| `App/Attention/IAttentionDetector.cs` | Hai bên cùng thêm helper vào `AttentionScanContext` (`trungkien`: `AdminsAsync`, `ReviewQueueRecipientsAsync`; nhánh: `ActiveUsersAsync`) | Ghép cả hai |
| `App/Attention/ChangeRequestDetector.cs` | Cùng đổi `Select` thành vòng `foreach`: `trungkien` thêm leo thang Producer, nhánh thêm lọc người còn hoạt động | Viết tay: giữ leo thang, áp lọc `active` cho cả danh sách người nhận (kể cả Producer cũng nên là thành viên đang hoạt động) |
| `App/DependencyInjection.cs` | Cùng thêm dòng đăng ký detector | Ghép cả hai |
| `test/.../AttentionTestScan.cs` | Cùng đổi helper test | Ghép, chạy lại test module assignment |

Tự gộp được, không xung đột: `AssignStageTaskLotsCommand.cs`, `RequestStageTaskChangesCommand.cs`, `TaskGridDtos.cs`, `StageTask.cs`, các test khác. Vẫn cần đọc lại `RequestStageTaskChangesCommand.cs` sau gộp vì `trungkien` đã đổi file này nhiều (C2, `0274eb6a`).

### 4.3. Điểm cần sửa trước khi gộp (ngoài xung đột)

1. **Đánh số lại `NotificationType`** như trên. Đồng thời rà FE map loại thông báo (nếu FE dùng số).
2. **`Guid.Empty` làm người chịu trách nhiệm phiếu sửa** khi "Để Producer giao" (`RequestStageTaskChangesCommand`, dòng `responsible = ... ?? Guid.Empty`). `responsible_user_id` không có FK (`ChangeRequestConfiguration.cs:82-85`) nên lưu được, nhưng đây là giá trị ma (vi phạm AGENTS §7.1.3). Hai cách:
   - **(a) Không migration:** giữ, nhưng gom kiểm `Guid.Empty` vào một chỗ (`ChangeRequest.IsUnowned`) và đảm bảo mọi truy vấn "phiếu của tôi", detector, FE hiển thị đúng "Chưa giao".
   - **(b) Migration:** `responsible_user_id` cho phép null. Sạch hơn nhưng đụng mọi chỗ đọc trường này. Đề xuất (a) cho demo, (b) sau.
3. **Handler gọi handler:** `RequestStageTaskChangesCommand` tạo `new AssignStageTaskLotsCommandHandler(_db)` để giao ô. Chạy đúng transaction nhờ dùng chung `_db`, nhưng nếu handler kia thêm dependency thì vỡ. Nên tách phần giao lô ra hàm tĩnh trong `TaskGridRules` (như `ReleaseMemberCellsAsync`) và cả hai handler cùng gọi.
4. **Xoá test luật cũ** `SeriesMembershipRulesTests` (−32 dòng) là đúng theo §12.1 (không chặn), cần ghi vào changelog plan 03/31 để người khác không khôi phục luật 409.

### 4.4. Đã gộp (2026-12-25)

- Merge `trungkien` vào nhánh: `0b2c283b`. Gộp về `trungkien`: `c2706c3f`. Chưa push. Worktree BE `panelforge-agent-uhc-02` và nhánh `feature/uhc-02-be` đã xoá.
- `NotificationType`: `MemberWorkUnassigned = 73`, `ReviewLockReleased = 74`, `ReworkNeedsAssignee = 75`. `AttentionKind.OrphanWork` đặt cuối enum.
- `ChangeRequestDetector`: giữ leo thang Producer, lọc người không còn hoạt động khỏi mọi danh sách nhận. Test `ChangeRequest_Overdue_NotifiesResponsibleAndEditor_ThenProducer` đăng ký Editor là thành viên Series.
- Build xanh. Test: Assignments, SeriesPipeline, TaskGrid, Progress, SeriesMembers, ScriptLines, Panels, MemberWork, Workspaces, Notifications, PreviewLinks, Pages, Chapters.Editions, Admin, ApiSecurityRatchet: **515/515 qua**.
- FE gộp vào `trungkien` `9c74d353` (2026-12-25): hộp gỡ thành viên có xem trước, giao từng việc và "Giao tất cả cho" (Nhân sự, Tổng quan studio, Thành viên Series); thẻ "Việc chưa giao" trên Tổng quan; lựa chọn người sửa thay khi người nộp đã rời ở bảng duyệt trang của Editor. Đã thử trên trình duyệt với dữ liệu seed (KomaForge): hộp liệt kê đúng ô việc và phiếu sửa; danh sách người nhận lọc theo vai nên trống khi Series không có người cùng vai.
- Chưa làm: §4.3 mục 2 (`Guid.Empty`, chờ ASR-Q2), mục 3 (handler gọi handler); badge "Cần sửa" ở hàng đợi Chưa giao (§12.2); 4 chỗ trả sửa khác (ChapterReviewView, ReviewView, ChapterReaderView, TaskGridWorkCards) chưa hỏi người sửa thay, dựa vào mặc định BE "Để Producer giao".

### 4.5. Kết luận: gộp, không viết lại

Phần logic khớp spec V3 §12 đã chốt, có test lớn, không migration. Xung đột đều là cộng dồn. Viết lại sẽ mất công tương đương mà không thêm gì. Thứ tự đề xuất (khi máy đủ RAM và Orchestrator xong FE):
1. Trong worktree `panelforge-agent-uhc-02`: `git merge trungkien`, sửa 6 file như §4.2, đánh số lại enum, áp §4.3 mục 3 nếu kịp.
2. `dotnet build`, chạy `run_module_tests.ps1 -Module assignment` (và `review` vì đụng trả sửa).
3. Gộp về `trungkien`, cập nhật plan 31 và TASK-88.3.
4. FE (hộp gỡ thành viên, thẻ Việc chưa giao, hộp trả sửa khi người nộp đã rời) theo plan 33 RDS-V04, V13, V14 — sau khi BE đã vào `trungkien`.

---

## 5. Cách các công cụ bên ngoài xử lý

Tra qua kết quả tìm kiếm web 2026-12-25; các trang được tóm tắt từ kết quả tìm kiếm, chưa mở từng trang. Trang ftrack chính thức và trợ giúp chính thức của Linear **không xuất hiện** trong kết quả nên không kết luận về hai công cụ này.

| Công cụ | Cách làm liên quan | Áp dụng cho PanelForge |
|---|---|---|
| **Flow Production Tracking (ShotGrid)** | Task dependency: đổi hạn task phụ thuộc thì bật cờ `dependency_violation` và `pinned`; bỏ ghim để task đi theo phụ thuộc. "Retake" là task đã xong phải sửa vì yêu cầu ở khâu sau: ghi note trạng thái retake, cập nhật các task bị ảnh hưởng. Lan truyền trạng thái giữa task thường là script riêng (event daemon) chứ không có sẵn. [Task Dependencies](https://developers.shotgridsoftware.com/python-api/cookbook/tasks/task_dependencies.html) · [Tracking retakes](https://help.autodesk.com/cloudhelp/ENU/SG-Tutorials/files/SG_Tutorials_tu_retakes_html.html) · [Tracking statuses](https://help.autodesk.com/cloudhelp/ENU/SG-Tutorials/files/SG_Tutorials_tu_tracking_statuses_html.html) · [Community: chuyển phòng ban](https://community.shotgridsoftware.com/t/how-to-track-a-shot-that-goes-from-one-department-to-another-and-back-again/9889) | Cờ cảnh báo thay vì tự đổi = đúng tinh thần V3-D2 và `IsInputOutdated` hiện có. Có thể áp cho hạn (ca 4) |
| **Kitsu (CGWire)** | Trạng thái mặc định TODO → WIP → WFA → Retake / Done; chỉ supervisor đặt Retake; đếm số lần retake; lọc hàng loạt `wfa` để duyệt dồn. [Kitsu review](https://kitsu.cg-wire.com/review/) · [Task status (bản mirror, kiểm lại)](https://www.mintlify.com/cgwire/kitsu/tasks/task-status) | Khớp `Submitted/UnderReview/ReworkRequired` + `ReworkRound`. Hàng đợi duyệt dồn đã có (`GetTaskGridReviewQueue`) |
| **ftrack** | Không tìm được tài liệu chính thức. Một wiki studio dùng các trạng thái *For Review*, *Internal Amends*, *Client Amends*, *Approved*; người nhận tự đặt *In Progress*, *For Review*. [Wiki studio](https://sites.google.com/visual-method.com/ccw-wiki/management/production-management/ftrack-task-statuses) | Chỉ tham khảo |
| **Asana** | Gỡ thành viên: việc thành *unassigned*, hệ thống tạo một project riêng chứa việc của người đó, admin chọn người sở hữu project; khuyên giao lại trước khi gỡ. Activity feed không ghi việc bị bỏ assign (cộng đồng đang xin). [Managing members](https://help.asana.com/s/article/managing-members-in-an-organization) · [Forum: tasks khi gỡ](https://forum.asana.com/t/what-happens-to-a-users-tasks-if-theyre-removed-from-our-organization/75099) · [Forum: offboard](https://forum.asana.com/t/remove-offboard-deprovision-or-pause-a-user-from-an-organization-and-what-to-do-beforehand/202645) · [Forum: activity feed](https://forum.asana.com/t/in-task-activity-feed-show-when-a-user-is-unassigned-due-to-their-account-being-removed-from-an-organization/1146316.md) | Gần đúng spec V3 §12.1 (về Chưa giao + thẻ báo cáo). PanelForge tốt hơn ở chỗ ghi Audit lý do "thành viên rời Studio" |
| **Jira** | Lọc `assignee in (inactiveUsers())` rồi Bulk Change assignee; REST `PUT /issue/{key}/assignee`. Advanced Roadmaps hiện việc của người inactive là *Unassigned* trong kế hoạch dù issue vẫn đứng tên. JSM: trigger "SLA will breach / breached" để đổi trạng thái và giao nhóm dự phòng; không có kiểm *out-of-office* sẵn. [KB: transfer user data](https://confluence.atlassian.com/display/JIRAKB/Transfer+user+data+to+another+user%2C+including+Assigned+Issue) · [Community: bulk transfer](https://community.atlassian.com/forums/Jira-questions/How-to-bulk-transfer-issues-assigned-to-Inactive-user/qaq-p/832205) · [Roadmaps unassigned](https://community.atlassian.com/forums/Advanced-Planning-in-Jira/The-issues-assigned-to-an-inactive-user-are-quot-Unassigned-quot/td-p/2135884) · [JSM SLA automation](https://confluence.atlassian.com/automation073/better-management-of-slas-in-jira-service-management-1093013462.html) · [Escalate L1→L2](https://community.atlassian.com/t5/Jira-Service-Management/How-to-Automate-Issue-Escalation-from-L1-to-L2-Support-in-Jira/qaq-p/2707628) | Leo thang theo ngưỡng đã có. PanelForge không tự giao lại (V3-D2) — khác JSM, giữ nguyên |
| **Linear** | Có "Suspend user" trong cài đặt thành viên; kết quả tìm kiếm không nói việc đang giao xử lý ra sao. [Guide suspend](https://www.guideflow.com/tutorial/how-to-suspend-members-from-a-workspace-on-linear) | Không kết luận |
| **Productboard / Oracle Unifier** | Productboard: thành viên bị vô hiệu vẫn đứng tên, phải giao tay. Oracle Unifier: màn "Inactive User Tasks" liệt kê việc của người inactive để admin giao lại. [Productboard](https://support.productboard.com/hc/en-us/articles/11503210864915) · [Oracle Inactive User Tasks](https://docs.oracle.com/cd/F50962_01/help/admin/en/10292897.htm) | Củng cố hướng thẻ "Việc chưa giao" |
| **Frame.io / Workfront** | Tải bản mới lên tài liệu đang chờ duyệt thì duyệt bản cũ thành *Withdrawn*, bản cũ khoá, mở vòng duyệt mới. [Workfront new version](https://experienceleague.adobe.com/en/docs/workfront/using/review-and-approve-work/document-reviews-and-approvals/manage-asset-review-and-approval/upload-new-doc-version) · [Frame.io version stacking](https://help.frame.io/en/articles/9101068-version-stacking) | Khớp BR-27 (bản nộp cũ `Superseded`) và C2 (duyệt đúng bản) |
| **Studio webtoon/manga** | Tài liệu công khai chỉ mô tả vai và giai đoạn (kịch bản, storyboard, line, màu, chữ, biên tập); không tìm được quy trình xử lý hiatus hay người rời giữa chừng. [Clip Studio: Work like a real webtoon studio](https://tips.clip-studio.com/en-us/articles/11512) · [Webtoon pipeline](https://thedesigninspiration.com/news/?p=41483) | Không có chuẩn ngành để chép; dựa vào spec V3 |

**Rút ra:** (1) không công cụ nào tự giao lại khi người rời — tất cả đưa về chưa giao và báo người quản lý, đúng hướng V3-D2; (2) "từ chối nhận" không phải trạng thái chuẩn ở công cụ sản xuất; (3) tự động hoá đổi trạng thái theo phụ thuộc thường là cảnh báo/cờ, không tự sửa.

---

## 6. Ưu tiên theo demo

| Mức | Việc | Repo | Migration |
|---|---|---|---|
| **P0** | Gộp `feature/uhc-02-be` sau khi sửa §4.2, §4.3 (ca 1, 2, 16) | BE | Không |
| **P0** | FE hộp gỡ thành viên có xem trước + hộp trả sửa khi người nộp đã rời (RDS-V04, V13, V14) | FE | — |
| **P1** | `GET` danh sách `attention_items` mở theo Studio/Series + khối "Cần xử lý" cho Producer, mỗi dòng có nút (Gỡ khoá, Bàn giao, Giao việc) — biến 8 detector đã có thành thứ thấy được khi demo (ca 5, 12) | BE + FE | Không |
| **P1** | Lưu trữ chương đang sản xuất: chặn khi còn ô chờ duyệt hoặc hỏi xác nhận; ẩn việc của chương Archived khỏi "Việc của tôi" (ca 13) | BE + FE | Không |
| **P1** | Cập nhật backlog TASK-88.2 (đã có code) và plan 31 §7 theo §2 báo cáo này | Hub | — |
| P2 | Trả lại việc chưa bắt đầu (ca 6); cảnh báo ô hạ nguồn khi ô trước trễ (ca 4); attention `ReworkLoop` (ca 10); `QuotaNearLimit` (ca 15); P8 đếm đủ loại việc khi đổi vai (ca 14) | BE + FE | Không |
| P2 | `ChangeRequest.ResponsibleUserId` nullable (§4.3 mục 2b) | BE + DB | **Có** |

---

## 7. Câu hỏi cần Kiên chốt

| # | Câu hỏi | Gợi ý |
|---|---|---|
| ASR-Q1 | Gộp `feature/uhc-02-be` (sửa enum, xung đột) hay viết lại | Gộp (§4.4) |
| ASR-Q2 | Phiếu sửa "Để Producer giao": giữ `Guid.Empty` (không migration) hay cho `responsible_user_id` null | Giữ cho demo, đổi sau |
| ASR-Q3 | Có cho người nhận **trả lại việc chưa bắt đầu** (ô `Assigned` → `Unassigned`, kèm lý do) không. Không thêm trạng thái mới | Có, P2 |
| ASR-Q4 | Lưu trữ chương đang `InProduction`: chặn khi còn ô `Submitted`/`UnderReview`, hay cho lưu trữ kèm xác nhận | Chặn khi còn ô chờ duyệt; còn lại hỏi xác nhận |
| ASR-Q5 | Màn "Cần xử lý" (UHC-05) làm trước hay sau FE của UHC-02 | Sau FE UHC-02, trước bảo vệ |
| ASR-Q6 | Người nhận thông báo leo thang (Producer) có phải lọc "còn là thành viên đang hoạt động" như người làm không | Có, áp chung một hàm |
| — | UHC-Q3, UHC-Q4 (plan 31 §8) vẫn mở | Giữ như plan 31 |
