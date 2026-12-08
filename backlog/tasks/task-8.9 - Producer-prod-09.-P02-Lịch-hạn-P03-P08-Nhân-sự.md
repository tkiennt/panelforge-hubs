---
id: TASK-8.9
title: '[Producer] prod-09. P02 Lịch hạn + P03/P08 Nhân sự'
status: Done
assignee: []
created_date: '2026-11-29T10:25:28Z'
updated_date: '2026-12-05T08:53:37Z'
labels:
  - producer
dependencies: []
references:
  - .agy-briefs/prod-09-schedule-people.md
parent_task_id: TASK-8
ordinal: 270000
---

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
30/11: giao agy run id prod-09 từ 659d1528 (P02 Lịch hạn + GanttTimeline, P03 Nhân sự studio, P08 Nhân sự series + bảng khối lượng theo người từ SeriesDashboardView). Test thu hẹp, -SkipVerify.

Nghiệm thu prod-09 (4d8651f0, d5651364, 023fa7f1): GẦN ĐẠT. Claude chạy eslint + tsc trên file đổi: 0 lỗi. agy báo 31 test đạt. Còn: 74/88 khoá i18n không có trong locales (tiếng Anh hiện chữ Việt), text-[10px]/[11px], class py-0.2, fallback hex trong var(--studio-accent), SeriesCrewView lấy phân công chương đang SX từ Assignment V2 thay vì lưới việc, chữ cứng 'Công đoạn'. Sửa ở bước 0 của prod-10 (đang chạy).
<!-- SECTION:NOTES:END -->
