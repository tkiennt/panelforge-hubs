---
id: TASK-54.6
title: >-
  [Real-time] RT-06. [FE] Hub chỉ xác thực bằng cookie, ngắt ai-stream khi
  logout, đếm người xem run
status: Done
assignee:
  - '@codex'
created_date: '2026-12-07T04:22:45Z'
updated_date: '2026-12-07T04:54:16Z'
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
- [x] #1 Cả ba client hub xác thực chỉ bằng cookie, không đọc token từ localStorage
- [x] #2 Logout ngắt mọi kết nối hub của người dùng, đăng nhập tài khoản khác trên cùng tab tạo kết nối mới
- [x] #3 Hai panel cùng xem một run: đóng một panel thì panel còn lại vẫn nhận sự kiện; LeaveRun chỉ gọi khi không còn ai xem
- [x] #4 Test tự động phủ đếm tham chiếu run và ngắt kết nối khi logout
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng cookie, dọn hub khi đăng xuất và đếm người xem run. Kiểm tra vòng đời và người dùng kế tiếp.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kiểm thử auth và AI stream phủ ngắt kết nối khi logout, phiên mới, nhiều người xem một run và chỉ LeaveRun khi hết tham chiếu. Cả ba client dùng cookie. Typecheck và kiểm tra i18n đạt.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Bỏ token localStorage khỏi ba hub, ngắt hub khi đăng xuất hoặc hết phiên, đếm lượt theo dõi run theo phiên.
<!-- SECTION:FINAL_SUMMARY:END -->
