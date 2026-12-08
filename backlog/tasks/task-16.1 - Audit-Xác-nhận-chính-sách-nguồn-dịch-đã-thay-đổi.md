---
id: TASK-16.1
title: '[Audit] Xác nhận chính sách nguồn dịch đã thay đổi'
status: Done
assignee: []
created_date: '2026-12-01T05:50:54Z'
updated_date: '2026-12-05T08:57:10Z'
labels:
  - workflow-audit
  - needs-business-confirmation
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: spike
ordinal: 92000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BC-01. TASK-10.1 ngày 01/12: stale chỉ cảnh báo. Audit đề xuất chặn duyệt/bàn giao. Mốc mở edition theo Pencil vẫn là baseline đã chốt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ghi quyết định stale áp dụng cho nộp, duyệt và bàn giao vào nhật ký BR-34, rồi đồng bộ các task TRN.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chốt 2026-12-02 · BC-01: Đổi bóng thoại Original thông thường chỉ cảnh báo, không chặn nộp/duyệt/bàn giao bản dịch. ReopenChapter đánh dấu ấn bản cần soát thì vẫn cho sửa/nộp, nhưng phải soát và duyệt lại trước bàn giao. Nếu sửa chính nội dung bản dịch, phiên bản mới phải được duyệt lại.

03/12 đối chiếu tài liệu: quyết định đã ghi trong khối chốt 2026-12-02 của Master Spec (dòng 70-76, có tham chiếu TASK-16.1-16.5). Có thể đóng khi Kiên xác nhận.

03/12 sửa ghi chú trước: khối chốt 2026-12-02 của Master Spec KHÔNG có BC-01. Đã ghi BC-01 vào khối "Chốt bổ sung 2026-12-03" và thêm ghi chú đồng bộ vào TASK-10, 10.6, 10.7 (dòng mô tả/kế hoạch cũ còn nói Stale chặn nộp/duyệt). TASK-10.13 đã đúng baseline. Code đã theo BC-01 (BE 8332557d, FE fd7eee02). AC#1 coi như đủ, chờ Kiên đóng.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BC-01 đã chốt và ghi vào Master Spec, khối "Chốt bổ sung 2026-12-03". Nguồn Original đổi chỉ cảnh báo, không chặn nộp, duyệt hay bàn giao bản dịch. ReopenChapter buộc soát và duyệt lại trước bàn giao. Sửa nội dung bản dịch đã duyệt thì phải duyệt lại. Đã thêm ghi chú đồng bộ vào TASK-10, 10.6 và 10.7; TASK-10.13 đã đúng sẵn. Code đã theo chính sách này (BE 8332557d, FE fd7eee02). Kiên đóng ngày 03/12.
<!-- SECTION:FINAL_SUMMARY:END -->
