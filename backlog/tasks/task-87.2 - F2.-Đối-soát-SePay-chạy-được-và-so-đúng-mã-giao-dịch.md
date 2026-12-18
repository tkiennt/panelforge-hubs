---
id: TASK-87.2
title: F2. Đối soát SePay chạy được và so đúng mã giao dịch
status: In Progress
assignee: []
created_date: '2026-12-14T07:08:23Z'
updated_date: '2026-12-18T11:09:21Z'
labels:
  - v3
  - v3-fix
  - payments
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
parent_task_id: TASK-87
priority: high
type: bug
ordinal: 505000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn đối soát SePay của Admin luôn báo lỗi vì BE chưa có class nào cài ISepayTransactionsClient. Ngoài ra đối soát so theo sepay:{ReferenceCode} trong khi webhook lưu sepay:{Id}, nên khi chạy được cũng sẽ báo lệch giả. Tương ứng UHC-M2 ở plan 31 (phần chạy theo lịch thuộc UHC-04).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Admin bấm đối soát nhận được danh sách giao dịch từ SePay thay vì lỗi
- [x] #2 Giao dịch đã vào qua webhook được coi là khớp, không báo lệch giả
- [x] #3 Khoá API SePay lấy từ cấu hình, không ghi trong code
- [x] #4 Có test cho phần so khớp với client giả
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-18 merged BE trungkien 780de09c: SepayTransactionsClient (typed HttpClient, key from config), unified key sepay:{Id} via SepayReference, tests with fake client. AC#1 not verified: needs a real SePay API key on a running env. Daily schedule goes to TASK-88.5 (Codex uhc-05-be).
<!-- SECTION:NOTES:END -->
