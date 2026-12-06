---
id: TASK-50
title: '[Bible] Tách lưới mục tổng quan khỏi khung chi tiết'
status: Done
assignee:
  - Codex
created_date: '2026-12-06T08:38:56Z'
updated_date: '2026-12-06T08:45:24Z'
labels:
  - bible
  - fe
dependencies: []
references:
  - TASK-49
type: enhancement
ordinal: 364000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn tổng quan chỉ hiển thị danh mục, bộ lọc, số đếm và thẻ mục có trạng thái. Chỉ hiện chi tiết khi người dùng chọn một mục hoặc mở liên kết trực tiếp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Màn tổng quan mặc định không chọn sẵn mục, hiển thị thẻ có tên và trạng thái.
- [x] #2 Chọn một thẻ mở khung chi tiết riêng và có nút quay về danh sách.
- [x] #3 Liên kết trực tiếp, bộ lọc và phiên bản mở từ nút Mở hồ sơ hoạt động như trước.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng lưới thẻ chung với tên, ảnh thu nhỏ và nhãn trạng thái. Chỉ hiển thị chi tiết theo tham số entry; nút trở về giữ danh mục/tìm kiếm/bộ lọc. Giữ đúng era/rev và nút Mở hồ sơ trong trang chi tiết. Kiểm thử Producer và màn dùng chung.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE 09ef7fd2. Producer và màn của các vai còn lại mặc định dùng lưới thẻ có trạng thái, chỉ hiển thị chi tiết khi chọn mục hoặc mở liên kết trực tiếp. Trở lại danh sách giữ tìm kiếm, danh mục và bộ lọc. Mở hồ sơ đúng phiên bản. Module Bible 144 ca, kiểm thử trực tiếp 54 ca, Chromium desktop/mobile và bàn phím, build, typecheck và i18n đều đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
