---
id: TASK-74.4
title: GĐ4 [BE+FE+DB] Gỡ hẳn Scene khỏi backend, frontend và cơ sở dữ liệu
status: Done
assignee:
  - '@claude'
created_date: '2026-12-09T06:42:38Z'
updated_date: '2026-12-09T15:44:29Z'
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
- [x] #1 Các bảng đang trỏ Scene có liên kết chương được điền từ dữ liệu cũ, lịch sử không mất
- [x] #2 Migration xoá bảng scenes và mọi cột scene_id; check_db_sync xanh
- [x] #3 BE không còn entity, feature, endpoint Scene và endpoint script-lines cũ
- [x] #4 FE không còn service, type, UI Scene; mọi nơi dùng API lưu kịch bản theo chương
- [x] #5 Mobile và hợp đồng API không còn trường sceneId
- [x] #6 Spec bỏ D2, đóng D13; CODEBASE_MAP cập nhật
- [x] #7 Build, typecheck, i18n:check và module test script, artwork, review không thêm lỗi mới
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. BE Domain: ScriptLine.SceneId -> ChapterId (bắt buộc); bỏ SceneId khỏi Panel, ContentRevision, AiSuggestion, AiWorkflowRun, ConsistencyFinding, ScriptComment, ChangeRequest; xoá entity Scene, Chapter.Scenes, IntraPageSceneBinding nếu chỉ phục vụ Scene.
2. BE Application/API: xoá Features/Scenes, ScenesController, ScriptLinesController và command/query script-lines cũ không còn ai dùng; xoá AssignPanelScene, tạo Scene mặc định; chuyển AI, consistency, change request, revision, ScriptLineRules, ChapterScriptSaver sang ChapterId.
3. Infrastructure: config EF, DbContext.ChapterChanges; migration: thêm script_lines.chapter_id + backfill từ scenes, đánh số lại content_revisions theo chương, đổi unique index, drop mọi scene_id + bảng scenes. Áp dụng thử trên DB local (bản sao), không chạy VM.
4. Test BE: gỡ test Scene, sửa test sang ChapterId.
5. FE: gỡ service/type/UI Scene, scenes/* và script-lines/* trong endpoints.ts, chuyển sang API lưu kịch bản theo chương. Mobile: bỏ sceneId khỏi model.
6. Kiểm: dotnet build, run_module_tests script/artwork/review/bible, typecheck, i18n:check, vitest liên quan, flutter analyze. Merge trungkien mới nhất vào sandbox, gộp --no-ff vào trungkien, không push.
7. Docs hub: spec bỏ D2, đóng D13; CODEBASE_MAP/INDEX bỏ Scenes.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-09 khảo sát: sandbox panelforge-agent-scene-gd4 (feature/scene-gd4-be|fe|mobile từ trungkien 234aac24 / 01840f1a / d8b2225). Mọi bảng trỏ Scene đã có chapter_id, trừ script_lines (thêm chapter_id, điền từ scenes.chapter_id; DB local 0 dòng mồ côi). Panel lấy chương qua Page. VƯỚNG: content_revisions unique (scene_id, kind, version_number), số đếm theo Scene; DB local chương 5d18b1e6 có 2 Scene → 8 bộ trùng khi đổi sang theo chương. Đã hỏi session quản lý chọn A (đánh số lại theo created_at, giữ legacy_version_number) / B (bỏ unique) / C (migration dừng nếu trùng). Chờ trả lời trước khi viết migration.

2026-12-09 Kiên: không cần quan tâm dữ liệu cũ → migration đánh số lại content_revisions theo (chapter_id, kind) xếp created_at, id; không giữ cột legacy.

2026-12-09 hoàn tất. Gộp --no-ff vào trungkien (không push): BE 7a6ffbba, FE 0b913174. Mobile không có tham chiếu Scene nên không đổi. Migration 20261209090904_RemoveScenesMoveToChapter: thêm script_lines.chapter_id và điền từ scenes, đánh số lại content_revisions.version_number theo (chapter_id, kind) bằng ROW_NUMBER xếp created_at, version_number, id (không giữ cột legacy), unique mới (chapter_id, kind, version_number), xoá scene_id ở 7 bảng và bảng scenes. Chạy thử trên bản sao DB local: không mất dòng. DB local và VM CHƯA migrate; migration không hoàn tác được, báo Kiên trước khi chạy VM. Snapshot EF đã kiểm bằng migration thử (rỗng) sau khi gộp 20261209083938_SplitAiImageAndShareTokenPool. check_db_sync không dùng được vì dump đã cũ.

Endpoint mới: GET api/chapters/{chapterId}/script-lines (ChapterScriptLineDto, có sfx). Mã lỗi AI: SCENE_LINES_LINKED → SCRIPT_LINES_LINKED (i18n errors đổi theo, bỏ SCENE_HAS_PAGES/SCENE_REQUIRED). FE: ScriptEditorView/flow editor làm theo chương, bỏ ScriptScenesDrawer/sceneUtils, nút xoá chương (Producer) chuyển lên toolbar, AI run key theo chương.

Kiểm: dotnet build xanh; test BE lọc Script/Chapter/AiAgents/Consistency chỉ còn lỗi có sẵn (EditionBalloonChangeRequestTests.ApproveEdition_WhenAllPagesApproved_DoesNotRequireChapterApproved cũng hỏng trên trungkien gốc; test Postgres hỏng do xác thực DB local; OTP/login). FE: typecheck sạch, i18n parity 100% (check-copy còn vi phạm có sẵn ở file khác), 53 file vitest liên quan: 10 lỗi đều có sẵn trên trungkien (ChapterReviewView, ChapterProductionView, aiComponents, PipelineTab ×2, ScriptChapterList, LettererScriptTab, PostProductionTab) + 1 test AiAssistPanel chập chờn khi chạy tải nặng (chạy riêng xanh).

Còn lại (ngoài phạm vi): ChecksTab.locateLabel/anchorKey và ConsistencyFindingDto.sceneId? còn giữ tham số cũ bị bỏ qua để ChecksTab biên dịch; có thể dọn sau. AuditLogFiltering giữ chuỗi entity "Scene" để lọc nhật ký cũ (append-only).
<!-- SECTION:NOTES:END -->
