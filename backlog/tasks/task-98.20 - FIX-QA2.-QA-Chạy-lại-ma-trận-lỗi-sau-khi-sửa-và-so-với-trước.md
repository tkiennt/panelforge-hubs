---
id: TASK-98.20
title: FIX-QA2. [QA] Chạy lại ma trận lỗi sau khi sửa và so với trước
status: To Do
assignee: []
created_date: '2026-12-25T08:32:13Z'
updated_date: '2026-12-25T08:35:15Z'
labels:
  - v3
  - ERR
  - qa
milestone: m-0
dependencies:
  - TASK-98.1
  - TASK-98.2
  - TASK-98.3
  - TASK-98.4
  - TASK-98.5
  - TASK-98.6
  - TASK-98.7
  - TASK-98.8
  - TASK-98.9
  - TASK-98.10
  - TASK-98.11
  - TASK-98.12
  - TASK-98.13
  - TASK-98.14
  - TASK-98.16
  - TASK-98.17
  - TASK-98.18
  - TASK-98.19
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: medium
type: task
ordinal: 628000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các task FIX sửa cùng một chuỗi: máy chủ, tầng gọi API, câu lỗi, màn hình. Test riêng từng task không cho thấy người dùng cuối thấy gì, nên cần chạy lại cùng ma trận với cùng cách tạo tình huống như FIX-QA1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Chạy lại đủ các ô đã chạy ở FIX-QA1, cùng cách tạo tình huống
- [ ] #2 Bốn lỗi ở REPORT.md §8.1 không còn; lỗi CORS khi 500 thử trên API thật ở VM test
- [ ] #3 REPORT.md có bảng trước và sau kèm ảnh
- [ ] #4 Ô còn hỏng được báo lại kèm đề xuất task
<!-- AC:END -->
