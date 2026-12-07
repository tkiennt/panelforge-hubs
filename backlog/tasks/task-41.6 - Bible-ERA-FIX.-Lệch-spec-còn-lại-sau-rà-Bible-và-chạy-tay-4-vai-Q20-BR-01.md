---
id: TASK-41.6
title: '[Bible] ERA-FIX. Lệch spec còn lại sau rà Bible và chạy tay 4 vai (Q20, BR-01)'
status: Done
assignee: []
created_date: '2026-12-05T08:00:22Z'
updated_date: '2026-12-07T05:13:22Z'
labels:
  - bible
  - era
  - qa
dependencies: []
parent_task_id: TASK-41
priority: medium
type: bug
ordinal: 333000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Found on 2026-12-05 while auditing the Series Bible against the V2.6 spec and running TASK-41.5 AC #6 by hand on local (Dragonball, Ch2). Small bugs were fixed in the same session: the supersede message, Age/ArtistNotes in BibleEntryRevisionDto, and the readiness blockers in PreProductionTab. These items are left: some need a business decision, others are too large to fix as part of the audit.

1. [FE] Writer soft endorsement (Q20 step 2): BE has `POST .../revisions/{id}/endorse`, but the FE never calls `bibleService.endorseRevision`. Writer has no way to endorse a concept. Medium.
2. [BE] The Artist can change Name/Description when submitting a concept (SubmitBibleConcept → AddBibleEntryRevision with ArtistUserId). The spec says the Writer defines the entry and the Artist only draws. Decision needed: block it, or allow it and record it. Medium.
3. [BE] `DELETE /bible/.../revisions/{id}` allows the Producer, but the spec says the Producer is read-only on the Bible. Low.
4. [BE] SubmitConcept accepts a second submit while the revision is already ConceptSubmitted, which creates a new conceptEventId. Decision: allow it (replacing the image while it waits) or return 409. Low.
5. [FE] vi `production.json` contains English strings "+ Era" and "{count} era". Low.
6. [BE] The speaker "NARRATION" is auto-created as a Character stub, so it blocks Gate 1 until the Writer marks it crowd. It should be skipped like SFX/caption. Low.
7. [FE] In the Gate panel, the "Đổi bản" select shows "-- Chọn bản --" even when the chapter is inheriting a locked revision. Also, the old "Mặc định v1 Draft" still shows under a locked v2. Low.
8. [Data] DetailsJson of YAMCHA (Dragonball) was already corrupted by the old Age/ArtistNotes DTO bug: the notes contain nested "artistNotes: - artistNotes: ...". It needs cleaning on dev/test, and the deploy DB should be checked.
9. [Docs] CODEBASE_MAP lists `roles/editor/views/BibleReviewView.tsx`, which does not exist. The Editor locks Canon in `shared/features/series-bible/SeriesBibleView.tsx`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Writer can endorse a concept from the FE (Q20) and the endorsement shows to the Editor
- [x] #2 Kiên has decided items 2 and 4; BE follows the decision and has a narrow test
- [x] #3 Producer gets 403 on DELETE revision
- [x] #4 NARRATION/caption speakers do not create Character stubs that block Gate 1
- [x] #5 vi production.json has no English strings for era; the Gate select shows the inherited revision correctly
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 artist desk Ch2 (InProduction): the per-panel model sheet is correct (GOKU — Thiếu niên QA v1, age 15). Two more issues: (a) the left-rail "Hồ sơ" lookup panel still shows GOKU "Mặc định (v2)" for frame 1 and does not follow the chapter's bound era (FE, low); (b) KRILLIN's notes are also corrupted (the notes contain the whole snapshot "- Id: ... - Name: KRILLIN - Description ..."), on top of YAMCHA. Item 8 covers both entries.

2026-12-05 items 5 and 9 fixed. #9: hub df47247 docs(notes): fix bible paths in codebase map and index - drop the missing BibleReviewView from CODEBASE_MAP (Editor locks Canon in SeriesBibleView) and replace the stale /api/bible/* endpoints in CODEBASE_INDEX.json with real BibleController routes (codex checked the paths but its sandbox cannot write .agents/, so Claude applied it). #5: FE f376d1cb fix(bible): translate era labels to vietnamese in production locale (codex) - every English 'era' value in vi production.json now says 'thời kỳ', keys unchanged; JSON parse + typecheck OK. AC #5 stays open: its second half (Gate select showing the inherited revision, item 7) is not done.

2026-12-05 (session bible-be, BE commit `1cf9ac22` fix(bible): keep producer read-only and skip narration speakers):
- #3 xong: `DELETE /api/series/{sid}/bible/entries/{eid}/revisions/{rid}` chỉ còn `[RequireWorkspaceRole(Writer)]`; Producer/Owner không giữ vai Writer của series nhận 403. Test `SeriesRoleGateFilterTests.DeleteRevision_OnlySeriesWriterPasses_ProducerIsReadOnly`. FE nếu còn hiện nút xoá bản cho Producer thì cần ẩn (chưa kiểm tra FE).
- #6 xong: `SpeakerResolver` bỏ qua nhãn người nói NARRATION/Narrator/Caption/SFX/N/A/Lời dẫn/Dẫn truyện/Dẫn chuyện/Người dẫn truyện/Người dẫn chuyện/Thuyết minh/Chú thích (không phân biệt hoa thường) → không tạo stub Nhân vật. Test `ChapterCastRecomputeTests.SpeakerResolver_NarrationOrCaptionSpeaker_DoesNotCreateCharacterStub` (5 nhãn). Lưu ý: stub "NARRATION" đã tạo trước đây trên DB vẫn còn; lần recompute kế tiếp binding nguồn Speaker của nó bị gỡ, mục thì Writer đánh dấu quần chúng nếu còn thấy.
- #8 DB dev cục bộ (`panelforge` @localhost) đã làm sạch `bible_entries.details_json` của đúng 2 mục, trong 1 transaction có điều kiện (UPDATE 1 mỗi mục):
  - KRILLIN `f1c462f8-3e0b-4ca0-8043-d968359b66a1`: cũ `{"age": "19", "artistNotes": "- artistNotes: - Id: f1c462f8-…\n- Name: KRILLIN\n- Description: Áo cam\n- DetailsJson: {}"}` → mới `{"age": "19"}` (ghi chú chỉ là bản dump snapshot, KRILLIN chưa từng có ghi chú thật).
  - YAMCHA `5a295349-ee19-41b3-a034-96f6978559a6`: cũ `{"age": "19", "artistNotes": "- artistNotes: - artistNotes: - Chiều cao: 180"}` → mới `{"age": "19", "artistNotes": "- Chiều cao: 180"}` (khớp bản gốc v2 `attributes: {age: 19, height: 180}`).
  - Không sửa `bible_entry_revisions` (append-only). Còn 3 snapshot bị hỏng: YAMCHA v3, v4 (CanonLocked), KRILLIN v2 (CanonLocked), nên `BibleEntryRevisionDto.ArtistNotes` của bản khoá vẫn hiện chữ lồng. Cần Kiên chọn: để nguyên (đúng lịch sử) hay Writer tạo bản thay thế.
  - DB deploy CHƯA động tới. Cách kiểm tra (chỉ đọc): `select id, name, details_json::text from bible_entries where details_json->>'artistNotes' like '%artistNotes:%' or details_json->>'artistNotes' like '%- Id: %';` và `select count(*) from bible_entry_revisions where snapshot_json::text like '%artistNotes: -%' or snapshot_json::text like '%- Id: %';`. Nếu có dòng: sao lưu giá trị cũ rồi UPDATE từng id có điều kiện `AND details_json->>'artistNotes' LIKE '- artistNotes:%'`, giữ phần ghi chú thật (dòng `- <khoá>: <giá trị>` cuối cùng), bỏ phần lồng `- artistNotes:` và dump `- Id/Name/Description/DetailsJson`.
  - AC #6 chưa tick vì phần DB deploy còn lại.
- Còn mở: #1, #5, #7 (FE), #2, #4 (chờ Kiên), #9 (docs), phần deploy của #8.

Sửa dòng trên: #9 và nửa đầu #5 đã xong ở phiên khác (hub df47247, FE f376d1cb). Còn mở: #1, #7 (FE), #2, #4 (chờ Kiên), phần DB deploy của #8.

2026-12-05 Kiên chốt #2 và #4 theo đề xuất. BE `9d77fecd` fix(bible): keep writer definition when artist submits concept (merge `8e1d4ec1` vào trungkien):
- #2: SubmitBibleConcept bỏ qua Name/Description/DetailsJson/Age/ArtistNotes/StageName của Artist; định nghĩa của Writer giữ nguyên, không tạo phiên bản nội dung. Chọn "bỏ qua" thay vì 403 vì luồng tải nhanh ở FE (SeriesBibleView ~dòng 1159) luôn gửi lại mô tả cấp mục, khác mô tả của bản thời kỳ, nên 403 sẽ chặn Artist nộp concept cho thời kỳ. Mục chưa có bản nào: tạo bản đầu chỉ kèm ảnh. Test `BibleConceptVersioningTests.ArtistContentFields_AreIgnored_WriterDefinitionStays`, `EntryWithoutRevision_CreatesFirstVersion_WithoutArtistContent`. Việc FE tiếp theo: form nộp concept của Artist nên để các trường nội dung ở chế độ chỉ đọc.
- #4: giữ nguyên hành vi: nộp lại khi đang chờ Editor được phép (thay ảnh, sự kiện mới, cùng phiên bản); Editor khoá theo conceptEventId cũ nhận 409. Đã có test `SubmitConcept_IncrementsConceptVersionNumber_AndRecordsServerSideSha`, `ConfirmCanon_WhenConceptEventMismatched_ReturnsConflict`.
- Test hẹp Bible + quyền: 266/266.

2026-12-06 FE `78a5b0e1` (trungkien): #1 Writer bấm 'Xác nhận tạo hình' trên concept đang chờ trong workbench (bibleService.endorseRevision), Editor thấy dấu đã xác nhận; #7 ô chọn thời kỳ ở Gate/cast hiện đúng bản đang kế thừa và ẩn bản cũ hơn cùng thời kỳ (visibleRevisionOptions). Vitest BibleEntityDetailModal, ChapterCastEntityCard. Còn mở: #6 (DB deploy, phiên cloud không truy cập được), panel 'Hồ sơ' ở rail trái artist desk chưa theo thời kỳ đã gắn (thấp), form nộp concept của Artist nên để trường nội dung chỉ đọc.

2026-12-07: Đã truy vấn chỉ đọc PostgreSQL local. Database hiện tại không có hai ID Dragonball của YAMCHA/KRILLIN ghi ở biên bản 2026-12-05 và không có dòng khớp mẫu lỗi DetailsJson hoặc snapshot. Kết quả này không xác minh lại bản ghi trên DB dev cũ. Chưa có kết nối chỉ đọc tới DB deploy nên AC #6 vẫn mở.

2026-12-07 Kiên chốt không xử lý dữ liệu cũ: bỏ AC #6 (dọn DetailsJson YAMCHA/KRILLIN và kiểm DB deploy). 3 snapshot hỏng YAMCHA v3, v4 và KRILLIN v2 để nguyên, không tạo bản thay thế, không chạy truy vấn trên DB deploy. Lỗi gây hỏng đã sửa trong DTO nên dữ liệu mới không bị ảnh hưởng. Còn hai việc FE nhỏ nằm ngoài AC: panel 'Hồ sơ' ở rail trái artist desk chưa theo thời kỳ đã gắn, và form nộp concept của Artist nên để trường nội dung chỉ đọc.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã sửa các lệch spec Bible tìm thấy khi rà và chạy tay 4 vai ngày 05/12:
- **Q20 (#1):** Writer xác nhận tạo hình concept, Editor thấy dấu xác nhận (FE `78a5b0e1`).
- **Mục 2 (#2):** BE bỏ qua các trường nội dung Artist gửi khi nộp concept, giữ định nghĩa của Writer.
- **Mục 4 (#2):** nộp lại khi đang chờ Editor vẫn được phép. Editor khoá theo sự kiện cũ thì nhận 409 (BE `9d77fecd`).
- **#3:** Producer nhận 403 khi xoá bản sửa đổi Bible.
- **#4:** người nói NARRATION/caption không tạo stub Nhân vật chặn Gate 1 (BE `1cf9ac22`).
- **#5:** chuỗi era trong vi đã dịch (FE `f376d1cb`). Ô chọn bản ở Gate hiện đúng bản đang kế thừa (FE `78a5b0e1`).
- **Docs:** sửa CODEBASE_MAP và INDEX (hub `df47247`).

Kiểm chứng: test hẹp Bible + quyền 266/266 (05/12); Vitest BibleEntityDetailModal và ChapterCastEntityCard (06/12). Mình không chạy lại test khi đóng task.

Kiên chốt 07/12 không xử lý dữ liệu cũ, nên AC dọn DB đã bỏ. Các snapshot hỏng YAMCHA v3, v4 và KRILLIN v2 để nguyên. DB deploy không kiểm.

Hai việc FE nhỏ còn lại chuyển sang TASK-41.7:
- panel Hồ sơ ở bàn Artist chưa theo thời kỳ đã gắn;
- form concept của Artist chưa để trường nội dung chỉ đọc.
<!-- SECTION:FINAL_SUMMARY:END -->
