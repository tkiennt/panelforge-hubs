---
id: TASK-54.5
title: >-
  [Real-time] RT-05. [FE] Hub production và ai-stream tự hồi phục sau mất mạng
  hoặc hết hạn cookie
status: To Do
assignee: []
created_date: '2026-12-07T04:22:43Z'
labels:
  - signalr
  - fe
  - service
dependencies: []
parent_task_id: TASK-54
priority: medium
type: bug
ordinal: 374000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
useChapterLiveUpdates và aiStream.service chỉ join lại nhóm sau khi tự nối lại, không tải lại dữ liệu, và không xử lý onclose. Mất mạng quá khoảng 47 giây (hết các lần thử 0/2/5/10/30 giây) thì kết nối chết hẳn cho tới khi component mount lại, sự kiện phát trong lúc mất kết nối bị mất. Ngoài ra JWT sống 30-60 phút với ClockSkew 0, FE không làm mới cookie trước khi nối lại nên các lần nối lại sau khi cookie hết hạn bị 401 mãi. Hub thông báo (notificationHub.service) đã xử lý đúng và có thể làm mẫu. Task này nên xong trước hoặc cùng RT-01, vì RT-01 sẽ chủ động đóng kết nối khi token hết hạn.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Sau khi nối lại thành công, màn hình đang mở tải lại dữ liệu chương/run để bù sự kiện bị lỡ
- [ ] #2 Mất mạng lâu hơn chuỗi thử lại mặc định rồi có mạng lại thì kết nối tự phục hồi mà không cần reload trang
- [ ] #3 Khi kết nối bị đóng do cookie access hết hạn, FE làm mới phiên rồi nối lại; nếu làm mới thất bại thì đi theo luồng hết phiên hiện có
- [ ] #4 Test tự động mô phỏng nối lại và đóng kết nối cho cả hai hub
<!-- AC:END -->
