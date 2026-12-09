---
id: TASK-73
title: >-
  [Bible] ERA-DEF. Bỏ bản thay thế, xoá thời kỳ chưa dùng, chọn thời kỳ Mặc định
  (Q53)
status: Done
assignee:
  - '@claude'
created_date: '2026-12-09T06:14:27Z'
updated_date: '2026-12-09T07:00:20Z'
labels:
  - bible
  - era
dependencies: []
references:
  - TASK-70
  - TASK-41
documentation:
  - panelforge-hub/docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
  - panelforge-hub/docs/note/plans/02_BIBLE_PLAN.md
priority: medium
type: feature
ordinal: 437000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt Q53 (2026-12-09) sau khi hỏi "tạo bản thay thế là sao": cơ chế bản thay thế (supersede) cùng thời kỳ khó hiểu và thừa so với tạo thời kỳ mới. Đổi thiết kế đã khoá thì tạo thời kỳ mới. Writer cần dọn thời kỳ thừa nên được xoá bản chưa chương/Panel nào dùng, kể cả bản đã khoá. Thời kỳ Mặc định ngầm theo tên "Mặc định" khó điều khiển; quy tắc mới: thời kỳ tạo đầu tiên là Mặc định, Writer chọn thời kỳ khác khi có từ hai thời kỳ. Kiên chốt gỡ hẳn, không giữ dữ liệu thay thế cũ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 BE, FE và DB không còn bản thay thế: không endpoint /supersede, /cancel-replacement, không cột supersedes_revision_id, không nút thay thế
- [x] #2 Writer xoá được bản (kể cả đã khoá) khi không chương nào gắn và không Panel nào dùng; đang dùng thì 409 kèm số chương/Panel; không xoá được bản cuối của mục; vai khác 403
- [x] #3 Thời kỳ Mặc định là thời kỳ tạo đầu tiên; Writer chọn thời kỳ khác làm Mặc định khi mục có từ hai thời kỳ; chương chưa chốt không có chương trước thì kế thừa theo Mặc định mới, chương đã chốt không đổi
- [x] #4 FE có nút xoá bản và đặt Mặc định cho Writer, chuỗi vi/en đủ
- [x] #5 Có test BE và FE cho xoá và đặt Mặc định; test Bible + Script BE xanh; merge local trungkien, không push
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-09. BE commit 6e049b5f (sandbox feature branch). Migration 20261209062350_RemoveBibleSupersedeAddDefaultStage drops supersedes_revision_id and adds bible_entries.default_stage_name. New endpoint PUT api/series/{seriesId}/bible/entries/{entryId}/default-stage (Writer). DELETE revision returns 409 listing the chapters and Panels that use it. The delete is a soft delete: review history (events) is kept per BR-01. The cancel-replacement endpoints and CancelReplacementRevisionCommand are removed.

FE commit ecfdbace: supersede/cancel UI, service calls and strings removed. A locked version now shows 'Tạo thời kỳ mới'. The era panel gives Writers 'Đặt làm Mặc định' and 'Xoá vN', and the default era shows a badge from defaultStageName.

Tests. BE: the Bible/Chapters/ScriptLines/Consistency suites pass, plus 9 new tests in EraDeleteAndDefaultTests. FE: series-bible/services/ScriptEditor pass, plus 2 new Q53 tests. Pre-existing failures not touched: EditionBalloonChangeRequestTests.ApproveEdition_WhenAllPagesApproved_DoesNotRequireChapterApproved (BE) and 2 modal tests that look for 'Các era / biến thể của nhân vật' (FE).

Both commits are being merged into trungkien in the main BE/FE repos by another session (MERGE_HEAD = 6e049b5f / ecfdbace, not yet committed). Nothing pushed.

Gộp local trungkien: backend a52b0995, frontend dc1a2221. Mobile đã cùng commit 7e8b4b6. Xử lý xung đột AddRevisionModal bằng cách giữ form tạo thời kỳ hiện tại và bỏ nhánh supersede. Kiểm thử backend theo phạm vi Bible, Script, Gate và quyền API đạt 374/374. Kiểm thử frontend đạt 216 bài qua hai lượt, typecheck và đối chiếu khóa dịch vi/en đạt.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã gộp Q53 vào trungkien. Writer có thể xoá thời kỳ chưa dùng và đổi thời kỳ mặc định. Mã nguồn chứa migration gỡ cơ chế bản thay thế. Kiểm thử tích hợp theo phạm vi thay đổi đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
