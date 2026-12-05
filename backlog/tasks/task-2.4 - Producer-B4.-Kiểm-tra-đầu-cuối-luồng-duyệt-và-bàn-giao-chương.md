---
id: TASK-2.4
title: '[Producer] B4. Kiểm tra đầu-cuối luồng duyệt và bàn giao chương'
status: To Do
assignee: []
created_date: '2026-11-29T06:47:31Z'
updated_date: '2026-12-05T08:46:25Z'
labels:
  - producer
  - publisher
  - chapter-handoff
  - e2e
dependencies:
  - TASK-2.1
  - TASK-2.2
  - TASK-2.3
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-2
priority: high
ordinal: 12000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chạy BE + FE local: duyệt hết ô lưới → Chốt chương → Duyệt chương → Bàn giao → Publisher thấy và Phát hành → Reader thấy chương. Báo cáo từng bước đạt/lỗi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có báo cáo từng bước đạt/lỗi trong .agy-out/producer-artist.md
- [ ] #2 Nếu không chạy được môi trường thì ghi rõ chưa kiểm tra tay
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chưa làm: báo cáo agy không có kết quả chạy tay luồng duyệt → bàn giao → Publisher phát hành.

29/11: Kiên tự chạy tay luồng này, không giao agy. Chờ kết quả từng bước đạt/lỗi để ghi vào .agy-out/producer-artist.md rồi mới đóng task.
<!-- SECTION:NOTES:END -->
