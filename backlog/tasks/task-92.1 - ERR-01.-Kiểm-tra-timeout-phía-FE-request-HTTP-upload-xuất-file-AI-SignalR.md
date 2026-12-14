---
id: TASK-92.1
title: 'ERR-01. Kiểm tra timeout phía FE: request HTTP, upload, xuất file, AI, SignalR'
status: To Do
assignee: []
created_date: '2026-12-14T08:12:02Z'
labels:
  - v3
  - ERR
  - audit
  - fe
milestone: m-0
dependencies: []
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
- [ ] #1 Liệt kê mọi nơi đặt hoặc thiếu timeout trong src/api và src/services, kèm nhóm request
- [ ] #2 Thử BE chậm (ví dụ chặn response 60s) và BE tắt trên ít nhất: lưu kịch bản, upload ảnh, xuất chương, sinh AI, mở danh sách; ghi người dùng thấy gì
- [ ] #3 Kiểm tra SignalR mất mạng rồi có lại: có tự nối lại và có báo không
- [ ] #4 Đề xuất mức timeout cho từng nhóm và cách báo khi hết giờ (có nút thử lại hay không)
- [ ] #5 Kết quả ghi vào báo cáo ERR trong hub, không sửa code
<!-- AC:END -->
