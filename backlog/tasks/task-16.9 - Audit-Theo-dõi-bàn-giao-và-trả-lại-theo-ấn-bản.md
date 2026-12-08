---
id: TASK-16.9
title: '[Audit] Theo dõi bàn giao và trả lại theo ấn bản'
status: Done
assignee: []
created_date: '2026-12-01T05:51:18Z'
updated_date: '2026-12-05T08:58:14Z'
labels:
  - workflow-audit
dependencies:
  - TASK-16.3
  - TASK-16.8
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: task
ordinal: 100000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-6.1/6.2; 6.4/6.5 tùy chọn. TASK-2 phụ trách bàn giao chương hiện có; TASK-10.12 phụ trách điều kiện phát hành. Chờ BC-10/11 trước khi đổi mô hình.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Bàn giao lặp an toàn, kiểm tra revision đã duyệt và Producer nhận lý do khi Publisher trả lại; phủ HP-01–05.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: BC-10/11 đã chốt (TASK-16.3 Done) nên task này không còn chờ. IMP-6.1 chưa làm: `EditionStatus` chưa có trạng thái bàn giao, `ChapterEdition` chưa có trường bàn giao, `PublishEditionCommand.cs:68` vẫn dựa `chapter.IsHandedOff`. IMP-6.2 chưa làm: chưa có lệnh trả lại. IMP-6.4 xong (`PublishEditionByIdCommand.cs:51-58`, `UnscheduleEditionCommand`). IMP-6.5 chưa làm: `ExportJob` chưa có Language.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Bàn giao và trả lại theo ấn bản (IMP-6.1/6.2/6.3). BE `eb13a95e` (merge 178b344a): `ChapterEdition` có thêm HandedOverAt/By, SentBackAt/By, SendBackReason; migration `20261203173000_AddEditionHandover` backfill ấn bản đã duyệt/đã phát hành thuộc chương đã bàn giao. `POST editions/{lang}/hand-over` (Producer, gọi lặp an toàn; bản dịch cần Original ChapterApproved, ấn bản Approved, mọi trang đã duyệt, không lệch nguồn). `POST editions/{lang}/send-back` (Publisher, bắt buộc lý do, báo Producer qua NotificationType.EditionSentBack=38). Phát hành bản dịch kiểm `edition.IsHandedOver`; bàn giao chương đánh dấu luôn ấn bản Original. FE `72b2dc11` (merge 11dfab97): bàn giao theo ngôn ngữ ở PostProductionTab/panel ngôn ngữ, nút Trả lại ở PublisherChapterManageView. Test: EditionHandoverTests (HP-01..05) cùng các lớp liên quan, 445 test BE đạt trên trungkien. Chưa làm IMP-6.5 (tuỳ chọn: ExportJob theo Language).
<!-- SECTION:FINAL_SUMMARY:END -->
