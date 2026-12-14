---
id: TASK-90.3
title: RDS-02. DESIGN_RULES v3 cho bản sắc mới
status: To Do
assignee: []
created_date: '2026-12-14T07:11:58Z'
updated_date: '2026-12-14T07:35:14Z'
labels:
  - v3
  - RDS
  - docs
  - hold
milestone: m-0
dependencies:
  - TASK-90.1
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-90
priority: high
type: docs
ordinal: 527000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
DESIGN_RULES hiện tại gắn với bản sắc Warm Stone và mực cam, và đã lệch code ở vài mục (font body, token Admin). Agent và người làm FE cần một bộ luật mới khớp bản Figma trước khi code, kể cả bảng ghi đè quy tắc chống slop (§10 cũ gắn với bản sắc cũ).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có docs/spec/DESIGN_RULES_V3.md: token ngữ nghĩa, thang chữ, khoảng cách, bo góc, bóng đổ, chuyển động, màu trạng thái và giai đoạn, dark mode
- [ ] #2 Mọi cặp chữ/nền ngữ nghĩa đạt tương phản AA
- [ ] #3 Bảng ghi đè quy tắc chống slop viết lại cho bản sắc mới
- [ ] #4 AGENTS.md, CODEBASE_MAP trỏ sang bản mới; bản cũ chuyển archive khi RDS xong
<!-- AC:END -->
