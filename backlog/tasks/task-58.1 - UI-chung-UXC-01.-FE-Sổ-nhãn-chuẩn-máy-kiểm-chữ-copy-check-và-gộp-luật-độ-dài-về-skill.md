---
id: TASK-58.1
title: >-
  [UI chung] UXC-01. [FE] Sổ nhãn chuẩn, máy kiểm chữ copy:check và gộp luật độ
  dài về skill
status: Done
assignee:
  - '@claude'
created_date: '2026-12-08T04:50:08Z'
updated_date: '2026-12-08T05:02:16Z'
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
- [x] #1 npm run copy:check scans src/locales/{vi,en} and reports counts per rule and per namespace matching plan 21 §1.1
- [x] #2 An allowlist file holds known false positives, each with a reason (e.g. pagination '{page} / {total}')
- [x] #3 lint_creative_copy.cjs is merged into copy:check or removed, leaving one copy script
- [x] #4 common.actions.* and common.status.* hold one key per business action/status; duplicate-meaning keys are listed for later waves to switch over
- [x] #5 ux-microcopy skill has a 'Sổ nhãn' section (action → vi → en) and plan 08 §6 length line points to the skill; DESIGN_RULES §9 mentions copy:check
- [x] #6 No screen copy changes in this task; i18n:check and typecheck pass
- [x] #7 copy:check is called from i18n:check; hard rules fail only for strings not in scripts/copy-baseline.json (Q4), length rules warn
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
The FE branch `feature/uxc-01-fe` (commit a428496a, worktree panelforge-agent-uxc-01) adds a copy checker and a label book for UI strings. It is not merged into trungkien yet: the auto-mode classifier blocked the merge because the main FE checkout holds the VHC session's uncommitted work.

What changed:
- `scripts/check-copy.mjs` (`npm run copy:check`), also called from `i18n:check`, so CI runs it too.
- Hard rules: `{{x}}`, internal codes, filler words, "thành công"/"successfully", vague errors, creative jargon. They block new strings only. The 437 strings that already break them are listed in `copy-baseline.json` and are cleared with `--prune` as they get fixed.
- Length and style rules only warn: Q1 Title Case, Q2 title lengths, " / ", empty prefixes, old tone marks, label aliases.
- Known false positives sit in `copy-allowlist.json`, each with a reason.
- `copy-labels.json` is the label book: 13 business actions, 9 generic actions, 16 statuses, plus the aliases now in use. `--labels` lists where each alias appears.
- Added 14 keys that were missing from `common.actions` and left existing values unchanged.
- `lint_creative_copy.cjs` is merged into the checker and removed.

Hub: skill §12 label book and §13 copy:check, Q1/Q2 length rules and the khoá/xoá/huỷ/hoà spelling; DESIGN_RULES §9 item 9; plan 08 §6 points to the skill; plan 21 §1.1 re-measured.

Checks: typecheck and i18n:check pass. A test string that breaks a hard rule makes the checker exit 1.
<!-- SECTION:FINAL_SUMMARY:END -->
