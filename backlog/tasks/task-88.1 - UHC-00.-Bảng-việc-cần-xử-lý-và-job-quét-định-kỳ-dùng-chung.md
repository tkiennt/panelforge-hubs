---
id: TASK-88.1
title: UHC-00. Bảng việc cần xử lý và job quét định kỳ dùng chung
status: To Do
assignee: []
created_date: '2026-12-14T07:09:32Z'
labels:
  - v3
  - UHC
  - be
  - db
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
parent_task_id: TASK-88
priority: high
type: feature
ordinal: 511000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nhắc việc hiện nay (SendAssignmentReminders, chạy 15 phút) chống gửi trùng bằng so nguyên văn nội dung thông báo, mỗi sự việc chỉ báo quá hạn một lần, có hai khoá cấu hình lệch nhau và chạy nhiều instance sẽ gửi trùng. Các nhóm UHC-01..04 cần một nền chung: một bản ghi cho mỗi tình huống (có nhắc lại, leo thang, đánh dấu đã xử lý) và một job quét. Nguyên tắc: job chỉ thêm hoặc đóng bản ghi tình huống, không đổi dữ liệu nghiệp vụ. Chi tiết plan 31 §2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mỗi tình huống đang mở chỉ có một bản ghi, kể cả khi job chạy song song
- [ ] #2 Bản ghi có mốc phát hiện, lần báo gần nhất, số lần báo, người và cách xử lý
- [ ] #3 Khi điều kiện hết, bản ghi tự đóng mà không đổi dữ liệu nghiệp vụ
- [ ] #4 Nhắc việc hiện có (phiếu sửa, lô quá hạn, ô bị ngâm) chuyển sang nền mới, không mất loại nhắc nào
- [ ] #5 Cấu hình ngưỡng nằm một chỗ, bỏ cặp khoá lệch nhau
- [ ] #6 Migration chỉ chạy khi Kiên cho phép; có test cho chống trùng và tự đóng
<!-- AC:END -->
