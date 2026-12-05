---
id: TASK-11.2
title: '[Letterer] lt-01. Điều hướng Letterer + L01 Việc của tôi + L02 Lịch hạn'
status: Done
assignee:
  - '@agy'
created_date: '2026-11-30T09:49:49Z'
updated_date: '2026-12-05T08:55:02Z'
labels:
  - letterer
  - agy
dependencies: []
parent_task_id: TASK-11
ordinal: 249000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
LETTERER_SPEC §2, L01, L02, §6 hàng lt-01. Sidebar 2 cấp + breadcrumb cho LETTERER (thay mục "Chèn chữ & Bóng thoại"), useLettererTodos, LettererStudioOverview, StudioScheduleView readOnly, adapter editionProgress.adapter.ts (rỗng). Giữ test AppShell về phân quyền Artist/Letterer. tsc + eslint, không test.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
30/11 21:53 agy lt-01 xong (8e735bd2, 678b02ea, 867999b1). Nghiệm thu (subagent, tsc/eslint sạch): CHƯA ĐẠT. Nặng: 45 khoá i18n code dùng không có ở vi/en (tên lệch JSON, translate không đọc defaultValue khi có tham số → hiện nguyên khoá); useLettererTodos .catch(() => []) nuốt lỗi; % tiến độ bịa khi adapter null; trạng thái StageTask/Edition tự đặt; link bàn dịch chết. Vừa: nhóm hạn sai §2.3, hiện series/chương không có việc, lỗi một nguồn chặn cả màn, mất lối vào bàn chữ, pageRanges trùng formatPageRange, LettererScheduleView chép EditorScheduleView, as any + localStorage user. Bản sửa .agy-briefs/lt-01-fix.md (15 mục, có script tạm kiểm khoá), hàng đợi 9 sau trn-e-fix3. Vai khác không bị ảnh hưởng.

30/11 23:4x: lt-01-fix (dd7f5efa, 3d77d50e, 93ecedf7): i18n còn 0 khoá thiếu (script kiểm), 9/15 mục đúng; còn: KPI hiện 0 khi nguồn tải/lỗi, đếm ô Assigned là làm được, lịch bỏ lỗi bản dịch, schedule.ts chép trùng bản Producer, query edition chạy cho mọi vai, any + comment, test AppShell luôn đúng; 3 link còn trỏ production (lt-02 xử lý). Gộp thành Bước 0 của lt-02 (.agy-briefs/lt-02-series-screens.md), hàng đợi 11 sau trn-e-fix4. Giữ In Progress tới khi bước 0 đạt.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
lt-01 (agy 8e735bd2, 678b02ea, 867999b1; agy lt-01-fix dd7f5efa, 3d77d50e, 93ecedf7; phần còn lại Claude sửa ở bước 0 của lt-02, 4be0994b): sidebar 2 cấp + breadcrumb Letterer, useLettererTodos (2 query riêng, nhóm hạn §2.3), L01 Việc của tôi (tải/lỗi theo khối, không số bịa), L02 Lịch hạn chỉ xem dùng GanttTimeline dùng chung. Khoá i18n 0 thiếu, tsc/eslint sạch. Test viết ở lượt test một lần Letterer.
<!-- SECTION:FINAL_SUMMARY:END -->
