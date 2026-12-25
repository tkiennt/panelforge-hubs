---
id: TASK-90.20
title: >-
  RDS-20. Màn dùng chung: Việc của tôi, thông báo, bảng việc, modal toàn cục,
  Studio
status: To Do
assignee: []
created_date: '2026-12-14T07:14:21Z'
updated_date: '2026-12-25T07:44:47Z'
labels:
  - v3
  - RDS
  - fe
  - hold
milestone: m-0
dependencies:
  - TASK-90.10
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: feature
ordinal: 544000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các màn dùng chung mọi vai đều thấy: Việc của tôi, thông báo, danh sách Studio, bảng việc, link xem thử. Còn CSS riêng theo màn (workspaceShelf, workspaceDirectory, UserProfileView). Rà theo DESIGN_RULES và thay CSS riêng bằng token, primitive.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các màn trong nhóm theo DESIGN_RULES ở 390px và 1440px, sáng và tối
- [ ] #2 CSS riêng theo màn của nhóm được thay bằng token và primitive
- [ ] #3 File trên 1.000 dòng được tách thành component nhỏ
- [ ] #4 Hành vi và data-testid không đổi; test của nhóm xanh
- [ ] #5 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->
