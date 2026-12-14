---
id: TASK-88.6
title: UHC-05. Màn "Cần xử lý" cho Producer, Admin và người liên quan
status: To Do
assignee: []
created_date: '2026-12-14T07:09:38Z'
labels:
  - v3
  - UHC
  - fe
milestone: m-0
dependencies:
  - TASK-88.1
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-88
priority: medium
type: feature
ordinal: 516000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các tình huống UHC-01..04 chỉ có ích nếu người có quyền thấy và bấm xử lý được. Producer cần khối "Cần xử lý" ở tổng quan Studio và Series; người liên quan thấy dòng của mình trong Việc của tôi; Admin thấy các loại tiền mới ở màn ngoại lệ tiền vào. Dựng trên primitive mới của plan 33 nếu đã có, để không làm hai lần.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Producer thấy danh sách tình huống đang mở của Studio và của từng Series, lọc được theo loại
- [ ] #2 Mỗi dòng có nút xử lý tương ứng; bấm xong dòng đóng và ghi người xử lý
- [ ] #3 Người liên quan thấy tình huống của mình trong Việc của tôi
- [ ] #4 Admin thấy các loại ngoại lệ tiền mới
- [ ] #5 Chuỗi hiển thị song ngữ vi/en, i18n:check xanh
- [ ] #6 Test view liên quan xanh
<!-- AC:END -->
