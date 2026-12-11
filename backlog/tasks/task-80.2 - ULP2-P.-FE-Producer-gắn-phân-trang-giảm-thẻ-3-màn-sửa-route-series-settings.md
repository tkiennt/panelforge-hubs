---
id: TASK-80.2
title: >-
  ULP2-P. [FE] Producer: gắn phân trang, giảm thẻ 3 màn, sửa route series
  settings
status: To Do
assignee: []
created_date: '2026-12-10T18:53:52Z'
updated_date: '2026-12-11T04:58:22Z'
labels:
  - ui-loop
  - producer
dependencies: []
parent_task_id: TASK-80
priority: medium
type: enhancement
ordinal: 490000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã merge: vòng 2 (`554f13fb`) và vòng 3 (`6b1f65e7`, gồm sửa màu skeleton dùng chung).

Worktree `panelforge-agent-producer-ui` đang sạch.

Còn lại:
1. Gắn phân trang: chạy lại brief `.agy-briefs/ui-producer-2.md`, đọc diff, kiểm tra rồi merge.
2. Giảm thẻ:
   - Tổng quan Series: từ 16 xuống 9 thẻ.
   - Tổng quan Studio: bỏ lưới thẻ chương.
   - Doanh thu Studio: gỡ 4 thẻ lồng.
3. Route `/series/{id}/settings` đang hiện màn tổng quan, cần sửa.
4. Dọn worktree.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Sau khi dừng, làn Producer làm thêm ở `b05b4c4c` (đã merge vào trungkien, chưa push):
- Bảng điều khiển chi tiết có ô lọc Series áp dụng cho cả 3 tab.
- Doanh thu có phân trang.
- Thanh dưới bỏ các chip mức dùng bị lặp.
47/47 test pass, đã kiểm tra ở 1440 và 375 px.
Khi làm tiếp, đối chiếu lại mục 1 (phân trang) trước khi chạy lại brief `ui-producer-2`.
<!-- SECTION:NOTES:END -->
