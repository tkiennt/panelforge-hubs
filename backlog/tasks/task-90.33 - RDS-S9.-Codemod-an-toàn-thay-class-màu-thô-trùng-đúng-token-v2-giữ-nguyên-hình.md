---
id: TASK-90.33
title: >-
  RDS-S9. Codemod an toàn: thay class màu thô trùng đúng token v2, giữ nguyên
  hình
status: To Do
assignee: []
created_date: '2026-12-16T05:52:19Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies:
  - TASK-90.31
  - TASK-90.29
parent_task_id: TASK-90
priority: high
type: chore
ordinal: 565000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Trên trungkien có 6.782 class palette thô, 730 giá trị tuỳ ý và 703 mã hex trong 398 file; các chỗ này không đổi theo bộ UI. Một phần class thô có giá trị trùng đúng một token v2 ở cả sáng và tối (RDS-S4 đánh dấu). Thay những chỗ này bằng class token thì hình không đổi mà màn bắt đầu đổi theo bộ. Chỗ không trùng đúng để lại cho RDS-08 sau khi có bản sắc v3. Đây là bước đầu của RDS-08 làm sớm, chỉ với ánh xạ chắc chắn.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script codemod đọc danh sách trùng đúng từ RDS_TOKEN_MAP.md hoặc báo cáo ui:debt, không ghi cứng bảng
- [ ] #2 Chỉ thay class có giá trị bằng nhau ở sáng và tối; mọi chỗ khác giữ nguyên
- [ ] #3 Chạy theo thư mục, mỗi thư mục một commit kèm test của thư mục đó xanh
- [ ] #4 Ảnh mốc RDS-S5 không đổi sau mỗi đợt
- [ ] #5 Baseline ui:debt hạ sau mỗi đợt; báo cáo số chỗ đã chuyển và còn lại
<!-- AC:END -->
