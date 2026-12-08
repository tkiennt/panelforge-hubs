---
id: TASK-58.10
title: >-
  [UI chung] UXC-10. [FE] copy:check chặn luật cứng, nghiệm thu số đo và cập
  nhật tài liệu
status: Done
assignee: []
created_date: '2026-12-08T04:50:18Z'
updated_date: '2026-12-08T07:08:38Z'
labels:
  - ui
  - copy
  - frontend
  - tooling
  - qa
dependencies:
  - TASK-58.2
  - TASK-58.3
  - TASK-58.4
  - TASK-58.5
  - TASK-58.6
  - TASK-58.7
  - TASK-58.8
  - TASK-58.9
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
parent_task_id: TASK-58
priority: medium
type: task
ordinal: 416000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Without a gate, verbose copy and internal codes will come back with the next feature, as `{{x}}` placeholders did before TASK-44.11. Once the waves are done:
- copy:check switches from report mode to blocking for the hard rules. Where it runs depends on Q4.
- The plan records the after numbers.
- Per Q6, the BE `Result.Failure` messages that the FE shows verbatim are rewritten too, starting with the 2 that contain BR codes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 copy:check fails on {{x}}, internal codes, filler phrases, 'thành công/successfully' and vague errors, and runs where Q4 decided
- [x] #2 Length rules stay warnings; remaining hits are below 30% of the plan 21 §1.1 baseline or allowlisted with reasons
- [x] #3 BE messages shown verbatim to users are rewritten per Q6 (at least the 2 with BR codes)
- [x] #4 Plan 21 §1.1 has after numbers, the changelog is updated, and the skill checklist reflects any new rule
<!-- AC:END -->
