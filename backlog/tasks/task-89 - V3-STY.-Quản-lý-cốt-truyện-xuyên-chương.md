---
id: TASK-89
title: '[V3] STY. Quản lý cốt truyện xuyên chương'
status: In Progress
assignee: []
created_date: '2026-12-14T07:07:33Z'
updated_date: '2026-12-18T04:44:49Z'
labels:
  - v3
  - STY
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/note/plans/30_V3_MASTER_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
priority: medium
type: feature
ordinal: 501000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cốt truyện hiện chỉ là hai ô văn bản (StoryArc của Series, Outline của chương), không có tuyến truyện, trạng thái nhân vật theo chương hay tóm tắt chương, và AI kiểm nhất quán không đọc được các chương trước. Kiên chốt (V3-D3, V3-D4): làm đủ arc nhiều chương, tuyến truyện mở/đóng, trạng thái nhân vật theo chương, AI kiểm mâu thuẫn; Writer sở hữu cốt truyện, vai khác góp ý và sửa. Kịch bản và Bible giữ luật V2.6. Thiết kế ở plan 32; cần Kiên chốt Q61, Q62 trước các task tạo dữ liệu mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi subtask STY ở trạng thái Done
- [ ] #2 Q61 đã ghi ở Master Spec V3 §2 (2026-12-15); Q62 ghi vào spec V3 trước khi code STY-07
- [ ] #3 Plan 32 cập nhật trạng thái từng task
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: Q61 đã chốt, thiết kế dữ liệu và quyền ở Master Spec V3 §7. Plan 32 có thêm STY-11..17 (Writer tạo chương, Kho kịch bản, Gate 1, ẩn DraftPerStep, số trang, góp ý kịch bản) chưa có task backlog; thứ tự làm theo plan 34 (P0).

2026-12-18 orchestrator wave: F4 (TASK-87.4) fixed BE 6eda6e99. 89.2 summary BE merged dde5c412 (Codex). Running in parallel: 89.1 FE (agy, panelforge-agent-sty-01), 89.2 FE summary UI (Codex, panelforge-agent-sty-02-fe), 89.4 StoryFact BE + DetailsJson backfill (Codex, panelforge-agent-sty-04-be). Next: 89.4 FE grid, 89.5 StoryRevision/comments, 89.6 rules, 89.8 tab + context column. 89.7 blocked on Q62.
<!-- SECTION:NOTES:END -->
