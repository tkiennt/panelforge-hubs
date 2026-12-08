---
id: TASK-57.4
title: >-
  [UI chung] VHC-04. Thí điểm: tổng quan series, tổng quan studio và Việc của
  tôi cho người đóng góp
status: To Do
assignee: []
created_date: '2026-12-08T04:36:56Z'
labels:
  - frontend
  - ui
  - VHC
  - writer
  - artist
  - letterer
dependencies:
  - TASK-57.3
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
  - docs/note/screenshots/vhc/mock-writer-series-overview.html
  - docs/note/screenshots/vhc/before/01-writer-series-overview-light.png
parent_task_id: TASK-57
priority: high
type: enhancement
ordinal: 401000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn Tổng quan series của Writer/Artist/Letterer là ví dụ Kiên gửi: cùng một việc hiện ở bảng chương, "Việc của tôi trong series" và khối theo vai; hàng "Tới lượt bạn" không khác hàng chờ người khác; khối chỉ xem to bằng khối việc chính. Tổng quan studio và Việc của tôi có cùng vấn đề nhẹ hơn. Đây là lô thí điểm để Kiên duyệt hướng bằng mắt trước khi lan sang vai khác; bố cục theo mock trong plan 20 §2.8 và quyết định Q3–Q5. Giữ data-testid, quyền và điều hướng hiện có.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Trên Tổng quan series của người đóng góp, việc đang chờ người xem nằm trong một vùng chính đầu trang có nút hành động chính, không lặp lại ở khối khác (theo Q3)
- [ ] #2 Bảng chương phân biệt hàng tới lượt người xem bằng nền, vạch và badge; hành động chính là nút, hàng khác dùng hành động phụ
- [ ] #3 Khối chỉ xem (việc của người khác, tiến độ series) dùng biến thể quiet và nằm sau vùng chính
- [ ] #4 Tổng quan studio và Việc của tôi dùng cùng vùng chính và cột phụ
- [ ] #5 Các data-testid, đường dẫn và quyền hiện có không đổi; test của ba màn đạt
- [ ] #6 Ảnh trước/sau Writer, Artist, Letterer ở sáng/tối, 1440 và 390 nằm trong docs/note/screenshots/vhc/after/ và Kiên đã duyệt
<!-- AC:END -->
