---
id: TASK-98.4
title: >-
  FIX-BE4. [BE] Request có giới hạn thời gian tổng, chuỗi AI không chờ nhau vô
  ích
status: To Do
assignee: []
created_date: '2026-12-25T08:27:28Z'
updated_date: '2026-12-25T08:33:01Z'
labels:
  - v3
  - ERR
  - be
  - ai
milestone: m-0
dependencies:
  - TASK-98.1
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: medium
type: bug
ordinal: 612000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Truy vấn DB hết giờ có thể được thử lại nhiều lần, một request kéo dài vài phút và giữ kết nối đúng lúc hệ thống chậm (suy luận từ cấu hình, cần xác nhận). Copilot ở BE chờ 30 s, bằng đúng một lần gọi model, nên lần thử lại ở AI không bao giờ kịp có ích. Ngưỡng quét lượt AI kẹt bằng đúng thời gian chạy tối đa nên có thể đánh kẹt nhầm.

Phát hiện T3, T4, T6. Mức thời gian đề xuất ở REPORT.md §2.3; FIX-FE5 và FIX-MO2 lấy theo mức chốt ở đây.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Request thường quá giới hạn bị dừng và trả lỗi có code riêng cho hết giờ
- [ ] #2 Đường dẫn chạy lâu hợp lệ (upload, xuất file, AI, SSE, SignalR) không bị cắt sai
- [ ] #3 Copilot trả lỗi AI cụ thể trước khi BE hết giờ chờ
- [ ] #4 Lượt AI đang chạy trong giới hạn không bị đánh dấu kẹt
- [ ] #5 Bảng mức thời gian đã chốt được ghi vào REPORT.md §2.3
- [ ] #6 Có test cho hết giờ và cho đường dẫn được miễn
<!-- AC:END -->
