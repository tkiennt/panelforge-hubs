---
id: TASK-62
title: >-
  [UI chung] SLA-F1. [FE] Sửa lỗi P1 nền tảng 390px, vùng chạm 44px, tương phản
  VI/EN & a11y sau audit SLA
status: To Do
assignee: []
created_date: '2026-12-08T09:32:11Z'
updated_date: '2026-12-25T07:33:57Z'
labels:
  - ui frontend mobile a11y
  - after-deploy
dependencies: []
priority: high
type: enhancement
ordinal: 420000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sinh từ báo cáo SLA (docs/audit/ui-slop-2026-12/REPORT.md): (1) AppShell navbar 390px: logo PanelForge đè lên nút VI/EN; (2) PageHeader 390px: nút hành động tràn mép phải; (3) Nâng vùng chạm tối thiểu 44x44px trên mobile cho Button/IconButton/LanguageToggle/Switcher; (4) Sửa tương phản < AA của nút VI active, link Xem tất cả thông báo, avatar chữ trắng; (5) Thay 68 <div|span onClick> sang <button> và bổ sung focus-visible cho outline-none; (6) Bổ sung width/height hoặc aspect-ratio cho ảnh ở WorkspaceListView (3) và ArtistDeskView (5).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Navbar và PageHeader ở 390px không đè chữ và không tràn mép phải
- [ ] #2 Nút VI/EN và link header đạt tương phản WCAG AA (>= 4.5:1)
- [ ] #3 Giảm >= 80% số vùng chạm < 44x44px ở 390px trong e2e/audit/ui-audit.spec.ts
- [ ] #4 npm run ui:check -- --prune giảm baseline clickableDivSpan và imgMissingDim = 0 ở WorkspaceListView/ArtistDeskView
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11: Kiên yêu cầu ưu tiên chuẩn bị deploy, phần UI sửa nhỏ để phiên sau. Task này hoãn tới sau deploy.

2026-12-25 (rà plan): còn đúng, làm chung đợt với PLR-4. Gộp thêm: ở 375 px mục lục trang đọc studio mở sẵn chiếm gần hết màn, cần thu gọn mặc định dưới md (chuyển từ TASK-80.3).
<!-- SECTION:NOTES:END -->
