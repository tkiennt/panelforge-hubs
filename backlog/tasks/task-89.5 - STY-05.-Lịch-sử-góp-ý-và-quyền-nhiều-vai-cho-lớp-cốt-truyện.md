---
id: TASK-89.5
title: STY-05. Lịch sử, góp ý và quyền nhiều vai cho lớp cốt truyện
status: Done
assignee: []
created_date: '2026-12-14T07:10:49Z'
updated_date: '2026-12-18T06:09:31Z'
labels:
  - v3
  - STY
  - be
  - db
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-89
priority: medium
type: feature
ordinal: 521000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt Writer sở hữu cốt truyện nhưng các vai khác cũng góp ý và sửa (V3-D4). Muốn vậy mà Writer vẫn giữ quyền chủ, mỗi lần sửa phải có lịch sử, Writer phải được báo và hoàn tác được. Hiện mỗi loại đối tượng có cơ chế góp ý riêng (ScriptComment, BibleConceptComment, PageComment), chưa có góp ý cho arc, tuyến truyện hay trạng thái nhân vật. Bảng quyền ở plan 32 §2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mọi thay đổi trên arc, tuyến truyện, dữ kiện nhân vật, tóm tắt ghi một bản lịch sử append-only
- [x] #2 Vai khác Writer sửa thì Writer nhận thông báo kèm phần thay đổi
- [x] #3 Writer hoàn tác một thay đổi bằng một lần bấm, tạo bản mới chứ không xoá lịch sử
- [x] #4 Góp ý có trả lời một cấp và đánh dấu đã xong
- [x] #5 Publisher chỉ đọc; quyền kiểm ở BE, gọi sai quyền trả 403
- [x] #6 Kịch bản và Bible vẫn giữ luật V2.6
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: bỏ phụ thuộc TASK-91 vì Q61 đã chốt 2026-12-15 (Master Spec V3 §7.1: Writer sở hữu, Editor và Producer sửa có ghi StoryRevision, Artist và Letterer góp ý, Publisher chỉ đọc).

2026-12-16: ở P1 của plan 34. Ở P0 chỉ Writer ghi lớp cốt truyện; task này mở quyền sửa cho Editor, Producer kèm StoryRevision.

2026-12-18: Codex worker ctx_66d94cec0745 in worktree panelforge-agent-sty-05-be, brief _scratch/.agy-runs/tasks/sty-05-be.md (BE only; FE history/comment UI later).

2026-12-18 BE merged trungkien 4584f669 (Codex 7df0a78d + my bd052d11 readable notification text). Migration 20261218052024_AddStoryRevisionsAndComments. trungkien: build 0 errors, Story+Consistency 215 pass (2 known Postgres-password failures).

## API contract (FE), prefix /api/series/{seriesId}/story, targetType Arc|Thread|Fact|Summary|Chapter (Summary uses chapterId)
- GET /revisions?targetType=&targetId= -> Revision[] newest first. Revision {id, seriesId, targetType, targetId, snapshotJson, changedBy, changedAt, reason?, revertOfRevisionId?}.
- POST /revisions/{revisionId}/revert {rowVersion} (Writer only) -> new Revision. Use the target's current rowVersion; for a fact-delete revision pass the rowVersion stored in that snapshot. 409 when stale or no predecessor (except fact delete). Thread revert restores only title, kind, planned payoff.
- GET /comments?targetType=&targetId= -> flat Comment[] oldest first (join replies by parentCommentId). Comment {id, seriesId, targetType, targetId, parentCommentId?, body, authorId, createdAt, resolvedAt?, resolvedBy?}.
- POST /comments {targetType, targetId, body<=2000}; POST /comments/{id}/replies {body} (reply to reply = 400); POST /comments/{id}/resolve (Writer any, others own).
- Roles: read all six roles; content edit Writer/Editor/Producer; create arc/thread, close/reopen arc, resolve/abandon/reopen thread and revert are Writer only; comment Writer/Editor/Producer/Artist/Letterer; Publisher read only.
- Notifications StoryEdited / StoryCommentAdded to series Writers with deepLink /workspaces/{ws}/series/{id}/story; grouped per kind + target type per minute.
Remaining: FE history panel, undo button, comment threads (AC #3, #4 UI).

2026-12-18 FE merged trungkien 0d599f52 (agy 6a17e055): StoryActivity.tsx modal (history with field diff + Writer revert, comments with one-level replies and resolve, Publisher read only), opened from arc rows, thread rows, fact dialog, summary dialog. StoryOutlineView splits canEdit (Writer/Editor/Producer) from writer-only actions. Checked: tsc 0, ui:debt OK, i18n OK, story vitest 34/34.
<!-- SECTION:NOTES:END -->
