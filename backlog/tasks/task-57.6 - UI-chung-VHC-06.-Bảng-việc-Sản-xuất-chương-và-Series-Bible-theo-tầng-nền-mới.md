---
id: TASK-57.6
title: >-
  [UI chung] VHC-06. Bảng việc, Sản xuất chương và Series Bible theo tầng nền
  mới
status: Done
assignee: []
created_date: '2026-12-08T04:37:25Z'
updated_date: '2026-12-08T05:53:02Z'
labels:
  - frontend
  - ui
  - VHC
dependencies:
  - TASK-57.3
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
  - docs/note/screenshots/vhc/before/06-series-work-board-light.jpg
  - docs/note/screenshots/vhc/before/07-artist-chapter-production-light.jpg
  - docs/note/screenshots/vhc/before/08-series-bible-light.jpg
parent_task_id: TASK-57
priority: medium
type: enhancement
ordinal: 403000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bảng việc (thanh lọc, chip và cột kanban cùng một mặt trắng), Sản xuất chương (thẻ trắng lồng thẻ trắng, việc chưa làm và đã xong cùng nền) và Series Bible (22 chỗ nền trắng tự dựng, ô số liệu cùng tầng với thẻ mục) không dùng Card/Panel nên không tự hưởng VHC-02. Các màn này không dùng bố cục tổng quan; chỉ cần tầng nền, viền, header và cách nhấn việc của mình như plan 20 §2.5, §2.7.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Thanh lọc của Bảng việc nằm trên tầng vùng phụ, cột và thẻ việc trên tầng thẻ; thẻ việc của người xem nhận ra được
- [x] #2 Sản xuất chương không còn thẻ lồng thẻ; việc của người xem tách khỏi việc đã xong
- [x] #3 Series Bible dùng primitive cho ô số liệu và thẻ mục; ô đang chọn theo DESIGN_RULES §1.2
- [x] #4 data-testid và hành vi kéo thả, lọc, chọn hiện có không đổi; test của các file bị sửa đạt
- [ ] #5 Ảnh trước/sau sáng và tối trong docs/note/screenshots/vhc/after/
<!-- AC:END -->
