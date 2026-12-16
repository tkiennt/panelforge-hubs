---
id: TASK-90.29
title: RDS-S5. Trang gallery primitive và ảnh mốc của bộ v2
status: In Progress
assignee:
  - codex
created_date: '2026-12-14T07:22:29Z'
updated_date: '2026-12-16T08:29:31Z'
labels:
  - v3
  - RDS
  - fe
  - qa
  - sync
milestone: m-1
dependencies:
  - TASK-90.25
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: task
ordinal: 553000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nền đồng bộ, không đổi giao diện. Đổi token thì phải thấy ngay chỗ lệch bằng ảnh, không bằng mắt. Gallery không cần backend nên chụp ổn định; các màn thật dùng dữ liệu giả có sẵn trong e2e/fixtures. Ảnh chụp ở bộ v2 bây giờ là mốc để so mọi đợt sau (codemod, bộ v3).

Gallery chỉ mở ở dev (cùng điều kiện với công tắc data-kit), người dùng không thấy.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Route gallery chỉ có ở dev, liệt kê mọi primitive của shared/ui với các biến thể và trạng thái
- [ ] #2 Playwright toHaveScreenshot cho gallery và các màn đại diện dùng mock sẵn có, sáng và tối, 390px và 1440px
- [ ] #3 Ảnh mốc bộ v2 được commit; ngày giờ và số liệu động được cố định
- [ ] #4 Có lệnh npm chạy riêng bộ so ảnh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: bỏ phụ thuộc vào TASK-90.26 để gallery và ảnh mốc làm được ngay với các primitive đang có; Menu, Popover, Tooltip thêm vào gallery khi 90.26 xong. RDS-S9 và RDS-S11 cần ảnh mốc này.

2026-12-16: giao Codex (Start-CodexTask.ps1, run id rds-s5, effort medium), worktree .worktrees/panelforge-fe-rds-s5, nhánh trungkien-rds-s5 từ trungkien 6d1a26a7, brief _scratch/.agy-runs/tasks/rds-s5.md. Phạm vi: route /dev/ui-gallery chỉ khi IS_UI_KIT_SWITCH_ENABLED; playwright.visual.config.ts với dev server riêng cổng 3107; npm test:visual, test:visual:update; ảnh mốc gallery, /, /login, /catalog ở sáng/tối × 390/1440. Menu, Popover, Tooltip ngoài phạm vi (TASK-90.26). Claude nghiệm thu diff rồi merge vào trungkien.
<!-- SECTION:NOTES:END -->
