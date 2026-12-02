---
id: TASK-22.4
title: >-
  ASG-10. Lưu kế hoạch chia việc của chương và tự giao công đoạn sau theo kế
  hoạch
status: To Do
assignee: []
created_date: '2026-12-02T17:50:51Z'
labels:
  - assignment
  - automation
dependencies:
  - TASK-22.3
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
parent_task_id: TASK-22
priority: medium
type: feature
ordinal: 135000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi Gate 1 chỉ giao công đoạn đầu, R1 tự giao công đoạn sau theo cài đặt chung của Studio (KeepPageOwner hoặc BalanceOnly), không biết chương được chia theo mode nào, nên mode Theo công đoạn bị chia lại sai. Quyết định A1 (2026-12-03): mode và cách chia đặt mặc định ở Series, từng chương được đổi. Cần ASG-09 xong trước (cấu trúc kế hoạch theo công đoạn).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Series có mode và cách chia mặc định; Gate 1 điền sẵn từ Series và cho chương đổi
- [ ] #2 Kế hoạch chia việc được lưu cùng chương khi qua Gate 1
- [ ] #3 R1 giao công đoạn sau đúng người theo kế hoạch của chương ở cả mode Theo trang và Theo công đoạn
- [ ] #4 Chương không có kế hoạch vẫn chạy R1 theo cài đặt Studio như cũ
- [ ] #5 Có test BE cho R1 theo từng mode
<!-- AC:END -->
