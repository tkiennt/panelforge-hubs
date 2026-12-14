---
id: TASK-92
title: '[V3] ERR. Kiểm tra timeout, thông báo và thông điệp lỗi chung toàn hệ thống'
status: To Do
assignee: []
created_date: '2026-12-14T08:10:48Z'
labels:
  - v3
  - ERR
  - audit
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
priority: high
type: task
ordinal: 554000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu 2026-12-14: kiểm tra cách hệ thống xử lý timeout, alert và thông điệp lỗi chung. Đợt này CHỈ kiểm tra và ghi kết quả, chưa sửa; mỗi chỗ hỏng thành task sửa riêng sau khi Kiên duyệt.

Hiện trạng đọc nhanh ngày 2026-12-14 (cần xác nhận khi làm):
- FE: axiosClient không đặt timeout mặc định, chỉ sinh thumbnail AI đặt 120s; request treo thì spinner quay mãi.
- FE: getApiErrorMessage (src/lib/api-error.ts) chỉ dùng ở 11 file; khoảng 174 chỗ trong .tsx đọc err.message trực tiếp, nên người dùng có thể thấy câu tiếng Anh của axios như "Request failed with status code 500" hay "Network Error".
- FE: có Alert, Toast, ConfirmDialog trong shared/ui nhưng còn 31 chỗ window.confirm; khoảng 38 khối catch chỉ console.log.
- BE: không có global exception handler (chỉ ConcurrencyConflictFilter cho 409), nên lỗi chưa bắt trả 500 mặc định, không có code; không có request timeout phía API. HttpClient ra ngoài (AI, email, Google Play, health) đã có timeout riêng.

Liên quan: plan 31 (UHC) xử lý tình huống nghiệp vụ hỏng; ERR là lớp kỹ thuật chung bên dưới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các subtask ERR-01..ERR-07 Done
- [ ] #2 Có báo cáo tổng hợp trong hub và danh sách task sửa đã được Kiên duyệt
- [ ] #3 Không sửa code trong đợt kiểm tra
<!-- AC:END -->
