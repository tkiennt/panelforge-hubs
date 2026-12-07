---
id: TASK-54
title: '[Real-time] RT. Sửa lỗi bảo mật, mất sự kiện và nối lại của SignalR'
status: To Do
assignee: []
created_date: '2026-12-07T04:21:24Z'
labels:
  - signalr
  - be
  - fe
dependencies: []
priority: high
type: task
ordinal: 367000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Rà soát SignalR ngày 2026-12-07 (chỉ đọc; BE trungkien 565a4c7c, FE trungkien 05b99f09) cho thấy hợp đồng sự kiện giữa BE và FE khớp nhau (3 hub: production, notifications, ai-stream; 4 sự kiện), nhưng còn lỗ hổng quyền trên kết nối đang sống, sự kiện ChapterChanged bị bỏ sót với nhiều loại thay đổi, màn hình không tự cập nhật, và hai hub không hồi phục sau khi mất mạng hoặc hết hạn cookie. Mobile không dùng SignalR nên nằm ngoài phạm vi. Task cha này gom 7 task con theo từng repo để giao song song.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Cả 7 task con RT-01 đến RT-07 ở trạng thái Done
- [ ] #2 Chạy tay luồng: Artist bị gỡ khỏi Series không còn nhận sự kiện của chương đó; Editor đang mở màn duyệt thấy cập nhật khi trang bị xoá; mất mạng hơn 1 phút rồi có mạng lại thì lưới việc tự đồng bộ
<!-- AC:END -->
