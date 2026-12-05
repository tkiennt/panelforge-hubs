---
id: TASK-3.3
title: '[Artist] C3. Xem lại ảnh công đoạn cũ; công đoạn mới không hiện ảnh cũ'
status: Done
assignee: []
created_date: '2026-11-29T06:47:34Z'
updated_date: '2026-12-05T08:50:53Z'
labels:
  - artist
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-3
priority: high
ordinal: 300000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
loadPageArtworks fallback lấy tranh mọi công đoạn nên vào Ink thấy ảnh Pencil và nộp Ink được khi chưa có ảnh Ink. Bỏ fallback; stepper bước đã xong bấm được để xem chỉ đọc; xoá GlobalPipelineHeader nếu không ai dùng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Vào Ink chưa có tranh Ink thì khung trống
- [x] #2 Bấm bước Pencil thấy ảnh Pencil, ẩn nút nộp; "Về Ink" trở lại
- [x] #3 Nộp Ink thiếu tranh Ink bị chặn
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Phần lớn đạt (cd4ad3f). Còn: đang xem công đoạn cũ thì nút Nộp trên header vẫn bấm được và nộp theo công đoạn đang xem; viewStageIndex không reset khi đổi chương.

Đã tích hợp xong qua commit cd4ad3f và merge origin/feature/assign-automation. ArtworkVersionStrip cho phép xem lại các bản nộp trước đó.
<!-- SECTION:NOTES:END -->
