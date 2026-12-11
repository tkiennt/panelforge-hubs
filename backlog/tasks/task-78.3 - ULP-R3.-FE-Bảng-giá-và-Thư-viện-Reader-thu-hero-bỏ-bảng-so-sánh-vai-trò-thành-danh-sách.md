---
id: TASK-78.3
title: >-
  ULP-R3. [FE] Bảng giá và Thư viện Reader: thu hero, bỏ bảng so sánh, vai trò
  thành danh sách
status: Done
assignee: []
created_date: '2026-12-10T18:21:36Z'
updated_date: '2026-12-11T07:05:25Z'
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
- [x] #1 Hero Bảng giá cao khoảng 200 px; 3 thẻ gói nằm trên nếp gấp ở 1440 px
- [x] #2 Bỏ bảng so sánh; Giá mỗi GB đưa vào thẻ gói; chữ Phổ biến chỉ xuất hiện một lần
- [x] #3 5 thẻ vai trò đổi thành danh sách dòng không viền, Producer đứng đầu; bỏ ô icon màu trước các dòng tính năng
- [x] #4 Trạng thái rỗng của Thư viện không có khung thẻ, chỉ một dòng chữ và nút Xem truyện
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 lane-reader: làm xong trên `feature/ui-reader-fe` (`46a3ef9b`), CHƯA merge. Hero → PageHeader, 3 gói trên nếp gấp ở 1440; bỏ bảng so sánh và CSS lucian-217; 'Phổ biến' 1 lần; dòng tính năng không icon; 5 vai trò thành dòng, Producer đầu; Thư viện rỗng 1 dòng + 'Xem truyện', phân trang 24 bìa. Báo cáo: ui-loop-reader.md Vòng 4.

2026-12-11 đã merge vào trungkien tại `2e96d9c3`. Xoá `lucian-217-plan-compare.css` (không còn import).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Bảng giá: hero thành PageHeader, 3 gói trên nếp gấp ở 1440, bỏ bảng so sánh, 'Phổ biến' một lần, dòng tính năng không icon, vai trò thành danh sách dòng (Producer đầu). Thư viện: rỗng còn một dòng + 'Xem truyện', phân trang 24 bìa. Merge `2e96d9c3`.
<!-- SECTION:FINAL_SUMMARY:END -->
