---
id: TASK-90.28
title: RDS-S4. Kiểm kê class thô theo tần suất làm đầu vào cho bảng ánh xạ
status: Done
assignee: []
created_date: '2026-12-14T07:22:27Z'
updated_date: '2026-12-16T08:43:49Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies:
  - TASK-90.27
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: task
ordinal: 552000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nền đồng bộ, không đổi giao diện. Bảng ánh xạ RDS-07a cần biết mỗi class thô (bg-stone-50, text-orange-700, bg-[#…]…) xuất hiện bao nhiêu lần, ở đâu, và class nào đã trùng đúng giá trị một token v2. Có danh sách này thì khi bản sắc trên Figma xong, chỉ việc điền token đích.

Chưa chạy codemod và chưa đổi class nào: đổi stone-50 sang token v2 gần nhất vẫn làm lệch màu và lệch dark mode, tức là đổi giao diện.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 ui:debt --report sinh bảng class thô theo tần suất, kèm số file và thư mục nhiều nhất
- [x] #2 Đánh dấu class có giá trị trùng đúng một token v2 ở cả sáng và tối
- [x] #3 Bản nháp docs/spec/RDS_TOKEN_MAP.md trong hub có cột class, số lần, token đích để trống chờ bản sắc
- [x] #4 Không sửa file màn nào
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16 đối chiếu (RDS-S6 AC#5): #1 ui:debt --report trong scripts/check-ui-debt.mjs; #2 cột trùng token v2 có trong bảng, kết quả 0 class trùng (RDS-S9 tính lại từ CSS); #3 docs/spec/RDS_TOKEN_MAP.md có cột class, số lần, token đích trống; #4 không sửa file màn.
<!-- SECTION:NOTES:END -->
