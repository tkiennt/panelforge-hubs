---
id: TASK-74.4
title: GĐ4 [BE+FE+DB] Gỡ hẳn Scene khỏi backend, frontend và cơ sở dữ liệu
status: To Do
assignee: []
created_date: '2026-12-09T06:42:38Z'
labels:
  - script
  - db
dependencies:
  - TASK-74.1
  - TASK-74.3
parent_task_id: TASK-74
priority: medium
type: chore
ordinal: 443000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mỗi chương chỉ dùng một Scene ẩn (D2) nên Scene không còn ý nghĩa nghiệp vụ, còn endpoint scenes/* và script-lines/* cũ vẫn sống dù D13 ghi đã gỡ. Kiên chốt 2026-12-09: xoá hẳn Scene ở BE, FE và DB bằng migration. SceneId đang nằm ở ScriptLine, Panel, ContentRevision (append-only), AiSuggestion, AiWorkflowRun, ConsistencyFinding, ScriptComment, ChangeRequest — phải chuyển liên kết sang chương trước khi xoá để không mất lịch sử. Migration không hoàn tác được: báo Kiên trước khi chạy trên VM.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các bảng đang trỏ Scene có liên kết chương được điền từ dữ liệu cũ, lịch sử không mất
- [ ] #2 Migration xoá bảng scenes và mọi cột scene_id; check_db_sync xanh
- [ ] #3 BE không còn entity, feature, endpoint Scene và endpoint script-lines cũ
- [ ] #4 FE không còn service, type, UI Scene; mọi nơi dùng API lưu kịch bản theo chương
- [ ] #5 Mobile và hợp đồng API không còn trường sceneId
- [ ] #6 Spec bỏ D2, đóng D13; CODEBASE_MAP cập nhật
- [ ] #7 Build, typecheck, i18n:check và module test script, artwork, review không thêm lỗi mới
<!-- AC:END -->
