---
id: TASK-90.7
title: RDS-07. Chốt chặn mới cấm màu thô, giá trị tuỳ ý và phần tử thô
status: To Do
assignee: []
created_date: '2026-12-14T07:12:38Z'
updated_date: '2026-12-25T07:43:35Z'
labels:
  - v3
  - RDS
  - fe
  - hold
milestone: m-0
dependencies:
  - TASK-90.4
  - TASK-90.27
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: chore
ordinal: 531000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ui:check và ui:debt đã chặn màu thô, giá trị tuỳ ý và phần tử thô, có baseline và chạy trong CI. Ngày 2026-12-25 ui:debt đang đỏ trên trungkien: 15 file vượt baseline (Artist, Letterer, Reader, Publisher), nên bước đó của CI sẽ lỗi. Cần đưa về xanh trước khi chạy codemod, và bổ sung luật còn thiếu.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Lint báo palette Tailwind thô, giá trị tuỳ ý bg-[ text-[ border-[, hex trong TSX
- [ ] #2 Lint báo button, input, select, textarea, table thô khi đã có primitive tương ứng
- [ ] #3 Lint báo class màu truyền vào primitive
- [ ] #4 Baseline ghi số lần hiện có, chỉ được giảm; CI fail khi tăng
- [ ] #5 Luật cũ gắn bảng màu cũ được gỡ
- [ ] #6 ui:debt xanh trên trungkien mà không nâng baseline của file đã có
<!-- AC:END -->
