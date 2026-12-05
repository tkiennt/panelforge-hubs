---
id: TASK-11.9
title: '[Letterer] lt-be1. [BE] Phản đối / giữ yêu cầu sửa trên ô lưới V3 (C2b)'
status: Done
assignee: []
created_date: '2026-11-30T10:10:23Z'
updated_date: '2026-12-05T08:55:45Z'
labels:
  - letterer
  - backend
  - agy
dependencies: []
parent_task_id: TASK-11
ordinal: 243000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Quyết định 5.3 (Kiên 30/11): agy tạo API. Hiện trạng trungkien: ChangeRequest đã có StageTaskId (C2e), Object(byUserId, reason) ghi ObjectedAt/ObjectionReason, ObjectChangeRequestCommand chỉ kiểm ResponsibleUserId. Cần kiểm và bù: (1) phản đối chạy được với CR gắn StageTaskId (route, quyền theo người được giao ô); (2) Editor "Giữ yêu cầu" sau phản đối (lệnh mới, xoá trạng thái phản đối, ghi lý do, đếm vòng tranh luận) — FE đang có adapter pending changeRequestDispute.adapter.ts keepChangeRequest; (3) "Đồng ý, đóng" = Reject hiện có; (4) query CR theo ô/trang cho người chịu trách nhiệm (Letterer) nếu chưa có; (5) DTO trả objectedAt, objectionReason, số vòng. Test API 200/403/409. Worktree BE riêng, nhánh trungkien-letterer-api; Kiên kiểm thử trước khi merge; không push.
<!-- SECTION:DESCRIPTION:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
agy lt-be1, commit 37dfc843 trên trungkien-letterer-api (worktree .worktrees/be-letterer-api). ChangeRequest thêm DisputeRound (tăng mỗi lần phản đối), KeptAt, KeepReason; KeepAfterObjection ở entity; KeepChangeRequestCommand + POST api/chapters/{chapterId}/change-requests/{id}/keep body {reason} (người tạo CR hoặc Producer; 400 thiếu lý do, 403 sai người, 409 không Open/không bị phản đối). Phản đối (…/object) và Đồng ý đóng (Reject) chạy với CR V3. ChangeRequestDto trả objectedAt, objectionReason, disputeRound, keptAt, keepReason. Migration AddChangeRequestDisputeRoundAndKeep chỉ thêm 3 cột. Theo báo cáo agy: build 0 lỗi, ChangeRequestDisputeTests 10/10, AssignmentTests 177/177 (Claude đọc diff, chưa chạy lại). Hợp đồng API: .agy-out/lt-be1.md §4. Nợ nhỏ (sửa khi đụng lại BE): handler lặp kiểm tra trạng thái đã có ở entity; kiểm `_db.SeriesMembers is not null` thừa; body nhận thêm alias Comment không cần; thông báo dùng NotificationType.ChangeRequestReopened. Kiên kiểm thử trước khi merge, không push.
<!-- SECTION:FINAL_SUMMARY:END -->
