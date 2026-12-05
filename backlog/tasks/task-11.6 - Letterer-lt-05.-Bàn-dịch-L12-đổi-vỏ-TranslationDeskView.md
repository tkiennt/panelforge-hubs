---
id: TASK-11.6
title: '[Letterer] lt-05. Bàn dịch L12 (đổi vỏ TranslationDeskView)'
status: Done
assignee:
  - '@claude'
created_date: '2026-11-30T09:49:51Z'
updated_date: '2026-12-05T08:55:20Z'
labels:
  - letterer
  - agy
dependencies: []
parent_task_id: TASK-11
ordinal: 246000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
LETTERER_SPEC §4.3, 5.2, 5.4, §6 hàng lt-05. Đổi vỏ TranslationDeskView theo khung chung; nộp cả edition theo 5.2; chuyển Đặt chữ ⇄ Dịch ở header. Tiến độ theo trang/bóng qua adapter pending. Không đụng luồng TRN (TASK-10). Phụ thuộc lt-03; chạy sau lt-04 (một lượt agy mỗi lúc).
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12: Kiên yêu cầu tham khảo các repo mã nguồn mở để dựng bàn dịch hoàn chỉnh, thân thiện. Thiết kế: .agy-runs/editor-ref/LETTERER_TRANSLATION_DESK.md (học từ Koharu, BallonsTranslator, comic-translate, TypeBubbleX, Weblate, OmegaT: danh sách ô theo thứ tự đọc nối hai chiều canvas, Enter/Ctrl+Enter theo câu, gợi ý máy Dùng/Sửa/Bỏ qua, đồng hồ vừa bóng, chip thuật ngữ, xem bản gốc không phá dữ liệu, tự lưu, undo gộp). Brief .agy-briefs/lt-05-translation-desk.md (phần làm được ngay với API trungkien-letterer-api; disposition/auto-translate/AiSuggestion để TASK-10.3/10.5/10.7). C1–C6 dùng mặc định đề xuất, chờ Kiên chốt. Giao sau khi lt-04 đạt.

01/12 01:5x: Kiên: xong lt-04 thì làm lt-05. Thiết kế bàn dịch tham khảo BallonsTranslator, comic-translate, Koharu, TypeBubbleX, Weblate, OmegaT: .agy-runs/editor-ref/LETTERER_TRANSLATION_DESK.md (C1–C6 dùng đề xuất mặc định). Brief .agy-briefs/lt-05-translation-desk.md, Claude subagent code từ 15b67385 (agy hết hạn mức). Phần disposition / auto-translate / AiSuggestion (TASK-10.3/10.5/10.7) chờ BE.

01/12 02:1x: Kiên đồng ý C1–C6 theo đề xuất (Tab không sang ô kế; có undo trong phiên; thuật ngữ chỉ hiện chip; dịch máy thành gợi ý cục bộ; chưa tìm-thay toàn ấn bản; không xoá bóng có nguồn). lt-05 do phiên fork 'Backlog task 7 8 10 (fork)' chạy (brief đã viết lại từ HEAD 15b67385); phiên gốc không giao trùng.

01/12: thiết kế bàn dịch L12 hoàn chỉnh đã viết: .agy-runs/editor-ref/LETTERER_TRANSLATION_DESK.md (học từ Koharu, comic-translate, BallonsTranslator, TypeBubbleX, Weblate, OmegaT — chỉ ý tưởng UX). Phạm vi lt-05 làm ngay: ghép vào LettererDeskShell, nộp/rút theo trang, tiến độ d/N câu + a/P trang, xác nhận trước khi sửa trang đã duyệt, canvas viền theo trạng thái + song song bản gốc, ô dịch theo thứ tự đọc + phím tắt, lưu ngầm + 409 + undo phiên, tìm, chặn nộp khi tràn cứng/Stale/ô rỗng. Phần chờ TASK-10.3/10.5/10.7, SFX-05/06. C1–C6 chờ Kiên chốt.

01/12 03:0x: lt-05 code xong (Claude subagent): 620538d0 (2 dòng sót lt-04), c0ae8d2f tách useLettererDeskFrame, 969cf9a9 state bàn dịch + tự lưu + undo, 100f01a7 LettererTranslationDeskView trong LettererDeskShell (route translate/:lang chọn theo vai LETTERER). Nghiệm thu độc lập: CHƯA ĐẠT — khoá 0 thiếu, tsc/eslint 0, 11 file test 83/83; Vừa: (1) invalidate workspace sau mỗi lần lưu → 409 giả, (2) sau 409 rời ô tự gửi lại đè máy chủ, (3) chặn nộp chỉ đếm hardOverflow trong khi canvas báo LỐ theo cỡ đã lưu (QD 6), (4) còn xác nhận bỏ qua tràn chữ; Nhỏ 5–12 (timer unmount, undo sau 409, lý do chặn khi đang lưu/lỗi, tiến độ d/N câu, Sửa rồi dùng lưu ngay, bóng gốc chưa có lớp không gắn nguồn, hiệu năng render, Esc). Chia việc: Claude sửa 1,2,3,10,11 (đang chạy); agy sửa 4–9,12 + lỗi nhỏ 2,4 của lt-04 + ghi nguồn token SFX theo .agy-briefs/lt-05-fix-small.md, chạy sau lượt Claude. Chưa làm: nút 'Đã xem, giữ bản dịch' (BE chưa xoá được cờ lệch khi Upsert lại), disposition SFX (TASK-10.3).

01/12 03:1x: Claude sửa lỗi khó lt-05 xong — 38614353 (bỏ invalidate sau lưu + cancelQueries, khoá xung đột 409 với nút Dùng bản của tôi/Lấy bản máy chủ, một định nghĩa tràn = fit.overflow ở cỡ đã lưu, bóng gốc chưa có lớp thành ô lớp ảo), 39bdc78d (memo canvas/ô). Đã nghiệm thu: tsc 0, test letterer đạt, 4 test mới useTranslationDesk đạt. BE trungkien-letterer-api: f92f4f76 Upsert theo id bóng gốc thêm sau khi rẽ nhánh tạo bóng dịch gắn nguồn (trước đó ném 409); 35c8873f cập nhật 2 test duyệt ấn bản theo duyệt từng trang (hỏng sẵn từ 6ace644c). 66/66 test edition đạt. agy đang chạy lt-05-fix-small (tab terminal).

01/12 03:3x: agy lt-05-fix-small ca2b8121 (bỏ xác nhận bỏ qua tràn, flush khi unmount, xoá undo sau 409, lý do chặn đang lưu/lỗi lưu, tiến độ d/N câu, Sửa rồi dùng chỉ vào nháp, Esc lần hai bỏ chọn, Đặt n SFX dừng ở lỗi đầu + 1 toast k/n, Đã sửa nộp lại chuyển trang rồi nộp một lần bấm, nguồn token SFX). Claude nghiệm thu ĐẠT + a361cd45 (chuỗi lỗi cứng → t(), gọn Esc). tsc 0, test letterer 11 file 83/83 + hook 4/4. DONE. Còn chờ BE: nút 'Đã xem, giữ bản dịch', disposition SFX (TASK-10.3).
<!-- SECTION:NOTES:END -->
