---
id: TASK-54
title: '[Real-time] RT. Sửa lỗi bảo mật, mất sự kiện và nối lại của SignalR'
status: Done
assignee:
  - '@codex'
created_date: '2026-12-07T04:21:24Z'
updated_date: '2026-12-07T04:54:33Z'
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
- [x] #1 Cả 7 task con RT-01 đến RT-07 ở trạng thái Done
- [x] #2 Chạy tay luồng: Artist bị gỡ khỏi Series không còn nhận sự kiện của chương đó; Editor đang mở màn duyệt thấy cập nhật khi trang bị xoá; mất mạng hơn 1 phút rồi có mạng lại thì lưới việc tự đồng bộ
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Triển khai ba hạng mục BE, ba hạng mục FE và tài liệu. Kiểm chứng kết nối, mất mạng và cập nhật dữ liệu.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Backend 64 kiểm thử đạt. Frontend 212 kiểm thử riêng biệt đạt trong 12 file; typecheck và i18n đạt. Kiểm tra tài liệu đối chiếu đúng 3 route và 4 sự kiện.

Chạy ba luồng trong Chromium với API và PostgreSQL cục bộ riêng: Artist bị gỡ còn 0 sự kiện và socket đóng; Editor thấy trang giảm từ 4 xuống 3 sau khi Producer xoá; lưới Artist tự tải còn 2 trang sau 65 giây offline, không reload. Fixture dùng tài khoản seed và dữ liệu riêng.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Hoàn tất RT-01 đến RT-07 cho backend, web và tài liệu. Ba luồng nghiệm thu đạt trên Chromium với API và PostgreSQL thử nghiệm.
<!-- SECTION:FINAL_SUMMARY:END -->
