---
id: TASK-98.6
title: FIX-FE1. [FE] Web chỉ kết thúc phiên khi máy chủ thật sự từ chối
status: To Do
assignee: []
created_date: '2026-12-25T08:29:19Z'
labels:
  - v3
  - ERR
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: high
type: bug
ordinal: 614000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã chạy thử: làm mới phiên bị 429 thì web xoá phiên và đưa về trang đăng nhập dù phiên còn hạn; cùng tình huống với 503 thì giữ phiên. Người đang làm việc mất chỗ đang mở. Thông báo hết phiên lại nằm sau lớp mờ của hộp đăng nhập nên gần như không đọc được.

Phát hiện F2, F8. Cách thử ở REPORT.md §8.1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Làm mới phiên bị 429, 5xx, mất mạng hoặc hết giờ thì giữ phiên và ở lại màn đang mở
- [ ] #2 Làm mới phiên bị 401 hoặc 403 thì kết thúc phiên như hiện nay
- [ ] #3 Lý do hết phiên đọc được rõ trong hộp đăng nhập, cả vi và en
- [ ] #4 Có test cho từng mã trả về của lần làm mới phiên
<!-- AC:END -->
