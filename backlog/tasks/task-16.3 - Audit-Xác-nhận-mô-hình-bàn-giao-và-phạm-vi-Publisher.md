---
id: TASK-16.3
title: '[Audit] Xác nhận mô hình bàn giao và phạm vi Publisher'
status: Done
assignee: []
created_date: '2026-12-01T05:51:01Z'
updated_date: '2026-12-05T08:57:27Z'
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
ordinal: 94000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BC-10, BC-11. Cần thống nhất bàn giao theo edition hay chương kèm readiness, Original có đi trước hay không, và quyền Publisher theo studio/series hay toàn nền tảng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ghi quyết định áp dụng cho từng ngôn ngữ, chuyển trả và quyền đặt giá/phát hành.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chốt 2026-12-02 · BC-10: bàn giao và trả lại theo từng ấn bản. Bản dịch cần mọi trang được duyệt, Producer chốt ấn bản và Original ChapterApproved; không yêu cầu Original đã bàn giao trước. Trả lại chỉ tác động ấn bản được chọn. BC-11: Publisher được cấp quyền ở cấp Studio, áp dụng cho mọi Series thuộc Studio đó; kiểm tra phạm vi Studio khi nhận/trả bàn giao, đặt giá và phát hành.

03/12 đối chiếu tài liệu: quyết định đã ghi trong khối chốt 2026-12-02 của Master Spec (dòng 70-76). Có thể đóng khi Kiên xác nhận.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BC-10 và BC-11 đã chốt ngày 02/12 và ghi vào Master Spec, khối chốt 2026-12-02. Bàn giao, trả lại, đặt giá và phát hành làm theo từng ấn bản. Bản dịch cần mọi trang được duyệt và chương gốc đạt ChapterApproved, nhưng Original không phải bàn giao trước. Publisher được cấp quyền ở cấp Studio. Kiên đóng ngày 03/12; phần code ở TASK-16.9.
<!-- SECTION:FINAL_SUMMARY:END -->
