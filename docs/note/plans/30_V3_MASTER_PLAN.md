# 30 · KẾ HOẠCH TỔNG PANELFORGE VERSION 3 (`V3`)

> **Nguồn:** Master Spec V2.6 (BR-01, BR-02, BR-06, BR-07, BR-11, BR-18, BR-36, BR-37; Q16–Q20, Q33, Q56). Bản so sánh `_local_references/PRN232v1-analysis/PRN232v1-vs-PanelForge.md` (chỉ ở máy, ngoài repo).
> **Đặc tả:** [Master Spec V3](../../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md) (lập 2026-12-16), gom các quyết định đã chốt của plan 30–33.
> **Plan con:** [31](31_V3_UNHAPPY_CASE_PLAN.md) (`UHC`, tình huống hỏng) · [32](32_V3_STORYLINE_PLAN.md) (`STY`, cốt truyện) · [33](33_V3_UI_REDESIGN_PLAN.md) (`RDS`, thiết kế lại UI) · [34](34_V3_MIGRATION_PLAN.md) (`MIG`, thứ tự chuyển sang V3 theo luồng, P0–P3; đề xuất cho Q64).
> **Lập ngày:** 2026-12-14.
> **Đo trên:** BE `PanelForge_FA26SE251` `trungkien` `e733808c` (= tag `v2.0.0` trên `main` `3887362f`) · FE `panelforge-fe` `trungkien` `b2a0fc5b` (= tag `v2.0.0` trên `main` `6b0a252b`).
> **Trạng thái:** Cập nhật 2026-12-25: P0, P1-COL, P1 và khu riêng của Writer đã có trong `trungkien`. Còn phần tạm giữ của plan 31 (S1–S10, P1–P8, C4), STY-07/08 chờ Q62, và giai đoạn B của plan 33.

---

## 1. Version 3 là gì

Version 2 (tag `v2.0.0`, 2026-12-14) có đủ 5 luồng lõi CF1–CF5. Version 3 có ba trụ:

| Trụ | Mục tiêu | Plan |
|---|---|---|
| **Tình huống hỏng** | Hệ thống phát hiện việc treo, quá hạn, người rời giữa chừng, sửa chồng, lỗi tiền. Báo người liên quan và Producer (hoặc Admin với tiền), đưa nút xử lý. **Không tự đổi dữ liệu.** | [31](31_V3_UNHAPPY_CASE_PLAN.md) |
| **Cốt truyện** | Quản lý mạch truyện nhiều chương, tuyến truyện mở/đóng, trạng thái nhân vật theo chương, AI đối chiếu kịch bản mới với Bible **và các chương trước**. Writer sở hữu; các vai khác góp ý và sửa. | [32](32_V3_STORYLINE_PLAN.md) |
| **Thiết kế lại UI** | Bản sắc hình ảnh mới hoàn toàn (màu, font, phong cách), làm lại mọi màn. | [33](33_V3_UI_REDESIGN_PLAN.md) |

## 2. Quyết định Kiên đã chốt (2026-12-14)

| # | Câu hỏi | Chốt |
|---|---|---|
| V3-D1 | Nhóm tình huống hỏng | Cả bốn: việc treo/quá hạn · đổi người giữa chừng · sửa chồng và lệch dữ liệu · lỗi tiền và Ví |
| V3-D2 | Mức tự động khi gặp tình huống hỏng | Báo và gợi ý, người quyết. Hệ thống không tự đổi dữ liệu |
| V3-D3 | Phạm vi cốt truyện | Cả bốn: arc nhiều chương · tuyến truyện mở/đóng · trạng thái nhân vật theo chương · AI kiểm mâu thuẫn |
| V3-D4 | Quyền với cốt truyện | Writer sở hữu cốt truyện; các vai khác cũng tham gia góp ý, chỉnh sửa |
| V3-D5 | Hướng UI | Thiết kế lại toàn bộ, bản sắc mới hoàn toàn |
| V3-D6 | Thứ tự, mốc | Chỉ lập kế hoạch; Kiên duyệt thứ tự sau |
| V3-D7 | Dạng plan | Plan tổng + 3 plan module |

## 3. Va chạm với spec V2.6 cần quyết định mới

Ba điểm dưới đây đổi luật đã chốt. Mỗi điểm sẽ thành một dòng Q mới (từ Q61) trong "Nhật ký quyết định" của spec khi Kiên chốt.

| Đề xuất | Luật hiện tại | Đề xuất v3 | Plan |
|---|---|---|---|
| **Q61 — Lớp cốt truyện tách khỏi kịch bản và Bible** | BR-07, Q33, BR-37, §5.1: chỉ Writer sửa kịch bản. Q19/Q20: Producer chỉ đọc Bible | Thêm "lớp cốt truyện" (arc, tuyến truyện, trạng thái nhân vật, tóm tắt chương) là dữ liệu riêng. Writer sở hữu; Producer, Editor, Artist, Letterer góp ý và sửa được, mỗi lần sửa có lịch sử và báo Writer. **Kịch bản và Bible giữ nguyên luật V2.6.** | 32 |
| **Q62 — Kiểm nhất quán đọc cả chương trước** | Q56(6): "Kiểm tra nhất quán chỉ đối chiếu Bible" | Cho phép đối chiếu thêm với kịch bản đã Frozen của các chương trước, tóm tắt chương, tuyến truyện và trạng thái nhân vật. Bằng chứng phải trích nguyên văn | 32 |
| **Q63 — Hành động tự động có sẵn** | Gỡ thành viên thì ô dở tự `Unassign` (`TaskGridRules.cs:203-207`). Duyệt ô thì tự giao bước sau (`ApproveStageTaskCommand.cs:83`). Run AI treo tự đánh dấu Interrupted | Ba hành động này do người bấm kích hoạt (gỡ thành viên, duyệt) hoặc thuần kỹ thuật, nên đề xuất **giữ**. V3-D2 chỉ áp cho việc phát hiện theo lịch (job nền) | 31 |

## 4. Lỗi tìm thấy khi khảo sát, nên sửa ngay ở v2.x

Các lỗi này không cần chờ v3. Làm như bản vá trên `trungkien`, sau đó lên `main` khi Kiên cho lệnh.

| # | Lỗi | Bằng chứng | Plan |
|---|---|---|---|
| F1 | Tiền vào mà nội dung chuyển khoản không có mã PF, hoặc mã không khớp đơn: chỉ ghi log, Admin không thấy | `ProcessSePayWebhookCommand.cs:78-84` | 31 UHC-M1 |
| F2 | Đối soát SePay luôn lỗi: không có class nào cài `ISepayTransactionsClient`; so khớp dùng `sepay:{ReferenceCode}` trong khi webhook lưu `sepay:{Id}` | `GetSepayReconciliationQuery.cs:66, 96-102, 118` · webhook dòng 90 | 31 UHC-M2 |
| F3 | Hoàn tiền Ví bấm hai lần là hoàn hai lần khi không truyền `PaymentExceptionId` | `AdminRefundWalletCommand.cs:40-92` | 31 UHC-M5 |
| F4 | Ba luật nhất quán (chết rồi vẫn xuất hiện, dùng đạo cụ trước khi có, biết bí mật trước khi lộ) gần như không chạy: `BibleDetailsParser` xoá `diesAtChapter`, `knownBy`… khi lưu qua API | `BibleDetailsParser.cs:168-246` | 32 STY-00 |
| F5 | `AiImageDraftWorker` có code nhưng không đăng ký, nên job nháp ảnh AI không chạy | `Program.cs:143-150` | 31 (ghi nhận) |
| F6 | Nhánh "Gỡ khoá duyệt" thứ hai có điều kiện tự mâu thuẫn nên không bao giờ hiện | `TaskGridWorkCards.tsx:967-982` | 31 UHC-S1 |
| F7 | `konva`/`react-konva` khai báo trong deps và chunk `vendor-konva`, nhưng không file nào import | `package.json`, `vite.config.ts` | 33 RDS-00 |

## 5. Thứ tự đề xuất (chờ Kiên duyệt)

Thứ tự này chỉ là gợi ý. Kiên chốt ở Q64.

1. **Bản vá F1–F7** (vài ngày, không đổi spec).
2. **Plan 31, nhóm rủi ro Cao**: khoá duyệt treo hoặc mồ côi, trang đổi sau khi nộp, người rời hoặc bị vô hiệu hoá, tiền vào không khớp đơn. Tiếp đó là phần còn lại của 31.
3. **Plan 33, giai đoạn bản sắc** (RDS-01..03) chạy song song với 2, vì đây là việc thiết kế, không đụng code BE.
4. **Plan 32** sau khi chốt Q61, Q62: STY-00 (sửa F4), rồi arc và tóm tắt chương, tuyến truyện, trạng thái nhân vật, cuối cùng là AI đọc chương trước.
5. **Plan 33, giai đoạn code**: token → primitive → khung → từng nhóm màn. Màn mới của plan 31 và 32 làm thẳng trên primitive mới, không làm hai lần.

Lý do đặt UI code sau cùng: màn mới của 31 và 32 (bảng việc treo, màn cốt truyện) nên dựng trên hệ mới ngay từ đầu. Nếu ưu tiên UI trước, các màn đó vẫn làm được, nhưng phải chờ primitive mới xong.

## 6. Câu hỏi chờ Kiên

| # | Câu hỏi | Gợi ý |
|---|---|---|
| Q61 | Lớp cốt truyện tách khỏi kịch bản/Bible, vai khác sửa được lớp này (§3) | Đồng ý |
| Q62 | Kiểm nhất quán đọc thêm chương trước (§3) | Đồng ý |
| Q63 | Giữ ba hành động tự động có sẵn (§3). Chốt một phần 2026-12-16: gỡ thành viên tự trả ô dở (UHC-P3, spec V3 §12.1); hai ý còn lại chờ | Giữ |
| Q64 | Thứ tự và mốc thời gian v3 (§5) | **Chốt thứ tự 2026-12-16:** theo [plan 34](34_V3_MIGRATION_PLAN.md) §2, P0 → P1 → P2 → P3; §5 ở trên chỉ còn là gợi ý ban đầu. Mốc thời gian chưa chốt |
| Q65 | Sửa F1–F7 ngay ở v2.x hay gộp vào v3 | Sửa ngay |
| Q66 | Ai làm bản sắc mới | **Đổi 2026-12-25:** bỏ Figma, lấy giao diện đã chốt trên code ([33](33_V3_UI_REDESIGN_PLAN.md) §2B). RDS-Q5 bỏ theo. Giữ RDS-Q6 (bọc thư viện headless) |

## 7. Theo dõi

- Mỗi plan con có bảng task riêng, trạng thái ❌ / 🟡 / ✅.
- Khi Kiên chốt Q61–Q65: ghi vào spec "Nhật ký quyết định", cập nhật §2 của plan này và plan con liên quan.
- Backlog (tạo 2026-12-14, milestone "Version 3"): TASK-87 sửa F1–F7 (87.1–87.7), TASK-88 UHC (88.1–88.6), TASK-89 STY (89.1–89.8), TASK-90 RDS (90.1–90.24), TASK-91 chốt câu hỏi mở. Task phụ thuộc câu hỏi chưa chốt đều chặn bởi TASK-91.
