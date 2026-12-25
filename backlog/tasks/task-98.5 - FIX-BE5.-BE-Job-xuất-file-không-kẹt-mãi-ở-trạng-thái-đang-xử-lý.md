---
id: TASK-98.5
title: FIX-BE5. [BE] Job xuất file không kẹt mãi ở trạng thái đang xử lý
status: To Do
assignee: []
created_date: '2026-12-25T08:28:29Z'
labels:
  - v3
  - ERR
  - be
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: medium
type: bug
ordinal: 613000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi API tắt giữa lúc xuất file, job giữ trạng thái đang chạy và hàng đợi không lấy lại. Producer thấy "Đang xử lý" mãi mà không huỷ được, vì chỉ huỷ được job đang chờ.

Phát hiện T5.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Job đang chạy khi API khởi động lại được chạy lại hoặc chuyển sang lỗi kèm lý do
- [ ] #2 Job chạy quá thời gian tối đa chuyển sang lỗi
- [ ] #3 Job đang chạy bình thường không bị thu hồi nhầm
- [ ] #4 Producer thấy lý do và xuất lại được
- [ ] #5 Có test cho khởi động lại giữa chừng và quá giờ
<!-- AC:END -->
