---
id: TASK-99.3
title: 'BE: chặn Gửi duyệt kịch bản ở không gian viết riêng (COL-01)'
status: Done
assignee: []
created_date: '2026-12-26T07:22:04Z'
updated_date: '2026-12-26T07:28:03Z'
labels:
  - backend
  - script
  - p40
dependencies: []
parent_task_id: TASK-99
type: bug
ordinal: 632000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Không gian viết riêng (StudioWorkspace.Kind = Personal) không có Editor, Kho kịch bản, Gate 1 nên Gửi duyệt và Khoá kịch bản vô nghĩa. BE trả 403 FORBIDDEN cho cả hai; Rút (InReview → Draft) vẫn mở. Plan: docs/note/plans/40_WRITER_SOLO_VS_CONTRIBUTOR_FLOW.md.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Gửi duyệt ở Personal trả 403 với câu báo tiếng Việt
- [x] #2 Gửi duyệt ở Studio vẫn chạy
- [x] #3 Rút ở Personal vẫn chạy
- [x] #4 Luồng hợp tác không phụ thuộc SubmittedAt ở bản gốc
- [x] #5 Khoá kịch bản (FreezeChapterScript) ở Personal trả 403
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE trungkien 2b8fa3cf (gộp 7c08fd7a + 0140c71b), chưa push. Gửi duyệt: chặn ở ScriptSubmitRules.ApplySubmitAsync (chỗ chung của SubmitChapterScript, SubmitScript, nhập hợp tác). Khoá: chặn ở FreezeChapterScriptCommandHandler, cùng luật StartChapterProduction. Mã 403 FORBIDDEN theo quy ước chặn Personal sẵn có. Không đặt ở Domain vì Chapter không nạp Series.Workspace ở các handler và seeder gọi StartProduction không có navigation. Hợp tác chỉ dựa vào ScriptVersions đã Lưu, không dùng SubmittedAt. Test: 557 (ScriptLines, Bible, Assignments, Chapters, SeriesCollaborations) và 89 (Personal, lifecycle, start production, collaboration) đều qua. Không migration. Mã lỗi đã gửi cho writer-polish.
<!-- SECTION:FINAL_SUMMARY:END -->
