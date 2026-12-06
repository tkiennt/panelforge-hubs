---
id: TASK-47
title: '[Bible] Bộ lọc nhanh tổng quan theo vai trò'
status: Done
assignee:
  - Codex
created_date: '2026-12-06T05:09:06Z'
updated_date: '2026-12-06T05:19:15Z'
labels:
  - bible
  - fe
dependencies: []
references:
  - TASK-46
  - TASK-44
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
type: enhancement
ordinal: 359000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
P2 cho màn tổng quan Series Bible. Cho phép lọc nhanh theo vai bằng hàng chờ Bible và dữ liệu mục đã tải, đồng thời mở chính xác hồ sơ từ khung xem nhanh.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mỗi vai thấy bộ lọc phù hợp và số mục khớp theo danh mục, kết hợp được với tìm kiếm.
- [x] #2 Một mục thuộc nhiều thời kỳ xuất hiện đúng trong từng bộ lọc và ưu tiên phiên bản khớp hàng chờ khi chưa chọn bản cụ thể.
- [x] #3 Giữ một nút Mở hồ sơ và giữ chính xác thời kỳ, phiên bản đã chọn khi mục vẫn còn khớp bộ lọc.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng FilterChips ngay phía dưới tab loại. Lấy Cần vẽ/Cần vẽ lại và Chờ duyệt từ design-queue; dùng IsStub cho Biên kịch, bản Canon hiệu lực cho Letterer và waitingChapterNumbers cho Producer. Kết hợp bộ lọc với tìm kiếm, lưu bộ lọc trên URL, giữ phiên bản đã chọn nếu mục còn phù hợp và ưu tiên đúng bản hàng chờ khi chưa chọn. Mở rộng ca kiểm thử tổng quan và chạy module Bible.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE 0edbe995. Thêm bộ lọc nhanh theo vai và số mục theo danh mục/tìm kiếm, tái sử dụng design queue cùng cờ IsStub và Canon hiệu lực. Giữ một nút Mở hồ sơ, ưu tiên bản trong hàng chờ khi chưa ghim và giữ đúng thời kỳ/phiên bản đang chọn khi lọc. Module Bible 142 ca, suite tổng quan 23 ca đều đạt (có trùng suite Producer). Chromium ở 390 px xác nhận lọc Artist theo hai trạng thái và chuyển đúng revision. Build, typecheck và i18n VI/EN đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
