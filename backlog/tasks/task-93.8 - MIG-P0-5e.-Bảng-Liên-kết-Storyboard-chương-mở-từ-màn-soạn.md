---
id: TASK-93.8
title: MIG-P0-5e. Bảng Liên kết Storyboard chương mở từ màn soạn
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-16T08:08:24Z'
updated_date: '2026-12-17T04:33:38Z'
labels:
  - v3
  - MIG
  - P0
  - fe
  - writer
milestone: m-0
dependencies:
  - TASK-93.5
  - TASK-93.7
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
parent_task_id: TASK-93
priority: medium
type: feature
ordinal: 576000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tầng thứ hai của mock Liên kết: lưới trang × khung của một chương, chọn khung thì nối tới mục Bible và tuyến liên quan, giúp Writer soát cả chương trước khi gửi duyệt. MIG-Q1 mở tầng này từ màn soạn. Dùng lại dữ liệu của GetChapterStoryboard (MIG-P0-5b) và nút, đường nối của bảng Toàn Series (MIG-P0-5d). Plan 34 MIG-15.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Từ màn soạn mở được Storyboard chương: lưới trang × khung ở giữa, arc và chương bên trái, Bible và tuyến bên phải
- [x] #2 Chọn khung thì sáng mục liên quan; Mở trong kịch bản về chế độ Theo khung đúng khung đó
- [x] #3 Dùng chung component nút và đường nối với bảng Toàn Series
- [x] #4 Bàn phím và màn 390px như bảng Toàn Series
- [x] #5 Test component xanh; chuỗi song ngữ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17 BE storyboard query merged trungkien 93646981 (46e02e69). Contract (also feeds TASK-93.5 panel-links column):
GET api/chapters/{chapterId}/storyboard, any series role. GY-1: series Writer sees the live script (versionShown null); other roles see LastSubmittedVersion (never submitted → 409 CONFLICT); after Frozen everyone sees the frozen version. 403 non-member, 404 missing.
{chapter:{id, chapterNumber, title, scriptStatus, versionShown:{id, number}|null}, pages:[{pageNumber, panels:[{panelId|null, panelNumber, readingOrder|null, direction|null, lines:[{scriptLineId|null, lineOrder (1-based in view), type, characterName, text, narrationMode|null, bibleLinks:[{bibleEntryId, surfaceText}]}], bibleEntries:[{id, name, category, canonStatus, lineIds}] (line refs + panel cast), beats:[{beatId, threadId, threadTitle, threadKind, beatKind, scriptLineId, quotedText, isRetracted:false}]}]}], unplacedLines:[line], chapterBeats:[beat] (no line, or line not on a panel), threads:[{id, title, kind, status}] (all series threads)}.
Notes: snapshot rows via ScriptSnapshotBuilder (same as GET script-versions/{id}); narrationMode and readingOrder from current tables; retracted beats excluded; beats whose line is not in the shown version are skipped.

2026-12-17 FE merged trungkien 1f2e6387 (abf44baf). Claude subagent. ChapterStoryboardBoard.tsx in shared/features/story, opened as full Modal from a 'Bảng liên kết' toolbar button in the script editor (mounted only while open). Left: arcs containing the chapter + chapter node; middle: page × panel grid; right: Bible entries + threads. Edges: panel→entry, panel→thread (beat letters), chapter→thread (chapterBeats), arc→chapter. Reuses LinkNode/LinkConnectors. 'Mở trong kịch bản' keeps the editor path/query and adds mode=panels&panelId={id} (panel mode lands with TASK-93.5). 409 → empty state. Checks on trungkien: tsc clean, i18n:check + ui:debt green, story + ScriptEditorView 61/62 (only the known CANNOT_DELETE banner failure). Unplaced lines shown as a count only.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Chapter storyboard link board opened from the script editor: page × panel grid with arcs, chapter, Bible entries and plot threads, same node/connector components and keyboard/narrow behaviour as the series board, and a deep link back into panel mode. Merged FE trungkien 1f2e6387.
<!-- SECTION:FINAL_SUMMARY:END -->
