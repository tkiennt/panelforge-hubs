---
id: TASK-58.1
title: >-
  [UI chung] UXC-01. [FE] Sổ nhãn chuẩn, máy kiểm chữ copy:check và gộp luật độ
  dài về skill
status: To Do
assignee: []
created_date: '2026-12-08T04:50:08Z'
labels:
  - ui
  - copy
  - i18n
  - frontend
  - tooling
dependencies: []
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
  - panelforge-hub/.agents/skills/ux-microcopy/SKILL.md
parent_task_id: TASK-58
priority: medium
type: task
ordinal: 407000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Every later UXC wave needs three things:
- A canonical list of action and status labels, so the same action stops getting different labels on different screens.
- A machine check of string content. `i18n:check` only checks that vi/en have the same keys.
- A single source for the length rules. DESIGN_RULES §9, plan 08 §6 and the skill currently disagree.

The existing `panelforge-fe/scripts/lint_creative_copy.cjs` is not wired into package.json and only scans `.tsx`. Plan 21 §1.1 lists the rules and the baseline numbers. Its §2.2 describes the canonical label list.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 npm run copy:check scans src/locales/{vi,en} and reports counts per rule and per namespace matching plan 21 §1.1
- [ ] #2 An allowlist file holds known false positives, each with a reason (e.g. pagination '{page} / {total}')
- [ ] #3 lint_creative_copy.cjs is merged into copy:check or removed, leaving one copy script
- [ ] #4 common.actions.* and common.status.* hold one key per business action/status; duplicate-meaning keys are listed for later waves to switch over
- [ ] #5 ux-microcopy skill has a 'Sổ nhãn' section (action → vi → en) and plan 08 §6 length line points to the skill; DESIGN_RULES §9 mentions copy:check
- [ ] #6 No screen copy changes in this task; i18n:check and typecheck pass
<!-- AC:END -->
