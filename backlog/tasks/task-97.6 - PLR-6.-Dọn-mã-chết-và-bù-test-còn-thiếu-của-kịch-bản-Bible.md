---
id: TASK-97.6
title: PLR-6. Dọn mã chết và bù test còn thiếu của kịch bản, Bible
status: To Do
assignee: []
created_date: '2026-12-25T07:35:31Z'
labels:
  - v3
  - PLR
  - be
  - fe
dependencies: []
documentation:
  - docs/note/plans/01_SCRIPT_PLAN.md
  - docs/note/plans/02_BIBLE_PLAN.md
parent_task_id: TASK-97
priority: low
type: chore
ordinal: 606000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Rà plan 01 và 02 thấy mã không còn ai gọi, hai comment trái với Q32 và ba ca test chưa viết. Để lại thì người sau dễ hiểu sai rằng kịch bản mở lại được.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không còn chapterScriptMachine, ScriptLineRules.RecordRevisionAsync, studioHome.css và biến thể directory của SeriesCompactList nếu xác nhận không ai gọi
- [ ] #2 Comment ở FreezeScriptCommands và ScriptStatus đúng với Q32: khoá kịch bản là vĩnh viễn
- [ ] #3 Có test cho ba ca BIB-12: bỏ liên kết khi đổi chữ, mã băm giữ nguyên khi không có liên kết, giữ công đoạn khi chèn khung
- [ ] #4 Test routes.contributor xanh
- [ ] #5 Không xóa cột DB nào
<!-- AC:END -->
