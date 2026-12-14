---
id: TASK-90.7
title: RDS-07. Chốt chặn mới cấm màu thô, giá trị tuỳ ý và phần tử thô
status: To Do
assignee: []
created_date: '2026-12-14T07:12:38Z'
updated_date: '2026-12-14T07:35:20Z'
labels:
  - v3
  - RDS
  - fe
  - hold
milestone: m-0
dependencies:
  - TASK-90.4
  - TASK-90.27
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: chore
ordinal: 531000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các chốt hiện có (ui:check, ESLint, badge:check) gắn với bảng màu cũ, ví dụ luật offPaletteNeutral bắt buộc stone-*. Không có chốt mới thì code mới sẽ tiếp tục ghi cứng màu trong lúc chuyển, và v3 lại trôi như v2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Lint báo palette Tailwind thô, giá trị tuỳ ý bg-[ text-[ border-[, hex trong TSX
- [ ] #2 Lint báo button, input, select, textarea, table thô khi đã có primitive tương ứng
- [ ] #3 Lint báo class màu truyền vào primitive
- [ ] #4 Baseline ghi số lần hiện có, chỉ được giảm; CI fail khi tăng
- [ ] #5 Luật cũ gắn bảng màu cũ được gỡ
<!-- AC:END -->
