---
id: TASK-26
title: '[UI chung] SUI. Gom component dùng chung frontend về một bộ primitive'
status: Done
assignee: []
created_date: '2026-12-03T04:08:57Z'
updated_date: '2026-12-07T07:22:18Z'
labels:
  - frontend
  - ui
  - SUI
dependencies: []
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
  - docs/spec/DESIGN_RULES.md
  - docs/standards/SYSTEM_DEFINITIONS_AND_COMPONENT_IMMUTABILITY.md
priority: medium
type: enhancement
ordinal: 146000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiểm định 2026-12-03 (fe `ab1915d7`) cho thấy FE có ba bộ primitive song song (`shared/ui`, `shared/ui/dashboard`, `shared/components/ui` — bộ cuối không còn ai import), ~25 component chết, ba hệ tone trạng thái, và markup tự dựng lặp nhiều trong `roles/*` (1077 `<button>` thô so với 287 `<Button>`, ~220 card tự code, 179 spinner, ~60 empty state, 46 bảng). Màn hình lệch nhau và AGENTS.md §8 (bất biến component dùng chung) không được giữ. Kế hoạch chia 8 đợt SUI-01..08 trong docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md; mỗi sub-task là một đợt làm và merge độc lập. Ràng buộc: mở rộng theo OCP (optional prop có default), không đổi hành vi, không đè theme sidebar `--sb-*`, chỉ chạy test hẹp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Các sub-task SUI-01..SUI-09 đều Done
- [x] #2 Chỉ còn một bộ primitive (`src/shared/ui`) và một hệ tone trạng thái
- [x] #3 Người dùng bật được dark mode và mọi màn hiển thị đúng (QĐ-3)
- [x] #4 Plan 13 cập nhật trạng thái và changelog khi mỗi đợt xong
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-03 Lead chốt QĐ-1..4 (plan 13 §4): xoá 9 Lucian chết; giữ Tabs + SegTabs theo luật dùng; cho phép dark mode (thêm SUI-09 = TASK-26.9); giữ charts/ cho thời gian/doanh thu và dashboard/ cho công đoạn, xoá dashboard/LineChart.

2026-12-05 Sidebar (Kiên yêu cầu qua Main + trực tiếp): FE `8ac9ef85`, merge `61e5b5a6` vào `trungkien` (chưa push).
- Đổi cấp (tài khoản / studio / series) không còn trượt ngang (#286 fwd/back): menu tắt thoáng rồi nạp lại tại chỗ, mục hiện lần lượt (chỉ opacity, stagger 30ms, trần 240ms); pill active đặt thẳng vào mục mới, không lò xo qua cấp. Khoá cấp gồm `workspaceId` nên đổi studio cũng nạp lại.
- Thu/mở: width 200ms `cubic-bezier(.16,1,.3,1)` → 320ms `cubic-bezier(.22,1,.36,1)` (ease-out không vọt). Màu theme/hover 150ms `ease` → 220ms `--studio-ease-standard`.
- Nhãn mục khi mở rộng: fade + trượt 6px sau 140ms, stagger theo `--i` 24ms (trần 192ms) — tham khảo Lucian #417/#040; trước đây `.pf-sb-label` có CSS nhưng không được gắn ở đâu. Trong lần nạp lại cấp thì nhãn không trượt (mục đã fade).
- `prefers-reduced-motion` tắt hết. Giữ `SIDEBAR_THEMES`, `onChangeTheme`, popover người dùng, không đè class lên `.pf-sidebar`.
- File: `styles/modules/sidebar-theme.css`, `styles/modules/lucian/lucian-286-sidebar-step.css`, `shared/ui/Sidebar.tsx`, `app/AppShellSidebar.tsx` (chỉ khối level/data-step). Test AppShell + ui + CollapsibleNavRail 71/71 xanh, tsc xanh. Chưa kiểm bằng mắt trên trình duyệt.

2026-12-07 rà soát: tick AC #2 theo code: `src/shared/components/ui` không còn; `dashboard/` và `charts/` nằm dưới `src/shared/ui` (QĐ-4); hai bảng tone đều theo `SurfaceTone` (`shared/lib/statusTone.ts:1`, `shared/ui/dashboard/statusTokens.ts:2`). AC #1 chờ 26.7 và 26.9 (7 sub-task khác Done). AC #3 chờ 26.9 #5, #6, #8. AC #4 chưa đạt: plan 13 vẫn đánh ❌ mọi mục SUI (`13_SHARED_UI_CONSOLIDATION_PLAN.md:93-155`), changelog dừng ở 2026-12-03, chưa ghi các lần merge 09b/09c và SUI-06/07/08 vào trungkien.

2026-12-07 hub `e3f4ef4`: plan 13 đã cập nhật trạng thái từng đợt SUI (01..06, 08 ✅; 07, 09 🟡), commit merge và changelog tới 07/12. Tick AC #4. Còn AC #1 (chờ 26.7, 26.9) và #3 (chờ 26.9 #5, #6, #8).

2026-12-07 đóng: 26.7 (nút publisher/admin/artist, ảnh trước/sau) và 26.9 (dark mode nghiệm thu, ảnh sáng/tối, theme sidebar) Done. Plan 13 cập nhật SUI-07, SUI-09 ✅ và changelog 07/12.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Gom FE về một bộ primitive src/shared/ui với một hệ tone trạng thái; xoá component chết; header, tab, bảng, spinner, badge, empty state, nút ở roles/* dùng primitive (ngoại lệ có lý do ghi trong TASK-26.7); ESLint chặn tái phát (SUI-08); dark mode bật qua token, mặc định Sáng, nghiệm thu 9 role và 4 theme sidebar (TASK-26.9). Ảnh ở docs/note/screenshots/sui-07, sui-09. Còn để sau: ~220 card tự code chưa thay; App.test.tsx đang lỗi do NotificationBell (không liên quan đợt này).
<!-- SECTION:FINAL_SUMMARY:END -->
