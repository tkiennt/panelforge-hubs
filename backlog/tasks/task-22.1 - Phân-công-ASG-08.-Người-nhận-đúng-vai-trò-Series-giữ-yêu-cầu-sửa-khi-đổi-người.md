---
id: TASK-22.1
title: >-
  [Phân công] ASG-08. Người nhận đúng vai trò Series, giữ yêu cầu sửa khi đổi
  người
status: Done
assignee:
  - '@claude'
created_date: '2026-12-02T17:50:49Z'
updated_date: '2026-12-05T09:00:34Z'
labels:
  - assignment
  - bug
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
modified_files:
  - PanelForge_FA26SE251/src/PanelForge.Domain/Entities/Workflow/StageTask.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Domain/Entities/Workflow/ChangeRequest.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/TaskGrid/Commands/AssignStageTaskLots/AssignStageTaskLotsCommand.cs
  - panelforge-fe/src/shared/modals/StartProductionModal.tsx
  - panelforge-fe/src/shared/features/pipeline-board/TaskGridBoard.tsx
  - panelforge-fe/src/shared/features/task-board/TaskAssignForm.tsx
  - panelforge-fe/src/shared/lib/taskGridSelection.ts
parent_task_id: TASK-22
priority: high
type: bug
ordinal: 199000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Rà soát 2026-12-03: modal Bắt đầu sản xuất và TaskGridBoard lấy người nhận theo vai trò Workspace nên hiện người không thuộc Series hoặc sai vai trò (bảng Phân công đã đúng nhờ seriesAssignableMembers). Bảng Phân công đổi người cho ô đang làm mà không hỏi lại. Đổi người cho ô Cần sửa thì yêu cầu sửa vẫn đứng tên người cũ (người mới bấm Đã sửa bị 403) và danh sách panel cần sửa bị xoá. Quyết định C1: yêu cầu sửa và panel cần sửa đi theo người mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Modal Bắt đầu sản xuất và TaskGridBoard chỉ liệt kê người giữ vai trò của Series cho công đoạn đó và Producer của studio
- [x] #2 Chọn nhiều cột khác vai trò trên TaskGridBoard không hiện người không đủ điều kiện cho mọi cột
- [x] #3 Bảng Phân công hỏi xác nhận (nêu tên người đang làm) trước khi đổi người cho ô Đang làm hoặc Cần sửa
- [x] #4 Đổi người cho ô Cần sửa: yêu cầu sửa còn mở chuyển sang người mới, ô giữ trạng thái Cần sửa và danh sách panel cần sửa
- [x] #5 Người mới đóng được yêu cầu sửa đã chuyển; người cũ không còn đóng được
- [x] #6 Có test BE cho chuyển yêu cầu sửa và test FE cho danh sách người nhận
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. BE domain: StageTask.AssignTo giữ FlaggedPanelIds khi giao lại ô đã bắt đầu; ô ReworkRequired giữ trạng thái ReworkRequired (InProgress vẫn về Assigned). ChangeRequest thêm TransferStageTaskTo(responsibleUserId): chỉ cho CR lưới V3, CR Resolved về Open (guard 5a của đề xuất V3).
2. BE AssignStageTaskLotsCommand: sau khi giao, chuyển CR chưa đóng của các ô sang người nhận lô mới. Test unit domain + handler.
3. FE StartProductionModal và TaskGridBoard: danh sách người nhận dùng vai trò Series (seriesAssignableMembers + SeriesMembers), chọn nhiều cột lọc người hợp lệ cho mọi cột.
4. FE TaskAssignForm: khi plan.reassign có ô InProgress/ReworkRequired thì hỏi xác nhận nêu tên người đang làm trước khi gửi confirmStartedWork.
5. Kiểm: dotnet build + test lọc TaskGrid; FE typecheck/eslint/prettier file sửa, vitest hẹp. Commit cục bộ trungkien theo đường dẫn.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-03: test BE TaskGrid/StageTask/ChangeRequest 139/139 qua trên bản HEAD + thay đổi này (thư mục tạm). Working tree BE đang có thay đổi chưa commit của phiên khác ở PipelineStage.cs (Pencil luôn là cổng duyệt) làm ~12 test TaskGridHandlerTests đỏ; không liên quan ASG-08, phiên đó cần cập nhật fixture.

AC5: quyền đóng yêu cầu sửa kiểm ResponsibleUserId, nay chuyển sang người mới; test kiểm ResponsibleUserId, chưa gọi endpoint Resolve. Chưa kiểm trên trình duyệt (API đang chạy giữ bản dll cũ).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE bb13f51a: giao lại ô Cần sửa giữ trạng thái ReworkRequired và FlaggedPanelIds; ChangeRequest.TransferStageTaskTo chuyển yêu cầu chưa đóng sang người nhận mới, yêu cầu Resolved về Open (guard 5a); test Reassign_ReworkCell_KeepsFlaggedPanels_AndMovesOpenChangeRequestsToNewHolder.
FE 666c80fe: modal Gate 1 và TaskGridBoard lấy người nhận theo vai trò Series (seriesAssignableMembers), chọn nhiều công đoạn chỉ hiện người giữ được mọi công đoạn; TaskAssignForm hỏi xác nhận nêu tên người đang làm trước khi đổi người ô Đang làm/Cần sửa, chỉ gửi confirmStartedWork khi có. i18n vi/en. Test: StartProductionModal 12, TaskAssignForm 2, taskGridSelection mới, TaskGridBoard/WorkspaceView/PreProductionTab 48 qua. Commit cục bộ trungkien, chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
