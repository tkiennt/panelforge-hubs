---
id: TASK-90.2
title: RDS-01a. Token đi từ Figma vào code qua một lệnh build
status: To Do
assignee: []
created_date: '2026-12-14T07:11:56Z'
updated_date: '2026-12-25T07:43:02Z'
labels:
  - v3
  - RDS
  - fe
  - design
  - hold
milestone: m-0
dependencies:
  - TASK-90.1
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: task
ordinal: 526000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Vì bản sắc được vẽ trên Figma (RDS-Q5), token nên đi thẳng từ Figma vào code để designer đổi màu là code nhận theo, không ai chép tay giá trị. Plan 33 §2A.5 đề xuất Tokens Studio xuất JSON và Style Dictionary sinh file theme CSS theo tầng gốc và tầng ngữ nghĩa của §2A.1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Token Figma xuất được ra file JSON lưu trong repo FE
- [ ] #2 Một lệnh npm sinh file theme CSS cho từng bộ (sáng, tối) theo tầng gốc và ngữ nghĩa
- [ ] #3 Đổi một màu trong Figma, xuất lại, chạy lệnh thì CSS đổi đúng một chỗ
- [ ] #4 Hướng dẫn xuất và build ghi trong plan 33 hoặc DESIGN_RULES v3
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25, Kiên chốt: bỏ Figma nên bỏ cả đường Tokens Studio và Style Dictionary. Token sửa thẳng trong src/styles/themes (plan 33 §2A.5). Lưu trữ, không tính là Done.
<!-- SECTION:NOTES:END -->
