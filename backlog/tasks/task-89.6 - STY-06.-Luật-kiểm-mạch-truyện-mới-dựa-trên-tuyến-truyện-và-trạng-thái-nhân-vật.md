---
id: TASK-89.6
title: STY-06. Luật kiểm mạch truyện mới dựa trên tuyến truyện và trạng thái nhân vật
status: Done
assignee: []
created_date: '2026-12-14T07:10:50Z'
updated_date: '2026-12-18T11:09:35Z'
labels:
  - v3
  - STY
  - be
  - consistency
milestone: m-0
dependencies:
  - TASK-89.3
  - TASK-89.4
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-89
priority: medium
type: feature
ordinal: 522000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi đã có tuyến truyện và dữ kiện nhân vật theo chương, kiểm nhất quán bằng luật code bắt được các lỗi rẻ mà chắc: nhân vật xuất hiện sau khi chết, ở hai nơi trong cùng chương, giải nút trước khi cài, tuyến truyện quá hạn giải quyết. Dùng lại vòng triage và lịch sử của ConsistencyFinding hiện có. Danh sách luật và mức ở plan 32 §4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Các luật sống chết, đạo cụ, bí mật đọc dữ kiện nhân vật theo chương thay cho DetailsJson
- [x] #2 Nhân vật ở hai địa điểm trong một chương không có dòng di chuyển cho ra cảnh báo
- [x] #3 Mốc giải đứng trước mốc cài cho ra cảnh báo
- [x] #4 Tuyến mở quá chương dự kiến cho ra cảnh báo và một tình huống cần xử lý
- [x] #5 Chế độ kể (hồi tưởng, mơ, nói dối, tin đồn) được miễn như luật hiện có
- [x] #6 Mỗi luật có unit test cả trường hợp báo và không báo
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-18: Codex worker ctx_4308f12836b2 in worktree panelforge-agent-sty-06-be, brief _scratch/.agy-runs/tasks/sty-06-be.md. Attention-item hookup skipped (TASK-88.1 not built).

2026-12-18 merged trungkien e7f3f7da (Codex 6d09d53f + review fix 382bd19f). Rules: CHARACTER_AFTER_DEATH / PROP_NOT_BEFORE / KNOWLEDGE_BEFORE_REVEAL read StoryFact when the series has facts (Present lines only), else legacy DetailsJson; revealedFromChapter still from DetailsJson. New Warnings CHARACTER_TWO_PLACES, THREAD_PAYOFF_BEFORE_SETUP (earliest live setup), THREAD_OVERDUE (checked ChapterNumber > PlannedPayoffChapter; differs from N4 frozen horizon). AC #4 attention item left for TASK-88.1. Consistency tests 86 pass (2 known Postgres-password failures).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Rules merged e7f3f7da. AC#4 closed by ThreadOverdueDetector on the attention base (TASK-88.1, merged 2026-12-18): open thread past its planned payoff chapter opens an attention item and notifies.
<!-- SECTION:FINAL_SUMMARY:END -->
