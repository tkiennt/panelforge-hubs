---
id: TASK-56.5
title: >-
  [Bản dịch] MLE-05. [QA] Nghiệm thu một chương phát hành ba ngôn ngữ dịch song
  song
status: To Do
assignee: []
created_date: '2026-12-07T06:22:01Z'
labels:
  - translation
  - qa
dependencies:
  - TASK-56.1
  - TASK-56.2
  - TASK-56.3
  - TASK-56.4
parent_task_id: TASK-56
priority: medium
type: task
ordinal: 394000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cần xác nhận trên app local với Postgres rằng các ấn bản của nhiều ngôn ngữ chạy song song mà không ảnh hưởng nhau, từ lúc Producer tạo ấn bản tới lúc Reader đọc. Chạy sau khi MLE-01 đến MLE-04 xong.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Một chương có 3 ngôn ngữ dịch được Producer mở trong một lần, giao 3 người dịch khác nhau
- [ ] #2 Một ngôn ngữ bị Editor trả sửa và một ngôn ngữ bị Producer mở lại trong khi ngôn ngữ còn lại vẫn đi tiếp tới phát hành
- [ ] #3 Dịch máy cho từng ngôn ngữ trừ quota đúng đơn vị, ghi đúng provider
- [ ] #4 Reader mua một ngôn ngữ chỉ đọc được ngôn ngữ đó trên cả web và mobile
- [ ] #5 Kết quả chạy và lỗi tìm thấy ghi vào task; lỗi tách thành task con riêng
<!-- AC:END -->
