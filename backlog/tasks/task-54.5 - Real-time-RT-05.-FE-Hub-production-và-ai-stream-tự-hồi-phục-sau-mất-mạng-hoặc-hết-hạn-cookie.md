---
id: TASK-54.5
title: >-
  [Real-time] RT-05. [FE] Hub production và ai-stream tự hồi phục sau mất mạng
  hoặc hết hạn cookie
status: Done
assignee:
  - '@codex'
created_date: '2026-12-07T04:22:43Z'
updated_date: '2026-12-07T04:54:13Z'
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
- [x] #1 Sau khi nối lại thành công, màn hình đang mở tải lại dữ liệu chương/run để bù sự kiện bị lỡ
- [x] #2 Mất mạng lâu hơn chuỗi thử lại mặc định rồi có mạng lại thì kết nối tự phục hồi mà không cần reload trang
- [x] #3 Khi kết nối bị đóng do cookie access hết hạn, FE làm mới phiên rồi nối lại; nếu làm mới thất bại thì đi theo luồng hết phiên hiện có
- [x] #4 Test tự động mô phỏng nối lại và đóng kết nối cho cả hai hub
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Khôi phục kết nối, làm mới phiên và tải lại dữ liệu sau reconnect. Kiểm thử cả hai hub.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kiểm thử tự động phủ vòng đời khôi phục kết nối và làm mới cookie trên production/AI. Chromium ngắt mạng 65 giây, xoá trang từ phiên Producer đang online, sau đó bật mạng và xác nhận lưới Artist giảm từ 3 xuống 2 trang mà không tải lại document.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Production và AI tự thử nối lại kể cả khi hết chuỗi retry tích hợp, làm mới phiên khi cần, vào lại nhóm và tải bù dữ liệu.
<!-- SECTION:FINAL_SUMMARY:END -->
