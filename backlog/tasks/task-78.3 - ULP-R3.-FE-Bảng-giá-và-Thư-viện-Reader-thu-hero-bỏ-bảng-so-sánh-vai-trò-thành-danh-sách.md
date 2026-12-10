---
id: TASK-78.3
title: >-
  ULP-R3. [FE] Bảng giá và Thư viện Reader: thu hero, bỏ bảng so sánh, vai trò
  thành danh sách
status: To Do
assignee: []
created_date: '2026-12-10T18:21:36Z'
labels:
  - ui-loop
  - agy
  - reader
dependencies:
  - TASK-78.1
parent_task_id: TASK-78
priority: medium
type: enhancement
ordinal: 483000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Thực hiện theo bảng "Đề xuất giảm thẻ" trong `ui-loop-reader.md`, gồm hai dòng Bảng giá và Thư viện. Kiên đã duyệt. Code nằm ở `ReaderPricingView.tsx` và view Thư viện.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Hero Bảng giá cao khoảng 200 px; 3 thẻ gói nằm trên nếp gấp ở 1440 px
- [ ] #2 Bỏ bảng so sánh; Giá mỗi GB đưa vào thẻ gói; chữ Phổ biến chỉ xuất hiện một lần
- [ ] #3 5 thẻ vai trò đổi thành danh sách dòng không viền, Producer đứng đầu; bỏ ô icon màu trước các dòng tính năng
- [ ] #4 Trạng thái rỗng của Thư viện không có khung thẻ, chỉ một dòng chữ và nút Xem truyện
<!-- AC:END -->
