---
id: TASK-49
title: '[Bible] Hiển thị trạng thái trên tổng quan Series Bible'
status: Done
assignee:
  - Codex
created_date: '2026-12-06T08:29:50Z'
updated_date: '2026-12-06T08:38:01Z'
labels:
  - bible
  - fe
dependencies: []
references:
  - TASK-47
  - TASK-48
type: enhancement
ordinal: 363000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cho thấy tình trạng toàn series cùng trạng thái của từng mục và phiên bản đang xem, áp dụng màn Producer và các vai còn lại.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tổng quan có số mục theo trạng thái trên toàn series và chỉ rõ một mục có thể có nhiều trạng thái.
- [x] #2 Danh sách hiển thị trạng thái dễ quét và khung xem nhanh dùng trạng thái của phiên bản đang chọn.
- [x] #3 Bộ lọc, quyền và nút Mở hồ sơ vẫn hoạt động đúng.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Thêm dải đếm trạng thái toàn series và nhãn dùng chung cho từng mục/bản đang xem. Tổng hợp theo mục từ revision hiệu lực, pending và design queue; mỗi mục đếm một lần mỗi trạng thái, cho phép xuất hiện ở nhiều trạng thái. Giữ bộ lọc theo vai, tìm kiếm và mở hồ sơ. Kiểm thử hai màn tổng quan và module Bible.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE 2128a8f9. Dải trạng thái toàn series và nhãn trên từng hàng/phiên bản dùng chung cho Producer và các vai sáng tác. Số đếm dựa trên revision hiệu lực, pending và design queue; mỗi mục tính một lần trong từng trạng thái. Giữ bộ lọc, quyền và một nút Mở hồ sơ đúng phiên bản. Module Bible 144 ca và kiểm thử trực tiếp 54 ca đạt (có trùng suite), Chromium Producer ở 390 px, build, typecheck, i18n đều đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
