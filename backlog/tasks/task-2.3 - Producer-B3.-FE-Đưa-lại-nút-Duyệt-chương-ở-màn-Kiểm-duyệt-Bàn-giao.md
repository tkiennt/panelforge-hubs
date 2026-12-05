---
id: TASK-2.3
title: '[Producer] B3. [FE] Đưa lại nút "Duyệt chương" ở màn Kiểm duyệt & Bàn giao'
status: Done
assignee: []
created_date: '2026-11-29T06:47:30Z'
updated_date: '2026-12-05T08:50:27Z'
labels:
  - producer
  - fe
  - chapter-handoff
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-2
priority: high
ordinal: 304000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Lỗi nặng nhất: FE không còn gọi approveChapter (nút bị xoá ở beae7d2), nên chương không bao giờ tới bước bàn giao. Thêm nút Duyệt chương trong ExportView dựa trên getChapterLockGate.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 InProduction + canApprove: bấm Duyệt gọi approveChapter, sau đó hiện nút Bàn giao
- [ ] #2 canApprove=false: nút khoá, title là mục chặn đầu tiên
- [ ] #3 ChapterApproved chưa bàn giao: không có nút Duyệt, có nút Bàn giao
- [ ] #4 409 hiện toast lỗi BE và tải lại gate
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (8e8dba9): nút Duyệt chương ở ExportView theo lock gate, sau đó hiện Bàn giao.
<!-- SECTION:NOTES:END -->
