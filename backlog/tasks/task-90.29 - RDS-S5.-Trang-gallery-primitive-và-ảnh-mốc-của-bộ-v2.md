---
id: TASK-90.29
title: RDS-S5. Trang gallery primitive và ảnh mốc của bộ v2
status: Done
assignee:
  - codex
created_date: '2026-12-14T07:22:29Z'
updated_date: '2026-12-16T09:08:17Z'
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
- [x] #1 Route gallery chỉ có ở dev, liệt kê mọi primitive của shared/ui với các biến thể và trạng thái
- [x] #2 Playwright toHaveScreenshot cho gallery và các màn đại diện dùng mock sẵn có, sáng và tối, 390px và 1440px
- [x] #3 Ảnh mốc bộ v2 được commit; ngày giờ và số liệu động được cố định
- [x] #4 Có lệnh npm chạy riêng bộ so ảnh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: bỏ phụ thuộc vào TASK-90.26 để gallery và ảnh mốc làm được ngay với các primitive đang có; Menu, Popover, Tooltip thêm vào gallery khi 90.26 xong. RDS-S9 và RDS-S11 cần ảnh mốc này.

2026-12-16: giao Codex (Start-CodexTask.ps1, run id rds-s5, effort medium), worktree .worktrees/panelforge-fe-rds-s5, nhánh trungkien-rds-s5 từ trungkien 6d1a26a7, brief _scratch/.agy-runs/tasks/rds-s5.md. Phạm vi: route /dev/ui-gallery chỉ khi IS_UI_KIT_SWITCH_ENABLED; playwright.visual.config.ts với dev server riêng cổng 3107; npm test:visual, test:visual:update; ảnh mốc gallery, /, /login, /catalog ở sáng/tối × 390/1440. Menu, Popover, Tooltip ngoài phạm vi (TASK-90.26). Claude nghiệm thu diff rồi merge vào trungkien.

2026-12-16 Claude nghiệm thu: Codex commit dc117311, merge trungkien ba6b2d38. Route /dev/ui-gallery (src/app/dev/UiGalleryView, GalleryDashboard, GalleryOverlays) chỉ có khi DEV và IS_UI_KIT_SWITCH_ENABLED, không có trong bản build. playwright.visual.config.ts: dev server riêng cổng 3107, strictPort, 4 project sáng/tối × 390/1440, giờ cố định bằng page.clock, mock catalog API. 28 ảnh mốc (gallery, modal, drawer, confirm, /, /login, /catalog). Lệnh npm test:visual, test:visual:update; playwright.config mặc định bỏ qua e2e/visual. vite.config đổi __dirname sang import.meta.url để chạy với --configLoader runner. Kiểm trên trungkien: tsc sạch, ui:debt xanh, eslint file mới sạch; 9 test đỏ ở App.test và routes.contributor có sẵn trước merge (cùng số ở 8ccb0db7). test:visual lần đầu 27/28: ảnh confirm light-mobile lệch ở trang mờ sau lớp phủ; Claude đổi 3 test hộp thoại sang chỉ chụp hộp thoại, tạo lại ảnh mốc, lặp 3 lần đạt 36/36. Gallery dùng chữ tiếng Anh ghi cứng vì chỉ là trang dev. Menu, Popover, Tooltip thêm khi TASK-90.26 xong.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Trang /dev/ui-gallery (chỉ ở dev) liệt kê primitive shared/ui với biến thể và trạng thái; bộ so ảnh Playwright riêng (npm run test:visual, test:visual:update) chạy dev server cổng 3107, sáng/tối × 390/1440, giờ cố định, mock catalog. 28 ảnh mốc bộ v2 đã commit và là mốc so cho mọi đợt gom và bộ v3 từ nay (Kiên chốt 2026-12-16). Ảnh hộp thoại chỉ chụp phần hộp thoại để không chập chờn. Còn thiếu Menu/Popover/Tooltip, chờ TASK-90.26.
<!-- SECTION:FINAL_SUMMARY:END -->
