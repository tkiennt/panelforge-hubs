---
id: TASK-45
title: '[Bible] Đồng bộ bố cục hồ sơ thiết kế Series Bible giữa các vai trò'
status: Done
assignee:
  - Codex
created_date: '2026-12-06T04:14:57Z'
updated_date: '2026-12-06T04:29:40Z'
labels:
  - bible
  - fe
dependencies: []
documentation:
  - panelforge-hub/docs/note/plans/02_BIBLE_PLAN.md
modified_files:
  - panelforge-fe/src/shared/features/series-bible/BibleEntityDetailModal.tsx
  - >-
    panelforge-fe/src/shared/features/series-bible/BibleEntityDetailModal.test.tsx
  - panelforge-fe/src/shared/features/series-bible/SeriesBibleView.tsx
  - panelforge-fe/src/shared/features/series-bible/SeriesBibleView.test.tsx
  - panelforge-fe/src/locales/en/bible.json
  - panelforge-fe/src/locales/vi/bible.json
type: enhancement
ordinal: 356000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các vai trò mở cùng một hồ sơ thiết kế nhưng header và cách đọc đặc tả khác nhau. Dùng giao diện hồ sơ Họa sĩ làm mẫu chung cho nhân vật, bối cảnh và đạo cụ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Hồ sơ thiết kế có header trạng thái, thanh tiến độ và bố cục đặc tả, bản vẽ, duyệt thống nhất cho cả năm vai trò.
- [x] #2 Các thao tác theo vai trò, điều hướng phiên bản và hồ sơ thuần văn bản tiếp tục hoạt động.
- [x] #3 Kiểm thử frontend Series Bible và kiểm tra khóa dịch VI/EN.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Đối chiếu route /bible và bố cục hồ sơ của Producer, Writer, Artist, Letterer và Editor.
2. Áp dụng header trạng thái, bối cảnh biến thể và cách đọc ghi chú của Artist cho hồ sơ thiết kế tại component dùng chung. Giữ nguyên phân quyền, điều hướng phiên bản và cách trình bày mục thuần văn bản.
3. Mở rộng kiểm thử hiện có theo năm vai trò, chạy kiểm thử Bible frontend, typecheck và kiểm tra khóa dịch VI/EN.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE 23129783. Thống nhất header, ghi chú và bố cục hồ sơ thiết kế nhân vật, bối cảnh và đạo cụ cho năm vai. Chromium với dữ liệu mẫu xác nhận ba cột cùng tỷ lệ ở 1920 px cho cả năm vai và xếp dọc ở 760 px. Kiểm thử Bible đạt 139 ca trong lần chạy module, ca còn lại đạt khi chạy lại sau khi điều chỉnh thao tác kiểm thử. Suite Editor đạt 9 ca. Vite build, typecheck và kiểm tra khóa dịch VI/EN đều đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
