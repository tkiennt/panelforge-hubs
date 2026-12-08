---
id: TASK-18.2
title: '[Producer] Điều hướng tổng quan studio/series và deep link KPI có lọc sẵn'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-02T19:03:07Z'
updated_date: '2026-12-05T08:59:41Z'
labels:
  - producer
  - fe
  - navigation
dependencies: []
references:
  - panelforge-fe@2581848d
  - panelforge-fe@c02273ec
parent_task_id: TASK-18
priority: medium
type: enhancement
ordinal: 191000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Producer ở trong series hoặc trang studio không có breadcrumb về tổng quan studio; KPI Quá hạn/Sắp đến hạn mở bảng hoặc lịch không lọc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tên studio trên breadcrumb mở tổng quan studio, mũi tên giữ bộ chuyển studio
- [x] #2 buildStudioOverviewUrl / buildSeriesOverviewUrl dùng cho sidebar, nút quay lại, breadcrumb; bộ chuyển series giữ crew và settings
- [x] #3 KPI Quá hạn mở bảng với flags=overdue; Sắp đến hạn và 'chưa đặt ngày' mở /schedule?series=<id>
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE 2581848d và c02273ec trên trungkien, chưa push. KPI Chờ duyệt vẫn mở bảng không lọc vì bảng chưa có bộ lọc chờ duyệt. Test StudioScheduleView 'navigates to production chapter' vẫn mong tab=pipeline trong khi app dùng tab=grid (ghi ở task theo dõi việc còn mở).
<!-- SECTION:FINAL_SUMMARY:END -->
