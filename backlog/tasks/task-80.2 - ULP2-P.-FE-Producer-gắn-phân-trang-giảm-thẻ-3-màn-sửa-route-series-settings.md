---
id: TASK-80.2
title: >-
  ULP2-P. [FE] Producer: gắn phân trang, giảm thẻ 3 màn, sửa route series
  settings
status: To Do
assignee: []
created_date: '2026-12-10T18:53:52Z'
labels:
  - ui-loop
  - producer
dependencies: []
parent_task_id: TASK-80
priority: medium
type: enhancement
ordinal: 490000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã merge: vòng 2 (`554f13fb`) và vòng 3 (`6b1f65e7`, gồm sửa màu skeleton dùng chung).

Worktree `panelforge-agent-producer-ui` đang sạch.

Còn lại:
1. Gắn phân trang: chạy lại brief `.agy-briefs/ui-producer-2.md`, đọc diff, kiểm tra rồi merge.
2. Giảm thẻ:
   - Tổng quan Series: từ 16 xuống 9 thẻ.
   - Tổng quan Studio: bỏ lưới thẻ chương.
   - Doanh thu Studio: gỡ 4 thẻ lồng.
3. Route `/series/{id}/settings` đang hiện màn tổng quan, cần sửa.
4. Dọn worktree.
<!-- SECTION:DESCRIPTION:END -->
