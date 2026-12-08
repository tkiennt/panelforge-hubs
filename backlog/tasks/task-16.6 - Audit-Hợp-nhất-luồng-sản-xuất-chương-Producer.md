---
id: TASK-16.6
title: '[Audit] Hợp nhất luồng sản xuất chương Producer'
status: Done
assignee: []
created_date: '2026-12-01T05:51:11Z'
updated_date: '2026-12-07T04:30:38Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: task
ordinal: 97000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-8.2/8.8, phần tùy chọn 8.4/8.9. TASK-8.1/8.2/8.3/8.5 là nền đã xong. Phạm vi còn lại là hội tụ màn hình và đồng bộ dữ liệu, phối hợp TASK-10.8 cho quota.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Readiness do API quyết định; còn một nơi bắt đầu sản xuất và bàn giao; cache readiness, grid, edition được làm mới sau mutation.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-8.2 làm dở — `chapters`/`workspace` đã chuyển hướng về `production` (routes.tsx:1046-1056), đã bỏ ProducerChapterManagementView (3f7c3918). Còn: `PreProductionTab.tsx:208-209` tự tính khi server không trả `canStartProduction`; modal Bắt đầu sản xuất mở từ 3 nơi (PreProductionTab, WorkspaceView, ScriptReviewView). IMP-8.8 làm dở: duyệt và bàn giao ở `PostProductionTab.tsx:89-93` chưa làm mới `['chapter-editions',id]`, `['letterer-edition-tasks']`.

03/12: đã merge vào FE trungkien (1b797a14).

07/12 kiểm tra lại trên studio: Tiền sản xuất lấy canStartProduction từ API. StartProductionModal và PostProductionTab là hai điểm vào tương ứng cho bắt đầu và bàn giao. Sau mutation, invalidateChapterProduction làm mới readiness, task grid và ấn bản. 26 ca Producer chapter, handover và cache đạt.
<!-- SECTION:NOTES:END -->
