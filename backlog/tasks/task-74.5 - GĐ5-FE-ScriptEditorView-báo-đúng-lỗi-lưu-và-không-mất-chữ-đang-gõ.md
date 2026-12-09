---
id: TASK-74.5
title: GĐ5 [FE] ScriptEditorView báo đúng lỗi lưu và không mất chữ đang gõ
status: Done
assignee:
  - claude-scene-gd5
created_date: '2026-12-09T06:42:39Z'
updated_date: '2026-12-09T09:26:47Z'
labels:
  - writer
dependencies: []
modified_files:
  - panelforge-fe/src/roles/writer/views/ScriptEditorView.tsx
  - >-
    panelforge-fe/src/roles/writer/components/script/flow/ScreenplayFlowEditor.tsx
  - panelforge-fe/src/roles/writer/utils/scriptSaveErrors.ts
  - panelforge-fe/src/roles/writer/views/ScriptEditorView.test.tsx
  - panelforge-fe/src/locales/vi/production.json
  - panelforge-fe/src/locales/en/production.json
parent_task_id: TASK-74
priority: medium
type: bug
ordinal: 444000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-72 tìm ra 4 lỗi ở màn soạn kịch bản nhưng chưa sửa vì file đang có thay đổi của phiên khác. Chỉ làm khi ScriptEditorView.tsx đã được commit.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 409 do kịch bản đã khoá hiện đúng lý do khoá, không hiện xung đột phiên bản chung
- [x] #2 Tải phiên bản lỗi thì báo lỗi có nút thử lại, không gửi lưu
- [x] #3 Tự động lưu lỗi 403/400/500 hiện thông báo và giữ trạng thái chưa lưu
- [x] #4 Chữ gõ trong lúc đang lưu không bị đánh dấu đã lưu
- [x] #5 Vitest cho từng trường hợp; typecheck và i18n:check xanh
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox: panelforge-agent-scene-gd5 (feature/scene-gd5-fe từ trungkien). BE không đổi.

Phát hiện: BE trả khoá Gate 1 dưới mã CONFLICT (ScriptLineRules: ScriptLockReason → Conflict, message = lý do khoá), không phải SCRIPT_FROZEN. FE phân biệt bằng: code SCRIPT_FROZEN (nếu có) HOẶC sau 409 tải lại chi tiết chương (getChapterById) thấy isScriptFrozen/scriptStatus Frozen/chương đã khoá nội dung.

1. Helper thuần `roles/writer/utils/scriptSaveErrors.ts`: classifyScriptSaveError(err) → forbidden/validation/server/conflict/unknown; isChapterScriptLocked(chapter).
2. ScriptEditorView handleSaveScript + handleSubmitScript + autosave: 409 → resolveSaveConflict: tải lại chương, nếu khoá → cập nhật currentChapter (màn chỉ đọc), banner lý do khoá (script-locked-reason-banner), không hiện xung đột phiên bản; ngược lại banner xung đột có nút tải lại như cũ.
3. Tải getScriptVersions lỗi → state versionsLoadError, banner có nút Thử lại (versionsTick+1); chặn lưu tay/tự lưu/gửi duyệt khi chưa biết phiên bản (báo lỗi, giữ chưa lưu).
4. Autosave catch 403/400/500: autosaveStatus kind 'error' + thông báo theo loại; không chuyển về 'saved'; 403 dừng tự lưu.
5. Chữ gõ lúc đang lưu: ScreenplayFlowEditor.handleSave so JSON doc trước/sau; khác → giữ dirty và lưu tiếp. Autosave view: so payload đã gửi với payload hiện tại; khác → giữ chưa lưu, lên lịch tự lưu lại.
6. i18n vi/en (writer namespace), Vitest ScriptEditorView.test.tsx cho từng trường hợp; typecheck, i18n:check.

Điều chỉnh khi làm: bước 5 dùng bộ đếm lần sửa (editSeqRef) thay vì so JSON doc để tránh lưu lặp khi máy chủ nạp lại doc; chuỗi i18n nằm ở production.json (namespace của view), không phải writer.json.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FE commit f7e19406 (fix(writer): report script save errors and keep text typed while saving), gộp local --no-ff vào trungkien tại 017fc7ab. Chưa push. Sandbox scene-gd5 đã dọn (gỡ junction node_modules trước).

BE trả khoá Gate 1 dưới mã CONFLICT, message = lý do khoá (ScriptLineRules.ScriptLockReason), không phải SCRIPT_FROZEN. FE không đổi API: sau 409 gọi getChapterById; chương khoá (isScriptFrozen/scriptStatus Frozen/ChapterApproved/HandedOffAndPublished) → banner script-locked-reason-banner + màn chỉ đọc; vẫn nhận code SCRIPT_FROZEN nếu BE đổi sau.

Lỗi 4: ScreenplayFlowEditor đếm số lần sửa (editSeqRef) thay vì so JSON doc, vì nạp lại từ máy chủ sau lưu có thể đổi doc (id dòng) và gây lưu lặp. Bỏ guard isSaving cũ khỏi handleSave (stale closure làm lưu tiếp bị bỏ); savingRef đủ chặn lưu chồng.

Kiểm chứng: Vitest ScriptEditorView.test.tsx + thư mục flow 133/133 pass (9 test mới TASK-74.5). npm run typecheck xanh. i18n:check: parity 100%, các key mới không lỗi copy; còn missingKey có sẵn ở file khác (production.cast.*, bible.overview.searchPlaceholder) không thuộc task này. Phiên GĐ4 chưa gộp vào trungkien lúc merge nên không có conflict.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Sửa 4 lỗi lưu ở màn soạn kịch bản (FE, không đổi API BE).
1) 409 khi lưu/gửi duyệt/tự lưu: tải lại chương; nếu Gate 1 đã khoá thì hiện lý do khoá từ API và chuyển chỉ đọc, không hiện xung đột phiên bản. Xung đột thật vẫn có nút Tải bản mới nhất.
2) Tải danh sách phiên bản lỗi: banner kèm nút Thử lại; chặn lưu tay, tự lưu và gửi duyệt khi chưa biết phiên bản.
3) Tự lưu lỗi 403/400/500: hiện thông báo theo loại lỗi, giữ "Chưa lưu" (không còn quay về "Đã tự lưu"); 403 dừng tự lưu.
4) Chữ gõ lúc đang lưu: editor giữ "Chưa lưu" và tự lưu tiếp; tự lưu nháp so lại nội dung sau khi lưu xong.
Commit f7e19406, merge vào trungkien 017fc7ab (chưa push). Test: 133 Vitest pass, typecheck xanh, i18n parity 100%.
<!-- SECTION:FINAL_SUMMARY:END -->
