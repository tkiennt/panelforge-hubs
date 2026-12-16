---
id: TASK-90.34
title: >-
  RDS-S10. Gom mã màu trong TS/TSX (biểu đồ, canvas, overlay) về một module đọc
  token
status: To Do
assignee: []
created_date: '2026-12-16T05:52:20Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies:
  - TASK-90.31
parent_task_id: TASK-90
priority: medium
type: chore
ordinal: 566000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khoảng 703 mã hex nằm trong 101 file .ts/.tsx, nhiều nhất ở biểu đồ (Recharts và SVG), overlay và handle của bàn vẽ, bàn chữ. Các chỗ này cần giá trị màu trong JS nên không dùng class được. Gom về một module đọc giá trị token lúc chạy (getComputedStyle trên :root, cập nhật khi đổi data-theme hoặc data-kit) với tên ngữ nghĩa. Màu thuộc dữ liệu truyện (màu bóng thoại, font lettering, ảnh xuất) không thuộc bộ UI và không đổi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có module đọc token màu cho JS, đổi theo data-theme và data-kit, có test
- [ ] #2 Mã hex UI trong biểu đồ, overlay, handle được thay bằng module này; giá trị tính ra như cũ
- [ ] #3 Màu thuộc dữ liệu truyện và ảnh xuất được đánh dấu là ngoại lệ, có danh sách
- [ ] #4 Ảnh chụp biểu đồ Admin, Producer và bàn vẽ trước/sau giống nhau
<!-- AC:END -->
