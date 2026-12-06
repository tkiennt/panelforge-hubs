---
id: TASK-49
title: '[Letterer] Gọn giao diện màn Dịch (thanh công cụ, thẻ bóng, thanh trạng thái)'
status: Done
assignee: []
created_date: '2026-12-06T08:00:41Z'
updated_date: '2026-12-06T08:08:41Z'
labels:
  - letterer
  - translation
  - ui
dependencies: []
priority: medium
ordinal: 363000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Rà UI/UX chế độ Dịch của bàn chữ và gom/ẩn điều khiển rườm rà. Kế hoạch đã được Long Thần duyệt 2026-12-06 (cả P1, P2). Không đổi API.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Thanh công cụ một hàng: zoom, undo/redo, menu Hiển thị (Song song, Chữ gốc, SFX Gốc/Dịch/Gốc dưới), Dịch cả trang, Sửa lố (khi có), Thêm bóng
- [x] #2 Thẻ bóng đang chọn còn hai hàng; Áp cỡ cùng loại, đổi lớp, cách xử lý, xoá bóng vào menu ⋯
- [x] #3 Thanh trạng thái: một chip tiến độ chương, bỏ nhãn Trang và chip trạng thái trùng; lý do khoá nộp bấm để nhảy tới ô
- [x] #4 Cột phải: ô tìm và phạm vi chung hàng, gợi ý phím chỉ trong popover phím tắt
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06 (FE 2cbc73d5): theo yêu cầu Long Thần, danh sách bóng thu gọn (bấm thẻ mới mở ô nhập + Gợi ý dịch AI); cỡ chữ, vừa bóng, khung, đổi lớp, cách xử lý, xoá bóng gom vào một thanh công cụ chung ở đầu danh sách, chọn bóng rồi dùng.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien 8f2152cb (refactor(letterer)): DeskMenu (Popover API) mới ở roles/letterer/components; LettererTranslationMode, TranslationCellList, LettererDeskShell (prop hidePageHeading). Bỏ nút 'Dịch nhanh/Tinh chỉnh AI bóng đã chọn' ở thanh (trùng nút trong thẻ). typecheck, i18n:check, lint, vitest TranslationCellList/TranslationDeskCanvas/LettererDeskView xanh; thêm 1 test menu ⋯.
<!-- SECTION:FINAL_SUMMARY:END -->
