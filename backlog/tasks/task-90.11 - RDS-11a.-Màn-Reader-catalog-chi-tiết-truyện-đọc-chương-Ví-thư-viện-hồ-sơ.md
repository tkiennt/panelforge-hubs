---
id: TASK-90.11
title: 'RDS-11a. Màn Reader: catalog, chi tiết truyện, đọc chương, Ví, thư viện, hồ sơ'
status: To Do
assignee: []
created_date: '2026-12-14T07:14:08Z'
updated_date: '2026-12-14T07:35:27Z'
labels:
  - v3
  - RDS
  - fe
  - reader
  - hold
milestone: m-0
dependencies:
  - TASK-90.10
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: feature
ordinal: 535000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn độc giả là thứ người ngoài thấy đầu tiên và có nhiều CSS riêng nhất (UserProfileView 908 dòng kèm CSS 1517 dòng, catalog-banner 1163, ranking-board 751). Làm lại theo thiết kế Figma trên primitive và token mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các màn trong nhóm khớp thiết kế Figma ở 390px và 1440px, sáng và tối
- [ ] #2 Không còn màu thô, giá trị tuỳ ý hay phần tử thô trong các file của nhóm
- [ ] #3 CSS riêng theo màn của nhóm được thay bằng token và primitive
- [ ] #4 Hành vi và data-testid không đổi; test của nhóm xanh
- [ ] #5 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->
