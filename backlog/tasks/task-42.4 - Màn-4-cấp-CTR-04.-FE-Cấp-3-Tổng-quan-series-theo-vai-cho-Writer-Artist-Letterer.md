---
id: TASK-42.4
title: >-
  [Màn 4 cấp] CTR-04. [FE] Cấp 3 Tổng quan series theo vai cho Writer, Artist,
  Letterer
status: To Do
assignee: []
created_date: '2026-12-05T08:01:44Z'
updated_date: '2026-12-05T09:03:22Z'
labels:
  - fe
  - ui
  - writer
  - artist
  - letterer
dependencies:
  - TASK-42.2
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: high
type: feature
ordinal: 337000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Vào một series, ba vai hiện rơi thẳng vào danh sách việc: không thấy chương nào đang ở giai đoạn nào, đang chờ ai, phần của mình so với cả series. Producer và Editor đã có tổng quan series; ba vai sáng tác chưa có. Màn mới dùng chung một khung cho cả ba vai, chỉ khác một khối đặc thù: Writer "Kịch bản cần viết / nộp", Artist "Tạo hình cần vẽ" (suy từ trạng thái Bible, không phải việc được giao), Letterer "Trang cần chữ / dịch". Plan 17 §3.4, §5.3. Chờ Kiên chốt Q2, Q4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 series/:sid/overview mở được cho Writer, Artist, Letterer với việc của tôi trong series ở trên cùng
- [ ] #2 Bảng chương hiện giai đoạn, thanh phần của tôi, đang chờ công đoạn nào / ai (chỉ xem) và hạn; bấm dòng mở khung chương đúng chương
- [ ] #3 Mỗi vai thấy đúng một khối đặc thù của vai mình; khối Artist không tạo hoặc đòi phân công Bible
- [ ] #4 Tiến độ series theo công đoạn hiển ở chế độ chỉ xem, ẩn khi không có dữ liệu
- [ ] #5 Vào series/:sid đưa ba vai tới trang theo kết quả Q2
- [ ] #6 Màn Việc của tôi cấp series vẫn giữ chế độ góp ý của Writer
- [ ] #7 Có test cho ba vai; chuỗi vi và en; theo DESIGN_RULES
<!-- AC:END -->
