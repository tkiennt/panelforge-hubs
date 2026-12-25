---
id: TASK-92
title: '[V3] ERR. Kiểm tra timeout, thông báo và thông điệp lỗi chung toàn hệ thống'
status: In Progress
assignee: []
created_date: '2026-12-14T08:10:48Z'
updated_date: '2026-12-25T08:36:06Z'
labels:
  - v3
  - ERR
  - audit
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
  - docs/audit/err-2026-12/REPORT.md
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
- [x] #3 Không sửa code trong đợt kiểm tra
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đợt 2026-12-25, chỉ đọc tĩnh trên bản đã commit của nhánh trungkien (git grep/git show), không build, không chạy test, không sửa mã.
1. 92.1/92.2: bảng timeout FE, SignalR, nginx, Kestrel, EF, HttpClient, job nền, mobile.
2. 92.3: khuôn body theo mã HTTP, đối chiếu code BE với errors.* ở FE và mobile.
3. 92.4/92.5: err.message thô, catch nuốt lỗi, toast/confirm/ErrorBoundary, báo trùng.
4. 92.6: ma trận tình huống suy ra từ mã, phần chạy thử để ngỏ.
5. 92.7: docs/audit/err-2026-12/REPORT.md và danh sách task sửa đề xuất để Kiên duyệt (không tự tạo task).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25: xong phần đọc tĩnh của 92.1 đến 92.7, báo cáo ở docs/audit/err-2026-12/REPORT.md. Không sửa mã. Còn lại: chạy thử theo §7 và §8 của báo cáo, và Kiên duyệt danh sách task sửa ở §10.

2026-12-25: đã chạy thử bốn điểm nặng, cả bốn đều xảy ra. Thứ tự sửa đề xuất đổi: FIX-FE2 (màn soạn kịch bản gửi bản thiếu) lên đầu. Chờ Kiên duyệt danh sách ở REPORT.md §10.

2026-12-25: danh sách task sửa đã được duyệt trong phiên và tạo thành TASK-98 (20 task con). Phần chạy thử còn lại của 92.4 #3 và 92.6 #2, #3 nằm ở TASK-98.19.
<!-- SECTION:NOTES:END -->
