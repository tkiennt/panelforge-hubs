# Tái cấu trúc Backlog — 2026-12-05

> Yêu cầu (Kiên): kiểm backlog, gộp task nhỏ vào task lớn, sửa tiêu đề để biết task làm chung phần nào.
> Nguồn: `panelforge-hub/backlog/` (211 mục: 208 task + 3 draft). Thao tác chỉ qua Backlog MCP.

## 1. Quy tắc đã áp dụng

- Tiêu đề mới = `[Mảng] <mã nội bộ nếu có>. <việc>`. Bỏ tiền tố cũ kiểu `Producer:`, `Artist:` vì đã nằm trong ngoặc vuông. Mã nội bộ (A1, prod-01, lt-00, TRN-x, SFXT-x, SUI-x, ERA-x, CTR-x, BWC-x, ASG-x, SPL-x) giữ nguyên.
- Không đổi ID, trạng thái, AC, mô tả; không archive, xoá, gộp nội dung.
- **Không đổi cha được:** `task_edit` của Backlog MCP không có trường parent (chỉ `task_create` nhận `parentTaskId`). Theo brief, không xoá/tạo lại task. Task lẻ đang mở rõ ràng thuộc task lớn được ghi "Thuộc TASK-x" bằng notesAppend; task lẻ đã Done chỉ thêm tiền tố.
- **Không tạo epic mới:** mảng Writer có 4 task lẻ (27, 28, 39, 40) và Artist có 6 (30, 31, 32, 38 + cha cũ đã Done) nhưng vì không gắn được task cũ vào cha mới, một epic rỗng chỉ thêm nhiễu. Tiền tố `[Writer]`/`[Artist]` đã gom chúng khi lọc theo tiêu đề.
- Task đang có phiên khác sửa (14.x, 26.x, 41.6, 42.x, 44.x): chỉ đổi tiêu đề, làm sau cùng.
- **Bỏ qua TASK-16.12 và TASK-42.2:** file đang có sửa dở chưa commit của phiên khác (notes 05/12, status In Progress). Đổi tiêu đề sẽ đổi tên file và trộn phần sửa dở vào commit này. Phiên đang giữ hai task đó tự thêm tiền tố khi commit.

## 2. Danh mục tiền tố mảng

| Tiền tố | Phạm vi | Task cha |
|---|---|---|
| [Producer] | Màn Producer, duyệt/bàn giao chương, Start Production | TASK-1, 2, 8, 18, 25 |
| [Phân công] | Lưới V3, chia/giao việc, bảng việc | TASK-22 (+18.4, 23) |
| [Bible] | Series Bible, nhân vật, thời kỳ (era), ô việc Bible | TASK-41, 44 |
| [Writer] | Bàn viết kịch bản, bộ chuyển kịch bản | — (lẻ) |
| [Artist] | Bàn vẽ, tách khung (S), tách/cắt ảnh (SPL) | TASK-3, 6, 17 |
| [Letterer] | Bàn chữ, màn Letterer | TASK-11, 9 |
| [Bản dịch] | TRN: dịch máy, quota, duyệt theo trang, ấn bản | TASK-10 |
| [SFX] | Kho SFX, công cụ SFX, SFX dịch | TASK-14 |
| [Editor] | Màn Editor, vòng duyệt/review loop | TASK-4, 5, 7 |
| [Màn ba vai] | Màn chung Writer/Artist/Letterer (trước màn 4 cấp) | TASK-21 |
| [Màn 4 cấp] | CTR: Đa studio → Đa series → Series → Chương | TASK-42 |
| [Điều hướng] | Route/đường dẫn v2 | TASK-20 |
| [UI chung] | SUI primitive, dark mode | TASK-26 |
| [Landing] | Landing, auth, catalog/reader công khai | TASK-13 |
| [Audit] | Theo dõi sau audit workflow | TASK-16 |
| [Docs] | Backlog/hub, hướng dẫn | TASK-15 |

## 3. Bảng ánh xạ

| ID | Trạng thái | Tiêu đề cũ | Tiêu đề mới | Cha mới | Ghi chú |
|---|---|---|---|---|---|
| TASK-1 | Done | Producer: rút gọn luồng màn hình | [Producer] Rút gọn luồng màn hình Producer | — |  |
| TASK-1.1 | Done | A1. Xoá menu Producer tĩnh toàn link chết | [Producer] A1. Xoá menu Producer tĩnh toàn link chết | — |  |
| TASK-1.2 | Done | A2. Gộp route trùng của trang studio | [Producer] A2. Gộp route trùng của trang studio | — |  |
| TASK-1.3 | Done | A3. Dọn hàm dựng URL trùng trong routePaths | [Producer] A3. Dọn hàm dựng URL trùng trong routePaths | — |  |
| TASK-1.4 | Done | A4. Sửa mục sidebar "Tiền sản xuất" sáng sai | [Producer] A4. Sửa mục sidebar "Tiền sản xuất" sáng sai | — |  |
| TASK-1.5 | Done | A5. Màn bị chặn quyền không đẩy người dùng ra danh mục công khai | [Producer] A5. Màn bị chặn quyền không đẩy người dùng ra danh mục công khai | — |  |
| TASK-1.6 | Done | A6. Chuyển chuỗi cứng ở Tổng quan chương sang i18n | [Producer] A6. Chuyển chuỗi cứng ở Tổng quan chương sang i18n | — |  |
| TASK-2 | In Progress | Producer: duyệt và bàn giao chương | [Producer] Duyệt và bàn giao chương | — |  |
| TASK-2.1 | Done | B1. [BE] Publisher chỉ thấy chương đã bàn giao | [Producer] B1. [BE] Publisher chỉ thấy chương đã bàn giao | — |  |
| TASK-2.2 | Done | B2. [BE] Bỏ thông báo Publisher lúc duyệt chương | [Producer] B2. [BE] Bỏ thông báo Publisher lúc duyệt chương | — |  |
| TASK-2.3 | Done | B3. [FE] Đưa lại nút "Duyệt chương" ở màn Kiểm duyệt & Bàn giao | [Producer] B3. [FE] Đưa lại nút "Duyệt chương" ở màn Kiểm duyệt & Bàn giao | — |  |
| TASK-2.4 | To Do | B4. Kiểm tra đầu-cuối luồng duyệt và bàn giao chương | [Producer] B4. Kiểm tra đầu-cuối luồng duyệt và bàn giao chương | — |  |
| TASK-3 | Done | Artist: sửa bàn vẽ | [Artist] Sửa bàn vẽ | — |  |
| TASK-3.1 | Done | C1. Đối chiếu số khung trang với kịch bản đã khoá | [Artist] C1. Đối chiếu số khung trang với kịch bản đã khoá | — |  |
| TASK-3.2 | Done | C2. Tự cập nhật công đoạn sau khi nộp | [Artist] C2. Tự cập nhật công đoạn sau khi nộp | — |  |
| TASK-3.3 | Done | C3. Xem lại ảnh công đoạn cũ; công đoạn mới không hiện ảnh cũ | [Artist] C3. Xem lại ảnh công đoạn cũ; công đoạn mới không hiện ảnh cũ | — |  |
| TASK-3.4 | Done | C4. Chọn nhiều trang để nộp cùng lúc | [Artist] C4. Chọn nhiều trang để nộp cùng lúc | — |  |
| TASK-3.5 | Done | C5. Chọn bóng thoại không tự đóng ngăn kịch bản | [Artist] C5. Chọn bóng thoại không tự đóng ngăn kịch bản | — |  |
| TASK-3.6 | Done | C6. Phóng to trang để đặt thoại | [Artist] C6. Phóng to trang để đặt thoại | — |  |
| TASK-3.7 | Done | C7. Thông báo "đã duyệt" cho Artist | [Artist] C7. Thông báo "đã duyệt" cho Artist | — |  |
| TASK-3.8 | Done | C8. Lưới việc cho Artist (Tất cả / Của tôi) | [Artist] C8. Lưới việc cho Artist (Tất cả / Của tôi) | — |  |
| TASK-4 | Done | Editor: sửa sau nghiệm thu màn Việc đang làm | [Editor] Sửa sau nghiệm thu màn Việc đang làm | — |  |
| TASK-4.1 | Done | Bỏ bảng "Việc đang làm" trùng ở màn tổng quan | [Editor] Bỏ bảng "Việc đang làm" trùng ở màn tổng quan | — |  |
| TASK-4.2 | Done | Sửa chữ "Chờ {stage}" hiện sai cho ô đang vẽ | [Editor] Sửa chữ "Chờ {stage}" hiện sai cho ô đang vẽ | — |  |
| TASK-4.3 | Done | Thay chữ nhỏ hơn text-xs ở màn Việc đang làm | [Editor] Thay chữ nhỏ hơn text-xs ở màn Việc đang làm | — |  |
| TASK-4.4 | Done | Sửa 2 test hỏng BibleReviewView và AssignmentWorkCard | [Editor] Sửa 2 test hỏng BibleReviewView và AssignmentWorkCard | — |  |
| TASK-5 | To Do | Review loop: sửa sau nghiệm thu luồng duyệt | [Editor] Vòng duyệt: sửa sau nghiệm thu luồng duyệt | — |  |
| TASK-5.1 | Done | Kiểm EF model snapshot sau merge review loop | [Editor] Vòng duyệt: kiểm EF model snapshot sau merge review loop | — |  |
| TASK-5.2 | Done | Bắt buộc chọn khung và nhận xét khi trả sửa (Q35/BR-39) | [Editor] Vòng duyệt: bắt buộc chọn khung và nhận xét khi trả sửa (Q35/BR-39) | — |  |
| TASK-5.3 | Done | Bỏ nút "Khóa lại kịch bản" ở WorkspaceView | [Editor] Vòng duyệt: bỏ nút "Khóa lại kịch bản" ở WorkspaceView | — |  |
| TASK-6 | Done | Tách khung | [Artist] Tách khung | — |  |
| TASK-6.1 | Done | Tách khung S1–S7 | [Artist] Tách khung S1–S7 | — |  |
| TASK-6.2 | Done | Bản sửa S2 của Tách khung | [Artist] Bản sửa S2 của Tách khung | — |  |
| TASK-7 | Done | Editor screens E01–E12 (agy, worktree fe-editor-screens) | [Editor] Màn Editor E01–E12 (agy, worktree fe-editor-screens) | — |  |
| TASK-7.1 | Done | studio-ui-0a: Phase 0 token trạng thái + widget dashboard dùng chung | [Editor] studio-ui-0a. Phase 0 token trạng thái + widget dashboard dùng chung | — |  |
| TASK-7.2 | Done | studio-ui-0b: useEditorQueue + adapter pending editor-dashboard | [Editor] studio-ui-0b. useEditorQueue + adapter pending editor-dashboard | — |  |
| TASK-7.3 | Done | editor-e1: E01 Tổng quan + E02 Cần duyệt + sidebar/breadcrumb studio | [Editor] editor-e1. E01 Tổng quan + E02 Cần duyệt + sidebar/breadcrumb studio | — |  |
| TASK-7.4 | Done | editor-e2: Màn series E04 Tổng quan, E05 Bible, E06 Nhân sự | [Editor] editor-e2. Màn series E04 Tổng quan, E05 Bible, E06 Nhân sự | — |  |
| TASK-7.5 | Done | editor-e2a: Khung Sản xuất chương + E10 chỉ xem (brief .agy-briefs/editor-e2a.md) | [Editor] editor-e2a. Khung Sản xuất chương + E10 chỉ xem | — |  |
| TASK-7.6 | Done | editor-e4: Duyệt trang E10/E11 (tách useChapterReview) | [Editor] editor-e4. Duyệt trang E10/E11 (tách useChapterReview) | — |  |
| TASK-7.7 | Done | editor-e5: Bản dịch E12 | [Editor] editor-e5. Bản dịch E12 | — |  |
| TASK-7.8 | Done | editor-e5: E07–E08 tab Kịch bản + Bible theo chương, E09 tab Pipeline | [Editor] editor-e5. E07–E08 tab Kịch bản + Bible theo chương, E09 tab Pipeline | — |  |
| TASK-8 | Done | Producer screens P01–P19 (agy, worktree trungkien-producer-screens) | [Producer] Màn Producer P01–P19 (agy, worktree trungkien-producer-screens) | — |  |
| TASK-8.1 | Done | prod-01 Điều hướng Producer: route, sidebar 2 cấp, breadcrumb | [Producer] prod-01. Điều hướng Producer: route, sidebar 2 cấp, breadcrumb | — |  |
| TASK-8.2 | Done | prod-02 Khung Sản xuất chương (thẻ chương, 3 giai đoạn, 7 tab, URL) | [Producer] prod-02. Khung Sản xuất chương (thẻ chương, 3 giai đoạn, 7 tab, URL) | — |  |
| TASK-8.3 | Done | prod-03 P11 Tiền sản xuất + P13 Pipeline | [Producer] prod-03. P11 Tiền sản xuất + P13 Pipeline | — |  |
| TASK-8.4 | Done | prod-04 P14 Lưới công đoạn + panel Phân công | [Producer] prod-04. P14 Lưới công đoạn + panel Phân công | — |  |
| TASK-8.5 | Done | prod-05 P16/P19 Hậu kỳ (chốt, bàn giao, link xem trước, xuất file) | [Producer] prod-05. P16/P19 Hậu kỳ (chốt, bàn giao, link xem trước, xuất file) | — |  |
| TASK-8.6 | Done | prod-06 P15 Đọc chương + drawer Lịch sử | [Producer] prod-06. P15 Đọc chương + drawer Lịch sử | — |  |
| TASK-8.7 | Done | prod-07 P17/P18 Đa ngôn ngữ + P12 Kịch bản | [Producer] prod-07. P17/P18 Đa ngôn ngữ + P12 Kịch bản | — |  |
| TASK-8.8 | Done | prod-08 P06 Tổng quan series + P01 Tổng quan studio | [Producer] prod-08. P06 Tổng quan series + P01 Tổng quan studio | — |  |
| TASK-8.9 | Done | prod-09 P02 Lịch hạn + P03/P08 Nhân sự | [Producer] prod-09. P02 Lịch hạn + P03/P08 Nhân sự | — |  |
| TASK-8.10 | Done | prod-10 P07 Bible, P04/P09 Doanh thu, P05/P10 Cài đặt | [Producer] prod-10. P07 Bible, P04/P09 Doanh thu, P05/P10 Cài đặt | — |  |
| TASK-9 | To Do | Trang đã nộp không bị kẹt ở "chờ duyệt" vì cờ kiểm tra lại bóng thoại | [Letterer] Trang đã nộp không kẹt "chờ duyệt" vì cờ kiểm tra lại bóng thoại | — | Thuộc mảng vòng duyệt TASK-5 |
| TASK-9.2 | Done | Letterer gỡ được cờ kiểm tra lại bóng thoại ngay ở màn Letterer | [Letterer] Gỡ cờ kiểm tra lại bóng thoại ngay ở màn Letterer | — |  |
| TASK-9.3 | Done | Gợi ý Duyệt trang khi Editor bấm "Đạt" phiếu sửa cuối | [Editor] Gợi ý Duyệt trang khi Editor bấm "Đạt" phiếu sửa cuối | — |  |
| TASK-10 | Done | Dịch thuật đa ngôn ngữ (TRN): AI dịch + quota + duyệt bản dịch trên nền ấn bản BR-34 | [Bản dịch] TRN. Dịch máy có quota, duyệt cuốn chiếu theo trang và ấn bản đa ngôn ngữ | — |  |
| TASK-10.1 | Done | TRN-0. Chốt quyết định: 8 câu hỏi mục 13 + xung đột với BR-34 | [Bản dịch] TRN-0. Chốt quyết định: 8 câu hỏi mục 13 + xung đột với BR-34 | — |  |
| TASK-10.2 | Done | TRN-A. [BE] Merge hệ Quotas từ deploy-b2b vào trungkien (tiền đề quota dịch) | [Bản dịch] TRN-A. [BE] Merge hệ Quotas từ deploy-b2b vào trungkien (tiền đề quota dịch) | — |  |
| TASK-10.3 | Done | TRN-B. [BE+DB] Meter ký tự/token, Usage Ledger, Disposition, cấu hình dịch Series (TRN-01..04) | [Bản dịch] TRN-B. [BE+DB] Meter ký tự/token, Usage Ledger, Disposition, cấu hình dịch Series (TRN-01..04) | — |  |
| TASK-10.4 | Done | TRN-C. [BE] Provider Azure/Gemini/OpenAI và điều phối fallback (TRN-05..08) | [Bản dịch] TRN-C. [BE] Provider Azure/Gemini/OpenAI và điều phối fallback (TRN-05..08) | — |  |
| TASK-10.4.1 | Done | Gỡ LibreTranslate khỏi luồng dịch máy hiện hành | [Bản dịch] Gỡ LibreTranslate khỏi luồng dịch máy hiện hành | — |  |
| TASK-10.5 | Done | TRN-D. [BE] API dịch: auto-translate vào lớp bản dịch, config Series, quota, admin provider (TRN-09) | [Bản dịch] TRN-D. [BE] API dịch: auto-translate vào lớp bản dịch, config Series, quota, admin provider (TRN-09) | — |  |
| TASK-10.6 | Done | TRN-E. [BE] Duyệt cuốn chiếu theo trang: Letterer nộp trang, Editor duyệt trang, Producer duyệt Edition (TRN-10) | [Bản dịch] TRN-E. [BE] Duyệt cuốn chiếu theo trang: Letterer nộp, Editor duyệt trang, Producer duyệt Edition (TRN-10) | — |  |
| TASK-10.7 | Done | TRN-F. [FE] Bàn dịch: thêm Dịch nhanh/Tinh chỉnh AI vào TranslationDeskView (TRN-11, TRN-13) | [Bản dịch] TRN-F. [FE] Bàn dịch: thêm Dịch nhanh/Tinh chỉnh AI vào TranslationDeskView (TRN-11, TRN-13) | — |  |
| TASK-10.8 | Done | TRN-G. [FE] Producer: Cài đặt dịch của Series + ô quota + tiến độ dịch (TRN-12, TRN-18, phần Producer TRN-14) | [Bản dịch] TRN-G. [FE] Producer: Cài đặt dịch của Series + ô quota + tiến độ dịch (TRN-12, TRN-18, TRN-14) | — |  |
| TASK-10.9 | Done | TRN-H. [FE] Editor duyệt bản dịch theo trang trong màn E12 (TRN-14 phần Editor) | [Bản dịch] TRN-H. [FE] Editor duyệt bản dịch theo trang trong màn E12 (TRN-14 phần Editor) | — |  |
| TASK-10.10 | Done | TRN-I. [FE] Admin: provider dịch + quota dịch trong màn Cấu hình AI / Tài nguyên (TRN-17) | [Bản dịch] TRN-I. [FE] Admin: provider dịch + quota dịch trong màn Cấu hình AI / Tài nguyên (TRN-17) | — |  |
| TASK-10.11 | Done | TRN-J. [QA] Fault-injection + E2E luồng dịch (TRN-15, TRN-16) | [Bản dịch] TRN-J. [QA] Fault-injection + E2E luồng dịch (TRN-15, TRN-16) | — |  |
| TASK-10.12 | Done | TRN-19. [BE+FE] Điều kiện phát hành ấn bản do Publisher: giá VNĐ, trang xem thử theo từng ngôn ngữ | [Bản dịch] TRN-19. [BE+FE] Điều kiện phát hành ấn bản do Publisher: giá VNĐ, trang xem thử theo ngôn ngữ | — |  |
| TASK-10.13 | Done | TRN-20. [QA] Test quota reset, giảm quota dưới usage, Stale invalidation, disposition | [Bản dịch] TRN-20. [QA] Test quota reset, giảm quota dưới usage, Stale invalidation, disposition | — |  |
| TASK-10.14 | Done | TRN-K. Chia trang bản dịch cho nhiều Letterer (BE + Producer UI + phía Letterer) | [Bản dịch] TRN-K. Chia trang bản dịch cho nhiều Letterer (BE + Producer UI + phía Letterer) | — |  |
| TASK-11 | Done | Letterer screens L01–L14 (agy, worktree fe-letterer-screens) | [Letterer] Màn Letterer L01–L14 (agy, worktree fe-letterer-screens) | — |  |
| TASK-11.1 | Done | lt-00: Chốt 4 điểm nghiệp vụ của LETTERER_SPEC §5 (5.1, 5.2, 5.3, 5.9) | [Letterer] lt-00. Chốt 4 điểm nghiệp vụ của LETTERER_SPEC §5 (5.1, 5.2, 5.3, 5.9) | — |  |
| TASK-11.2 | Done | lt-01: Điều hướng Letterer + L01 Việc của tôi + L02 Lịch hạn | [Letterer] lt-01. Điều hướng Letterer + L01 Việc của tôi + L02 Lịch hạn | — |  |
| TASK-11.3 | Done | lt-02: Màn series Letterer L03–L08, L13, L14 | [Letterer] lt-02. Màn series Letterer L03–L08, L13, L14 | — |  |
| TASK-11.4 | Done | lt-03: Bàn chữ – bố cục (LettererDeskShell) | [Letterer] lt-03. Bàn chữ – bố cục (LettererDeskShell) | — |  |
| TASK-11.5 | Done | lt-04: Bàn chữ – công cụ (L09–L11) | [Letterer] lt-04. Bàn chữ – công cụ (L09–L11) | — |  |
| TASK-11.6 | Done | lt-05: Bàn dịch L12 (đổi vỏ TranslationDeskView) | [Letterer] lt-05. Bàn dịch L12 (đổi vỏ TranslationDeskView) | — |  |
| TASK-11.7 | Done | lt-99: Test một lần Letterer + sửa lỗi | [Letterer] lt-99. Test một lần Letterer + sửa lỗi | — |  |
| TASK-11.8 | Done | lt-06: Màn /me/work — việc của tôi gộp nhiều studio | [Letterer] lt-06. Màn /me/work — việc của tôi gộp nhiều studio | — |  |
| TASK-11.9 | Done | lt-be1: [BE] Phản đối / giữ yêu cầu sửa trên ô lưới V3 (C2b) | [Letterer] lt-be1. [BE] Phản đối / giữ yêu cầu sửa trên ô lưới V3 (C2b) | — |  |
| TASK-12 | Done | Cải thiện giao diện màn Editor theo chuẩn màn Producer | [Editor] Cải thiện giao diện màn Editor theo chuẩn màn Producer | — |  |
| TASK-13 | Done | Cải thiện landing / + auth + reader theo Hallmark (playful manga, hero chia đôi) | [Landing] Cải thiện landing, auth và reader theo Hallmark (playful manga, hero chia đôi) | — |  |
| TASK-13.1 | Done | landing-p0: Token màu + dark mode, bỏ số liệu bịa, đổi badge Phổ biến nhất, bổ sung spec gói Studio | [Landing] landing-p0. Token màu + dark mode, bỏ số liệu bịa, đổi badge, bổ sung spec gói Studio | — |  |
| TASK-13.2 | Done | landing-p1: Redesign landing / — hero chia đôi, Studio bằng ảnh thật, tone playful manga | [Landing] landing-p1. Redesign landing — hero chia đôi, Studio bằng ảnh thật, tone playful manga | — |  |
| TASK-13.3 | Done | landing-p2: Restyle Auth (Login/Register/AuthGateModal) theo token, dark mode | [Landing] landing-p2. Restyle Auth (Login/Register/AuthGateModal) theo token, dark mode | — |  |
| TASK-13.4 | Done | landing-p3: Polish Catalog / Series detail / Chapter reader theo token landing mới | [Landing] landing-p3. Polish Catalog / Series detail / Chapter reader theo token landing mới | — |  |
| TASK-14 | To Do | SFX: kho SFX hệ thống, ô nhập font/cỡ, công cụ SFX và SFX đa ngôn ngữ (plan 12, 14) | [SFX] Kho SFX hệ thống, ô nhập font/cỡ, công cụ SFX và SFX đa ngôn ngữ (plan 12, 14) | — | CHỈ đổi tiêu đề |
| TASK-14.1 | To Do | SFXT-F1. [FE] Chế độ xem Gốc/Dịch/Song song cho SFX ở bàn dịch và Editor, đổi thứ tự lớp SFX | [SFX] SFXT-F1. [FE] Chế độ xem Gốc/Dịch/Song song cho SFX ở bàn dịch và Editor, đổi thứ tự lớp SFX | — | CHỈ đổi tiêu đề |
| TASK-14.2 | In Progress | SFXT-B1. [BE] TextStyle có dáng cong, nghiêng chữ, viền ngoài, chữ rỗng ruột và ảnh xuất vẽ đúng | [SFX] SFXT-B1. [BE] TextStyle có dáng cong, nghiêng chữ, viền ngoài, chữ rỗng ruột và ảnh xuất vẽ đúng | — | CHỈ đổi tiêu đề |
| TASK-14.3 | To Do | SFXT-B2. [BE] Chú thích nhỏ (Gloss) cho SFX giữ gốc trong ấn bản dịch | [SFX] SFXT-B2. [BE] Chú thích nhỏ (Gloss) cho SFX giữ gốc trong ấn bản dịch | — | CHỈ đổi tiêu đề |
| TASK-14.4 | In Progress | SFXT-K1. [BE] Kho SFX nhỏ dùng chung cả hệ thống, danh mục font và liên kết dòng kịch bản | [SFX] SFXT-K1. [BE] Kho SFX nhỏ dùng chung cả hệ thống, danh mục font và liên kết dòng kịch bản | — | CHỈ đổi tiêu đề |
| TASK-14.5 | To Do | SFXT-F2. [FE] Chỉnh dáng cong, nghiêng chữ, viền ngoài, rỗng ruột cho SFX trên bàn chữ | [SFX] SFXT-F2. [FE] Chỉnh dáng cong, nghiêng chữ, viền ngoài, rỗng ruột cho SFX trên bàn chữ | — | CHỈ đổi tiêu đề |
| TASK-14.6 | To Do | SFXT-F3. [FE] Nhập và kéo chú thích SFX giữ gốc trong bàn dịch | [SFX] SFXT-F3. [FE] Nhập và kéo chú thích SFX giữ gốc trong bàn dịch | — | CHỈ đổi tiêu đề |
| TASK-14.7 | To Do | SFXT-R1. [BE+FE] Kiểm SFX khi nộp trang và lọc Chỉ SFX cho Editor | [SFX] SFXT-R1. [BE+FE] Kiểm SFX khi nộp trang và lọc Chỉ SFX cho Editor | — | CHỈ đổi tiêu đề |
| TASK-14.8 | In Progress | SFXT-I2. [FE] Ô nhập SFX ở bàn chữ, bàn dịch và màn quản lý kho của Admin | [SFX] SFXT-I2. [FE] Ô nhập SFX ở bàn chữ, bàn dịch và màn quản lý kho của Admin | — | CHỈ đổi tiêu đề |
| TASK-14.9 | To Do | SFXT-A1. [BE+FE] AI gợi ý phiên âm, nghĩa và chữ tương đương cho SFX khi dịch | [SFX] SFXT-A1. [BE+FE] AI gợi ý phiên âm, nghĩa và chữ tương đương cho SFX khi dịch | — | CHỈ đổi tiêu đề |
| TASK-14.10 | To Do | SFXT-S1. Ghi kho SFX và quyết định Q-T vào spec V2.6 | [SFX] SFXT-S1. Ghi kho SFX và quyết định Q-T vào spec V2.6 | — | CHỈ đổi tiêu đề |
| TASK-14.11 | To Do | SFXT-I1. [FE] Ô nhập SFX có gợi ý kho, chọn font và cỡ trong bàn viết kịch bản | [SFX] SFXT-I1. [FE] Ô nhập SFX có gợi ý kho, chọn font và cỡ trong bàn viết kịch bản | — | CHỈ đổi tiêu đề |
| TASK-15 | Done | Đưa Backlog thành SSOT trong panelforge-hub | [Docs] Đưa Backlog thành SSOT trong panelforge-hub | — |  |
| TASK-16 | To Do | Theo dõi triển khai sau audit workflow | [Audit] Theo dõi triển khai sau audit workflow | — |  |
| TASK-16.1 | Done | Xác nhận chính sách nguồn dịch đã thay đổi | [Audit] Xác nhận chính sách nguồn dịch đã thay đổi | — |  |
| TASK-16.2 | To Do | Xác nhận chính sách thanh toán quota dịch | [Audit] Xác nhận chính sách thanh toán quota dịch | — |  |
| TASK-16.3 | Done | Xác nhận mô hình bàn giao và phạm vi Publisher | [Audit] Xác nhận mô hình bàn giao và phạm vi Publisher | — |  |
| TASK-16.4 | Done | Xác nhận thay đổi Script, Canon và Crowd | [Audit] Xác nhận thay đổi Script, Canon và Crowd | — |  |
| TASK-16.5 | Done | Xác nhận các cổng duyệt và chỉnh sửa Original | [Audit] Xác nhận các cổng duyệt và chỉnh sửa Original | — |  |
| TASK-16.6 | Done | Hợp nhất luồng sản xuất chương Producer | [Audit] Hợp nhất luồng sản xuất chương Producer | — |  |
| TASK-16.7 | To Do | Đồng bộ điều hướng và phân tách bàn Artist và Letterer | [Audit] Đồng bộ điều hướng và phân tách bàn Artist và Letterer | — |  |
| TASK-16.8 | To Do | Gắn duyệt trang dịch với phiên bản nội dung | [Audit] Gắn duyệt trang dịch với phiên bản nội dung | — |  |
| TASK-16.8.1 | Done | Mở quyền dịch theo điều kiện của từng trang | [Audit] Mở quyền dịch theo điều kiện của từng trang | — |  |
| TASK-16.9 | Done | Theo dõi bàn giao và trả lại theo ấn bản | [Audit] Theo dõi bàn giao và trả lại theo ấn bản | — |  |
| TASK-16.10 | Done | Tăng cường kiểm tra quyền và phạm vi tài nguyên | [Audit] Tăng cường kiểm tra quyền và phạm vi tài nguyên | — |  |
| TASK-16.11 | To Do | Củng cố readiness và phiên bản Start Production | [Audit] Củng cố readiness và phiên bản Start Production | — |  |
| TASK-16.12 | In Progress | Bảo toàn phiên bản artwork và snapshot khi duyệt đồng thời | [Audit] Bảo toàn phiên bản artwork và snapshot khi duyệt đồng thời | — | BỎ QUA: file đang có sửa dở chưa commit của phiên khác |
| TASK-16.13 | Done | Củng cố cổng duyệt và gửi yêu cầu sửa có vùng đánh dấu | [Audit] Củng cố cổng duyệt và gửi yêu cầu sửa có vùng đánh dấu | — |  |
| TASK-16.14 | Done | Bảo đảm Reader chỉ chọn được ấn bản đủ điều kiện | [Audit] Bảo đảm Reader chỉ chọn được ấn bản đủ điều kiện | — |  |
| TASK-16.15 | To Do | Khép khoảng trống kiểm thử và tài liệu workflow | [Audit] Khép khoảng trống kiểm thử và tài liệu workflow | — |  |
| TASK-16.15.1 | Done | Đồng bộ tài liệu mục tiêu với các quyết định tháng 12 | [Audit] Đồng bộ tài liệu mục tiêu với các quyết định tháng 12 | — |  |
| TASK-17 | Done | Cải thiện luồng tách và cắt ảnh trang (SPL): chuẩn hoá toạ độ, nén ảnh cắt, thuật toán rãnh khó và an toàn tài nguyên | [Artist] SPL. Tách và cắt ảnh trang: chuẩn hoá toạ độ, nén ảnh cắt, rãnh khó, an toàn tài nguyên | — |  |
| TASK-17.1 | Done | SPL-01. [FE] Chuẩn hoá ánh xạ toạ độ ảnh - trang khi khác tỉ lệ và sửa cắt lệch ở Ink/Color | [Artist] SPL-01. [FE] Chuẩn hoá ánh xạ toạ độ ảnh - trang khi khác tỉ lệ, sửa cắt lệch ở Ink/Color | — |  |
| TASK-17.2 | Done | SPL-02. [FE] Tối ưu định dạng nén ảnh cắt, giới hạn Canvas song song và kiểm tra trần dung lượng sớm | [Artist] SPL-02. [FE] Tối ưu nén ảnh cắt, giới hạn Canvas song song, kiểm trần dung lượng sớm | — |  |
| TASK-17.3 | Done | SPL-03. [FE] Cứng hoá luồng lưu ảnh cắt, chế độ tách lại và tự cắt ảnh khi chia đôi khung thủ công | [Artist] SPL-03. [FE] Cứng hoá lưu ảnh cắt, chế độ tách lại, tự cắt ảnh khi chia đôi khung thủ công | — |  |
| TASK-17.4 | Done | SPL-04. [FE] Mở rộng thuật toán panelDetection: gỡ bẫy khung bao trang, rãnh đen, góc chéo 50°, khử nghiêng ±8° và hướng đọc Vertical | [Artist] SPL-04. [FE] Mở rộng panelDetection: khung bao trang, rãnh đen, góc chéo, khử nghiêng, Vertical | — |  |
| TASK-17.5 | Done | SPL-05. [FE] Cho phép chỉnh khung/đỉnh đa giác và cắt lại cục bộ từ ảnh trang cho ca khó (pinwheel, inset, phá khung) + dọn PageArtworkWorkflow | [Artist] SPL-05. [FE] Chỉnh khung/đỉnh đa giác và cắt lại cục bộ cho ca khó + dọn PageArtworkWorkflow | — |  |
| TASK-17.6 | Done | SPL-06. [BE] Cứng hoá OpenCvPanelSplitter: kiểm magic bytes, chặn Pixel Bomb + downscale chuẩn hoá DPI, hỗ trợ Vertical và hoàn tất ART-13 | [Artist] SPL-06. [BE] Cứng hoá OpenCvPanelSplitter: magic bytes, chặn Pixel Bomb, chuẩn DPI, Vertical, ART-13 | — |  |
| TASK-17.7 | Done | SPL-07. [BE] Cắt chia nhiều dải ảnh (multi-strip slicing) khi xuất chương Webtoon vượt giới hạn chiều cao JPEG | [Artist] SPL-07. [BE] Cắt nhiều dải ảnh khi xuất chương Webtoon vượt giới hạn chiều cao JPEG | — |  |
| TASK-18 | Done | Producer UI v2: màn 2 cấp Studio/Series, biểu đồ, thu gọn | [Producer] UI v2: màn 2 cấp Studio/Series, biểu đồ, thu gọn | — |  |
| TASK-18.1 | Done | Dashboard Producer: KPI theo hạn, tiêu đề panel, khối việc cần làm lên đầu | [Producer] Dashboard: KPI theo hạn, tiêu đề panel, khối việc cần làm lên đầu | — |  |
| TASK-18.2 | Done | Điều hướng tổng quan studio/series và deep link KPI có lọc sẵn | [Producer] Điều hướng tổng quan studio/series và deep link KPI có lọc sẵn | — |  |
| TASK-18.3 | Done | Chuyển động Lucian cho dashboard, sidebar, rail chương và tab sản xuất | [Producer] Chuyển động Lucian cho dashboard, sidebar, rail chương và tab sản xuất | — |  |
| TASK-18.4 | Done | Bảng việc Phân công: chọn thẻ, thanh giao việc dưới đáy, quy tắc giao theo BE | [Phân công] Bảng việc: chọn thẻ, thanh giao việc dưới đáy, quy tắc giao theo BE | — |  |
| TASK-19 | Done | Editor UI v2: đồng bộ 2 cấp Studio/Series theo Producer v2 | [Editor] UI v2: đồng bộ 2 cấp Studio/Series theo Producer v2 | — |  |
| TASK-20 | Done | Đường dẫn v2: mỗi đích một route, chuyển hướng 1 bước, có đường về | [Điều hướng] Đường dẫn v2: mỗi đích một route, chuyển hướng 1 bước, có đường về | — |  |
| TASK-21 | Done | Cải thiện màn Writer, Artist, Letterer theo chuẩn màn Producer | [Màn ba vai] Cải thiện màn Writer, Artist, Letterer theo chuẩn màn Producer | — |  |
| TASK-21.1 | Done | Vào series từ màn studio đưa Writer, Artist, Letterer tới đúng màn việc của vai | [Màn ba vai] Vào series từ màn studio đưa Writer, Artist, Letterer tới đúng màn việc | — |  |
| TASK-21.2 | Done | Thống nhất số việc được giao giữa Studio Hub, màn studio và Việc của tôi | [Màn ba vai] Thống nhất số việc được giao giữa Studio Hub, màn studio và Việc của tôi | — |  |
| TASK-21.3 | Done | Sidebar Writer, Artist, Letterer: cùng một cấu trúc, có Việc của tôi và Lịch hạn, nhãn đúng đích | [Màn ba vai] Sidebar Writer, Artist, Letterer cùng cấu trúc, có Việc của tôi và Lịch hạn | — |  |
| TASK-21.4 | Done | Việt hoá tên công đoạn, vai, và thống nhất định dạng ngày, số chương ở màn ba vai | [Màn ba vai] Việt hoá tên công đoạn, vai; thống nhất định dạng ngày, số chương | — |  |
| TASK-21.5 | Done | Writer: màn Việc của tôi đưa chương cần viết lên đầu, có hạn và bước tiếp theo rõ | [Màn ba vai] Writer: Việc của tôi đưa chương cần viết lên đầu, có hạn và bước tiếp theo | — |  |
| TASK-21.6 | Done | Writer: sửa nhãn, trạng thái và truy cập bàn phím ở bàn viết kịch bản | [Màn ba vai] Writer: sửa nhãn, trạng thái và truy cập bàn phím ở bàn viết kịch bản | — |  |
| TASK-21.7 | Done | Artist: Việc của tôi nhóm theo hạn, ẩn việc đã duyệt, mở thẳng bàn vẽ đúng trang | [Màn ba vai] Artist: Việc của tôi nhóm theo hạn, ẩn việc đã duyệt, mở thẳng bàn vẽ đúng trang | — |  |
| TASK-21.8 | Done | Artist: bàn vẽ không gọi trang giả, chặn chương tiền sản xuất, nhãn khung rõ | [Màn ba vai] Artist: bàn vẽ không gọi trang giả, chặn chương tiền sản xuất, nhãn khung rõ | — |  |
| TASK-21.9 | Done | Letterer: bàn chữ đếm bóng đúng và không đặt thoại trang khác lên trang đang mở | [Màn ba vai] Letterer: bàn chữ đếm bóng đúng, không đặt thoại trang khác lên trang đang mở | — |  |
| TASK-21.10 | Done | Bảng việc cho Artist, Letterer, Editor, Writer theo làn trạng thái | [Màn ba vai] Bảng việc cho Artist, Letterer, Editor, Writer theo làn trạng thái | — |  |
| TASK-21.11 | Done | Kiểm màn dùng chung Writer, Artist, Letterer: đúng đường dẫn, cùng giao diện ngoài bàn làm việc | [Màn ba vai] Kiểm màn dùng chung Writer, Artist, Letterer: đúng đường dẫn, cùng giao diện | — |  |
| TASK-22 | Done | Chia việc theo mode và bàn giao việc trên lưới V3 (ASG-07..12) | [Phân công] Chia việc theo mode và bàn giao việc trên lưới V3 (ASG-07..12) | — |  |
| TASK-22.1 | Done | ASG-08. Người nhận đúng vai trò Series và giữ yêu cầu sửa khi đổi người | [Phân công] ASG-08. Người nhận đúng vai trò Series, giữ yêu cầu sửa khi đổi người | — |  |
| TASK-22.2 | Done | ASG-07. Chặn giao việc sản xuất trước Gate 1 trên lưới V3 | [Phân công] ASG-07. Chặn giao việc sản xuất trước Gate 1 trên lưới V3 | — |  |
| TASK-22.3 | Done | ASG-09. Gate 1 chia việc theo trang, theo công đoạn hoặc kết hợp | [Phân công] ASG-09. Gate 1 chia việc theo trang, theo công đoạn hoặc kết hợp | — |  |
| TASK-22.4 | Done | ASG-10. Lưu kế hoạch chia việc của chương và tự giao công đoạn sau theo kế hoạch | [Phân công] ASG-10. Lưu kế hoạch chia việc của chương, tự giao công đoạn sau theo kế hoạch | — |  |
| TASK-22.5 | Done | ASG-11. Lưới cho biết việc nào đổi được và quy trình chuyển giao việc đang làm | [Phân công] ASG-11. Lưới cho biết việc nào đổi được và quy trình chuyển giao việc đang làm | — |  |
| TASK-22.6 | Done | ASG-12. Hạn sửa riêng, cảnh báo sửa nhiều lần và Editor quyết Impact Review | [Phân công] ASG-12. Hạn sửa riêng, cảnh báo sửa nhiều lần, Editor quyết Impact Review | — |  |
| TASK-22.7 | Done | ASG-V2. Gỡ luồng giao việc V2, chỉ giữ lưới V3 | [Phân công] ASG-V2. Gỡ luồng giao việc V2, chỉ giữ lưới V3 | — |  |
| TASK-23 | Done | Bản dịch trong Phân công: lý do chờ trên thẻ Translate, nút giao việc dịch, khoá cổng duyệt Pencil | [Phân công] Bản dịch trên lưới: lý do chờ thẻ Translate, nút giao việc dịch, khoá cổng Pencil | — |  |
| TASK-24 | Done | Sửa màn Artist và Letterer sau merge artist-letterer (02–03/12) | [Màn ba vai] Sửa màn Artist và Letterer sau merge artist-letterer (02–03/12) | — |  |
| TASK-25 | Done | Việc còn mở sau đợt Producer, Phân công và bản dịch 02–03/12 | [Producer] Việc còn mở sau đợt Producer, Phân công và bản dịch 02–03/12 | — |  |
| TASK-26 | To Do | SUI: Gom component dùng chung frontend về một bộ primitive | [UI chung] SUI. Gom component dùng chung frontend về một bộ primitive | — | CHỈ đổi tiêu đề |
| TASK-26.1 | Done | SUI-01. Xoá component dùng chung không còn nơi dùng | [UI chung] SUI-01. Xoá component dùng chung không còn nơi dùng | — | CHỈ đổi tiêu đề |
| TASK-26.2 | In Progress | SUI-02. Một hệ tone trạng thái cho Badge và các pill | [UI chung] SUI-02. Một hệ tone trạng thái cho Badge và các pill | — | CHỈ đổi tiêu đề |
| TASK-26.3 | In Progress | SUI-03. Hợp nhất Card/Panel, EmptyState, Skeleton | [UI chung] SUI-03. Hợp nhất Card/Panel, EmptyState, Skeleton | — | CHỈ đổi tiêu đề |
| TASK-26.4 | Done | SUI-04. Thêm primitive Spinner, DataTable, MemberSelect, IconButton xs | [UI chung] SUI-04. Thêm primitive Spinner, DataTable, MemberSelect, IconButton xs | — | CHỈ đổi tiêu đề |
| TASK-26.5 | Done | SUI-05. Một hệ Toast, Confirm và Lightbox | [UI chung] SUI-05. Một hệ Toast, Confirm và Lightbox | — | CHỈ đổi tiêu đề |
| TASK-26.6 | In Progress | SUI-06. Thay markup lặp nhỏ trong role views bằng primitive | [UI chung] SUI-06. Thay markup lặp nhỏ trong role views bằng primitive | — | CHỈ đổi tiêu đề |
| TASK-26.7 | To Do | SUI-07. Thay khung lớn tự dựng: header, tab, bảng, card, nút | [UI chung] SUI-07. Thay khung lớn tự dựng: header, tab, bảng, card, nút | — | CHỈ đổi tiêu đề |
| TASK-26.8 | To Do | SUI-08. Chốt chặn lint và tài liệu primitive | [UI chung] SUI-08. Chốt chặn lint và tài liệu primitive | — | CHỈ đổi tiêu đề |
| TASK-26.9 | In Progress | SUI-09. Bật dark mode cho người dùng qua token màu | [UI chung] SUI-09. Bật dark mode cho người dùng qua token màu | — | CHỈ đổi tiêu đề |
| TASK-27 | Done | Dán kịch bản vào chương mới không đẩy nội dung sang trang 2 | [Writer] Dán kịch bản vào chương mới không đẩy nội dung sang trang 2 | — |  |
| TASK-28 | Done | Khôi phục ô chọn bản tạo hình của chương và giai đoạn theo Panel cho Writer (Q18, Q23) | [Writer] Khôi phục ô chọn bản tạo hình của chương và giai đoạn theo Panel (Q18, Q23) | — |  |
| TASK-29 | Done | Series Bible: đổi "Bàn làm việc" thành "Chi tiết" và sửa modal chi tiết nhân vật | [Bible] Đổi "Bàn làm việc" thành "Chi tiết" và sửa modal chi tiết nhân vật | — |  |
| TASK-30 | Done | Artist: gợi ý template khung khớp số panel của trang trong kịch bản | [Artist] Gợi ý template khung khớp số panel của trang trong kịch bản | — |  |
| TASK-31 | To Do | Artist: nộp nhiều trang qua drawer bên phải thay cho modal giữa màn | [Artist] Nộp nhiều trang qua drawer bên phải thay cho modal giữa màn | — | Mảng bàn vẽ Artist; cha cũ TASK-3 đã Done, không đổi cha được |
| TASK-32 | Done | Artist: kiểm kích thước và tỉ lệ ảnh tải lên cho từng panel | [Artist] Kiểm kích thước và tỉ lệ ảnh tải lên cho từng panel | — |  |
| TASK-33 | Done | Letterer: bỏ nút "Bắt đầu" thừa, mở ô là bắt đầu như Artist | [Letterer] Bỏ nút "Bắt đầu" thừa, mở ô là bắt đầu như Artist | — |  |
| TASK-34 | To Do | Editor và Producer đọc cả chương liền mạch và ghim góp ý theo Q31 | [Editor] Vòng duyệt: Editor và Producer đọc cả chương liền mạch, ghim góp ý (Q31) | — | Thuộc TASK-5 |
| TASK-35 | Done | Writer, Artist, Letterer xem được thành viên series (chỉ đọc) | [Màn ba vai] Writer, Artist, Letterer xem được thành viên series (chỉ đọc) | — |  |
| TASK-36 | To Do | Producer đánh dấu trang màu ở modal Bắt đầu sản xuất | [Producer] Đánh dấu trang màu ở modal Bắt đầu sản xuất | — | Liên quan TASK-16.11 (readiness Start Production) |
| TASK-37 | Done | Gộp thông tin nhân vật vào ghi chú, biến thể chỉ còn tên | [Bible] Gộp thông tin nhân vật vào ghi chú, biến thể chỉ còn tên | — |  |
| TASK-38 | Done | Artist nộp lại bản mới khi bài đang chờ duyệt | [Artist] Nộp lại bản mới khi bài đang chờ duyệt | — |  |
| TASK-39 | Done | Chỉ Writer bật/tắt Quần chúng theo Q19 | [Writer] Chỉ Writer bật/tắt Quần chúng theo Q19 | — |  |
| TASK-40 | Done | Bộ chuyển kịch bản: bỏ panel rỗng cuối và giữ mô tả panel khi nhập | [Writer] Bộ chuyển kịch bản: bỏ panel rỗng cuối, giữ mô tả panel khi nhập | — |  |
| TASK-41 | Done | Thời kỳ nhân vật xuyên vai: Writer chọn/tạo nháp → Artist vẽ → Editor khoá → Producer mở sản xuất (Q40) | [Bible] ERA. Thời kỳ nhân vật xuyên vai: Writer tạo nháp → Artist vẽ → Editor khoá → Gate 1 (Q40) | — |  |
| TASK-41.1 | Done | ERA-BE. [BE] Tạo nháp thời kỳ từ kịch bản (gắn chương), báo Artist, hàng đợi vẽ tính cả Panel | [Bible] ERA-BE. [BE] Tạo nháp thời kỳ từ kịch bản, báo Artist, hàng đợi vẽ tính cả Panel | — |  |
| TASK-41.2 | Done | ERA-FE-W. [FE] Writer: chọn thời kỳ có trạng thái và tạo nháp thời kỳ ngay trong kịch bản (chương + Panel) | [Bible] ERA-FE-W. [FE] Writer chọn thời kỳ có trạng thái, tạo nháp thời kỳ trong kịch bản | — |  |
| TASK-41.3 | Done | ERA-FE-A. [FE] Artist: bàn vẽ hiện đúng thời kỳ + ảnh Canon theo Panel, lối vào "Tạo hình cần vẽ (N)" | [Bible] ERA-FE-A. [FE] Artist: bàn vẽ hiện đúng thời kỳ + ảnh Canon theo Panel, lối vào cần vẽ | — |  |
| TASK-41.4 | Done | ERA-FE-P. [FE] Producer: danh sách thời kỳ chương cần, kèm trạng thái, ở Tiền sản xuất | [Bible] ERA-FE-P. [FE] Producer: danh sách thời kỳ chương cần, kèm trạng thái, ở Tiền sản xuất | — |  |
| TASK-41.5 | Done | ERA-QA. [QA] Kịch bản đầu-cuối luồng thời kỳ: Writer tạo nháp → Artist nộp → Editor khoá → Gate 1 mở | [Bible] ERA-QA. [QA] Đầu-cuối luồng thời kỳ: Writer tạo nháp → Artist nộp → Editor khoá → Gate 1 | — |  |
| TASK-41.6 | To Do | ERA-FIX. Lệch spec còn lại sau rà Bible và chạy tay 4 vai (Q20, BR-01) | [Bible] ERA-FIX. Lệch spec còn lại sau rà Bible và chạy tay 4 vai (Q20, BR-01) | — | CHỈ đổi tiêu đề |
| TASK-42 | To Do | Màn 4 cấp Đa studio → Đa series → Series → Chapter, chung trải nghiệm cho mọi vai trong studio | [Màn 4 cấp] Đa studio → Đa series → Series → Chương, chung trải nghiệm cho mọi vai | — | CHỈ đổi tiêu đề |
| TASK-42.1 | To Do | CTR-01. [BE] API danh sách series của tôi xuyên studio, kèm vai và tiến độ phần của tôi | [Màn 4 cấp] CTR-01. [BE] API series của tôi xuyên studio, kèm vai và tiến độ phần của tôi | — | CHỈ đổi tiêu đề |
| TASK-42.2 | In Progress | CTR-02. [FE] Một mô hình và một danh sách "việc của tôi" dùng chung cho cả 4 cấp | [Màn 4 cấp] CTR-02. [FE] Một mô hình và một danh sách "việc của tôi" cho cả 4 cấp | — | BỎ QUA: file đang có sửa dở chưa commit của phiên khác |
| TASK-42.3 | To Do | CTR-03. [FE] Cấp 1 Bàn việc của tôi và Cấp 2 Tổng quan studio gộp mọi vai, kèm Lịch hạn chung | [Màn 4 cấp] CTR-03. [FE] Cấp 1 Bàn việc của tôi, Cấp 2 Tổng quan studio gộp mọi vai, Lịch hạn chung | — | CHỈ đổi tiêu đề |
| TASK-42.4 | To Do | CTR-04. [FE] Cấp 3 Tổng quan series theo vai cho Writer, Artist, Letterer | [Màn 4 cấp] CTR-04. [FE] Cấp 3 Tổng quan series theo vai cho Writer, Artist, Letterer | — | CHỈ đổi tiêu đề |
| TASK-42.5 | To Do | CTR-05. [FE] Cấp 4 một khung chương chung cho ba vai, có đường về từ mọi bàn làm việc | [Màn 4 cấp] CTR-05. [FE] Cấp 4 khung chương chung cho ba vai, có đường về từ mọi bàn | — | CHỈ đổi tiêu đề |
| TASK-42.6 | To Do | CTR-06. [FE] Điều hướng 4 cấp: sidebar, breadcrumb chuyển studio/series, deep link thông báo, gỡ màn chọn chương V2 | [Màn 4 cấp] CTR-06. [FE] Điều hướng 4 cấp: sidebar, breadcrumb, deep link thông báo, gỡ màn chọn chương V2 | — | CHỈ đổi tiêu đề |
| TASK-42.7 | To Do | CTR-07. [QA] Nghiệm thu 4 cấp với ba vai seed và người giữ nhiều vai, nhiều studio | [Màn 4 cấp] CTR-07. [QA] Nghiệm thu 4 cấp với ba vai seed, người nhiều vai, nhiều studio | — | CHỈ đổi tiêu đề |
| TASK-42.8 | To Do | CTR-08. [FE] Một hàm dựng sidebar cho mọi vai, nhãn thống nhất, nút quay lại lên đúng một cấp | [Màn 4 cấp] CTR-08. [FE] Một hàm dựng sidebar cho mọi vai, nhãn thống nhất, nút quay lại đúng một cấp | — | CHỈ đổi tiêu đề |
| TASK-42.9 | To Do | CTR-09. [FE] Sidebar cấp 1 cho mọi vai: đưa /workspaces và /my-work vào AppShell | [Màn 4 cấp] CTR-09. [FE] Sidebar cấp 1 cho mọi vai: đưa /workspaces và /my-work vào AppShell | — | CHỈ đổi tiêu đề |
| TASK-42.10 | To Do | CTR-10. [FE] Một màn Lịch cho mọi vai, bỏ EditorScheduleView | [Màn 4 cấp] CTR-10. [FE] Một màn Lịch cho mọi vai, bỏ EditorScheduleView | — | CHỈ đổi tiêu đề |
| TASK-42.11 | To Do | CTR-11. [FE] Producer và Editor dùng vỏ khung chương chung, giữ nội dung tab của vai | [Màn 4 cấp] CTR-11. [FE] Producer và Editor dùng vỏ khung chương chung, giữ nội dung tab của vai | — | CHỈ đổi tiêu đề |
| TASK-42.12 | To Do | CTR-12. [Docs+BE+FE] Publisher là vai cấp studio: sửa spec và đưa Publisher vào mô hình cấp | [Màn 4 cấp] CTR-12. [Docs+BE+FE] Publisher là vai cấp studio: sửa spec, đưa vào mô hình cấp | — | CHỈ đổi tiêu đề |
| TASK-43 | Done | Editor: tab Phân công chỉ xem thay Lưới công đoạn, bỏ Bảng việc riêng | [Editor] Tab Phân công chỉ xem thay Lưới công đoạn, bỏ Bảng việc riêng | — |  |
| TASK-44 | To Do | Ô việc Series Bible suy ra từ trạng thái cho Artist, Editor, Writer, Producer | [Bible] BWC. Ô việc Series Bible suy ra từ trạng thái cho Artist, Editor, Writer, Producer | — | CHỈ đổi tiêu đề |
| TASK-44.1 | To Do | BWC-BE. [BE] Query và endpoint ô việc Bible theo series (4 loại, lọc theo vai) | [Bible] BWC-BE. [BE] Query và endpoint ô việc Bible theo series (4 loại, lọc theo vai) | — | CHỈ đổi tiêu đề |
| TASK-44.2 | To Do | BWC-BE-MW. [BE] Việc của tôi xuyên studio trả kèm ô việc Bible | [Bible] BWC-BE-MW. [BE] Việc của tôi xuyên studio trả kèm ô việc Bible | — | CHỈ đổi tiêu đề |
| TASK-44.3 | To Do | BWC-FE-MW. [FE] Việc của tôi (series và xuyên studio) hiện ô việc Bible cho 4 vai | [Bible] BWC-FE-MW. [FE] Việc của tôi (series và xuyên studio) hiện ô việc Bible cho 4 vai | — | CHỈ đổi tiêu đề |
| TASK-44.4 | To Do | BWC-FE-TB. [FE] Cột Bible chỉ đọc trên Bảng việc và badge Bible ở sidebar series | [Bible] BWC-FE-TB. [FE] Cột Bible chỉ đọc trên Bảng việc và badge Bible ở sidebar series | — | CHỈ đổi tiêu đề |
| TASK-44.5 | To Do | BWC-QA. [QA] Đối chiếu ô việc Bible trên 4 bề mặt với 4 vai ở local | [Bible] BWC-QA. [QA] Đối chiếu ô việc Bible trên 4 bề mặt với 4 vai ở local | — | CHỈ đổi tiêu đề |
| DRAFT-3 | Draft | Bỏ hoặc định nghĩa dung lượng theo series ở Cài đặt series | [Producer] Bỏ hoặc định nghĩa dung lượng theo series ở Cài đặt series | — |  |
| DRAFT-6 | Draft | Nghiệm thu hiển thị era và biến thể nhân vật cho mọi vai | [Bible] Nghiệm thu hiển thị era và biến thể nhân vật cho mọi vai | — | Thuộc TASK-41 (đóng góp cho TASK-41.6) |
| DRAFT-8 | Draft | Hướng dẫn sử dụng studio cho người mới | [Docs] Hướng dẫn sử dụng studio cho người mới | — |  |

## 4. Kết quả áp dụng

- Đã đổi tiêu đề **208/211** mục (205 task + 3 draft): 16 mục đang mở qua MCP `task_edit`, phần còn lại qua Backlog CLI `backlog task edit <id> -t` (cwd hub; MCP và CLI đều không có trường đổi cha).
- Ghi "Thuộc/liên quan TASK-x" vào notes: TASK-9 → 5, TASK-34 → 5, TASK-36 → 16.11, TASK-31 → mảng Artist (cha cũ TASK-3 đã Done), DRAFT-6 → 41.
- Không đổi cha, không tạo epic mới (lý do ở mục 1).
- Không đổi: TASK-16.12, TASK-42.2 (sửa dở chưa commit của phiên khác).
- TASK-14.5: tiêu đề đã đổi trong working tree nhưng **không commit** ở đây, vì trong lúc chạy một phiên khác đã đánh dấu AC và thêm notes 05/12 vào cùng file (chưa commit). Phiên giữ TASK-14 commit file mới cùng phần xoá tên cũ `task-14.5 - SFXT-F2...md`.
- 12 task có tên file chỉ khác hoa/thường (task-2, 3, 4, 18, 19, 30–33, 38, 43, 14): Windows giữ tên file cũ, Git ghi là sửa nội dung; Backlog khớp theo ID nên không ảnh hưởng.
