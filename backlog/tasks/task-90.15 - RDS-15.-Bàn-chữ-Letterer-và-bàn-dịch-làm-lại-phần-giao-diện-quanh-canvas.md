---
id: TASK-90.15
title: 'RDS-15. Bàn chữ Letterer và bàn dịch: làm lại phần giao diện quanh canvas'
status: To Do
assignee: []
created_date: '2026-12-14T07:14:14Z'
updated_date: '2026-12-14T07:35:35Z'
labels:
  - v3
  - RDS
  - fe
  - letterer
  - hold
milestone: m-0
dependencies:
  - TASK-90.10
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: feature
ordinal: 539000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bàn chữ và bàn dịch có nhiều bảng thuộc tính và danh sách ô (LettererTranslationMode 1304 dòng, TranslationCellList 1148, LettererPropertyPanel 696). Chỉ đổi giao diện quanh canvas. Font lettering và cách vẽ bóng thoại là dữ liệu đồng bộ với BE, không đổi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Giao diện quanh canvas khớp thiết kế Figma, sáng và tối
- [ ] #2 Font lettering, hình bóng thoại và ảnh xuất không đổi
- [ ] #3 File trên 1.000 dòng được tách thành component nhỏ
- [ ] #4 Hành vi và data-testid không đổi; test bàn chữ và bàn dịch xanh
- [ ] #5 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->
