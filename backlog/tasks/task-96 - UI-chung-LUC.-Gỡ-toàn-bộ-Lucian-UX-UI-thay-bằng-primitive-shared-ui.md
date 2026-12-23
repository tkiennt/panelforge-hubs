---
id: TASK-96
title: '[UI chung] LUC. Gỡ toàn bộ Lucian UX/UI, thay bằng primitive shared/ui'
status: To Do
assignee: []
created_date: '2026-12-23T05:29:08Z'
labels:
  - fe
  - ui
  - lucian
dependencies: []
references:
  - TASK-90.21
documentation:
  - docs/note/plans/35_LUCIAN_REMOVAL_PLAN.md
  - docs/note/plans/IDENTITY_REVIEW.md
priority: medium
type: chore
ordinal: 591000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 2026-12-23: gỡ hết phần port từ Lucian UX/UI Prompt (lucianlabs.dev) khỏi panelforge-fe và thay bằng component thường. Lý do: 34 file CSS Lucian (4.681 dòng) cùng bộ token --ux-* mang bóng, blur và bo góc riêng, trái với bản sắc phẳng vừa chốt. Khoảng 1/3 trong số đó là code chết, làm agent đọc nhầm thành luật. Plan 33 RDS-21 vốn xếp việc này sau Figma; plan 35 kéo lên làm ngay. Quyết định LQ-1..6 đã chốt, xem plan 35 §5. Liên quan TASK-90.21.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 src/ không còn file, import, class u###-*, pf-delete-* hay var(--ux-*) nào của Lucian
- [ ] #2 Các subtask LUC-0..5 đều Done
- [ ] #3 ui:check chặn việc dùng lại Lucian
- [ ] #4 Tài liệu hub (AGENTS, DESIGN_RULES, plan 33, RDS_TOKEN_MAP) không còn coi Lucian là một phần stack
<!-- AC:END -->
