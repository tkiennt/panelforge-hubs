---
id: TASK-16.4
title: '[Audit] Xác nhận thay đổi Script, Canon và Crowd'
status: Done
assignee: []
created_date: '2026-12-01T05:51:05Z'
updated_date: '2026-12-05T08:57:39Z'
labels:
  - workflow-audit
  - needs-business-confirmation
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: medium
type: spike
ordinal: 95000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BC-04, BC-05, BC-06. Giữ script Frozen và Crowd exemption hiện hành trong lúc chờ chốt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Chốt script amendment sau Gate 1, yêu cầu lock cho nhóm text, và phạm vi/role quản lý Crowd.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chốt 2026-12-02 · BC-04: không cho sửa kịch bản sau Gate 1; giữ Frozen, không mở luồng tu chỉnh. BC-05: Terminology, StyleRule và PlotFact chỉ cần được định nghĩa cho Gate 1; giữ các yêu cầu Canon Locked hiện hành cho nhóm khác. BC-06: Crowd gắn với mục/đối tượng, không phải thuộc tính của Era. Cùng đối tượng đã là Crowd thì vẫn là Crowd ở mọi Era. Quyền bật/tắt Crowd chưa được xác nhận riêng.

03/12 đối chiếu tài liệu: Master Spec Q19 đã trả lời — chỉ Writer bật/tắt Quần chúng (Crowd). Code lệch: Producer tắt được trong `StartProductionModal.tsx` (`togglingCrowdId`), audit ghi BE cho Writer, Producer và Editor. Việc còn lại là chọn: sửa code theo Q19, hay sửa Q19 cho Producer cũng được tắt.

03/12 Kiên chốt: Writer bật/tắt Quần chúng vì sở hữu nguyên tác (giữ Q19). Đã ghi vào Master Spec khối "Chốt bổ sung 2026-12-03". Việc sửa code tách sang TASK-39.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đủ ba quyết định của AC: BC-04 giữ kịch bản Frozen sau Gate 1; BC-05 nhóm text chỉ cần định nghĩa cho Gate 1; BC-06 Crowd gắn theo đối tượng, và 03/12 chốt chỉ Writer bật/tắt (Q19). Sửa code quyền Crowd ở TASK-39.
<!-- SECTION:FINAL_SUMMARY:END -->
