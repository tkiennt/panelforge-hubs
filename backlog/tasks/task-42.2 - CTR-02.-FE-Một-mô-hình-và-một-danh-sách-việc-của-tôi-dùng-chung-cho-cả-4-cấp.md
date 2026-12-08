---
id: TASK-42.2
title: >-
  CTR-02. [FE] Một mô hình và một danh sách "việc của tôi" dùng chung cho cả 4
  cấp
status: Done
assignee: []
created_date: '2026-12-05T08:00:50Z'
updated_date: '2026-12-05T09:17:06Z'
labels:
  - fe
  - writer
  - artist
  - letterer
dependencies: []
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: high
type: enhancement
ordinal: 335000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mỗi màn của ba vai đang tự gom việc theo cách riêng (hook việc của Letterer, hàm làm phẳng của màn Việc của tôi, tính hạn riêng), nên số việc từng lệch giữa các màn (TASK-21.2). Plan 17 §2 nguyên tắc 3: mọi danh sách việc ở cấp 1–4 đọc chung một mô hình (mức ưu tiên, nhóm hạn, dải trang, chip studio/series/vai, đích mở bàn làm việc) và chỉ khác bộ lọc. Đây là nền cho CTR-03, CTR-04, CTR-05.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có một mô hình việc dùng chung gộp việc lưới V3, chương kịch bản của Writer và việc dịch ấn bản, lọc được theo studio, series, chương, vai
- [x] #2 Có một component danh sách việc nhóm theo hạn (Quá hạn, Hôm nay, 7 ngày, Sau, Chưa có hạn) với nút mở đúng bàn làm việc và đúng trang
- [x] #3 Màn tổng quan studio của Letterer và màn Việc của tôi chuyển sang dùng mô hình này, số việc không đổi so với trước
- [x] #4 Việc dịch không có hạn hiện ở nhóm Chưa có hạn, không bịa hạn
- [x] #5 Có test đơn vị cho gộp, lọc và nhóm hạn; chuỗi hiển thị có đủ vi và en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 nhận việc (phiên Shared component), sandbox `panelforge-agent-ctr-02`, nhánh `feature/ctr-02-fe` từ trungkien `94fd879d`.

Xong 2026-12-05, merge FE `1770cb8b` vào trungkien (commit `c7d58632`), chưa push. Mô hình `src/shared/lib/myTodos.ts`: `todosFromLots` / `todosFromScriptChapters` / `todosFromReviewQueue` / `todosFromMyWork` / `todosFromEditions` → `MyTodo` (kind, bucket, dueGroup, pages, pagesByState, href, lot/edition gốc); `filterTodos({workspaceId, seriesId, chapterId, role, kind})`; `todoDueGroup` + `groupTodosByDue` (overdue · today · week ≤7 ngày · later · none). Component `src/shared/features/my-todos/MyTodoList.tsx` (props `todos`, `showStudio`, `showRole`, `emptyTitle`, `onOpen`), chuỗi `workspace.myTodos.*` vi+en. `myWorkItems.ts` chỉ còn re-export (đường import cũ giữ nguyên). MyWorkHubView và `useLettererTodos` (nguồn của LettererStudioOverview, LettererChapterProductionView, AppShell) đọc mô hình; API của hook không đổi, số việc không đổi. Việc dịch lấy `dueDate` từ API, thiếu thì vào nhóm Chưa có hạn. Fixture test hook Letterer sửa status lô `InProgress` → `Active` (API chỉ có Active/Completed/Closed). Test: myTodos 3, MyTodoList 3, 23 file liên quan xanh, typecheck xanh.

Để lại cho CTR-03/04/05: LettererStudioOverview vẫn nhóm hạn kiểu cũ (Trong 3 ngày / Trong tuần) và hàng dịch ấn bản vẫn mở bàn chữ `letterer/desk?lang=`, còn mô hình mở `chapters/:cid/translate/:lang`; thống nhất khi thay khối "Cần bạn làm" bằng MyTodoList.
<!-- SECTION:NOTES:END -->
