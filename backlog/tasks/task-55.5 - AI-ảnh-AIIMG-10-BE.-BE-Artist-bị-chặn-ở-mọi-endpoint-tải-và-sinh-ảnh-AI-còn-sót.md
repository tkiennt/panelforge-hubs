---
id: TASK-55.5
title: >-
  [AI ảnh] AIIMG-10-BE. [BE] Artist bị chặn ở mọi endpoint tải và sinh ảnh AI
  còn sót
status: Done
assignee:
  - codex
created_date: '2026-12-07T04:35:09Z'
updated_date: '2026-12-07T05:26:57Z'
labels:
  - ai-image
  - be
dependencies: []
documentation:
  - docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
parent_task_id: TASK-55
priority: medium
type: bug
ordinal: 383000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Q45 gỡ hoàn toàn sinh ảnh AI khỏi Artist, nhưng một số endpoint vẫn phân quyền theo ô việc Artist: tải nháp ảnh AI (Download, DownloadPage), `POST /api/series/{seriesId}/ai/thumbnail` (RunThumbnail) và workflow AI loại Artist (Plan 19 §2.3, §6.3 mục 4, §6.8 mục 8). Artist vẫn phải giữ được tự kiểm Vision và tách khung.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Artist gọi Download, DownloadPage, RunThumbnail và chạy workflow AI loại Artist đều nhận 403
- [x] #2 Editor của Series bật AI vẫn tải được nháp ảnh như trước
- [x] #3 Artist vẫn gọi được kiểm Vision panel và tách khung trang
- [x] #4 Test RBAC cho các endpoint trên chạy xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Giao Codex 2026-12-07, brief `.agy-briefs/codex-task-55-5.md`, worktree `panelforge-agent-task-55-5/PanelForge_FA26SE251`. Download/DownloadPage chuyển sang Editor của Series; RunThumbnail trả 403 mọi vai; RunRoles(Artist) rỗng.

Codex commit `76e2a08f` + Claude `c410c4b1` (bỏ thân hàm chết sau guard), merge BE `trungkien` `2f110a68`. ThumbnailTests (mọi vai 403, không ghi run/usage, không gọi AI) và test Download theo Editor xanh trong sandbox; Vision panel và tách khung của Artist không đổi.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Download và DownloadPage nháp ảnh AI giờ chỉ cho Editor của Series (qua `IWorkspaceAuthorizationService`). RunThumbnail trả 403 cho mọi vai, không ghi dữ liệu và không gọi AI. Vai Artist không còn được chạy workflow AI (`RunRoles` = []). Artist vẫn tự kiểm Vision và tách khung như cũ. Test RBAC xanh. Đã merge vào BE `trungkien` (`2f110a68`), chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
