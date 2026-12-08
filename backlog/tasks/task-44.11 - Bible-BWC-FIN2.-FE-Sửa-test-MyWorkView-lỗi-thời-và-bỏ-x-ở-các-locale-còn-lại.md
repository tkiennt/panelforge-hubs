---
id: TASK-44.11
title: >-
  [Bible] BWC-FIN2. [FE] Sửa test MyWorkView lỗi thời và bỏ {{x}} ở các locale
  còn lại
status: Done
assignee: []
created_date: '2026-12-07T07:44:25Z'
updated_date: '2026-12-07T07:51:12Z'
labels:
  - bible
  - frontend
  - i18n
dependencies: []
modified_files:
  - panelforge-fe/src/locales/vi/artist.json
  - panelforge-fe/src/locales/en/artist.json
  - panelforge-fe/src/locales/vi/publisher.json
  - panelforge-fe/src/locales/en/publisher.json
  - panelforge-fe/src/locales/vi/shared.json
  - panelforge-fe/src/locales/en/shared.json
  - panelforge-fe/src/locales/vi/workspace.json
  - panelforge-fe/src/locales/en/workspace.json
  - panelforge-fe/src/lib/i18n.test.tsx
  - panelforge-fe/src/shared/features/collaboration/MyWorkView.test.tsx
parent_task_id: TASK-44
priority: low
type: bug
ordinal: 396000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Left over from TASK-44.10, which Kiên asked to finish.
- The MyWorkView test "Artist xuyên chương mở Artist Desk…" expects `submitStageTasks('chap-1', ['cell-submit'], undefined)`, but the service now takes only `(chapterId, taskIds)`. So the test fails on trungkien even though the code is correct.
- The project's i18n replaces only `{x}`. Five keys still use `{{x}}` in both vi and en: artist `fontShrunkTitle`, publisher `desk.scheduleSubtitle`/`desk.subtitle`, shared `dashboard.target`/`dashboard.wait.*`, and workspace `producer.settings.publishers.grantedSince`/`revokeDesc`. Users see stray braces (e.g. "{12}px").
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The MyWorkView test matches the current submitStageTasks(chapterId, taskIds) signature and passes
- [x] #2 No string in src/locales uses {{x}}; the placeholders render without braces
- [x] #3 typecheck, i18n:check and the targeted tests pass
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Two leftovers from TASK-44.10 fixed (FE only, no logic change).

What changed:
- Locales: switched `{{x}}` to `{x}` in artist (`fontShrunkTitle`), publisher (`desk.scheduleSubtitle`, `desk.subtitle`), shared (`dashboard.target`, `dashboard.wait.*`, not used in code yet) and workspace (`producer.settings.publishers.grantedSince`, `revokeDesc`), vi and en.
- New guard test in `src/lib/i18n.test.tsx`: scans every locale file for `{{x}}` and checks `publisher.desk.subtitle` fills the studio name.
- MyWorkView test: the `submitStageTasks` assertion now matches the current `(chapterId, taskIds)` signature, so it no longer expects a third `undefined`.
- Email-template `{{name}}` in the admin templates is backend syntax, left as is.

Commits (panelforge-fe, local, not pushed):
- c22b050b fix(ui): drop double-brace placeholders and fix stale submit test
- 82c68c98 merge into trungkien

Verification on trungkien:
- typecheck OK, i18n:check 100%.
- vitest i18n, MyWorkView, StudioPublishersPanel, LetteringPropertyPanel: 35/35.
- In the sandbox, publisher tests too: 55/55.
<!-- SECTION:FINAL_SUMMARY:END -->
