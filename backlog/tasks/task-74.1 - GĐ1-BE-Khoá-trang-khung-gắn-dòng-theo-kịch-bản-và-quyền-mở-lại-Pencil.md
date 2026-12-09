---
id: TASK-74.1
title: GĐ1 [BE] Khoá trang, khung, gắn dòng theo kịch bản và quyền mở lại Pencil
status: Done
assignee:
  - claude-scene-gd1
created_date: '2026-12-09T06:42:35Z'
updated_date: '2026-12-09T08:43:28Z'
labels:
  - script
  - artwork
dependencies: []
modified_files:
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Panels/Common/ScriptLayoutLock.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Panels/Services/PageLayoutReplacer.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/TaskGrid/Commands/RollbackToPencil/RollbackToPencilCommand.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/TaskGrid/Commands/ReopenStageTask/ReopenStageTaskCommand.cs
  - PanelForge_FA26SE251/src/PanelForge.API/Controllers/TaskGridController.cs
  - >-
    PanelForge_FA26SE251/test/PanelForge.UnitTests/Application/Panels/ScriptLayoutLockTests.cs
  - panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx
parent_task_id: TASK-74
priority: high
type: feature
ordinal: 440000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hiện Artist bất kỳ đổi thứ tự/xoá trang, Writer/Producer vẫn gắn dòng sau Gate 1, Artist thêm/bớt khung lệch kịch bản và tự mở lại Pencil Editor đã duyệt. Đổi thứ tự trang làm lệch kế hoạch chia việc theo số trang. Kiên chốt 2026-12-09: sau Gate 1 chỉ vẽ theo kịch bản.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Sau Gate 1 không vai nào thêm, xoá hay đổi thứ tự trang; trước Gate 1 trang chỉ đổi qua lưu kịch bản
- [x] #2 Sau Gate 1 không vai nào gắn, gỡ hay tự động gắn dòng vào khung
- [x] #3 Sau Gate 1 không thêm/xoá khung; dựng lại bố cục phải giữ đúng các khung của kịch bản và dòng đã gắn
- [x] #4 Trước Gate 1 Artist bị chặn mọi thao tác bố cục với cùng một lý do
- [x] #5 Artist rút được Pencil đang chờ duyệt; Pencil đã duyệt chỉ Editor/Producer mở lại, bắt buộc lý do, ghi audit và báo Artist
- [x] #6 Mỗi luật có test; run_module_tests script, artwork, review không thêm lỗi mới
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox: panelforge-agent-scene-gd1 (feature/scene-gd1-*), gộp --no-ff vào trungkien, không push.

1. Thêm helper `Features/Panels/Common/ScriptLayoutLock.cs`: 
   - Sau Gate 1 (chương khác PreProduction): chặn mọi vai, mã `SCRIPT_FROZEN` (409), một lý do chung "kịch bản đã chốt ở Gate 1, trang/khung/dòng gắn khung đi theo kịch bản".
   - Trước Gate 1: vai không phải Writer/Producer (Artist, Editor, Letterer) bị chặn `FORBIDDEN` bằng đúng lý do CreatePanel đang dùng (gom về một hằng).
2. Trang (CreatePage, DeletePage, ReorderPage): chạy helper đầy đủ (sau Gate 1 chặn hết; trước Gate 1 chỉ Writer/Producer).
   Quyết định: không chặn luôn trước Gate 1 vì FE chỉ gọi các endpoint trang từ ArtistDeskView (bị chặn bởi luật Artist), Writer/Producer đổi trang qua ChapterScriptSaver; giữ đường Writer/Producer trước Gate 1 để không phá luật WriterStructureBlocked và test hiện có. Gỡ endpoint thuộc GĐ4.
3. Gắn dòng (AssignPanelScriptLines, AutoAssignScriptLines khi ghi, AssignPanelScene): helper đầy đủ.
4. Khung: CreatePanel/DeletePanel helper đầy đủ. UpdatePanelCoordinates chỉ áp phần trước Gate 1 (sau Gate 1 người giữ Pencil vẫn sửa toạ độ qua WorkScopeGuard layout).
   ReplacePageLayout + ApplyFrameTemplate: trước Gate 1 Artist bị chặn cùng lý do; sau Gate 1 tập PanelNumber mới phải trùng tập khung hiện có (cùng số khung), nếu không trả `SCRIPT_FROZEN`. PageLayoutReplacer ghép khung cũ → mới theo PanelNumber (không theo thứ tự đọc) để dòng/artwork/ghim giữ đúng khung.
5. RollbackToPencil: chỉ Editor/Producer của series (controller đổi RequireWorkspaceRole sang Editor, Producer); Artist nhận FORBIDDEN, hướng dẫn rút bài khi Pencil đang chờ duyệt (WithdrawStageTask). Bắt buộc lý do (đã có), ghi AuditLog `PENCIL_REOPENED`, gửi thông báo cho Artist giữ ô. Logic hạ nguồn giữ nguyên, chỉ đổi "người giữ" từ cmd.UserId sang Artist giữ ô. Không đổi state machine.
6. FE tối thiểu nếu cần: ArtistDeskView nút rút Pencil đã duyệt → ẩn/đổi sang rút bài; kiểm test FE liên quan.
7. Test xUnit mỗi luật; dotnet build; run_module_tests script/artwork/review.

Bổ sung trong lúc làm: ReopenStageTask (Editor/Producer mở lại ô đã duyệt, kể cả Pencil) cũng ghi audit STAGE_TASK_REOPENED để mọi đường mở lại Pencil đều có vết; FE ArtistDeskView gỡ nút 'Sửa lại Pencil' (Artist nay nhận 403).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Commit: BE f7f73a12 (merge vào trungkien e0fb251b); FE 50c2a689 (merge vào trungkien 15392060). Chưa push.

Quyết định endpoint trang trước Gate 1: KHÔNG chặn hẳn. FE chỉ gọi createPage/deletePage/reorderPage từ ArtistDeskView (Artist nay bị chặn trước Gate 1 và mọi vai bị chặn sau Gate 1); Writer/Producer đổi trang qua ChapterScriptSaver. Giữ đường Writer/Producer trước Gate 1 để không phá luật WriterStructureBlocked và test hiện có; gỡ hẳn endpoint nên làm cùng GĐ4.

Mã lỗi: sau Gate 1 = SCRIPT_FROZEN (409) với ScriptLayoutLock.FrozenMessage; trước Gate 1 Artist/Letterer/Editor = FORBIDDEN với ScriptLayoutLock.PreProductionMessage (gom từ lý do CreatePanel). Writer khi tạo trang/khung sau Gate 1 giờ nhận SCRIPT_FROZEN thay CONFLICT. AutoAssign DryRun vẫn chạy. UpdatePanelCoordinates sau Gate 1 vẫn theo WorkScopeGuard layout (người giữ Pencil).

ReplacePageLayout/ApplyFrameTemplate sau Gate 1: tập PanelNumber mới phải trùng tập hiện có; PageLayoutReplacer ghép theo PanelNumber (trước là theo thứ tự đọc), giữ SceneId, nạp dòng trước khi xoá khung (dòng đang theo dõi bị EF gán null). Test FrameTemplate 'ít/nhiều khung hơn' đổi thành test bị từ chối.

RollbackToPencil: controller đổi RequireWorkspaceRole(Artist) → (Editor, Producer); handler kiểm Producer (series/studio) hoặc Editor của series, Artist nhận FORBIDDEN với RollbackToPencilCommandHandler.ArtistMessage. Audit PENCIL_REOPENED (Details = lý do), thông báo ChangesRequested cho Artist giữ ô. State machine không đổi.

Kiểm tra: dotnet build xanh; bộ lọc module script+artwork+review (1349 test) chỉ còn 6 lỗi có sẵn (4 OTP/đăng nhập, 2 Integration Postgres). Kết quả merge trên trungkien: build xanh, 166 test Pages/Panels/TaskGrid/FrameTemplate/ScriptLayoutLock xanh. FE typecheck xanh; ArtistDeskView.test 33/34, lỗi 'renumbers remaining pages immediately after deleting an earlier page' có sẵn trên trungkien (đã chạy đối chứng repo chính). ApiSecurityRatchet báo BibleController.StartBibleDesign mới chưa review — của phiên Bible, không thuộc task này.

Follow-up gợi ý: FE chưa có nút cho Editor/Producer gọi rollback-to-pencil (họ vẫn dùng Mở lại ô); ArtistDeskView vẫn còn nút thêm/xoá trang/khung sẽ nhận lỗi từ BE — nên ẩn theo trạng thái chương ở GĐ3/GĐ4.

2026-12-09 sửa hồi quy: 4 test PageCommentTests (ReworkHandler_*) hỏng sau GĐ1 vì ReopenStageTask nay ghi audit STAGE_TASK_REOPENED qua _db.AuditLogs, mà fixture mock IPanelForgeDbContext của PageCommentTests không dựng AuditLogs (NullReferenceException khi ConvertPageCommentToRework mở lại ô Approved). Không phải lỗi luật khoá: sửa fixture (mock AuditLogs + khẳng định dòng audit). Commit c4e6fbb6, merge vào trungkien 113065bb. PageCommentTests 24/24; bộ lọc review+artwork+PageComments+TaskGrid 1305/1311, chỉ 6 lỗi có sẵn (4 OTP, 2 Postgres). Chưa push.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Khoá bố cục theo kịch bản sau Gate 1 và siết quyền mở lại Pencil.

- `Features/Panels/Common/ScriptLayoutLock.cs`: sau Gate 1 (chương rời PreProduction), không vai nào thêm/xoá/đổi thứ tự trang, thêm/xoá khung hay gắn/gỡ/tự gắn dòng (Scene) → `SCRIPT_FROZEN`. Trước Gate 1, Artist/Letterer/Editor bị chặn mọi thao tác bố cục với cùng một lý do (`FORBIDDEN`). Luật áp vào CreatePage, DeletePage, ReorderPage, CreatePanel, DeletePanel, AssignPanelScriptLines, AutoAssignScriptLines, AssignPanelScene, UpdatePanelCoordinates (chỉ phần trước Gate 1), ReplacePageLayout và ApplyFrameTemplate.
- ReplacePageLayout/ApplyFrameTemplate sau Gate 1 phải giữ đúng tập khung của kịch bản; PageLayoutReplacer ghép theo PanelNumber nên dòng, artwork và ghim ở lại đúng khung.
- RollbackToPencil chỉ cho Editor/Producer; bắt buộc lý do, ghi audit `PENCIL_REOPENED`, báo Artist. Artist chỉ rút bài khi còn chờ duyệt. ReopenStageTask cũng ghi audit `STAGE_TASK_REOPENED`.
- FE: gỡ nút "Sửa lại Pencil" của Artist (BE đã trả 403).

Commit: BE f7f73a12 → trungkien e0fb251b; FE 50c2a689 → trungkien 15392060. Chưa push.
Test: ScriptLayoutLockTests mới (8 test) và cập nhật test TaskGrid/FrameTemplate/WriterPageStructure. Module script/artwork/review chỉ còn 6 lỗi có sẵn. FE typecheck xanh.
<!-- SECTION:FINAL_SUMMARY:END -->
