---
id: TASK-4.3
title: '[Editor] Thay chữ nhỏ hơn text-xs ở màn Việc đang làm'
status: Done
assignee: []
created_date: '2026-11-29T06:47:42Z'
updated_date: '2026-12-05T08:51:34Z'
labels:
  - editor
  - fe
  - ui
dependencies: []
references:
  - handoff/editor-phases-fix-prompt.md
parent_task_id: TASK-4
priority: low
ordinal: 292000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Còn 6 chỗ text-[10px]/text-[11px] trong SeriesWorkBoardView.tsx, EditorDeskView.tsx và các file AG-15..17.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không còn text-[10px]/text-[11px] trong các file nêu
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 phân loại: GIAO AGY (việc đơn giản), Claude nghiệm thu.

01/12 02:2x agy small-01 (16 phút) commit 7278f5a7 trên nhánh trungkien-agy-small (.worktrees/fe-agy-small, tách từ 708684e8). Claude nghiệm thu ĐẠT: 16 file chỉ trong roles/editor, roles/publisher, shared/features, shared/modals; git grep text-[10px]/text-[11px]/py-0.2 trong 4 thư mục = 0; chỉ đổi class (thêm leading-4/py-0 ở vài badge, gộp 2 dòng JSX), không đổi logic; tsc 0, eslint 0. Chưa merge vào trungkien — chờ Kiên.

01/12 Kiên cho merge: đã merge --no-ff vào trungkien (sau b6b9707c letterer), không conflict, tsc 0, không push. Đã xoá worktree fe-agy-small và nhánh trungkien-agy-small.
<!-- SECTION:NOTES:END -->
