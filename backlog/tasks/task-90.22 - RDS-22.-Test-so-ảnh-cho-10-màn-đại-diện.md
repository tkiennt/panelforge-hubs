---
id: TASK-90.22
title: RDS-22. Test so ảnh cho 10 màn đại diện
status: To Do
assignee: []
created_date: '2026-12-14T07:14:24Z'
updated_date: '2026-12-14T07:35:48Z'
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
FE có 355 file test nhưng không có test so ảnh, nên lỗi hình chỉ phát hiện bằng mắt. Chụp ảnh gốc ở bộ v2 trước khi chạy codemod để so từng đợt; khi xong v3 thì chụp lại làm mốc cho các lần đổi sau.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có test Playwright toHaveScreenshot cho 10 màn đại diện, sáng và tối, 390px và 1440px
- [ ] #2 Ảnh gốc bộ v2 được chụp trước đợt codemod đầu tiên
- [ ] #3 Sau RDS-21, ảnh gốc được chụp lại ở bộ v3
- [ ] #4 Dữ liệu động (ngày giờ, số liệu) được cố định để ảnh không nhảy
<!-- AC:END -->
