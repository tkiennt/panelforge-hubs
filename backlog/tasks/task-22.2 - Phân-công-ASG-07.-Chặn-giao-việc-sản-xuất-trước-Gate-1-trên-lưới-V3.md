---
id: TASK-22.2
title: '[Phân công] ASG-07. Chặn giao việc sản xuất trước Gate 1 trên lưới V3'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-02T17:50:50Z'
updated_date: '2026-12-05T09:00:38Z'
labels:
  - assignment
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
modified_files:
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Assignments/Common/AssignmentRules.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/TaskGrid/Commands/AssignStageTaskLots/AssignStageTaskLotsCommand.cs
  - panelforge-fe/src/shared/features/pipeline-board/TaskGridBoard.tsx
parent_task_id: TASK-22
priority: high
type: bug
ordinal: 198000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan ASG-07 yêu cầu chặn việc sản xuất trước Gate 1 nhưng lưới V3 vẫn giao được lô trên chương chưa bắt đầu sản xuất. Quyết định A10 (2026-12-03): chặn, và không có kế hoạch nháp. Gate 1 là cửa duy nhất để giao việc lần đầu, nên mọi quy tắc chia việc chỉ cần kiểm ở một chỗ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Giao lô trên chương chưa qua Gate 1 trả 409 với lý do chương chưa bắt đầu sản xuất (kể cả dryRun)
- [x] #2 Lưới và bảng Phân công của chương chưa qua Gate 1 chỉ xem, ẩn thao tác giao và hiện gợi ý chờ Bắt đầu sản xuất
- [x] #3 Sau Gate 1 giao lô bình thường
- [x] #4 Có test BE cho cả hai trường hợp
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
BE: AssignmentRules.ProductionNotStartedReason (Status PreProduction → 409), gọi trong AssignStageTaskLotsCommand trước dryRun. Gate 1 (StartChapterProduction) đã lưu InProduction qua FreezeChapterScript trước khi tạo lô nên không bị chặn. FE: TaskGridBoard đọc trạng thái chương, trước Gate 1 tắt quyền Producer/điều phối (sinh ô, giao, đổi người) và hiện gợi ý. Bảng Phân công (TaskBoard) chỉ có ô lưới khi chương đã qua PreProduction (ChapterProductionView chỉ nhúng sau Gate 1) nên không cần sửa.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE 218bc8b6: giao lô trên chương PreProduction trả 409 "Chương chưa qua Gate 1…", kể cả dryRun; fixture TaskGridHandlerTests chạy Gate 1 trước; test AssignLots_BeforeGate1_IsConflict_AndChangesNothing (dryRun true/false). 349/349 test TaskGrid/StartChapterProduction/Assignment/AutoAssign/Automation qua.
FE dc4ada53: TaskGridBoard đọc trạng thái chương; trước Gate 1 ẩn sinh ô, giao, đổi người và hiện gợi ý (vi/en). TaskGridBoard 40/40, WorkspaceView + PreProductionTab qua. Ngoài phạm vi: V2 CreateAssignment/StartAssignment vẫn chưa chặn (lưới V3 đã thay V2). Chưa thử trên trình duyệt. Commit cục bộ trungkien, chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
