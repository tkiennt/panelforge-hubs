---
id: TASK-3.2
title: '[Artist] C2. Tự cập nhật công đoạn sau khi nộp'
status: Done
assignee: []
created_date: '2026-11-29T06:47:33Z'
updated_date: '2026-12-05T08:50:47Z'
labels:
  - artist
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-3
priority: high
ordinal: 301000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
handleSubmitStage chỉ vá gridTasks, không tính lại công đoạn; stepper đứng yên tới khi F5. Tách resolveArtistStageFromGrid thành hàm thuần, gọi lại sau mỗi lần nộp (kể cả tự duyệt).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 artistStage.test cho hàm mới (giữ / sang Ink / completed)
- [ ] #2 Nộp trang cuối của Pencil thì stepper sang Ink không cần tải lại
- [ ] #3 Effect lúc mở desk dùng cùng hàm
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (6aa71d2): tải lại lưới và tính lại công đoạn sau khi nộp.
<!-- SECTION:NOTES:END -->
