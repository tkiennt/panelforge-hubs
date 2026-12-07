---
id: TASK-44.8
title: >-
  [Bible] BWC-QC-FE. [FE] Form giao người vẽ Bible hiện hạn chương đang chờ để
  Editor tham khảo
status: To Do
assignee: []
created_date: '2026-12-07T06:00:51Z'
labels:
  - bible
  - frontend
dependencies: []
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: enhancement
ordinal: 387000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Quyết định Q-c (Kiên, 2026-12-07): hạn của ô việc Bible là hạn Editor đặt khi giao người vẽ. Khi đặt hạn, Editor được thấy hạn chương đang chờ mục/thời kỳ đó để tham khảo.

Hiện trạng: form giao người vẽ (`shared/features/series-bible/BibleDesignAssignment.tsx` và khối giao trong `BibleEntityDetailModal.tsx` quanh dòng 3587/3609) chỉ có ô chọn Artist và ô hạn, không hiện chương đang chờ hay hạn của chương. BE đã có `EarliestWaitingDueDate` và `WaitingChapterNumbers` trên ô việc / design-queue (`BibleDtos.cs`), nên không cần đổi API.

Hiển thị ô việc giữ như code: `assignmentDueDate ?? earliestWaitingDueDate` (`taskBoardModel.ts:103`, `myTodos.ts:295`).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Form giao người vẽ (cả mục và từng thời kỳ) hiện các chương đang chờ và hạn sớm nhất của chúng, chỉ đọc, cạnh ô chọn hạn
- [ ] #2 Khi không có chương nào đang chờ, form ghi rõ là chưa có chương cần mục này thay vì để trống
- [ ] #3 Hạn hiện trên ô việc ưu tiên hạn Editor đặt, chưa đặt thì dùng hạn chương; có test cho cả hai trường hợp
- [ ] #4 Chuỗi mới có đủ vi/en, ngày định dạng bằng Intl theo ngôn ngữ hiện hành
<!-- AC:END -->
