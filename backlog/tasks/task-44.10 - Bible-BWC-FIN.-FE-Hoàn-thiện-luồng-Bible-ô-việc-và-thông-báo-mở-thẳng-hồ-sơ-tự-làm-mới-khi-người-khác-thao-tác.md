---
id: TASK-44.10
title: >-
  [Bible] BWC-FIN. [FE] Hoàn thiện luồng Bible: ô việc và thông báo mở thẳng hồ
  sơ, tự làm mới khi người khác thao tác
status: Done
assignee: []
created_date: '2026-12-07T07:14:13Z'
updated_date: '2026-12-07T07:40:17Z'
labels:
  - bible
  - frontend
dependencies: []
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
modified_files:
  - panelforge-fe/src/app/routePaths.ts
  - panelforge-fe/src/app/AppShell.tsx
  - panelforge-fe/src/shared/lib/myTodos.ts
  - panelforge-fe/src/shared/features/task-board/taskBoardModel.ts
  - panelforge-fe/src/shared/features/collaboration/MyWorkView.tsx
  - panelforge-fe/src/shared/features/collaboration/notificationBadge.ts
  - panelforge-fe/src/locales/vi/bible.json
  - panelforge-fe/src/locales/en/bible.json
parent_task_id: TASK-44
priority: medium
type: enhancement
ordinal: 395000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
QA TASK-44.5 on 2026-12-07 left these gaps in the Bible flow. Kiên asked to finish the whole flow.
- For Editor and Producer, the Bible route rewrites the `entityId` link to the preview (`?entry&rev`), so clicking the EditorLock card needs one more "Mở hồ sơ" click to reach the lock button.
- Bible notifications (concept submitted, rework requested, canon locked, design assigned, concept comment) open the Bible with `entry`. The Editor gets the preview, and the Artist/Writer only get the overview without the entry.
- Plan 18 §5 requires refreshing the Bible work cells when a Bible notification arrives over SignalR. Only the unread count refreshes today, so the badge, Việc của tôi and Bảng việc of the other person stay stale until the cache expires.
- The `bible.json` strings `detailModal.conceptIteration` and `view.approvedOn` use `{{x}}`, but the project's i18n replaces only `{x}`, so stray braces show up.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Clicking a Bible work cell (Việc của tôi, Bảng việc, Phân công Tiền kỳ, Artist's Tổng quan series) opens the Chi tiết workbench at the right entry and revision directly for Writer, Artist, Editor and Producer
- [x] #2 Clicking a Bible notification opens the workbench of that entry for every role; closing the workbench returns to the Bible page as before
- [x] #3 When a NotificationsChanged signal arrives, the Bible work cells and Việc của tôi refetch without reloading the page
- [x] #4 Strings in bible.json no longer use {{x}}; the concept iteration count and approval date render without extra braces
- [x] #5 Tests cover the new open target for work cells and notifications; typecheck and i18n:check pass; checked by hand in the browser
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Browser check 2026-12-07 (sandbox FE :3000 → API :5044, seed accounts):
- Artist, Tổng quan series: the Kien row opens `bible?workbench=35dd90bd…&revisionId=dc457754…` on Kien · Mặc định, and the Zoro row opens Zoro · Mặc định (rev cbdfd71e) directly.
- Editor, Việc của tôi: the "Zoro (Giai đoạn chuẩn)" card, via "Mở Bible", opens the workbench at rev 7a05e5bc with the "Xác nhận & khóa Canon" button. No extra "Mở hồ sơ" step.
- Closing the workbench ("Đóng cửa sổ chi tiết") returns to `/bible` (the Editor Bible page).
- Artist notification "Được giao vẽ thiết kế Bible" opens `bible?workbench=1a2f3b6e…` on QA BWC 44 · Mặc định.
- Switching from Kien to Zoro in one SPA session shows the right entity.

Out of scope, left as is:
- Notifications open the default era, because NotificationDto has no revisionId.
- `{{x}}` remains in the artist, publisher, shared and workspace locales.
- The MyWorkView test "Artist xuyên chương mở Artist Desk…" already failed on trungkien 35a92259 (the submit mock expects a third argument).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Finishes the Bible flow after the TASK-44.5 QA (FE only).

What changed:
- `buildBibleUrl` gains a `workbench` param (with `revisionId`).
- Work cells in Việc của tôi, Bảng việc, ChapterBibleWorkCards and the Artist's Tổng quan series link `bible?workbench=<entry>&revisionId=<rev>`. Bible notifications link `bible?workbench=<entry>`. Editor/Producer no longer get rewritten to the preview, and Artist/Writer no longer land on the overview.
- AppShell: on NotificationsChanged it also invalidates `bible-work-cells`, `bible-design-queue` and `me/work` (plan 18 §5).
- bible.json: `{{n}}`/`{{date}}` become `{n}`/`{date}`.

Commits (panelforge-fe, local, not pushed):
- ac5b5be7 fix(bible): open bible work cells and notifications in the workbench
- 6f0cb704 merge into trungkien

Verification:
- typecheck OK, i18n:check 100%.
- Targeted vitest on trungkien: 180/181. The only failure is the existing MyWorkView test.
- Checked by hand in the browser with Artist and Editor (notes).
<!-- SECTION:FINAL_SUMMARY:END -->
