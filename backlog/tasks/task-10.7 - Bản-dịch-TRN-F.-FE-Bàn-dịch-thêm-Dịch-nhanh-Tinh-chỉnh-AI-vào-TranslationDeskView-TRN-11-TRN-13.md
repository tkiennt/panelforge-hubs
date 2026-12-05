---
id: TASK-10.7
title: >-
  [Bản dịch] TRN-F. [FE] Bàn dịch: thêm Dịch nhanh/Tinh chỉnh AI vào
  TranslationDeskView (TRN-11, TRN-13)
status: Done
assignee: []
created_date: '2026-11-30T06:41:19Z'
updated_date: '2026-12-05T08:54:27Z'
labels:
  - translation
  - frontend
dependencies:
  - TASK-10.5
  - TASK-10.6
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 261000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mở rộng `src/shared/features/language-edition/TranslationDeskView.tsx` + `chapter-edition.service.ts` — KHÔNG tạo TranslationWorkbenchView mới hay `src/shared/api/translationApi.ts` (repo dùng `src/services/`).
- Thanh công cụ gọn: Dịch nhanh, Tinh chỉnh AI (ẩn nếu strategy không cho), Dịch trang / Dịch bóng đã chọn. Thay nút LibreTranslate từng bóng hiện có.
- Badge nhỏ trên bóng: nguồn dịch (Gemini/Azure/Libre), Dự phòng, Đã sửa tay; giữ cảnh báo tràn chữ và "chữ gốc đã đổi" hiện có.
- Lỗi quota/provider hiện thông báo một dòng, không khoá bàn; vẫn sửa tay được.
- Nộp theo trang nếu TRN-E chọn duyệt trang.
- i18n vi/en, tuân DESIGN_RULES (không slate/gray, ≥ text-xs, Lucide).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Dịch nhanh/Tinh chỉnh AI gọi API thật, chỉ Letterer được giao thấy
- [x] #2 Đặt được Giữ nguyên gốc / Không cần dịch kèm lý do
- [x] #3 Bóng chưa xử lý hoặc tràn chữ cứng chặn nộp; nguồn đổi chỉ cảnh báo trong lúc chờ BC-01.
- [x] #4 Provider lỗi hoặc hết quota: hiện lỗi, vẫn sửa tay và nộp được
- [x] #5 409 hiện thông báo + nút tải lại, không ghi đè
- [x] #6 typecheck + i18n:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo TASK-10.1 (4, 5, 6, 9):
- Chỉ Letterer được giao thấy nút Dịch nhanh / Tinh chỉnh AI.
- Mỗi bóng có lựa chọn xử lý: Đã dịch / Giữ nguyên gốc / Không cần dịch; hai lựa chọn sau bắt nhập lý do ngắn. Bóng chưa xử lý hiện "Chưa xử lý".
- Tràn chữ cứng (bị cắt/chồng lấn) hiện lỗi đỏ, chặn nộp, không còn nút "xác nhận bỏ qua"; gần giới hạn chỉ cảnh báo vàng.
- Stale hiện lỗi, chặn nộp tới khi dịch lại hoặc xác nhận đã xử lý.
- Nút "Nộp trang" theo từng trang (thay nút nộp cả ấn bản); trạng thái từng trang trong dải trang (Đang làm/Đã nộp/Đã duyệt/Cần sửa) + lý do Editor trả sửa.

Phạm vi người dùng duyệt ngày 01/12: trong tab Dịch hiện có của Letterer, gọi Copilot theo ngữ cảnh bóng thoại qua credential chữ của Studio (Gemini hoặc OpenAI), chỉ áp dụng khi Letterer chọn. Kiểm tra script theo trang ở cổng nộp để phân biệt thiếu bóng và trang không thoại. Kiểm thử theo module và commit local FE/BE. Các AC mở rộng của task tiếp tục theo kế hoạch.

Tích hợp trong Bàn Letterer hiện có. Dùng chiến lược Series để hiển thị Dịch nhanh (Machine) hoặc Tinh chỉnh AI (Ai), hỗ trợ một bóng hoặc lô bóng trên trang. Hiện nguồn gợi ý đã áp dụng theo metadata và dùng thao tác disposition có lý do. Kiểm thử lô gợi ý không tự lưu, lỗi quota/provider không chặn sửa tay và phiên bản cũ không ghi đè.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.3/5.4. Dịch nhanh và Tinh chỉnh AI trả gợi ý có chấp nhận/từ chối. Provider lỗi hoặc quota cạn vẫn dịch tay được. Stale chỉ cảnh báo theo TASK-10.1 ngày 01/12; chờ TASK-16.1 trước khi đổi.

01/12: đã tích hợp gợi ý theo cảnh/bóng trên tab Dịch Letterer, cấu hình OpenAI chữ qua Admin, kiểm tra bóng thoại gốc khi nộp. Commit local BE 47c5d7e3, FE 3b1bcc9c. Test mock cho Gemini/OpenAI; chờ kiểm tra với API thật. Giữ In Progress vì task gốc có các AC mở rộng ngoài phạm vi lượt này.

03/12 đồng bộ theo TASK-16.1 (BC-01 đã chốt): dòng kế hoạch "Stale hiện lỗi, chặn nộp" đã cũ; AC#3 (nguồn đổi chỉ cảnh báo) là quyết định cuối, code FE fd7eee02 đã bỏ chặn nộp stale.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Bàn Letterer hiển thị Dịch nhanh hoặc Tinh chỉnh AI theo chiến lược Series, hỗ trợ bóng đang chọn hoặc cả trang. Các gợi ý vẫn cần chấp nhận trước khi lưu. Có disposition kèm lý do, metadata nguồn/fallback/đã sửa tay, cảnh báo nguồn và xung đột 409. Khi quota/provider lỗi vẫn sửa tay. Đạt 65 test backend, 26 test frontend, TypeScript và parity i18n.
<!-- SECTION:FINAL_SUMMARY:END -->
