---
id: TASK-90.9
title: RDS-08. Bảng ánh xạ và codemod chuyển màn sang token, primitive
status: To Do
assignee: []
created_date: '2026-12-14T07:12:41Z'
updated_date: '2026-12-25T07:43:39Z'
labels:
  - v3
  - RDS
  - fe
  - hold
milestone: m-0
dependencies:
  - TASK-90.4
  - TASK-90.5
  - TASK-90.7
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
Còn 3.013 chỗ ghi cứng màu và khoảng 1.300 phần tử thô (đo 2026-12-25). Đổi tay thì chậm và dễ lệch. Codemod đọc bảng ánh xạ đã duyệt, chạy theo từng thư mục nên lỗi khoanh được và hoàn tác được. Gồm cả RDS-07a (TASK-90.8 cũ). Plan 33 §2A.4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script codemod đọc RDS_TOKEN_MAP, không ghi cứng bảng trong code
- [ ] #2 Chỗ không chắc được gắn chú thích RDS-REVIEW, script không đoán
- [ ] #3 Mỗi thư mục một commit, test của thư mục xanh sau mỗi đợt
- [ ] #4 data-testid không đổi
- [ ] #5 Baseline của chốt chặn RDS-07 giảm sau mỗi đợt
- [ ] #6 RDS_TOKEN_MAP.md có token hoặc primitive đích cho mọi class thô đang dùng; chỗ không chắc ghi rõ cần xem tay
- [ ] #7 Kiên duyệt bảng ánh xạ trước khi chạy codemod
<!-- AC:END -->
