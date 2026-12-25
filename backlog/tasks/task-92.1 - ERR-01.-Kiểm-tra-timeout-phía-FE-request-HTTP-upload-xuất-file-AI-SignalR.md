---
id: TASK-92.1
title: 'ERR-01. Kiểm tra timeout phía FE: request HTTP, upload, xuất file, AI, SignalR'
status: In Progress
assignee: []
created_date: '2026-12-14T08:12:02Z'
updated_date: '2026-12-25T07:58:39Z'
labels:
  - v3
  - ERR
  - audit
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-92
priority: high
type: spike
ordinal: 555000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chỉ kiểm tra, chưa sửa. axiosClient (src/api/axiosClient.ts) không đặt timeout; chỉ aiAgents.service đặt 120s cho thumbnail. Cần biết người dùng thấy gì khi BE chậm hoặc không trả lời: spinner quay mãi, nút bị khoá mãi, hay có báo lỗi.

Nhóm cần xem: request thường (đọc/lưu), upload ảnh và tài sản, xuất CBZ/PDF, gọi AI (chữ, ảnh, dịch, stream), SignalR (cookieHubConnection, productionHub) khi mất kết nối, keep-alive phiên (sessionKeepAlive).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Liệt kê mọi nơi đặt hoặc thiếu timeout trong src/api và src/services, kèm nhóm request
- [ ] #2 Thử BE chậm (ví dụ chặn response 60s) và BE tắt trên ít nhất: lưu kịch bản, upload ảnh, xuất chương, sinh AI, mở danh sách; ghi người dùng thấy gì
- [ ] #3 Kiểm tra SignalR mất mạng rồi có lại: có tự nối lại và có báo không
- [x] #4 Đề xuất mức timeout cho từng nhóm và cách báo khi hết giờ (có nút thử lại hay không)
- [x] #5 Kết quả ghi vào báo cáo ERR trong hub, không sửa code
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đọc tĩnh mã đã commit (FE f88a1d10), không chạy server. Ghi vào docs/audit/err-2026-12/REPORT.md §2.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25, chỉ đọc tĩnh. Bảng timeout ở REPORT.md §2.1, mức đề xuất ở §2.3. FE không có timeout mặc định; chỉ thumbnail AI đặt 120 s. SignalR hub sản xuất tự nối lại không giới hạn, hub thông báo dừng sau 5 lần rồi hỏi lại mỗi 30 s; chưa thấy chỗ báo người dùng. Còn thiếu: #2 chạy thử BE chậm và BE tắt, #3 ngắt rồi nối lại mạng thật. Cách tạo tình huống ở §7.3.
<!-- SECTION:NOTES:END -->
