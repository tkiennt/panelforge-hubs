---
id: TASK-11.3
title: '[Letterer] lt-02. Màn series Letterer L03–L08, L13, L14'
status: Done
assignee:
  - '@claude'
created_date: '2026-11-30T09:49:49Z'
updated_date: '2026-12-05T08:55:06Z'
labels:
  - letterer
  - agy
dependencies: []
parent_task_id: TASK-11
ordinal: 250000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
LETTERER_SPEC §3 L03–L08, L13, L14, §6 hàng lt-02. ChapterProductionView vai Letterer (thẻ chương, ChapterStageStepper, 4 tab Đặt chữ/Bản dịch/Kịch bản/Tiến độ), Series Bible chỉ xem, drawer Lịch sử; redirect series/:sid/letterer → production?tab=letter. Phụ thuộc lt-01.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
30/11 23:5x: Claude tự code (agy hết hạn mức). Bước 0 (sửa nốt lt-01) commit 4be0994b: tải/lỗi theo khối ở Việc của tôi, bỏ đếm ô Assigned, lịch báo lỗi bản dịch, schedule.ts một bản (producer re-export), query edition có enabled, kiểu nav, Gantt rounded-sm, test AppShell kiểm nhãn riêng Letterer. tsc + eslint sạch. Phần chính (mục 8–14 của .agy-briefs/lt-02-series-screens.md) giao subagent Claude, Claude nghiệm thu.

01/12 00:2x: phần chính lt-02 do subagent Claude code xong: fc1457e5, 255f95ec, 3edf122d, 64124fce, fad7f4a4 (route production/bible theo vai Letterer, chuyển hướng series/:sid/letterer, L04/L13/L14, L05 + LettererChangeRequestList + phản đối CR, L06 nộp/rút theo trang theo hợp đồng trn-e-fix4, L07, L08, L03 readOnly; dời ChapterCardList/ChapterHistoryDrawer/PipelineTab sang src/shared/features/production, Editor giữ re-export). Theo báo cáo: 347 khoá 0 thiếu, tsc 0, eslint 0 lỗi (3 cảnh báo react-refresh). Đang nghiệm thu (reviewer độc lập, chạy cả test Editor bị dời chỗ).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
lt-02 (Claude tự code khi agy hết hạn mức): bước 0 4be0994b + phần chính fc1457e5, 255f95ec, 3edf122d, 64124fce, fad7f4a4. Route production/bible theo vai Letterer, series/:sid/letterer → production?tab=letter (giữ chapter/page, vai khác không đổi); L04 khung chương + stepper + 4 tab, L13 drawer lịch sử dùng chung, L14; L05 tab Đặt chữ + LettererChangeRequestList + Phản đối CR (lý do bắt buộc, chỉ CR của mình); L06 chỉ ấn bản được giao, nộp/rút theo trang theo hợp đồng trn-e-fix4, 404/409 báo rõ; L07 kịch bản chỉ xem; L08 pipeline chỉ xem; L03 Bible readOnly. Dời ChapterCardList/ChapterHistoryDrawer/PipelineTab sang src/shared/features/production (Editor giữ re-export, prop mới tuỳ chọn). Nghiệm thu (reviewer độc lập): khoá i18n 0 thiếu, tsc 0, eslint 0 lỗi, 6 file test Editor 65/65 — Editor không đổi hành vi. Còn 2 lỗi vừa + 3 nhỏ (lỗi một nguồn che cả màn, ẩn Nộp trang khi ấn bản khác Draft, editions lỗi ẩn thẻ, nhãn phản đối, cấu hình nav chết) và bàn chữ chưa đọc ?page → làm ở bước 0 của lt-03. Phụ thuộc BE trungkien-letterer-api chưa merge (getEditionPages/submit/recall theo trang, C2b).
<!-- SECTION:FINAL_SUMMARY:END -->
