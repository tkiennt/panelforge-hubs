---
id: TASK-55.5
title: >-
  [AI ảnh] AIIMG-10-BE. [BE] Artist bị chặn ở mọi endpoint tải và sinh ảnh AI
  còn sót
status: To Do
assignee: []
created_date: '2026-12-07T04:35:09Z'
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
- [ ] #1 Artist gọi Download, DownloadPage, RunThumbnail và chạy workflow AI loại Artist đều nhận 403
- [ ] #2 Editor của Series bật AI vẫn tải được nháp ảnh như trước
- [ ] #3 Artist vẫn gọi được kiểm Vision panel và tách khung trang
- [ ] #4 Test RBAC cho các endpoint trên chạy xanh
<!-- AC:END -->
