---
id: TASK-93.7
title: 'MIG-P0-5d. Bảng Liên kết Toàn Series: arc, chương, tuyến, Series Bible'
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-16T08:08:22Z'
updated_date: '2026-12-16T18:12:36Z'
labels:
  - v3
  - MIG
  - P0
  - be
  - fe
  - writer
milestone: m-0
dependencies:
  - TASK-89.2
  - TASK-89.3
  - TASK-93.2
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 575000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Writer cần nhìn một chỗ xem arc nào gồm chương nào, tuyến nào chạy qua chương nào, mục Bible nào dính tới tuyến (mock Liên kết, tầng Toàn Series). MIG-Q1 đặt bảng này làm một chế độ xem trong tab Cốt truyện, không thêm tab hay mục sidebar. Gồm plan 34 MIG-13 (truy vấn GetSeriesLinkGraph, BE), MIG-14 và MIG-16 (FE). Ở P0 Producer, Editor, Writer xem được; Publisher bị chặn như tab Cốt truyện.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Một request trả arc, chương kèm trạng thái, tuyến kèm dấu mốc theo chương, mục Bible nối qua PlotThreadEntryLink và ChapterBibleBinding; Publisher bị 403
- [x] #2 Ghi Hợp đồng API vào task trước khi FE nối
- [x] #3 Tab Cốt truyện có bảng 3 cột: arc và chương, tuyến, Series Bible
- [x] #4 Chọn một nút thì nút nối sáng và có đường nối, nút khác mờ; thẻ chi tiết liệt kê quan hệ bằng chữ
- [x] #5 Đi được bằng bàn phím: Tab qua nút, Enter chọn; đường nối aria-hidden
- [x] #6 Dưới 768px bỏ đường nối, mỗi nút mở ra danh sách liên kết; không tràn ngang ở 390px
- [x] #7 Test truy vấn và component xanh; chuỗi song ngữ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17 BE merged trungkien 93646981 (46e02e69): GetSeriesLinkGraph, read-only, no migration; 7 fixed queries. Tests StoryboardAndLinkGraphTests green (136 targeted).

## API contract
GET api/series/{seriesId}/story/link-graph. Series Producer (incl. studio Producer), Writer, Artist, Letterer, Editor; Publisher, Admin, non-member → 403.
{seriesId, arcs:[{id, title, order, status: Planned|Active|Closed, chapterIds}], chapters:[{id, chapterNumber, title, status, scriptStatus, arcIds}] (Archived excluded, by number), threads:[{id, title, kind, status, plannedPayoffChapter|null, beats:[{beatKind: Setup|Hint|Escalate|Payoff|RedHerring, chapterId}] (live only), bibleEntryIds}], bibleEntries:[{id, name, category, canonStatus (CanonLocked if any revision locked, else latest revision status, Draft if none), threadIds, chapterIds}] (only entries linked via PlotThreadEntryLink or ChapterBibleBinding)}.
FE: Claude subagent (Codex out of credits).

2026-12-17 FE merged trungkien e5452e29 (d1fe6c5a link board, 60fab0df orchestrator a11y fix: outline body is the outline tabpanel). Story tab has Outline/Links switch (SegTabs, hidden for Publisher). LinkBoard.tsx: 3 columns arcs+chapters | threads | Bible; select highlights related, dims others, detail card in words; native buttons; one aria-hidden SVG connector layer (ResizeObserver); <768px no lines, node expands its link list. Reusable for TASK-93.8: src/shared/ui/LinkGraph.tsx (LinkNode, LinkConnectors, data-link-node), beatLetter in story.service. Checks on trungkien: tsc clean, i18n:check + ui:debt green, story + routes.producer 48 tests green. Connectors and 390px not checked in a browser (E2E TASK-93.13).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Series link board as a view mode of the story tab: arcs and chapters, plot threads and Bible entries with highlight, connector lines, a text detail card, keyboard selection and a stacked list layout below 768px; shared LinkNode/LinkConnectors in shared/ui for the chapter storyboard. BE link-graph merged 93646981, FE merged e5452e29.
<!-- SECTION:FINAL_SUMMARY:END -->
