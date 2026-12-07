---
id: TASK-54.6
title: >-
  [Real-time] RT-06. [FE] Hub chỉ xác thực bằng cookie, ngắt ai-stream khi
  logout, đếm người xem run
status: To Do
assignee: []
created_date: '2026-12-07T04:22:45Z'
labels:
  - signalr
  - fe
  - service
  - security
dependencies: []
parent_task_id: TASK-54
priority: low
type: bug
ordinal: 375000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BE không còn trả token trong body đăng nhập, nhưng ba client hub (aiStream.service, notificationHub.service, useChapterLiveUpdates) vẫn ưu tiên token trong localStorage; BE lại ưu tiên access_token trên query hơn cookie, nên một token cũ còn sót làm mọi lần kết nối bị 401, và useChapterLiveUpdates còn đọc token một lần rồi dùng mãi. aiStreamService là singleton không bao giờ bị ngắt, handleLogout trong App.tsx không gọi disconnect, nên sau logout kết nối vẫn mang danh tính người trước. activeRuns là Set không đếm tham chiếu: hai AiAssistPanel cùng xem một run, panel nào đóng trước sẽ gọi LeaveRun cho cả hai.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Cả ba client hub xác thực chỉ bằng cookie, không đọc token từ localStorage
- [ ] #2 Logout ngắt mọi kết nối hub của người dùng, đăng nhập tài khoản khác trên cùng tab tạo kết nối mới
- [ ] #3 Hai panel cùng xem một run: đóng một panel thì panel còn lại vẫn nhận sự kiện; LeaveRun chỉ gọi khi không còn ai xem
- [ ] #4 Test tự động phủ đếm tham chiếu run và ngắt kết nối khi logout
<!-- AC:END -->
