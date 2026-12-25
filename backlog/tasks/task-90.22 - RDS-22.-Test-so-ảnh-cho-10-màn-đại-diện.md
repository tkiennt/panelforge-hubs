---
id: TASK-90.22
title: RDS-22. Test so ảnh cho 10 màn đại diện
status: To Do
assignee: []
created_date: '2026-12-14T07:14:24Z'
updated_date: '2026-12-25T07:45:00Z'
labels:
  - v3
  - RDS
  - fe
  - qa
  - hold
milestone: m-0
dependencies:
  - TASK-90.4
  - TASK-90.29
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: task
ordinal: 546000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã có e2e/visual/v2.spec.ts chụp gallery và vài trang độc giả ở bộ v2. Chưa có ảnh mốc cho màn Studio, vốn chạy bộ v3, nên lỗi hình ở đó chỉ phát hiện bằng mắt. Chụp mốc trước khi chạy codemod để so từng đợt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có test Playwright toHaveScreenshot cho 10 màn đại diện, sáng và tối, 390px và 1440px; màn Studio chụp ở bộ v3, màn độc giả ở bộ v2
- [ ] #2 Ảnh mốc được chụp trước đợt codemod đầu tiên của TASK-90.9
- [ ] #3 Sau RDS-21, ảnh mốc được chụp lại
- [ ] #4 Dữ liệu động (ngày giờ, số liệu) được cố định để ảnh không nhảy
<!-- AC:END -->
