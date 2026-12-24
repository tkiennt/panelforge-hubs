---
id: TASK-90.12
title: >-
  RDS-12. Màn Producer: tổng quan Studio và Series, sản xuất chương, thành viên,
  doanh thu
status: To Do
assignee: []
created_date: '2026-12-14T07:14:10Z'
updated_date: '2026-12-16T08:00:07Z'
labels:
  - v3
  - RDS
  - fe
  - producer
  - hold
milestone: m-0
dependencies:
  - TASK-90.10
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
parent_task_id: TASK-90
priority: medium
type: feature
ordinal: 536000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Producer có các màn tổng quan dày thông tin nhất (ProducerStudioOverview 1461 dòng, SeriesOverviewView 1119) và là vai demo nhiều nhất trước hội đồng. Làm lại theo Figma; tách file lớn thành component nhỏ trong cùng đợt, không đổi hành vi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các màn trong nhóm khớp thiết kế Figma ở 390px và 1440px, sáng và tối
- [ ] #2 Không còn màu thô, giá trị tuỳ ý hay phần tử thô trong các file của nhóm
- [ ] #3 File trên 1.000 dòng được tách thành component nhỏ
- [ ] #4 Hành vi và data-testid không đổi; test của nhóm xanh
- [ ] #5 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: trước khi đổi hình, các màn Producer nhận việc luồng V3 trên bộ v2 (plan 33 §6 đợt V0, V1; plan 34 P0): thanh tiêu đề Series 3 tab, popup Ê-kíp thay mục crew, tab Kho kịch bản, hộp Gate 1 mới, hộp gỡ thành viên, thẻ Việc chưa giao. AC #4 "hành vi không đổi" tính từ sau các việc đó.
<!-- SECTION:NOTES:END -->
