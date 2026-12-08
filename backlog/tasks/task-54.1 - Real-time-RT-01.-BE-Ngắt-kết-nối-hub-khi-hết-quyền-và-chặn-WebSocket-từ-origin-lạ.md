---
id: TASK-54.1
title: >-
  [Real-time] RT-01. [BE] Ngắt kết nối hub khi hết quyền và chặn WebSocket từ
  origin lạ
status: Done
assignee:
  - '@codex'
created_date: '2026-12-07T04:22:36Z'
updated_date: '2026-12-07T04:51:55Z'
labels:
  - signalr
  - be
  - security
dependencies:
  - TASK-54.5
parent_task_id: TASK-54
priority: high
type: bug
ordinal: 370000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Quyền chỉ được kiểm một lần lúc bắt tay và lúc JoinChapter/JoinRun (ProductionHub, AiStreamHub); MapHub ở Program.cs không bật đóng kết nối khi xác thực hết hạn. Hệ quả: người dùng bị gỡ khỏi Series, bị khoá, logout hay hết hạn JWT vẫn tiếp tục nhận ChapterChanged và StepRecorded (có nội dung AI chưa phát hành) cho tới khi đóng tab. Ngoài ra BE nhận cookie pf_access cho request GET không cần header chống CSRF, cookie SameSite=None trên HTTPS, và CORS không áp cho WebSocket, nên một trang độc có thể mở kết nối hub bằng phiên của nạn nhân (cross-site WebSocket hijacking). Đi cùng RT-05: khi BE bắt đầu đóng kết nối hết hạn, FE cần tự làm mới cookie và nối lại, nếu không người dùng sẽ mất real-time.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Kết nối tới cả 3 hub bị đóng khi access token của kết nối đó hết hạn
- [x] #2 Khi một thành viên bị gỡ khỏi Series hoặc tài khoản bị khoá, các kết nối hub đang mở của người đó không còn nhận sự kiện của Series/chương/run liên quan
- [x] #3 Request tới /api/hubs/* có header Origin không nằm trong Cors:AllowedOrigins bị từ chối; request không có Origin (client không phải trình duyệt) vẫn theo luật xác thực hiện có
- [x] #4 Test tự động phủ: origin lạ bị từ chối, origin hợp lệ vào được, thành viên bị gỡ không còn nhận sự kiện
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Áp dụng kiểm tra Origin, hạn kết nối và quyền nhận sự kiện cho các hub. Kiểm thử ca thu hồi quyền và Origin.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kiểm thử loopback xác nhận cả ba kết nối đóng khi vé xác thực hết hạn. Kiểm thử middleware phủ Origin hợp lệ, lạ, rỗng và vắng mặt. Kiểm thử EF và Chromium cục bộ xác nhận Artist bị gỡ ngừng nhận sự kiện, Editor vẫn nhận. Có kiểm thử tài khoản bị khoá và phiên bị thu hồi.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Áp dụng hạn xác thực và chính sách Origin cho cả ba hub. Kiểm tra lại phiên, tài khoản và quyền tài nguyên trước khi phát.
<!-- SECTION:FINAL_SUMMARY:END -->
