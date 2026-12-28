# 31 · V3 — QUẢN LÝ TÌNH HUỐNG HỎNG (`UHC`)

> **Thay bởi [plan 41](41_SERIES_WORK_SLOTS_PLAN.md) (2026-12-26):** Các lệnh `RemoveSeriesMember`, `UpdateSeriesMemberRole` (UHC-P1) không còn; gỡ người khỏi Series nay là kết thúc khe việc.

> **Nguồn:** Master Spec V2.6 BR-06 (luật 4 mắt), BR-11 (optimistic concurrency), BR-18 (audit), BR-36 (duyệt đúng bản, thông báo cùng transaction), Q57/Q58 (Ví). Plan tổng [30](30_V3_MASTER_PLAN.md) V3-D1, V3-D2, Q63. Quyết định đổi người giữa chừng: [Master Spec V3](../../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md) §12.
> **Liên quan:** [03](03_ASSIGNMENT_PLAN.md) (giao việc), [06](06_RELEASE_PLAN.md), [10](10_PLATFORM_OPS_PLAN.md), [26](archive/26_ADMIN_CONSOLE_PLAN.md) (`ADM`, ngoại lệ tiền vào).
> **Lập ngày:** 2026-12-14.
> **Đo trên:** BE `trungkien` `e733808c` · FE `trungkien` `b2a0fc5b`.
> **Trạng thái (2026-12-25):** UHC-00 xong (TASK-88.1). UHC-03: C1, C2, C3, C5 xong ở BE và FE; C4 làm cuối (UHC-Q2). UHC-04: M3, M6, M7, M8, M10 xong; M2, M4, M9 tạm giữ. UHC-01: 8 bộ phát hiện đã ở `trungkien` (`cc65f784`), còn thiếu API đọc danh sách và màn hiển thị. UHC-02, 07, 08: BE đã gộp vào `trungkien` (`c2706c3f`, 2026-12-25, test 515/515), FE chưa làm; cách gộp ở [38](38_ASSIGNMENT_UNHAPPY_CASE_RESEARCH.md) §4. UHC-05 tạm giữ. Backlog: TASK-88 và 88.1–88.6.

---

## 1. Nguyên tắc (V3-D2)

1. **Phát hiện → báo → nút.** Job nền hoặc truy vấn phát hiện tình huống; gửi `Notification` cho người liên quan và người có quyền xử lý (Producer với sản xuất, Admin với tiền); màn hiện tình huống kèm nút xử lý.
2. **Job không tự đổi dữ liệu nghiệp vụ.** Không tự nhả khoá, không tự chuyển việc, không tự hoàn tiền. Mọi thay đổi do một người bấm, đi qua lệnh MediatR có sẵn, ghi AuditLog.
3. **Một tình huống, một bản ghi.** Thay việc chống trùng bằng so nguyên văn nội dung thông báo (`SendAssignmentRemindersCommand.cs:53, 83`) bằng một bảng ghi tình huống có khoá duy nhất. Bảng này cho phép nhắc lại theo chu kỳ, leo thang, và đánh dấu "đã xử lý".
4. Ngoại lệ (Q63): hành động tự động do người kích hoạt (gỡ thành viên, duyệt ô) và việc kỹ thuật (`AiRunSweeper`) giữ nguyên.

## 2. Nền tảng mới dùng chung

### 2.1. Bảng `attention_items` (đề xuất)

| Cột | Ý nghĩa |
|---|---|
| `Id`, `WorkspaceId`, `SeriesId?`, `ChapterId?` | Phạm vi |
| `Kind` | `ReviewLockStale`, `ReviewQueueStale`, `LotOverdue`, `OrphanWork`, `PageChangedAfterSubmit`, `PaymentUnmatched`, `PaymentOverpaid`, `WalletDrift`… |
| `SubjectType`, `SubjectId` | Ô, lô, phiếu sửa, ấn bản, mục Bible, giao dịch |
| `Severity` | Info / Warning / Critical |
| `DetectedAt`, `LastNotifiedAt`, `NotifyCount` | Nhắc lại có chu kỳ, leo thang theo số lần |
| `ResolvedAt?`, `ResolvedByUserId?`, `Resolution` | Người xử lý, cách xử lý (nút đã bấm, hoặc "tình huống tự hết") |

- Khoá duy nhất `(Kind, SubjectType, SubjectId)` khi `ResolvedAt is null`. Job chạy nhiều instance cũng không sinh trùng (sửa luôn rủi ro ở `SendAssignmentRemindersCommand.cs:129`).
- Job chỉ **thêm** dòng và **đóng** dòng khi điều kiện không còn (ví dụ khoá đã được nhả). Đóng dòng không đổi dữ liệu nghiệp vụ.

### 2.2. Job `AttentionScanWorker`

- Thay `AssignmentReminderWorker`, chu kỳ 15 phút như hiện tại.
- Gom mọi bộ quét: sản xuất, người rời, tiền.
- Cấu hình một chỗ. Bỏ cặp lệch `Reminders:LeadHours` / `SystemFlowPolicy.ReminderLeadHours`.

### 2.3. Màn "Cần xử lý"

- **Producer:** khối "Cần xử lý" ở tổng quan Studio và Series, lọc theo loại. Mỗi dòng có nút xử lý.
- **Người liên quan:** dòng tương ứng trong "Việc của tôi".
- **Admin:** "Ngoại lệ tiền vào" đã có (plan 26), mở rộng thêm loại mới.
- UI dựng trên primitive mới của plan 33.

## 3. Nhóm 1 — Việc treo, quá hạn

| ID | Tình huống | Hiện trạng | Việc cần làm | Rủi ro |
|---|---|---|---|---|
| UHC-S1 | Editor mở duyệt rồi bỏ đi, khoá treo mãi | Chỉ gỡ tay (`ClaimStageTaskReviewCommand.cs:45-58`). Không có mốc thời gian mở khoá. Nhánh FE thứ hai không bao giờ hiện (`TaskGridWorkCards.tsx:967-982`) | Thêm `StageTask.ReviewClaimedAt`. Phát hiện khoá quá N giờ (mặc định 24h) → báo Editor đang giữ, rồi Producer; nút "Gỡ khoá" và "Nhắc". Xoá nhánh FE chết | Cao |
| UHC-S2 | Ô Submitted chờ duyệt lâu | Reminder chỉ đếm ô Assigned/InProgress/ReworkRequired (`SendAssignmentRemindersCommand.cs:99-100`) | SLA hàng đợi Gate 2: quá N giờ → báo Editor được gợi ý (`SuggestReviewersAsync`), quá 2N → Producer | Cao |
| UHC-S3 | Lô quá hạn nhưng mọi ô đã nộp, trễ do phía duyệt | `open == 0` thì bỏ qua (dòng 99-101) | Gộp vào S2: báo phía duyệt, không báo người làm | Trung bình |
| UHC-S4 | Quá hạn hơn 7 ngày, chỉ báo một lần | `OverdueWindow = 7 ngày` (dòng 20) | Nhắc lại theo chu kỳ (`LastNotifiedAt`). Producer có danh sách "quá hạn lâu" | Trung bình |
| UHC-S5 | Phiếu sửa quá hạn không leo thang | Chỉ báo người phụ trách (dòng 49-59) | Leo thang lên Editor đã mở phiếu và Producer | Trung bình |
| UHC-S6 | Chương có nguy cơ trễ hạn phát hành | `TargetReleaseDate` chỉ để hiển thị | Ước lượng theo số ô chưa xong so với ngày còn lại → cảnh báo Producer, Publisher | Trung bình |
| UHC-S7 | Hạn ấn bản dịch, trang dịch chờ duyệt | `ChapterEdition.DueDate` có trường, không nhắc (`ChapterEdition.cs:53`) | Thêm vào bộ quét | Trung bình |
| UHC-S8 | Hạn thiết kế Bible, concept chờ khoá Canon | `BibleEntry.AssignmentDueDate` không nhắc | Thêm vào bộ quét, báo Artist và Editor | Trung bình |
| UHC-S9 | Chương kẹt ở PreProduction (kịch bản, Bible) | Reminder chỉ quét InProduction (dòng 34) | Cảnh báo khi chương không có hoạt động sau N ngày | Thấp |
| UHC-S10 | Nhánh "chỉ ghi phiếu sửa, không trả ô chính" không kiểm Editor khác đang mở duyệt | `RequestStageTaskChangesCommand.cs:170-176` | Thêm kiểm `ReviewerUserId` như nhánh `ReturnAsync` | Trung bình |

## 4. Nhóm 2 — Đổi người giữa chừng

| ID | Tình huống | Hiện trạng | Việc cần làm | Rủi ro |
|---|---|---|---|---|
| UHC-P1 | Editor bị gỡ khỏi Series, hoặc đổi vai Series, khi đang giữ khoá duyệt | `RemoveSeriesMember` chỉ kiểm lô (`:65-73`). `UpdateSeriesMemberRole` không gọi `ReleaseReviewerAsync` | Gọi `ReleaseReviewerAsync` trong cả hai lệnh (do người gỡ kích hoạt nên hợp Q63). Báo Producer | Cao |
| UHC-P2 | Người làm rời khi ô Submitted/UnderReview, sau đó bị trả sửa | Phiếu sửa giao cho `HolderOf(target)` là người đã rời (`RequestStageTaskChangesCommand.cs:183-191`) | Khi trả sửa ô có người giữ không còn là thành viên: chặn và đưa nút "Giao lại rồi trả sửa". **Chốt 2026-12-16, thay hướng chặn:** không chặn; hộp thoại giữ nhận xét, gợi ý người nhận (giữ bước trước, trang kế bên), cho chọn "Để Producer giao". Chữ giao diện theo spec V3 §12.2, §12.3 | Cao |
| UHC-P3 | Người rời chỉ có ô đã nộp, phiếu sửa, ấn bản, Bible | `if (cells.Count == 0) return;` (`TaskGridRules.cs:208`) | Báo cáo "việc người rời để lại" quét mọi loại: ô, phiếu sửa, ấn bản, trang dịch, concept Bible. Gửi Producer, kèm nút giao lại từng dòng. **Chốt 2026-12-16:** gỡ thành viên không bị chặn; hộp thoại xem trước 4 nhóm việc, giao tại chỗ hoặc gỡ ngay; thẻ *Việc chưa giao* trên dashboard Producer. Chữ giao diện theo spec V3 §12.1, §12.3 | Cao |
| UHC-P4 | Admin vô hiệu hoá tài khoản | Chỉ `user.Deactivate()` (`DeactivateUserCommand.cs:31`) | Dùng chung báo cáo P3 cho mọi Studio của người đó | Cao |
| UHC-P5 | Phiếu sửa Open của người đã rời | Reminder vẫn gửi cho người đã rời (`:53-57`) | Bộ quét `OrphanWork` phát hiện. Nút "Chuyển phiếu" | Trung bình |
| UHC-P6 | Người dịch rời, ấn bản và trang dịch kẹt | `RemoveWorkspaceMember` không chạm Edition (`EditionWorkGuard.cs:93-104`). Trang đã nộp không đổi người được (`PageTranslationReview.cs:68-74`) | Thêm lệnh giao lại ấn bản và trang dịch cho trường hợp người cũ không còn là thành viên | Trung bình–Cao |
| UHC-P7 | Họa sĩ Bible rời | Không xử lý | Gộp vào P3, nút giao lại qua `AssignBibleDesignCommand` | Trung bình |
| UHC-P8 | Gỡ vai Producer: chỉ đếm ô lưới | `OpenWorkCountAsync` (`AssignmentRules.cs:15-17`) | Đếm thêm ấn bản, Bible, phiếu sửa | Thấp |

## 5. Nhóm 3 — Sửa chồng và lệch dữ liệu

| ID | Tình huống | Hiện trạng | Việc cần làm | Rủi ro |
|---|---|---|---|---|
| UHC-C1 | Producer, Writer, Editor sửa canvas/panel của trang đang chờ duyệt | `WorkScopeGuard` chỉ áp cho Artist/Letterer (`WorkScopeGuard.cs:49-50`) | **Cần chốt UHC-Q1:** chặn hẳn, hay cho sửa kèm cảnh báo và ghi lại. Gợi ý: chặn mọi vai trừ Producer; Producer sửa thì phải ghi lý do | Cao |
| UHC-C2 | Duyệt trên canvas đã đổi sau khi nộp | Approve chỉ so `SubmissionId`, mà trường này tuỳ chọn (`ApproveStageTaskCommand.cs:42`) | So `StageTaskSubmission.CanvasVersionsJson` với version trang hiện tại. Lệch thì trả 409 kèm danh sách trang đổi; Editor chọn "Duyệt bản hiện tại" hoặc "Trả về". Bắt buộc gửi `SubmissionId` | Cao |
| UHC-C3 | Lỗi version canvas lúc ra 409, lúc ra 400 | Map bằng so chuỗi (`ElementsController.cs:305-308`) | Dùng mã `ResultErrorCodes.Conflict` thống nhất | Thấp–Trung bình |
| UHC-C4 | Cần sửa kịch bản sau Gate 1 | Frozen chặn, không có luồng đề xuất (`ScriptLineRules.cs:96,126`) | Luồng "đề xuất sửa kịch bản sau Gate 1": Writer đề xuất, Producer duyệt, ô bị ảnh hưởng gắn `MarkInputOutdated` (đã có, `StageTask.cs:260`). **Đụng Q32, cần chốt UHC-Q2** | Trung bình |
| UHC-C5 | Có thời kỳ Bible mới trong khi chương khác đang sản xuất cùng nhân vật | Chương Frozen giữ bản lúc chốt; không ai được báo | Báo Writer và Producer của các chương đang sản xuất có nhân vật đó (chỉ báo, không đổi bản đang gắn) | Thấp |

## 6. Nhóm 4 — Tiền và Ví

| ID | Tình huống | Hiện trạng | Việc cần làm | Rủi ro |
|---|---|---|---|---|
| UHC-M1 | Tiền vào không có mã PF hoặc mã không khớp đơn | Chỉ ghi log (`ProcessSePayWebhookCommand.cs:78-84`) | Tạo `PaymentException(Unmatched)` cùng dữ liệu webhook gốc, báo Admin. Admin xử lý bằng gán vào đơn hoặc hoàn tiền | Cao |
| UHC-M2 | Đối soát SePay không chạy | Không có class cài `ISepayTransactionsClient`; lệch khoá `sepay:{Id}` / `sepay:{ReferenceCode}` | Cài client, thống nhất khoá so khớp, chạy hằng ngày trong `AttentionScanWorker`. Lệch thì tạo mục `PaymentUnmatched` | Cao |
| UHC-M3 | Chuyển dư tiền | Chỉ cộng `AmountVnd`, phần dư mất dấu (`PaymentFulfillment.cs:17-21`) | `PaymentException(Overpaid)` | Trung bình |
| UHC-M4 | Đơn Pending không bao giờ hết hạn | `Expire()` chỉ khi tạo đơn mới (`CreateTopupCommand.cs:63-86`) | Bộ quét đánh dấu hết hạn và báo người dùng. Đây là việc **dọn trạng thái kỹ thuật** của đơn chưa có tiền, không đụng tiền, nên hợp Q63 (cần Kiên xác nhận ở UHC-Q3). Webhook vẫn mở lại được đơn Expired như hiện nay | Trung bình |
| UHC-M5 | Hoàn tiền trùng | Không có idempotency (`AdminRefundWalletCommand.cs:40-92`) | Bắt buộc idempotency key; đối chiếu đơn gốc; trần số tiền theo đơn; báo người dùng | Trung bình |
| UHC-M6 | Người dùng không được báo về tiền | Module Payments không tạo `Notification` nào | Thông báo khi duyệt, có ngoại lệ, hết hạn, hoàn tiền | Trung bình |
| UHC-M7 | Duyệt tay đơn kẹt không cấp gì | `PaymentFulfillment.GrantAsync` thiếu nhánh StudioPackage/StudioResources | Thống nhất luồng duyệt tay đơn Topup kẹt | Trung bình |
| UHC-M8 | Giá chương đổi giữa lúc xem và lúc mở khoá | `ExpectedPriceVnd` tuỳ chọn (`UnlockChapterCommand.cs:109-154`) | Bắt buộc với ấn bản trả phí. FE và Mobile gửi | Trung bình |
| UHC-M9 | Số dư Ví lệch tổng giao dịch | Không có kiểm tra | Bộ quét `WalletDrift` hằng ngày: số dư ≠ nạp + hoàn − mở khoá − gói → báo Admin, không tự sửa | Trung bình |
| UHC-M10 | Google Play huỷ hoặc hoàn phía Google | Không xử lý | Ghi nhận voided purchase thành ngoại lệ | Thấp–Trung bình |

## 7. Task

| ID | Việc | Repo | Phụ thuộc | Trạng thái |
|---|---|---|---|---|
| UHC-00 | Bảng `attention_items`, `AttentionScanWorker`, chuyển reminder cũ sang | BE + DB | Q63 | ✅ BE `4326d7fa` |
| UHC-01 | Nhóm 1 (S1–S10) | BE + FE | UHC-00 | 🟡 BE S1–S9 `cc65f784`; FE chưa (cần UHC-05) |
| UHC-02 | Nhóm 2 (P1–P8) | BE + FE | UHC-00 | 🟡 BE xong `c2706c3f` (2026-12-25, test 515/515); FE chưa |
| UHC-03 | Nhóm 3 (C1–C5) | BE + FE | UHC-Q1, UHC-Q2 | 🟡 BE C1–C3, C5 `1611a5da`, `29457dc8`; C4 sau cùng |
| UHC-04 | Nhóm 4 (M1–M10) | BE + FE + Mobile (M8) | UHC-00 | ❌ |
| UHC-05 | Màn "Cần xử lý" cho Producer, Admin, người liên quan | FE | UHC-00, plan 33 primitive | ❌ |
| UHC-07 | Hộp thoại gỡ thành viên có xem trước và giao tại chỗ; API trả danh sách việc dở 4 nhóm; giao và gỡ trong một transaction; thẻ "Việc chưa giao" trên dashboard Producer (spec V3 §12.1). Chuỗi vi/en theo bảng §12.1, §12.3 | BE + FE | UHC-P5, UHC-P6, UHC-P7 | ✅ BE `c2706c3f`, FE `9c74d353` (hộp gỡ ở Nhân sự, Tổng quan, Thành viên Series; thẻ Việc chưa giao) |
| UHC-08 | Trả sửa khi người nộp đã rời: gợi ý người nhận, giao và trả sửa trong một lệnh, lựa chọn "Để Producer giao"; sửa `HolderOf`; hàng đợi Chưa giao hiện badge Cần sửa và số phiếu sửa (spec V3 §12.2) | BE + FE | — | 🟡 BE `c2706c3f`, FE `9c74d353` (lựa chọn người sửa thay ở bảng duyệt trang). Chưa: badge Cần sửa ở hàng đợi Chưa giao; 4 chỗ trả sửa khác dùng mặc định BE "Để Producer giao" |
| UHC-06 | Test theo module: assignment, review, release, reader | QA | Từng nhóm | ❌ |

M1, M2, M5 và S1 (phần FE chết) có thể làm ngay ở v2.x (plan 30 §4, F1–F3, F6).

## 8. Câu hỏi chờ Kiên

| # | Câu hỏi | Gợi ý |
|---|---|---|
| UHC-Q1 | Trang đang chờ duyệt: chặn mọi vai, hay cho Producer sửa kèm lý do | **Chốt 2026-12-18: chặn mọi vai**, kể cả Producer |
| UHC-Q2 | Có mở luồng đề xuất sửa kịch bản sau Gate 1 không (đụng Q32) | **Chốt 2026-12-18: có, làm sau cùng** của plan này |
| UHC-Q3 | Đơn nạp Pending quá hạn: cho job tự đánh dấu Expired không (đơn chưa có tiền) | 2026-12-18: ghi lại, hỏi sau. M4 chưa làm |
| UHC-Q4 | Ngưỡng mặc định: khoá duyệt 24h, hàng đợi Gate 2 48h, nhắc lại 24h. Studio tự chỉnh được không | Chưa hỏi. Tạm dùng ngưỡng gợi ý, cố định, cấu hình một chỗ |

Q63 phần còn lại (tự giao bước sau, run AI `Interrupted`): 2026-12-18 ghi lại, hỏi sau; code hiện có giữ nguyên. Q62: hoãn, TASK-89.7 chưa làm.
