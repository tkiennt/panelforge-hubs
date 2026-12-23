---
id: TASK-90.36
title: >-
  UL-BUI. Dùng Base UI làm lõi cho Popover, Menu, Select, Combobox, Tooltip
  trong shared/ui
status: Done
assignee:
  - '@claude'
created_date: '2026-12-23T07:20:39Z'
updated_date: '2026-12-23T08:20:51Z'
labels:
  - v3
  - RDS
  - fe
milestone: m-1
dependencies:
  - TASK-90.26
documentation:
  - docs/note/plans/UI_LIBRARY_REVIEW.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
modified_files:
  - panelforge-fe/package.json
  - panelforge-fe/src/shared/ui/floating.ts
  - panelforge-fe/src/shared/ui/Popover.tsx
  - panelforge-fe/src/shared/ui/Menu.tsx
  - panelforge-fe/src/shared/ui/SelectMenu.tsx
  - panelforge-fe/src/shared/ui/Combobox.tsx
  - panelforge-fe/src/shared/ui/Tooltip.tsx
  - panelforge-fe/src/shared/ui/MemberSelect.tsx
  - panelforge-fe/src/shared/ui/index.ts
  - panelforge-fe/src/shared/ui/ui.test.tsx
  - panelforge-fe/src/test/combobox.ts
  - panelforge-fe/src/roles/writer/components/script/PanelSelect.tsx
  - panelforge-fe/src/app/dev/UiGalleryView.tsx
  - panelforge-fe/src/shared/README.md
  - panelforge-fe/src/locales/vi/common.json
  - panelforge-fe/src/locales/en/common.json
parent_task_id: TASK-90
priority: high
type: feature
ordinal: 598000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 2026-12-23 (UL-1..4 trong UI_LIBRARY_REVIEW.md): dùng Base UI (@base-ui/react) làm lõi headless, chỉ cho 5 primitive Popover, Menu, Select, Combobox, Tooltip. Mỗi màn đang tự dựng dropdown/menu, bàn phím và focus không đồng đều; Popover hiện tự viết bằng popover gốc + Floating UI. Task này thực hiện phần thư viện của RDS-S2 (TASK-90.26), mở rộng thêm Select và Combobox. Modal, Drawer, Tabs giữ nguyên (UL-2).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 @base-ui/react là gói duy nhất được thêm vào panelforge-fe
- [x] #2 Popover giữ nguyên API và data-testid; ChapterSwitcher, NotificationBell chạy như cũ
- [x] #3 Có Menu, Select, Combobox, Tooltip trong shared/ui, props trung lập không lộ kiểu Base UI, xuất qua index.ts
- [x] #4 Style bằng token studio-*, phẳng, focus ring rõ, tôn trọng prefers-reduced-motion
- [x] #5 Test hành vi: mở/đóng, mũi tên/Enter/Esc, trả focus, Combobox lọc, Enter bỏ qua khi isComposing
- [x] #6 PanelSelect (Writer) và MemberSelect chuyển sang primitive mới, MemberSelect giữ API
- [x] #7 Mỗi primitive có mục trong UiGalleryView và dòng trong src/shared/README.md
- [x] #8 typecheck, ui:check, i18n:check, build xanh; ghi mức tăng bundle
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox `panelforge-agent-base-ui/panelforge-fe`, nhánh `feature/base-ui-fe` từ trungkien 71e1b854. Base UI 1.10.0.
1. `shared/ui/floating.ts`: đổi `placement` → side/align, hook tìm `<dialog>` gần nhất làm container portal (Modal/Drawer mở bằng showModal nên portal ra body sẽ nằm dưới top layer và bị inert), class popup dùng chung (phẳng, viền 1px, data-starting/ending-style, motion-reduce).
2. Popover.tsx: ruột Base UI Popover (Root luôn điều khiển bằng state nội bộ/`open`, Trigger render = `trigger(props, ctx)`, Portal keepMounted, Popup nhận role/aria-label/data-testid/onKeyDown, initialFocus = initialFocusRef ?? false). Giữ API.
3. Menu.tsx, Select.tsx, Combobox.tsx, Tooltip.tsx: props trung lập (items {value,label,…}), không export kiểu Base UI.
4. PanelSelect → Select; MemberSelect → Combobox (giữ props: members/value/onChange/placeholder/loading/loadingLabel/size/id/disabled/className/aria-label/data-testid).
5. Test ui.test.tsx, gallery, README; typecheck, ui:check, i18n:check, build, test liên quan.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-23 · nhánh `feature/base-ui-fe` (sandbox `panelforge-agent-base-ui/panelforge-fe`), 6 commit 03c4a43c..6a15820d trên 71e1b854. Chưa merge, chưa push.
- `@base-ui/react` 1.10.0 (gói duy nhất thêm). `@floating-ui/react` giờ không file nào dùng: có thể gỡ ở task sau.
- Select mới tên `SelectMenu` vì Field đã export `Select` gốc.
- `floating.ts`: portal vào `<dialog>` gần nhất, vì Modal/Drawer dùng showModal() (top layer + inert). Có test Combobox trong Modal.
- MemberSelect: props giữ nguyên trừ việc không còn nhận mọi thuộc tính `<select>` (chỉ id/disabled/className/aria-label/data-testid, đủ cho 6 nơi gọi); ref giờ là HTMLInputElement. Vai trò hiện dưới tên, tìm được; nút xoá trả ''.
- 4 file test nơi gọi (language-edition ×3, BibleDesignAssignment) đổi sang helper `src/test/combobox.ts`.
- Kiểm tra: typecheck, lint file đã sửa, ui:check, i18n:check, build xanh. Test: shared/ui, collaboration, production, language-edition, series-bible, writer/script, app = 989/990; lỗi còn lại `routePaths.routes.test.ts` (route /story thiếu cổng vai trò) có từ trước. ui:debt đỏ 45 file có sẵn, không file nào của nhánh này.
- Bundle: tổng JS 7 363 649 → 7 539 144 B (+175 KB thô), gzip 2 072 642 → 2 133 252 (+60,6 KB). Chunk index +151 KB vì Popover nằm trong khung app.
- Xem gallery dev sáng/tối: Menu, Popover, Tooltip, Combobox, SelectMenu đúng màu token.

2026-12-23 · Đã merge vào FE `trungkien` ở d1db235e (cha c1f16c75 + 6a15820d). Trên trungkien: typecheck sạch, 274/274 test liên quan (shared/ui, language-edition, BibleDesignAssignment, NotificationBell, production, ScriptRightBiblePanel) qua. Chưa push. Sandbox `panelforge-agent-base-ui` còn giữ.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Base UI 1.10.0 là lõi của Popover, Menu, SelectMenu, Combobox, Tooltip trong shared/ui; PanelSelect và MemberSelect đã chuyển. Đã merge vào trungkien FE ở d1db235e; typecheck, ui:check, i18n:check sạch, test liên quan xanh. Còn lại: gỡ @floating-ui/react (không còn ai dùng).
<!-- SECTION:FINAL_SUMMARY:END -->
