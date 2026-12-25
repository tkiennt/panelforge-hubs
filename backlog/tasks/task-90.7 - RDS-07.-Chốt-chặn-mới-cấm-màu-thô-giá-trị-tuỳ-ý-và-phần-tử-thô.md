---
id: TASK-90.7
title: RDS-07. Chốt chặn mới cấm màu thô, giá trị tuỳ ý và phần tử thô
status: Done
assignee: []
created_date: '2026-12-14T07:12:38Z'
updated_date: '2026-12-25T08:58:18Z'
labels:
  - v3
  - RDS
  - fe
milestone: m-0
dependencies:
  - TASK-90.4
  - TASK-90.27
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: chore
ordinal: 531000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ui:check và ui:debt đã chặn màu thô, giá trị tuỳ ý và phần tử thô, có baseline và chạy trong CI. Ngày 2026-12-25 ui:debt đang đỏ trên trungkien: 15 file vượt baseline (Artist, Letterer, Reader, Publisher), nên bước đó của CI sẽ lỗi. Cần đưa về xanh trước khi chạy codemod, và bổ sung luật còn thiếu.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Lint báo palette Tailwind thô, giá trị tuỳ ý bg-[ text-[ border-[, hex trong TSX
- [x] #2 Lint báo button, input, select, textarea, table thô khi đã có primitive tương ứng
- [x] #3 Lint báo class màu truyền vào primitive
- [x] #4 Baseline ghi số lần hiện có, chỉ được giảm; CI fail khi tăng
- [x] #5 Luật cũ gắn bảng màu cũ được gỡ
- [x] #6 ui:debt xanh trên trungkien mà không nâng baseline của file đã có
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25: Kiên bỏ tạm giữ. Xong trên nhánh feature/rds-07, commit 1a7af257, chưa gộp. ui:debt về xanh, 15 file vượt mức đã sửa, không số nào trong baseline của 4 loại cũ tăng. Loại mới primitiveColor đếm class màu truyền vào primitive, mức đầu 75 chỗ ở 28 file. Bảng màu trang đọc chương chỉ còn hiệu lực khi trang đó mở; trước đây rời chương thì trang truyện giữ token xanh. AC6 chỉ tính sau khi gộp vào trungkien.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã gộp feature/rds-07 vào trungkien của panelforge-fe (2130182b), chưa push. Trên trungkien: typecheck, ui:debt, ui:check, i18n:check, copy:check đều xanh. Test của các component đã sửa đạt; lượt đầu có 2 test quá 5 giây và 2 file không khởi động được do máy tải nặng, chạy lại riêng 4 file đó đạt 56/56. Chưa xem bằng mắt các màn Artist, Letterer, Publisher; MultilingualPublishingMatrix chưa có test.
<!-- SECTION:FINAL_SUMMARY:END -->
