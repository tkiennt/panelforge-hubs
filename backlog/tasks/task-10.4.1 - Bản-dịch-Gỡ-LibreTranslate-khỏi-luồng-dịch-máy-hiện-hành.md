---
id: TASK-10.4.1
title: '[Bản dịch] Gỡ LibreTranslate khỏi luồng dịch máy hiện hành'
status: Done
assignee: []
created_date: '2026-12-01T18:01:50Z'
updated_date: '2026-12-05T08:54:19Z'
labels: []
dependencies: []
parent_task_id: TASK-10.4
priority: high
type: chore
ordinal: 234000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
LibreTranslate không còn thuộc danh sách provider đích. Đường dịch nhanh cũ đang gọi thẳng dịch vụ này; cần ngừng gọi provider cũ và bảo toàn dịch thủ công trong lúc chờ đường gợi ý mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Backend không còn đăng ký hoặc gọi LibreTranslate; cấu hình chạy mới không khởi động container LibreTranslate.
- [x] #2 API cũ báo rõ không khả dụng khi chưa có đường dịch máy được thay thế, không trả bản dịch giả và vẫn cho dịch thủ công.
- [x] #3 Kế hoạch provider ghi Azure, Gemini và ChatGPT/OpenAI; model và cách đo token riêng của OpenAI còn cần chốt.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Gỡ tích hợp LibreTranslate cũ ở backend và Compose. Giữ route cũ để client nhận 503 rõ ràng trong lúc chưa có provider mới; dịch thủ công không đổi. Cập nhật kiểm thử API và kế hoạch provider; xác minh phạm vi kiểm thử và Compose.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã gỡ LibreTranslate khỏi backend, DI, Docker Compose dev/staging và lệnh deploy. Endpoint dịch nhanh cũ trả 503 có thông báo nhập thủ công cho yêu cầu hợp lệ; yêu cầu sai vẫn trả 400. 8/8 test TranslationsControllerTests đạt. Hai tệp Compose xác thực danh sách service không còn LibreTranslate. Provider Azure/Gemini/OpenAI và quota thuộc TASK-10.4/10.5. Không thao tác trên môi trường đang chạy.
<!-- SECTION:FINAL_SUMMARY:END -->
