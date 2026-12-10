---
id: TASK-77.11
title: >-
  [Màn 4 cấp] CUX-11. [FE] Sửa 5 lỗi hiển thị mới sau khi gộp /my-work theo
  chương
status: Done
assignee: []
created_date: '2026-12-10T11:11:50Z'
updated_date: '2026-12-10T11:14:45Z'
labels:
  - fe
  - ui
  - writer
  - artist
  - letterer
dependencies: []
parent_task_id: TASK-77
priority: medium
type: bug
ordinal: 479000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
5 lỗi mới phát sinh sau khi gộp /my-work theo chương (#1, #5, #7, #9, #12): đồng bộ cách ghi trễ hạn giữa Ưu tiên và danh sách, phân biệt trạng thái công đoạn trong dòng gộp, căn thẳng cột hạn, báo quá hạn trên thẻ studio, không lặp ngày và hạn tương đối.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ưu tiên làm ngay và dòng việc dùng cùng cách ghi trễ hạn (Quá hạn N ngày / Hạn hôm nay)
- [x] #2 Mỗi công đoạn trong dòng gộp hiện rõ trạng thái và có lối mở riêng khi khả dụng
- [x] #3 Cột hạn căn thẳng hàng giữa mọi dòng kể cả dòng không có hạn
- [x] #4 Thẻ studio tô đỏ Quá hạn khi ngày hạn đã qua
- [x] #5 Mỗi dòng chỉ hiện một thông tin hạn (không lặp Hạn hôm nay kèm ngày)
<!-- AC:END -->
