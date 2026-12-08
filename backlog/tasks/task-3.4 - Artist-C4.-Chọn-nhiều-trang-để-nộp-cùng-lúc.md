---
id: TASK-3.4
title: '[Artist] C4. Chọn nhiều trang để nộp cùng lúc'
status: Done
assignee: []
created_date: '2026-11-29T06:47:35Z'
updated_date: '2026-12-05T08:50:58Z'
labels:
  - artist
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-3
priority: medium
ordinal: 299000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
handleSubmitStage chỉ nộp trang đang mở dù BE nhận danh sách. Có ≥2 ô nộp được thì mở Modal chọn trang (checkbox, khoá trang chưa đủ điều kiện), gọi submitStageTasks một lần.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 3 trang, 2 đủ điều kiện: chỉ tích được 2, gọi submitStageTasks đúng 2 id
- [x] #2 Chỉ 1 ô thì nộp ngay, không mở modal
- [x] #3 Lỗi nhiều dòng từ BE hiện nguyên văn
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Có modal (6084a2b) nhưng thiếu: mặc định tích hết thay vì chỉ trang đang mở; không kiểm tra từng trang phía client, không khoá trang chưa đủ điều kiện, bỏ qua kiểm tra lệch khung C1 với trang khác; badge hiện mã trạng thái tiếng Anh thô; lỗi startStageTask bị nuốt.

Đã hoàn thành qua commit 6084a2b8 (hỗ trợ nộp nhiều trang cùng lúc ở Artist Desk).
<!-- SECTION:NOTES:END -->
