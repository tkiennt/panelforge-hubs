---
id: TASK-10.7
title: >-
  TRN-F. [FE] Bàn dịch: thêm Dịch nhanh/Tinh chỉnh AI vào TranslationDeskView
  (TRN-11, TRN-13)
status: To Do
assignee: []
created_date: '2026-11-30T06:41:19Z'
updated_date: '2026-12-01T05:52:50Z'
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
ordinal: 64000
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
- [ ] #1 Dịch nhanh/Tinh chỉnh AI gọi API thật, chỉ Letterer được giao thấy
- [ ] #2 Đặt được Giữ nguyên gốc / Không cần dịch kèm lý do
- [ ] #3 Bóng chưa xử lý hoặc tràn chữ cứng chặn nộp; nguồn đổi chỉ cảnh báo trong lúc chờ BC-01.
- [ ] #4 Provider lỗi hoặc hết quota: hiện lỗi, vẫn sửa tay và nộp được
- [ ] #5 409 hiện thông báo + nút tải lại, không ghi đè
- [ ] #6 typecheck + i18n:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo TASK-10.1 (4, 5, 6, 9):
- Chỉ Letterer được giao thấy nút Dịch nhanh / Tinh chỉnh AI.
- Mỗi bóng có lựa chọn xử lý: Đã dịch / Giữ nguyên gốc / Không cần dịch; hai lựa chọn sau bắt nhập lý do ngắn. Bóng chưa xử lý hiện "Chưa xử lý".
- Tràn chữ cứng (bị cắt/chồng lấn) hiện lỗi đỏ, chặn nộp, không còn nút "xác nhận bỏ qua"; gần giới hạn chỉ cảnh báo vàng.
- Stale hiện lỗi, chặn nộp tới khi dịch lại hoặc xác nhận đã xử lý.
- Nút "Nộp trang" theo từng trang (thay nút nộp cả ấn bản); trạng thái từng trang trong dải trang (Đang làm/Đã nộp/Đã duyệt/Cần sửa) + lý do Editor trả sửa.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.3/5.4. Dịch nhanh và Tinh chỉnh AI trả gợi ý có chấp nhận/từ chối. Provider lỗi hoặc quota cạn vẫn dịch tay được. Stale chỉ cảnh báo theo TASK-10.1 ngày 01/12; chờ TASK-16.1 trước khi đổi.
<!-- SECTION:NOTES:END -->
