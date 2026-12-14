---
id: TASK-87
title: '[V3] Sửa 7 lỗi tìm thấy khi khảo sát v3 (F1–F7)'
status: To Do
assignee: []
created_date: '2026-12-14T07:07:19Z'
labels:
  - v3
  - v3-fix
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/30_V3_MASTER_PLAN.md
priority: high
type: bug
ordinal: 499000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Lúc khảo sát code cho version 3 (2026-12-14), nhóm tìm ra 7 lỗi đang có trên bản v2.0.0: tiền vào bị mất dấu, đối soát SePay không chạy, hoàn tiền trùng, ba luật kiểm mạch truyện không chạy, job nháp ảnh AI không bật, nút gỡ khoá duyệt không hiện, thư viện thừa. Các lỗi này không cần chờ v3, sửa trên nhánh làm việc rồi lên main theo lệnh Kiên. Danh sách và bằng chứng: plan 30 §4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Cả 7 subtask F1–F7 ở trạng thái Done
- [ ] #2 Plan 30 §4 ghi commit sửa của từng lỗi
<!-- AC:END -->
