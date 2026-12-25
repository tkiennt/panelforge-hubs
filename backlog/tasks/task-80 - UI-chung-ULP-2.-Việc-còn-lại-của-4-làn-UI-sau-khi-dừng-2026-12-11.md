---
id: TASK-80
title: '[UI chung] ULP-2. Việc còn lại của 4 làn UI sau khi dừng 2026-12-11'
status: Done
assignee: []
created_date: '2026-12-10T18:53:11Z'
updated_date: '2026-12-25T07:28:15Z'
labels:
  - ui-loop
  - frontend
dependencies: []
priority: medium
type: enhancement
ordinal: 488000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đêm 2026-12-11 Kiên dừng mọi làn để tắt máy. Mỗi làn đã ghi mục "Dừng 2026-12-11" trong `ui-loop-<lane>.md` ở `side-session-notes/local_afff247e-48ba-4c5d-8007-035dcf62eab9/`. Phần của Reader và Editor/Publisher nằm ở TASK-78; phần Publisher có thêm ở TASK-79.

Kiên đã duyệt mọi đề xuất giảm thẻ, không cần mockup. Primitive dùng chung `Pagination` và `useClientPagination` có sẵn ở `@/shared/ui` (FE `bcce8027`). Trước khi xoá một worktree, phải `rmdir` junction `node_modules`.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Gộp nhánh/worktree 2026-12-11 (phiên merge-worktrees, không push):
- FE `feature/ui-editor-publisher-fe` → trungkien `fafa555d` (ngày Editor bằng Intl, i18n ReviewInsights). typecheck, i18n:check, 4 file test xanh (32 test).
- FE `feature/ui-workbench-fe` → trungkien `3f506d54` (Reader đọc từng chương + mục lục phân trang, inspector Artist giảm khối, phân trang lịch sử). typecheck, i18n:check xanh; 98/99 test, 1 lỗi `ArtistCanvaSidebar.test.tsx` 'switches to Script tab…' (tìm 'Phân cảnh 1: Cổng Thành Phía Nam') đã lỗi sẵn trên trungkien trước merge, cần sửa test riêng.
- Đã xoá worktree + nhánh local: ui-editor-publisher, ui-workbench (rmdir junction trước, node_modules/react còn). aiu, sync-remote, fe-release-gate, .worktrees/panelforge-fe-cux-p1 và .worktrees/panelforge-fe-uca đã bị phiên khác xoá trước khi tới lượt.
- Để lại: `feature/ai-image` (BE+FE, ngoài phạm vi TASK-55); `panelforge-agent-sepay` (BE 12 file chưa commit của làn SePay); thư mục rỗng `panelforge-agent-ui-workbench/panelforge-fe` đang bị process khác giữ khoá; các thư mục lạ không phải worktree: panelforge-agent-69, -ai-config (rỗng), -task-55-7 (log QA), -uxc-01 (.agents, note).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Cả 4 làn UI đã vào trungkien. Việc sót chuyển sang TASK-62 (mobile) và TASK-83 (định dạng ngày). Đóng khi rà plan 2026-12-25.
<!-- SECTION:FINAL_SUMMARY:END -->
