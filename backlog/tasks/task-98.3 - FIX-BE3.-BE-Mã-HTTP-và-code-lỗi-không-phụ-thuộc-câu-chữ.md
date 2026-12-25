---
id: TASK-98.3
title: FIX-BE3. [BE] Mã HTTP và code lỗi không phụ thuộc câu chữ
status: To Do
assignee: []
created_date: '2026-12-25T08:26:45Z'
updated_date: '2026-12-25T08:32:53Z'
labels:
  - v3
  - ERR
  - be
milestone: m-0
dependencies:
  - TASK-98.1
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: medium
type: bug
ordinal: 611000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần lớn lỗi 400 và 404 không có code nên giao diện tiếng Anh hiện câu tiếng Việt. 12 chỗ chọn 404 bằng cách dò chữ "không tồn tại" trong câu lỗi, nên sửa câu là đổi mã HTTP. UsersController trả thẳng câu của exception .NET, và vài câu ở Story viết bằng tiếng Anh.

Phát hiện B4, B5, B8, B9. Cần khuôn lỗi của FIX-BE1. Danh sách vị trí ở REPORT.md §3.3.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi lỗi 4xx do controller trả đều có code
- [ ] #2 Không còn chỗ nào chọn mã HTTP theo nội dung câu lỗi
- [ ] #3 Không còn phản hồi nào chứa câu của exception .NET
- [ ] #4 Các câu lỗi tiếng Anh ở Features/Story đã sang tiếng Việt và có code riêng
- [ ] #5 Mã HTTP mà web và mobile đang dựa vào không đổi; có test cho các endpoint từng dò chữ
<!-- AC:END -->
