---
id: TASK-92.7
title: ERR-07. Tổng hợp báo cáo ERR và đề xuất task sửa để Kiên duyệt
status: In Progress
assignee: []
created_date: '2026-12-14T08:12:23Z'
updated_date: '2026-12-25T08:35:57Z'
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
documentation:
  - docs/audit/err-2026-12/REPORT.md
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
- [x] #2 Đề xuất khuôn lỗi chung BE, mức timeout FE/BE, quy tắc hiển thị lỗi FE
- [ ] #3 Danh sách task sửa dạng Draft, ghi rõ BE/FE/mobile và phụ thuộc
- [ ] #4 Kiên duyệt trước khi các task sửa chuyển sang To Do
- [x] #5 Chỗ đụng tới giao diện được đối chiếu với quyết định RDS (đợt hiện tại không đổi hình)
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Tổng hợp thành docs/audit/err-2026-12/REPORT.md, đề xuất task sửa theo BE, FE, mobile, QA để Kiên duyệt.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25: báo cáo đã viết, nhưng nằm ở docs/audit/err-2026-12/REPORT.md theo đường dẫn được giao, không phải docs/spec/ERR_AUDIT_REPORT.md như #1 ghi; để #1 trống cho tới khi chốt đường dẫn. #3: 20 task đề xuất nằm trong §10 của báo cáo, chưa tạo Draft trong backlog vì được yêu cầu không tự tạo task sửa. #4 chờ Kiên duyệt. Đối chiếu RDS ở §9.

2026-12-25: người dùng duyệt danh sách ngay trong phiên kiểm tra; đã tạo TASK-98 và 98.1 đến 98.20 ở To Do, có phụ thuộc, bỏ bước Draft. #3 để trống vì không qua Draft; #4 để trống tới khi xác nhận người duyệt là Kiên.
<!-- SECTION:NOTES:END -->
