---
id: TASK-90.9
title: RDS-08. Codemod chuyển màn sang token và primitive theo từng thư mục
status: To Do
assignee: []
created_date: '2026-12-14T07:12:41Z'
updated_date: '2026-12-16T05:52:36Z'
labels:
  - v3
  - RDS
  - fe
  - hold
milestone: m-0
dependencies:
  - TASK-90.7
  - TASK-90.8
  - TASK-90.33
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: chore
ordinal: 533000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đổi khoảng 8.500 chỗ bằng tay thì chậm và dễ lệch. Codemod đọc bảng ánh xạ đã duyệt và chạy theo từng thư mục, mỗi đợt một commit kèm test của thư mục đó, nên lỗi khoanh được và hoàn tác được.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script codemod đọc RDS_TOKEN_MAP, không ghi cứng bảng trong code
- [ ] #2 Chỗ không chắc được gắn chú thích RDS-REVIEW, script không đoán
- [ ] #3 Mỗi thư mục một commit, test của thư mục xanh sau mỗi đợt
- [ ] #4 data-testid không đổi
- [ ] #5 Baseline của chốt chặn RDS-07 giảm sau mỗi đợt
<!-- AC:END -->
