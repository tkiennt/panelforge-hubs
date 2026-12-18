---
id: TASK-93.3
title: MIG-P0-2. Writer tự tạo chương với số trang mục tiêu
status: Done
assignee:
  - mig-p0-2
created_date: '2026-12-16T08:07:25Z'
updated_date: '2026-12-18T17:52:20Z'
labels:
  - v3
  - MIG
  - P0
  - be
  - db
  - fe
  - writer
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 571000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
V3 đổi luồng thành Writer viết trước (spec V3 §5.1, X1), nhưng hiện chỉ Producer tạo được chương và FE có hai bản CreateChapterModal (roles/producer/modals và shared/features/script-list). Chương cũng chưa có số trang mục tiêu, nên không có trần 100 trang hay cảnh báo PG-4 (spec V3 §14). Gồm plan 32 STY-11, STY-16; plan 33 RDS-V16, V20, V21; plan 34 R-FE1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Writer là thành viên Series tạo được chương, đổi số chương, xoá chương trống do mình tạo; vai không phải thành viên bị 403
- [x] #2 Chapter có TargetPageCount kèm migration; thêm trang thứ 101 trả 409
- [x] #3 FE chỉ còn một CreateChapterModal dùng chung cho Producer và Writer, có ô số trang mục tiêu
- [x] #4 Writer thấy nút Thêm chương
- [x] #5 Màn soạn hiện x trên y trang; nút thêm trang khoá ở trang 100
- [x] #6 Test module script xanh; chuỗi song ngữ
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox: panelforge-agent-mig-p0-2 (BE feature/mig-p0-2-be, FE feature/mig-p0-2-fe). Không merge trungkien, không push.

BE
1. Chapter entity: TargetPageCount (mặc định 20, 1–100), SetTargetPageCount (chỉ PreProduction), PageLimitError (PG-2, >100), PageCountWarning (PG-4 ±20%), CanBeDeletedBy(userId, isProducer) (X1).
2. ChaptersController: POST series/{id}/chapters và DELETE chapters/{id} mở cho Writer của Series; PUT chapters/{id} thêm Writer. Filter RequireWorkspaceRole kiểm vai trong Series → không phải thành viên 403.
3. Delete handler: Writer không phải người tạo → 403 FORBIDDEN.
4. 409 CHAPTER_PAGE_LIMIT ở ChapterScriptSaver (lưu/gửi/khôi phục), CreatePage, áp layout AI.
5. PG-4: cảnh báo PAGE_COUNT_OFF_TARGET trong readiness (Gate 1) và ChapterLockGate (Gate 3).
6. Migration AddChapterTargetPageCount + check constraint; test domain + handler.

FE
7. Gộp CreateChapterModal về shared/features/script-list (commit riêng), rồi thêm ô số trang mục tiêu.
8. Writer thấy nút Thêm chương (bỏ điều kiện isProducer), xoá chương do mình tạo.
9. Màn soạn: "x trên y trang", khoá thêm trang ở 100, xử lý 409 CHAPTER_PAGE_LIMIT. Chạm ScriptEditorView tối thiểu.
10. typecheck, i18n:check, test file đụng tới, run_module_tests -Module script.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
BE xong commit 04cc8db0 (feature/mig-p0-2-be). Migration 20261216082454_AddChapterTargetPageCount.

## Hợp đồng API
- POST /api/series/{seriesId}/chapters — Producer hoặc Writer là thành viên Series (khác: 403). Body: { chapterNumber, title?, targetReleaseDate?, outline?, targetPageCount? } (targetPageCount 1–100, bỏ trống = 20; ngoài khoảng → 400). 201 ChapterDto.
- PUT /api/chapters/{chapterId} — thêm Writer. Body thêm targetPageCount?: int (1–100 → ngoài khoảng 400; sau Gate 1 → 409 CONFLICT).
- DELETE /api/chapters/{chapterId} — Producer hoặc Writer. Writer xoá chương không do mình tạo → 403 code FORBIDDEN. Chương có dữ liệu / đã vào sản xuất → 409 CONFLICT (như cũ).
- ChapterDto và ChapterDetailDto thêm targetPageCount: number (mặc định 20).
- PG-2: PUT /chapters/{id}/script, POST script/submit, restore version, POST tạo trang, áp layout AI: vượt 100 trang → 409 { code: "CHAPTER_PAGE_LIMIT", error }.
- PG-4: GET /chapters/{id}/readiness warnings[] có code PAGE_COUNT_OFF_TARGET (severity WARNING) khi chưa Gate 1; GET lock-gate items[] có PAGE_COUNT_OFF_TARGET blocking=false. Message tiếng Việt từ BE: "Chương có x trang, mục tiêu y trang."

FE xong trong sandbox (feature/mig-p0-2-fe): d30d7f0a refactor gộp CreateChapterModal (xoá roles/producer/modals/CreateChapterModal.tsx + khoá locale production.createChapterModal), 34c3ac75 feat Writer tạo chương, ô số trang mục tiêu, "x trên y trang", khoá trang 101 bằng filterTransaction của TipTap. Writer thấy nút xoá chương do mình tạo (createdBy === selfUserId). Hằng MAX_CHAPTER_PAGES/DEFAULT_TARGET_PAGE_COUNT ở shared/features/script-list/scriptListModel.ts (chapter.service bị vi.mock trong test).

Kiểm: dotnet build slnx xanh; test BE bộ lọc module script + Chapters/Pages/Domain.Chapter 557/558 (đỏ EditionBalloonChangeRequestTests.ApproveEdition_WhenAllPagesApproved_DoesNotRequireChapterApproved, không đụng code task này). FE typecheck xanh, i18n:check xanh, vitest writer + script-list + script-review + 2 view Producer: chỉ đỏ ScriptEditorView 'banner chặn xóa ... CANNOT_DELETE_ACTIVE_PRODUCTION_PAGE' (chữ xóa/xoá, có sẵn). run_module_tests.ps1 trỏ cứng repo chính nên chạy cùng bộ lọc ngay trong sandbox.

Chưa làm (ngoài AC): cảnh báo N2 khi đổi số chương (cần PlotThread, P0-4); FE hiện PAGE_COUNT_OFF_TARGET trong hộp Gate 1/Gate 3 dùng danh sách warnings sẵn có, chưa kiểm hiển thị bằng trình duyệt; E2E 07-script-flow (TASK-93.13). Chưa merge trungkien, chưa push.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE 04cc8db0 và FE 34c3ac75 đã nằm trong trungkien. Đối chiếu AC với code ngày 2026-12-19: Writer và Producer tạo, xoá chương; trần 100 trang trả CHAPTER_PAGE_LIMIT; còn một CreateChapterModal dùng chung.
<!-- SECTION:FINAL_SUMMARY:END -->
