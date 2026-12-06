---
id: TASK-51
title: '[Bible] Làm nổi bật số liệu trên dashboard tổng quan'
status: Done
assignee:
  - Codex
created_date: '2026-12-06T08:49:59Z'
updated_date: '2026-12-06T08:55:55Z'
labels:
  - bible
  - fe
dependencies: []
references:
  - TASK-49
  - TASK-50
type: enhancement
ordinal: 365000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đổi dải trạng thái thành các thẻ KPI và sửa trường hợp tổng quan hiển thị 0 dù danh sách có dữ liệu.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tổng số mục và năm số liệu trạng thái nằm ở đầu trang trên cả hai bố cục.
- [x] #2 Số liệu khớp các thẻ mục trong cả React StrictMode và luồng lọc không đổi.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng KpiCard/KpiRow cho tổng số mục và năm trạng thái. Truyền map thay cho iterator để React StrictMode có thể dựng lại số đếm. Kiểm thử StrictMode ở cả hai bố cục và kiểm tra dashboard ở màn rộng/hẹp.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE 2f4d4e46. Tổng quan hiển thị sáu thẻ KPI ở đầu trang, gồm tổng số mục và năm trạng thái. Dùng Map cho dữ liệu đếm để số không về 0 khi React StrictMode render lại. Chromium xác nhận một hàng KPI trên desktop, tự xuống hàng trên mobile, số liệu đúng và mở hồ sơ đúng bản. Module Bible 144 ca, kiểm thử trực tiếp 24 ca, build, typecheck, i18n đều đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
