---
id: TASK-57.5
title: >-
  [UI chung] VHC-05. Tổng quan và màn quản lý của Producer, Editor, Publisher
  theo tầng và vùng chính
status: Done
assignee: []
created_date: '2026-12-08T04:37:25Z'
updated_date: '2026-12-08T05:53:01Z'
labels:
  - frontend
  - ui
  - VHC
  - producer
  - editor
  - publisher
dependencies:
  - TASK-57.4
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
parent_task_id: TASK-57
priority: medium
type: enhancement
ordinal: 402000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các màn tổng quan của Producer, Editor và Publisher (ProducerStudioOverview, SeriesOverviewView, EditorStudioOverview, EditorSeriesOverview, PublisherSeriesCatalogView) cũng dựng bằng Panel và KpiCard ngang hàng, việc cần quyết định chưa nằm ở vùng chính. Các màn cài đặt, nhân sự, lịch, doanh thu dùng Panel sẽ đổi theo VHC-02 nhưng có chỗ thẻ lồng thẻ. Làm sau khi Kiên duyệt lô thí điểm VHC-04, áp cùng bố cục và biến thể.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mỗi màn tổng quan của Producer, Editor, Publisher có một vùng chính cho việc cần người xem quyết định, số liệu và tham chiếu nằm ở vùng phụ
- [x] #2 Màn cài đặt, nhân sự, lịch, doanh thu không còn thẻ trắng lồng thẻ trắng
- [x] #3 data-testid, quyền và điều hướng hiện có không đổi; test của các màn bị sửa đạt
- [ ] #4 Ảnh trước/sau sáng và tối của từng màn trong docs/note/screenshots/vhc/after/
<!-- AC:END -->
