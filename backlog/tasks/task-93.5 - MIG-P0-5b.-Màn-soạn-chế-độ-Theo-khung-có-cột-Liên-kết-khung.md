---
id: TASK-93.5
title: MIG-P0-5b. Màn soạn chế độ Theo khung có cột Liên kết khung
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-16T08:08:18Z'
updated_date: '2026-12-17T04:46:12Z'
labels:
  - v3
  - MIG
  - P0
  - be
  - fe
  - writer
milestone: m-0
dependencies:
  - TASK-93.4
  - TASK-89.3
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 573000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mock Kịch bản cho Writer xem kịch bản theo trang và khung, chọn một khung thì thấy mục Bible và tuyến truyện nối với khung đó. Dữ liệu Page → Panel → ScriptLine và ScriptLineBibleLink đã có, nhưng màn soạn chỉ có trình soạn văn bản liền, và dựng màn theo khung bằng các API hiện có sẽ phải gọi nhiều lần. Gồm plan 34 MIG-10 (truy vấn GetChapterStoryboard, BE) và MIG-11 (FE). MIG-Q3: chế độ Theo khung không sửa tại chỗ; Sửa khung chuyển sang chế độ văn bản tại dòng đầu khung để chỉ có một trình soạn.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Một request trả đủ trang, khung, dòng, mục Bible gộp theo khung kèm trạng thái Canon, dấu mốc tuyến neo dòng; không N+1
- [x] #2 Writer đọc bản đang làm; vai khác đọc bản gửi gần nhất, chưa gửi lần nào thì 409 (GY-1)
- [x] #3 Ghi Hợp đồng API vào task trước khi FE nối
- [x] #4 Màn soạn có nút đổi chế độ Văn bản / Theo khung; đổi chế độ giữ khung đang chọn
- [x] #5 Chế độ Theo khung có phân trang, thẻ khung kèm lời thoại, cột Liên kết khung với mục Bible và tuyến; phần chưa có dữ liệu thì ẩn
- [x] #6 Writer tạo mục Bible mới từ dòng đang chọn và nối ngay vào dòng
- [x] #7 Sửa khung chuyển sang chế độ văn bản và cuộn tới dòng đầu khung
- [x] #8 Ở 390px cột Liên kết khung xếp xuống dưới, không tràn ngang
- [x] #9 Test module script xanh; chuỗi song ngữ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17 BE GetChapterStoryboard merged trungkien 93646981 (46e02e69); contract written in TASK-93.8 notes (GET api/chapters/{chapterId}/storyboard). FE by Claude subagent (Codex out of credits) in panelforge-agent-mig-p0-5b, then 93.6 in the same worktree. Shared deep link with 93.8: script editor URL query mode=panels&panelId={panelId} opens Theo khung on that panel.

2026-12-17 FE merged trungkien c4727729 (bc7b402f). ScriptPanelMode.tsx + PanelLinksColumn.tsx in roles/writer/views/script-editor; mode switch Văn bản / Theo khung keeps the selected panel; deep link ?mode=panels&panelId={id} (URL follows panel in panel mode; text mode drops both). Panel mode read-only; text editor stays mounted hidden (one editor, MIG-Q3). 'Sửa khung' jumps to the panel heading in text mode (cursor on heading, first line visible). Links column: Bible entries + Canon status, panel beats, chapter beats; empty parts hidden; stacks below at 390px (layout only, browser check in E2E). AC 6 via ScreenplayFlowEditor.registerLinkNewEntry: applies the same draft Bible mark as the floating Bible menu to the excerpt of a saved line, then normal save creates the draft entry and link (action/caption/SFX lines, name 2–100 chars). Storyboard refetches after each save. Checks on trungkien: tsc, i18n:check, ui:debt green; src/roles/writer + story + routes.producer 228/229 (only the known CANNOT_DELETE banner).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Script editor gets a read-only 'Theo khung' mode: paged panel cards with their lines and a 'Liên kết khung' column (Bible entries with Canon status, thread beats), deep link mode=panels&panelId, 'Sửa khung' back to text at that panel, and creating a Bible entry from a line through the existing editor path. BE storyboard 93646981, FE c4727729.
<!-- SECTION:FINAL_SUMMARY:END -->
