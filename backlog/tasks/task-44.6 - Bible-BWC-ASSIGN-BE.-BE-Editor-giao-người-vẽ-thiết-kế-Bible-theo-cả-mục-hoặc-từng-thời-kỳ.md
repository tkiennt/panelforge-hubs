---
id: TASK-44.6
title: >-
  [Bible] BWC-ASSIGN-BE. [BE] Editor giao người vẽ thiết kế Bible theo cả mục
  hoặc từng thời kỳ
status: Done
assignee: []
created_date: '2026-12-05T09:30:16Z'
updated_date: '2026-12-05T09:30:23Z'
labels:
  - bible
  - backend
dependencies: []
modified_files:
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Commands/AssignBibleDesign/AssignBibleDesignCommand.cs
  - PanelForge_FA26SE251/src/PanelForge.API/Controllers/BibleController.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Commands/SubmitBibleConcept/SubmitBibleConceptCommand.cs
  - PanelForge_FA26SE251/src/PanelForge.Domain/Entities/Bible/BibleEntry.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Domain/Entities/Bible/BibleEntryRevision.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Infrastructure/Persistence/Migrations/20261205091733_AddBibleArtistAssignment.cs
parent_task_id: TASK-44
priority: medium
type: feature
ordinal: 354000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt ngày 2026-12-05. Quyết định này thay giả định Q-a cũ ("không có người phụ trách"):
- Editor là người giao việc.
- Chặn cứng: chỉ người được giao mới được nộp concept.
- Cho phép giao từng thời kỳ và giao cả mục.
- Migration đã được duyệt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có migration AddBibleArtistAssignment: 4 cột nullable trên bible_entries và bible_entry_revisions
- [x] #2 Editor giao hoặc bỏ giao cho cả mục, một thời kỳ, hoặc nhiều mục một lần; một dòng lỗi thì cả lô không lưu
- [x] #3 Người được giao phải là Artist của Series; ghi AuditLog và gửi thông báo BibleDesignAssigned
- [x] #4 Nộp concept trả 403 nếu đã có người được giao khác; chưa giao thì Artist nào cũng nộp được
- [x] #5 Work cells, design queue và DTO entry/revision trả về người được giao và hạn
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE trungkien e772661c, merge 06052ba0 (chưa push). Đã test 349/349 theo bộ lọc hẹp (Bible, quyền, TaskGrid, ChapterCast, Notification), gồm 6 test mới trong AssignBibleDesignTests.

API
- PUT /api/series/{sid}/bible/entries/{eid}/assignee, body {artistUserId?, dueDate? "yyyy-MM-dd"}: giao cho cả mục. Gửi artistUserId null để bỏ giao. Trả về BibleDesignAssignmentDto.
- PUT /api/series/{sid}/bible/entries/{eid}/revisions/{rid}/assignee: giao riêng một thời kỳ. Body như trên.
- POST /api/series/{sid}/bible/assignments, body {items:[{entryId, revisionId?, artistUserId?, dueDate?}]}: giao nhiều dòng một lần. Trả về BibleDesignAssignmentDto[]. Một dòng lỗi thì không dòng nào được lưu.
- BibleDesignAssignmentDto gồm: entryId, revisionId?, assignedArtistUserId?, assignedArtistName?, assignmentDueDate?, assignedById?, assignedAt?.
- Quyền: chỉ Editor của Series. Mã lỗi:
  - 400: người được giao không phải Artist, hoặc trùng dòng trong lô.
  - 404: không tìm thấy mục hoặc thời kỳ.
  - 409: mục không cần vẽ (stub, quần chúng, thuật ngữ), bản đã khoá Canon, hoặc giao người mới cho bản không ở Draft/ReworkRequired. Bỏ giao thì vẫn được.

Quy tắc
- Người phụ trách thật = người giao riêng cho thời kỳ, nếu không có thì người giao cho cả mục.
- Bản mới của cùng thời kỳ giữ người được giao. Yêu cầu vẽ lại giữ nguyên người được giao.
- Nộp concept trả 403 nếu người nộp không phải người được giao. Chưa giao ai thì như cũ.
- Ô ArtistDesign tính isMine = người được giao là mình, hoặc chưa giao và mình là Artist.

Trường thêm vào (đều tuỳ chọn)
- BibleWorkCellDto và BibleDesignQueueItemDto: assignedArtistUserId, assignedArtistName, assignmentDueDate.
- BibleEntryDto: assignedArtistUserId, assignmentDueDate (của cả mục).
- BibleEntryRevisionDto: assignedArtistUserId, assignmentDueDate (riêng thời kỳ).
- Thêm NotificationType.BibleDesignAssigned = 42, gửi dạng chuỗi.

DB: API tự chạy migration khi khởi động (Program.cs MigrateAsync). DB local và deploy sẽ nhận migration ở lần chạy API kế tiếp.
<!-- SECTION:FINAL_SUMMARY:END -->
