---
id: TASK-58.7
title: >-
  [UI chung] UXC-07. [FE] Chữ và skill pass cho bàn soạn kịch bản, bàn vẽ
  Artist, bàn chữ Letterer và bàn dịch
status: Done
assignee: []
created_date: '2026-12-08T04:50:14Z'
updated_date: '2026-12-08T07:08:35Z'
labels:
  - ui
  - copy
  - frontend
  - writer
  - artist
  - letterer
dependencies:
  - TASK-58.2
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
  - panelforge-hub/docs/note/plans/16_LETTERER_DESK_UI_PLAN.md
  - panelforge-hub/docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
parent_task_id: TASK-58
priority: medium
type: enhancement
ordinal: 413000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The workbench desks are not in any VHC wave, but they are where people spend most of their time, so the text there should be the shortest. Namespaces `writer` and `artist` have about 170 flagged strings, and `artist.lettering.*` shows BR codes to users. Plan 16 (Letterer desk) and plan 19 (AI Studio) may be editing the same files, so claim the work on TEAM_WORKBOARD first.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script editor, Artist desk, Letterer desk and translation desk passed the skill pass with before/after screenshots and rows in plan 21 §3.3
- [ ] #2 Craft terms (balloon, SFX, reading order) follow plan 08 §6 and the Ubiquitous Language glossary
- [ ] #3 No BR codes remain in writer/artist strings
- [ ] #4 Text-based tests updated; i18n:check, typecheck, copy:check pass
<!-- AC:END -->
