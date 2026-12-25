---
id: TASK-98.17
title: FIX-MO2. [MO] App chờ đủ lâu và nói rõ khi thao tác ghi hết giờ
status: To Do
assignee: []
created_date: '2026-12-25T08:31:33Z'
updated_date: '2026-12-25T08:34:30Z'
labels:
  - v3
  - ERR
  - mobile
milestone: m-0
dependencies:
  - TASK-98.4
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: medium
type: bug
ordinal: 625000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
App chỉ chờ nhận 15 giây, thấp hơn thời gian một truy vấn ở máy chủ. App báo hết giờ khi máy chủ còn chạy; với thao tác ghi, việc có thể đã xong và người dùng bấm lại lần nữa. App cũng chưa giới hạn thời gian gửi.

Phát hiện T2. Lấy mức theo FIX-BE4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Thời gian chờ nhận không thấp hơn giới hạn request của máy chủ
- [ ] #2 Có giới hạn thời gian gửi và câu báo cho trường hợp này
- [ ] #3 Thao tác ghi hết giờ thì câu báo nhắc kiểm tra kết quả trước khi làm lại
- [ ] #4 Mở khoá chương và thanh toán hết giờ rồi bấm lại không bị tính hai lần
- [ ] #5 Có test cho hết giờ khi gửi, khi nhận và khi ghi
<!-- AC:END -->
