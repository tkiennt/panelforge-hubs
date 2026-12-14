---
id: TASK-89.7
title: >-
  STY-07. AI đối chiếu kịch bản mới với các chương trước, Writer đánh dấu được
  "cố ý"
status: To Do
assignee: []
created_date: '2026-12-14T07:10:52Z'
labels:
  - v3
  - STY
  - be
  - ai
  - fe
milestone: m-0
dependencies:
  - TASK-91
  - TASK-89.2
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-89
priority: medium
type: feature
ordinal: 523000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
AI kiểm nhất quán hiện chỉ thấy Bible và kịch bản chương đang viết, bằng chứng bắt buộc trích Bible; nó không phát hiện được mâu thuẫn với điều đã xảy ra ở chương trước. Spec Q56(6) đang chốt "chỉ đối chiếu Bible", cần Q62 đổi. Writer cũng chưa được tự đánh dấu một phát hiện là cố ý (chỉ Producer và Editor triage). Thiết kế ở plan 32 §4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writer, Editor, Producer chạy được kiểm mạch truyện bằng AI độc lập với luồng viết
- [ ] #2 AI nhận tóm tắt chương trước, dòng chương trước có chung thực thể, tuyến đang mở và dữ kiện nhân vật, có trần token và tính vào hạn mức AI
- [ ] #3 Phát hiện có thể dẫn chứng bằng dòng của chương trước; trích không khớp nguyên văn bị loại
- [ ] #4 Gợi ý sửa vẫn là đề xuất chờ Writer chấp nhận
- [ ] #5 Writer đánh dấu được phát hiện cốt truyện là cố ý
- [ ] #6 Bộ đánh giá offline ContinuityEval có thêm ca đối chiếu chương trước
- [ ] #7 Q62 đã ghi vào spec trước khi code
<!-- AC:END -->
