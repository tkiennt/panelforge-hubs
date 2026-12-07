---
id: TASK-44.5.1
title: '[Bible] Hiện ô việc Bible cho Editor và Producer trong Phân công Tiền kỳ'
status: In Progress
assignee: []
created_date: '2026-12-07T04:48:00Z'
updated_date: '2026-12-07T05:09:10Z'
labels:
  - bible
  - task-board
  - qa
dependencies: []
parent_task_id: TASK-44.5
priority: medium
type: bug
ordinal: 377000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
QA local TASK-44.5, One Piece chương 2, mục QA BWC 2F6B512D. Trong các bước nháp, nộp, trả sửa và nộp lại, /bible/work-cells?mine=false trả ô của mục và một GateBlock của chương cho cả Editor lẫn Producer; readiness cũng trả 1 blocker Bible. Mở Bảng việc series bằng hai vai này chuyển sang Sản xuất chương, tab Phân công của chương Tiền kỳ, nhưng màn không hiển thị thẻ Bible hay GateBlock. Vì vậy Editor có một ô Chờ khóa Canon ở badge và Việc của tôi mà không thể xem hoặc mở từ Bảng việc tương ứng. Producer thấy 1 mục chưa xác nhận ở Tiền kỳ nhưng không có thẻ để mở chương từ Bảng việc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Editor thấy ô Chờ khóa Canon và mở đúng mục/bản từ Bảng việc của chương Tiền kỳ.
- [ ] #2 Producer thấy GateBlock chỉ đọc, số mục chặn khớp Tiền kỳ, và mở đúng chương.
- [ ] #3 Sau khi khóa Canon, ô Chờ khóa và GateBlock của fixture biến mất trên các bề mặt liên quan.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Hiện thẻ Bible chỉ đọc cùng lưới Phân công Tiền kỳ và kiểm tra đích mở, số blocker, dữ liệu sau khóa.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 FE 9d43861e (studio, chưa push): ChapterBibleWorkCards hiện ô việc Bible của chương và GateBlock chỉ đọc phía trên lưới Phân công Tiền kỳ cho Editor (GateBlock mở tab Kịch bản/Bible) và Producer (mở tab Tiền kỳ). Sửa lỗi lint Date.now trong render và test chờ cache cập nhật bất đồng bộ. tsc, eslint và 195 test liên quan qua. Còn lại: đối chiếu bằng trình duyệt trên fixture QA ở trạng thái chờ khóa (AC #1–#3).
<!-- SECTION:NOTES:END -->
