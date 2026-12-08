---
id: TASK-3.1
title: '[Artist] C1. Đối chiếu số khung trang với kịch bản đã khoá'
status: Done
assignee: []
created_date: '2026-11-29T06:47:32Z'
updated_date: '2026-12-05T08:50:41Z'
labels:
  - artist
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-3
priority: high
ordinal: 303000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bàn Artist không so số khung với kịch bản (frozenScriptVersionId). Đếm khung dự kiến mỗi trang bằng hàm thuần trong src/roles/artist/lib, hiện badge {có}/{cần} trên dải trang, chặn nộp Pencil khi lệch. Không sửa panelDetection.ts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Hàm đếm khung có test (2 trang, 3 và 4 khung)
- [ ] #2 Trang lệch hiện badge amber {có}/{cần}
- [ ] #3 Nộp Pencil bị chặn khi lệch, qua khi bằng; Ink/Color/Letter không chặn
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (e12cdc1): đếm khung từ bản kịch bản khoá, badge trên dải trang, chặn nộp Pencil khi lệch.
<!-- SECTION:NOTES:END -->
