---
id: TASK-96.3
title: LUC-2. Khung ứng dụng không còn phụ thuộc Lucian
status: Done
assignee:
  - claude-luc-2
created_date: '2026-12-23T05:32:18Z'
updated_date: '2026-12-23T07:23:39Z'
labels:
  - fe
  - lucian
dependencies: []
documentation:
  - docs/note/plans/35_LUCIAN_REMOVAL_PLAN.md
parent_task_id: TASK-96
type: chore
ordinal: 594000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sidebar, cột chương (ChapterFrame/ChapterRail), ô chuyển chương (ChapterSwitcher) và chuông thông báo đang dùng CSS Lucian #286, #417, #040c, #430, #074. Đã chốt LQ-2: popover dùng popover gốc của trình duyệt cộng @floating-ui/react (đã có trong FE) để định vị, đặt thành primitive Popover trong shared/ui.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Các component khung trong plan 35 §1.1 (nhóm LUC-2) không còn import CSS Lucian
- [x] #2 shared/ui có Popover dùng chung, có test, và được ChapterSwitcher, NotificationBell dùng
- [x] #3 Chuyển động mở/thu sidebar và cột chương có nhánh prefers-reduced-motion
- [x] #4 Test của module bị đụng xanh
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox: panelforge-agent-luc-2/panelforge-fe, nhánh feature/luc-2-fe (từ trungkien @0cf6a11b).
1. shared/ui/Popover.tsx: div popover="auto" (top layer, light-dismiss, Esc gốc) + useFloating của @floating-ui/react (strategy fixed, offset/flip/shift, autoUpdate chỉ khi mở). Trigger dạng render-prop nhận ref, popoverTarget, aria-expanded, aria-controls. Trả focus về trigger khi đóng nếu focus đang trong panel; initialFocus; fade opacity có motion-reduce. Fallback khi trình duyệt (jsdom) không có Popover API: onClick tự show/hide. Test trong ui.test.tsx, export ở index.ts, 1 dòng README.
2. ChapterSwitcher: Popover + ô tìm + PhasePill, Tailwind; bỏ import lucian-430.
3. NotificationBell: IconButton + Popover + CountChip; giữ ý thay đổi chưa commit của Kiên (dòng gọn: icon, tiêu đề, mô tả, dòng phụ "loại · thời gian", bỏ nhãn loại lạ, emptyUnread, ArrowRight, neo màn hình trên điện thoại); bỏ click-outside/Esc tự viết; bỏ import lucian-074.
4. ChapterFrame/ChapterRail: Tailwind, transition-[width] + motion-reduce; bỏ import lucian-040-chapter-rail.
5. AppShellSidebar/Sidebar: class #286/#417 chuyển vào sidebar-theme.css hoặc Tailwind; không đổi bộ chuyển theme.
6. typecheck, ui:check, i18n:check, test module + AppShell; xem bằng mắt nếu chạy được dev server.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-23 (claude-luc-2): xong trên nhánh feature/luc-2-fe (worktree panelforge-agent-luc-2/panelforge-fe, từ trungkien @0cf6a11b). Chưa merge, chưa push. Commit: 4cd19902 Popover; f2bcbb89 ChapterSwitcher; cca0c2fe NotificationBell; 3996f5d3 ChapterFrame/ChapterRail; 002cd777 AppShellSidebar + sidebar-theme.css.

API Popover (shared/ui/Popover.tsx): props trigger(props, {open}) render-prop (props = ref, popoverTarget, aria-expanded, aria-controls, onClick: rải lên nút), children là node hoặc ({open, close}) => node, placement (Placement của floating-ui, mặc định bottom-start), offset (6), onOpenChange, initialFocusRef, className, role, aria-label, data-testid, onKeyDown. Panel là div popover=auto, định vị bằng useFloating (fixed, offset/flip/shift/size, autoUpdate chỉ khi mở), Esc/light-dismiss gốc, trả focus về nút khi focus đang trong panel, fade opacity có motion-reduce. Môi trường không có Popover API (jsdom) thì onClick tự show/hide và Esc đóng bằng JS.

Quyết định nhỏ: bỏ hiệu ứng trang trí (lò xo, so le, viên trượt #417, nền chọn trượt #040c, chuông rung #074, đổi chương #430). Giữ chuyển động có mục đích: cột chương co giãn, nhóm đã phát hành mở ra, menu sidebar mờ rồi hiện khi đổi cấp (viết lại thành .pf-sb-step trong sidebar-theme.css). Sidebar.tsx không có phần Lucian nên không đổi. NotificationBell giữ ý của thay đổi chưa commit ở checkout chính (dòng gọn, dòng phụ loại · thời gian, bỏ nhãn loại lạ, emptyUnread, ArrowRight); thêm khoá emptyUnread giống hệt bản của Kiên để merge không xung đột. Khi Kiên commit bản của mình, NotificationBell.tsx và lucian-074.css sẽ xung đột với nhánh này: lấy bản của nhánh luc-2 cho .tsx.

Kiểm tra: typecheck, eslint các file đụng: sạch. ui:check báo 2 vi phạm cứng có sẵn ở EmailTemplatesCard.tsx và SubmittedScriptPane.tsx (không thuộc nhánh này). i18n:check sạch. Vitest: collaboration, production, ui.test, AppShell, routes.* : 395/396 xanh; 1 test routes.contributor (Writer schedule) lỗi khi chạy chung, chạy riêng thì xanh (chập chờn). Xem bằng mắt trên :5174 với producer seed: chuông mở/đóng, Esc trả focus về chuông, số 99+, sáng và tối; sidebar; cột chương mở/thu. Chưa xem ChapterSwitcher bằng mắt (chỉ vai sáng tạo thấy), đã có test ContributorChapterFrame xanh.

2026-12-23 bổ sung: commit 94568cd8. Popover có thêm prop `open` (kiểu điều khiển, đi cùng `onOpenChange`). `placement` dùng kiểu riêng PopoverPlacement thay cho kiểu của Floating UI. Mục đích: sau LUC-4 thay ruột bằng Base UI mà nơi gọi không phải sửa. Thêm test cho kiểu điều khiển; ui.test, NotificationBell và ContributorChapterFrame: 100/100 xanh. Base đã chứa 5 commit nền trắng; các commit mới trên trungkien không đụng file của nhánh này. Đã báo phiên writer-polish về thay đổi ở AppShellSidebar.tsx.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merge vào FE `trungkien` (LUC-2 `dfe3cec4`). Thêm `shared/ui/Popover` (popover gốc + floating-ui, API sẵn để thay ruột Base UI); ChapterSwitcher, NotificationBell, ChapterFrame/ChapterRail, AppShellSidebar bỏ CSS Lucian.
<!-- SECTION:FINAL_SUMMARY:END -->
