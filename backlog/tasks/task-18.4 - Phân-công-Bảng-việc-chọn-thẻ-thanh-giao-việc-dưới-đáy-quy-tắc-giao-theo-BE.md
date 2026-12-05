---
id: TASK-18.4
title: >-
  [Phân công] Bảng việc: chọn thẻ, thanh giao việc dưới đáy, quy tắc giao theo
  BE
status: Done
assignee:
  - '@claude'
created_date: '2026-12-02T19:03:12Z'
updated_date: '2026-12-05T08:59:46Z'
labels:
  - producer
  - fe
  - assignment
  - task-board
dependencies: []
references:
  - panelforge-fe@5b69e43c
  - panelforge-fe@eaf66163
  - panelforge-fe@5669cf09
  - panelforge-fe@ef75b031
  - panelforge-fe@63bd67d8
  - panelforge-fe@a03ca2a5
  - panelforge-fe@0e61827c
parent_task_id: TASK-18
priority: high
type: feature
ordinal: 189000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tab Phân công của chương thay lưới công đoạn trùng bằng bảng việc của chương; Producer chọn nhiều thẻ hoặc cả công đoạn rồi giao người + hạn từ một thanh giao việc không che cột.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tab Phân công chỉ còn bảng việc của chương, lấy từ task grid nên có cả việc chưa giao; việc Review/Approved nằm cột Kiểm duyệt; rail chương thu gọn được
- [x] #2 Checkbox trên thẻ giao được; bấm thanh tiêu đề công đoạn chọn/bỏ cả cột; thanh giao việc ghim dưới đáy, không che cột
- [x] #3 Người nhận theo vai Series (+ Producer studio) khớp AssignableRoleMapAsync; bỏ qua ô đầu vào đã đổi; hạn mặc định theo giờ địa phương
- [x] #4 Chỉ đếm và giao thẻ đang hiện sau lọc; Esc không đóng thanh khi đang mở drawer/dialog; 409 báo xung đột, lỗi khác hiện thông báo server
- [x] #5 Chuyển động chọn thẻ và checkbox (Lucian #178, #433)
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien, chưa push: 5b69e43c (bảng việc thay lưới trong Phân công), eaf66163 (thu rail, việc review vào Kiểm duyệt), 5669cf09 → ef75b031 (panel cạnh thẻ che cột nên đổi sang thanh dưới đáy, chọn theo tiêu đề cột), 63bd67d8 (chuyển động), a03ca2a5 (khớp quy tắc lô của BE), 0e61827c (mặc định người nhận, lỗi, lọc, Esc). Phần chặn trước Gate 1, đổi người giữ yêu cầu sửa, chia việc Gate 1 theo TASK-22.1–22.3.
<!-- SECTION:FINAL_SUMMARY:END -->
