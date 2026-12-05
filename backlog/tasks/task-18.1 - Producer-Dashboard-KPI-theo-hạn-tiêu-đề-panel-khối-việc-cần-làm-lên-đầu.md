---
id: TASK-18.1
title: '[Producer] Dashboard: KPI theo hạn, tiêu đề panel, khối việc cần làm lên đầu'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-02T19:03:06Z'
updated_date: '2026-12-05T08:59:37Z'
labels:
  - producer
  - fe
  - ui
  - dashboard
dependencies: []
references:
  - panelforge-fe@5d4de19b
  - panelforge-fe@97bf524d
  - panelforge-fe@b2854219
  - panelforge-fe@277ad4a6
  - panelforge-fe@f2158e1a
  - panelforge-fe@1b13dc9f
parent_task_id: TASK-18
priority: high
type: enhancement
ordinal: 192000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 02/12: tổng quan studio/series phải mở đầu bằng việc Producer cần xử lý. Gồm hàng KPI, tiêu đề panel rõ, khối việc cần làm nổi lên đầu, trạng thái rỗng/lỗi dùng chung, màn Nhân sự (quyết định đội, giới hạn tải) và Doanh thu, cùng các lỗi đếm/bố cục phát hiện khi làm.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tổng quan studio và series mở đầu bằng KPI Quá hạn, Chờ duyệt, Sắp đến hạn, Chương đang làm; số chỉ đổi màu khi khác 0 và bấm được
- [x] #2 Tiêu đề panel cỡ lớn hơn, có icon và chip đếm; khối việc cần làm nằm ngay dưới KPI, mỗi việc có mức độ và nút hành động (cam khi hover/focus)
- [x] #3 Trạng thái rỗng và lỗi dùng component chung, giữ nhánh lỗi khi thử lại
- [x] #4 Nhân sự: khối vấn đề đội (trễ, quá tải) mở bảng việc lọc theo người; thanh tải có mốc giới hạn 8
- [x] #5 Sửa đếm trạng thái studio trên mọi chương đang sản xuất và các lỗi bố cục dashboard
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Làm trên panelforge-fe trungkien, chưa push: 5d4de19b (KPI theo hạn, bảng chương có %, 'Chưa đặt hạn'), 97bf524d (Panel có icon/chip/emphasis, NeedsYouPanel mức độ, khối việc cần làm toàn chiều rộng), b2854219 (nút cam theo hover/focus thay vì vị trí), 277ad4a6 (đếm task-grid trên mọi chương, padding, vai Member, nhãn Hôm nay), f2158e1a (trạng thái rỗng/lỗi Lucian #090/#440, sửa đếm ngược khi refetch), 1b13dc9f (quyết định đội, BulletBar giới hạn tải 8, chuyển động Doanh thu). Chưa có UAT của Kiên.
<!-- SECTION:FINAL_SUMMARY:END -->
