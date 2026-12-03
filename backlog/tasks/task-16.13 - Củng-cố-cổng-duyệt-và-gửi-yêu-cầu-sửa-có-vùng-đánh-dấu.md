---
id: TASK-16.13
title: Củng cố cổng duyệt và gửi yêu cầu sửa có vùng đánh dấu
status: To Do
assignee: []
created_date: '2026-12-01T05:51:28Z'
updated_date: '2026-12-03T08:38:35Z'
labels:
  - workflow-audit
dependencies:
  - TASK-16.5
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: task
ordinal: 104000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-2.1/3.2/8.5/8.7. IMP-3.3 tùy chọn trong phạm vi cần cho 8.5 và là tiền đề hợp đồng dữ liệu. TASK-12 tiếp tục sở hữu giao diện Editor đang nghiệm thu; TASK-10.9 sở hữu duyệt bản dịch E12.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Hàng chờ Pencil và quyền duyệt theo BC-02; xử lý sửa Original theo BC-03; vùng đánh dấu đi cùng yêu cầu sửa và hiển thị khi mở lại.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-2.1 xong (TaskGridController cho Editor và Producer duyệt/trả sửa/mở lại; một cổng Duyệt trang, 6b55acaf, 67d5fe88). IMP-3.2 làm dở: Letterer bị chặn trên trang đã duyệt tới khi mở lại (đúng BC-03), nhưng Producer sửa trang đã duyệt không bị chặn hay hạ duyệt (`WorkScopeGuard.cs`). IMP-8.5 chưa làm: yêu cầu sửa ấn bản chỉ gửi comment (`ReviewView.tsx:528-531`). IMP-8.7 làm dở: hàng chờ gắn nhãn 'Layout', chưa có loại 'Pencil', `scrollReviewUtils.ts:130` còn regex. BC-02/03 đã chốt (TASK-16.5 Done).
<!-- SECTION:NOTES:END -->
