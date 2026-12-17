---
id: TASK-93.4
title: >-
  MIG-P0-5a. Tách ScriptEditorView thành thư mục script-editor, không đổi hành
  vi
status: Done
assignee:
  - '@codex'
created_date: '2026-12-16T08:07:26Z'
updated_date: '2026-12-16T16:59:41Z'
labels:
  - v3
  - MIG
  - P0
  - fe
  - writer
  - refactor
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
parent_task_id: TASK-93
priority: high
type: chore
ordinal: 572000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ScriptEditorView.tsx dài 3.626 dòng, gom dữ liệu bản làm việc, góp ý, thông tin chương và toàn bộ giao diện. P0 thêm chế độ Theo khung và cột Liên kết khung vào màn này; thêm vào file hiện tại sẽ khó review và dễ hỏng. Plan 34 R-FE3: view gốc chỉ ghép, hook dữ liệu và từng phần giao diện thành file riêng trong roles/writer/views/script-editor/. Đây là refactor thuần, commit riêng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 ScriptEditorView.test.tsx xanh mà không sửa nội dung test
- [x] #2 Không file nào trong thư mục mới vượt 1.000 dòng
- [x] #3 data-testid, route và hành vi giữ nguyên; gõ tiếng Việt bằng bộ gõ vẫn đúng
- [x] #4 typecheck và test module script xanh
- [x] #5 CODEBASE_MAP cập nhật đường dẫn mới
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Codex in panelforge-agent-mig-p0-5a (feature/mig-p0-5a-fe), brief _scratch/.agy-runs/tasks/mig-p0-5a.md: move ScriptEditorView into roles/writer/views/script-editor/ (root view composes hooks + parts, each file ≤1000 lines), test moved with only import paths changed, no behaviour/testid/i18n change. Orchestrator reviews diff, runs tsc, vitest src/roles/writer, ui:debt before merge; then updates CODEBASE_MAP.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16 merged FE trungkien 56dff9bc (c52cc794). roles/writer/views/script-editor/: root view 124 lines + 14 hooks/parts, largest 674 lines; test moved with only import paths changed. Old path roles/writer/views/ScriptEditorView.tsx kept as one-line re-export because main FE has another session's uncommitted routes.tsx edits; switch routes.tsx import later and delete it. ui-debt baseline redistributed with same totals. tsc OK; ScriptEditorView.test 44/45 = same single pre-existing failure as base (CANNOT_DELETE_ACTIVE_PRODUCTION_PAGE banner). Pre-existing ui:debt failure on trungkien (ScreenplayFlowEditor.tsx, CreateChapterModal.tsx) not from this task.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Split ScriptEditorView (3,631 lines) into roles/writer/views/script-editor/ (root view 124 lines, 9 data hooks, 8 UI parts, largest 674 lines). Pure refactor by Codex, reviewed and merged into FE trungkien 56dff9bc. Test moved with only import paths changed; 44/45 green = same single pre-existing failure as base. tsc OK. Old path kept as one-line re-export because routes.tsx has another session's uncommitted edits. CODEBASE_MAP/INDEX updated in hub 6fd2a55.
<!-- SECTION:FINAL_SUMMARY:END -->
