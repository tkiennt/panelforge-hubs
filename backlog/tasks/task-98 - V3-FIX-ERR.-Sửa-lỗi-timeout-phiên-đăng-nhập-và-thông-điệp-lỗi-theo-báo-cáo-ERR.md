---
id: TASK-98
title: >-
  [V3] FIX-ERR. Sửa lỗi timeout, phiên đăng nhập và thông điệp lỗi theo báo cáo
  ERR
status: To Do
assignee: []
created_date: '2026-12-25T08:14:58Z'
labels:
  - v3
  - ERR
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
  - docs/audit/err-2026-12/APPENDIX.md
priority: high
type: task
ordinal: 608000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đợt kiểm tra TASK-92 (2026-12-25) tìm thấy lỗi ở cách BE, FE và mobile xử lý hết giờ, hết phiên và báo lỗi. Bốn lỗi nặng đã chạy thử và đều xảy ra: màn soạn kịch bản gửi bản thiếu khi tải lỗi, web văng đăng nhập khi làm mới phiên bị 429, mobile văng phiên và treo hàng đợi, lỗi 500 ngoài Development mất header CORS (điểm này thử trên app mô phỏng).

Danh sách 20 task con được duyệt ngày 2026-12-25. Mã B, F, N, M, T trong các task con là mã phát hiện ở docs/audit/err-2026-12/REPORT.md; vị trí mã nguồn ở APPENDIX.md cùng thư mục, đo tại FE trungkien f88a1d10 nên số dòng có thể đã lệch.

Thứ tự nên làm: FIX-FE2; FIX-MO1, FIX-FE1, FIX-BE2; FIX-FE3; FIX-BE1, FIX-FE4; rồi phần còn lại.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các task con đã Done hoặc được đóng kèm lý do
- [ ] #2 Bốn lỗi ở REPORT.md §8.1 không còn tái hiện khi chạy lại đúng cách thử đã ghi
- [ ] #3 REPORT.md ghi task nào đã xử lý từng phát hiện
<!-- AC:END -->
