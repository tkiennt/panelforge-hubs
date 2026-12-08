---
id: TASK-58
title: >-
  [UI chung] UXC. Refactor giao diện theo skill: chữ gọn, một nhãn cho một hành
  động, kiểm tra người dùng cho từng màn
status: To Do
assignee: []
created_date: '2026-12-08T04:49:00Z'
labels:
  - ui
  - copy
  - i18n
  - frontend
dependencies: []
references:
  - TASK-57
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
  - panelforge-hub/.agents/skills/ux-microcopy/SKILL.md
  - panelforge-hub/docs/spec/DESIGN_RULES.md
  - panelforge-hub/docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
priority: medium
type: enhancement
ordinal: 406000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên (2026-12-08): many screens read verbose and messy. Titles repeat context or join two ideas with "/". One action has several labels ("Mở trình soạn kịch bản" / "Làm tiếp" / "Viết"). Notes sit inside titles, and the main action is an underlined link. Kiên asked for a UI refactor plan that applies the skills (`ux-microcopy`, which now includes rules from content-designer/ux-writing-skill and Anthropic ux-copy, plus antislop-ui/human/layoutmobile, checklist-design, modern-web-guidance).

Measured 2026-12-08 (heuristic, upper bound) over 16,559 strings per language:
- 241 vi strings joined with " / "
- 364 long titles
- 372 en Title Case strings
- 97/129 filler phrases (vi/en)
- 92 "thành công"
- 32 internal codes shown in the UI

Root causes: there is no canonical label list, the length rules are scattered and inconsistent (DESIGN_RULES §9, plan 08 §6, the skill), and nothing checks string content.

Plan 21 (`UXC`) runs alongside plan 20 (`VHC`, TASK-57):
- VHC fixes color, surface layers and primitives.
- UXC fixes copy and per-screen structure, and defines the "skill pass" each screen must go through.
- Screens that belong to a VHC wave get UXC done in the same wave and the same commit, by the same owner, so no file is edited twice.

Q1–Q6 in plan 21 §6 still need Kiên's decision.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Kiên has decided Q1–Q6 in plan 21 §6 and the decisions are recorded in the plan
- [ ] #2 Every screen in waves UXC-03..09 has passed the skill pass (plan 21 §2.3) and has a row in plan 21 §3.3 with before/after screenshots
- [ ] #3 copy:check blocks the hard rules ({{x}}, internal codes, filler phrases, 'thành công/successfully', vague errors) and they are at zero
- [ ] #4 Length-rule violations are down at least 70% from plan 21 §1.1; every remaining one is in the allowlist with a reason
- [ ] #5 The same business action uses the same label key from the canonical list on every screen
- [ ] #6 i18n:check, typecheck and the tests of every touched file pass
- [ ] #7 Subtasks UXC-01..UXC-10 are Done
<!-- AC:END -->
