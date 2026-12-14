---
id: TASK-92.7
title: ERR-07. Tổng hợp báo cáo ERR và đề xuất task sửa để Kiên duyệt
status: To Do
assignee: []
created_date: '2026-12-14T08:12:23Z'
labels:
  - v3
  - ERR
  - docs
milestone: m-0
dependencies:
  - TASK-92.1
  - TASK-92.2
  - TASK-92.3
  - TASK-92.4
  - TASK-92.5
  - TASK-92.6
parent_task_id: TASK-92
priority: medium
type: docs
ordinal: 561000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Gom kết quả ERR-01..06 vào một báo cáo trong hub và tách thành task sửa có thứ tự ưu tiên. Không tạo task sửa ở trạng thái To Do trước khi Kiên duyệt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có docs/spec/ERR_AUDIT_REPORT.md: hiện trạng, bằng chứng, mức độ cho từng vấn đề
- [ ] #2 Đề xuất khuôn lỗi chung BE, mức timeout FE/BE, quy tắc hiển thị lỗi FE
- [ ] #3 Danh sách task sửa dạng Draft, ghi rõ BE/FE/mobile và phụ thuộc
- [ ] #4 Kiên duyệt trước khi các task sửa chuyển sang To Do
- [ ] #5 Chỗ đụng tới giao diện được đối chiếu với quyết định RDS (đợt hiện tại không đổi hình)
<!-- AC:END -->
