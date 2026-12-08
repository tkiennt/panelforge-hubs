---
id: TASK-63.1
title: >-
  [Bảo mật] Mở rộng ratchet IDOR: {id}, nhiều id trên route, lọc Status thành
  viên
status: Done
assignee:
  - '@claude'
created_date: '2026-12-08T10:26:23Z'
updated_date: '2026-12-08T10:41:55Z'
labels:
  - security
  - be
  - test
dependencies: []
modified_files:
  - >-
    PanelForge_FA26SE251/test/PanelForge.UnitTests/API/ApiSecurityRatchetTests.cs
parent_task_id: TASK-63
priority: high
type: task
ordinal: 422000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Việc còn lại mục 6 của TASK-63: ratchet ApiSecurityRatchetTests chưa bắt được loại IDOR vừa sửa (route {id}, id thứ hai trên route, handler đọc WorkspaceMembers không lọc Status). Làm trong worktree ratchet, merge local vào trungkien, không push, không đổi hành vi endpoint.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Test mới xanh trên code hiện tại
- [x] #2 Mỗi dòng allow-list có lý do đã rà
- [x] #3 Gỡ bộ lọc Active ở RevokeWorkspaceSessionCommand làm test đỏ (mutation check)
- [x] #4 Chỉ chạy test API/ratchet, không full test
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE 6129d4da (merge 0b20605f vào trungkien, chưa push). Thêm 5 test vào ApiSecurityRatchetTests:
- GenericIdEndpointsWithoutWorkspaceRole: endpoint có id route bất kỳ ({id}, {runId}, {userId}...) chỉ [Authorize] → 19 dòng đã rà (Users self/Admin, Notifications lọc UserId, Workspaces kiểm Owner/IsMemberAsync...).
- SystemRoleIdEndpoints: endpoint theo id chỉ khoá vai hệ thống khác Admin → hiện rỗng (Publisher đã có [RequireStudioPublisher] cấp class).
- MultiIdEndpoints: endpoint có ≥2 id trên route (RequireWorkspaceRole chỉ kiểm 1 id) → 122 dòng, mỗi dòng ghi cách handler ràng id còn lại.
- WorkspaceRoleFilter_IdParamMeansWorkspace: {id} dưới [RequireWorkspaceRole] phải là workspaceId (route api/workspaces/{id}).
- WorkspaceMemberReads_FilterStatusOrAreReviewed: quét nguồn Application/API/Infrastructure/Services, câu lệnh .WorkspaceMembers không nhắc Status → 28 file đã rà. Mutation check: gỡ lọc Active ở RevokeWorkspaceSessionCommand → test đỏ đúng file.
Kiểm chứng: test PanelForge.UnitTests.API 150/150 xanh; ratchet 9/9 xanh trên trungkien sau merge.

Lỗ hổng mới tìm ra khi rà (đánh dấu "CÒN MỞ" trong allow-list, CHƯA sửa vì đổi hành vi, chờ Kiên):
1. TRUNG BÌNH — BibleController GetConceptComments / ReplyConceptComment / ResolveConceptComment: handler kiểm entryId thuộc series nhưng lọc bình luận chỉ theo revisionId → thành viên series A đọc/trả lời/đánh dấu xong bình luận concept của series B (cần biết revisionId). Sửa: ràng revision vào entry (BibleEntryRevisions.Any(r.Id == revisionId && r.BibleEntryId == entryId)).
2. TRUNG BÌNH — SessionPolicy.ForUserAsync lấy mọi hàng WorkspaceMembers của user, kể cả Pending: Producer mời email bất kỳ là áp hạn phiên/idle/số thiết bị của studio lên người đó. Sửa: lọc Status == Active.
3. THẤP — ScriptLinesController.Create nhánh replay clientLineId không kiểm Scene thuộc chapterId → đọc được dòng thoại của scene chương khác (cần biết sceneId + lineId).
4. THẤP — GetWorkspaceUsageQuery đếm phiên của người chỉ mới được mời; ChapterReviewRules.MemberIdsAsync gửi thông báo chương cho người Pending; GetLandingContextQuery tính lời mời Pending như studio đã tham gia.
Sửa xong thì cập nhật lý do (multi-id) hoặc xoá dòng (member reads) tương ứng.

08/12 Kiên duyệt sửa 2 lỗ TRUNG BÌNH: BE 74b310c3 (merge aca3fc1e vào trungkien, chưa push).
- Bình luận concept (Get/Reply/Resolve): entry phải chứa revisionId trên route (e.Revisions.Any), nếu không 404.
- SessionPolicy.ForUserAsync chỉ tính membership Status == Active; lời mời Pending/Rejected không áp hạn phiên.
- Test mới: ConceptCommentScopeTests (4), SessionPolicyTests.PendingOrRejectedInvitation_DoesNotImposeTheStudioPolicy; cả 4 test chặn đỏ khi gỡ bản sửa. Ratchet: đổi lý do 3 dòng Bible, bỏ dòng SessionPolicy.
- Test liên quan (Bible, Auth, SessionPolicy, ratchet) xanh. Lỗi có sẵn, không liên quan: SeriesQueryAuthorizationTests.GetSeriesById_WhenUserIsSeriesMember (NullReference, đỏ cả trước bản sửa) và test Integration Postgres (sai mật khẩu postgres ở máy này).
Còn mở (thấp, chưa sửa): ScriptLines Create nhánh replay; GetWorkspaceUsage, ChapterReviewRules.MemberIdsAsync, GetLandingContext tính người Pending.

08/12 Kiên duyệt sửa nốt các lỗ THẤP: BE 8ac23f79 (merge f0977f5c vào trungkien, chưa push).
- CreateScriptLine nhánh replay clientLineId kiểm Scene thuộc chapterId (404 như nhánh tạo mới).
- GetWorkspaceUsage, ChapterReviewRules.MemberIdsAsync, GetLandingContext chỉ tính thành viên Active.
- Test mới: ManualScriptLineTests.Create_ReplayWithSceneOfAnotherChapter, PendingInviteeScopeTests (2), WorkspaceUsageTests thêm người Pending; cả 4 đỏ khi gỡ bản sửa. Ratchet: bỏ 3 file khỏi danh sách member reads, đổi lý do dòng ScriptLines. Không còn mục 'CÒN MỞ'.
- Lỗi có sẵn, không liên quan: EditionBalloonChangeRequestTests.ApproveEdition_WhenAllPagesApproved_DoesNotRequireChapterApproved (đỏ cả trước bản sửa, lỗi fingerprint lớp dịch).
<!-- SECTION:FINAL_SUMMARY:END -->
