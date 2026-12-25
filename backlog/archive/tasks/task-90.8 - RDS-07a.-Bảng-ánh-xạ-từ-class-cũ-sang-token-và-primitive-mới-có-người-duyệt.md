---
id: TASK-90.8
title: RDS-07a. Bảng ánh xạ từ class cũ sang token và primitive mới, có người duyệt
status: To Do
assignee: []
created_date: '2026-12-14T07:12:39Z'
updated_date: '2026-12-25T07:43:13Z'
labels:
  - v3
  - RDS
  - docs
  - hold
milestone: m-0
dependencies:
  - TASK-90.4
  - TASK-90.5
  - TASK-90.28
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: docs
ordinal: 532000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Codemod chỉ an toàn khi mỗi class cũ có một đích rõ ràng đã được người xem. Hiện có khoảng 6.400 chỗ palette thô, 690 giá trị tuỳ ý và 1.400 phần tử thô. Bảng ánh xạ cũng là tài liệu cho lần đổi bộ sau. Plan 33 §2A.4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có docs/spec/RDS_TOKEN_MAP.md liệt kê mọi class palette thô và giá trị tuỳ ý đang dùng cùng token đích
- [ ] #2 Mỗi dạng phần tử thô có primitive và props đích
- [ ] #3 Chỗ không ánh xạ chắc được ghi rõ là cần xem tay
- [ ] #4 Kiên hoặc người phụ trách UI duyệt bảng trước khi chạy codemod
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25: gộp vào TASK-90.9. Bảng ánh xạ và bước Kiên duyệt bảng trở thành tiêu chí của 90.9. Lưu trữ.
<!-- SECTION:NOTES:END -->
