---
id: TASK-46
title: '[Bible] Cải thiện danh sách và khung xem nhanh Series Bible'
status: Done
assignee:
  - Codex
created_date: '2026-12-06T04:34:16Z'
updated_date: '2026-12-06T04:53:04Z'
labels:
  - bible
  - fe
dependencies: []
type: enhancement
ordinal: 357000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
P1: gom thao tác mở hồ sơ thành một nút, tổ chức lại danh sách và khung xem nhanh, bảo toàn phiên bản và thời kỳ khi mở chi tiết.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mỗi mục được chọn có một nút Mở hồ sơ, danh sách dễ quét và có trạng thái rỗng phù hợp.
- [x] #2 Thông tin khung xem nhanh và hồ sơ mở theo cùng phiên bản, kể cả liên kết tới bản cũ và thời kỳ khác.
- [x] #3 Các thao tác và quyền hiện tại của từng vai vẫn hoạt động.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Gom nút mở hồ sơ vào đầu khung xem nhanh, giữ các thao tác trực tiếp theo vai. Ưu tiên đúng bản theo era/rev, bảo toàn URL và giữ trạng thái xem khi quay lại. Dùng ảnh nhỏ, badge trạng thái và ghi chú thu gọn; áp dụng bố cục chung cho bốn vai và đồng bộ affordance/phiên bản cho Producer. Kiểm thử luồng theo module Bible.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE 0fdddc2f. Màn tổng quan có một nút Mở hồ sơ cho mục đang chọn, danh sách có ảnh thu nhỏ/trạng thái, khung xem nhanh gắn cùng phiên bản với ảnh và ghi chú. Bảo toàn phiên bản cũ từ deep link và thời kỳ đang chọn, kể cả Producer. Các thay đổi điều hướng của SeriesBibleView đã nằm trong commit cục bộ 652c76fb. Chromium dùng dữ liệu mẫu xác nhận desktop, mobile, xem thêm ghi chú và tham số phiên bản. Suite Bible mở rộng 157 ca đạt, các suite bị ảnh hưởng chạy lại sau cùng đạt 92 ca. Build, typecheck và i18n VI/EN đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
