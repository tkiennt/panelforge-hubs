---
id: TASK-21.4
title: >-
  Việt hoá tên công đoạn, vai, và thống nhất định dạng ngày, số chương ở màn ba
  vai
status: To Do
assignee: []
created_date: '2026-12-02T16:55:22Z'
labels:
  - writer
  - artist
  - letterer
  - fe
  - i18n
dependencies: []
parent_task_id: TASK-21
priority: medium
type: bug
ordinal: 125000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12 ở giao diện tiếng Việt. Chữ tiếng Anh và định dạng lẫn lộn: tên công đoạn "Pencil, Ink, Color, Letter, Review, Approved" ở Studio Hub, Việc của tôi Artist, thanh công đoạn bàn vẽ; vai thô "LETTERER" ở /my-work; nhãn "WRITER WORKSPACE", "ARTIST WORKSPACE", "Version", "(Script Editor)", "(Frozen)", "(Gate 3)", "Mở Lưới V3"; tiêu đề viết hoa từng chữ "Chọn Chương Để Thực Hiện Kịch Bản". Ngày: cùng một hạn hiện "Hạn 9/12/2026" ở Hub nhưng "12/09/2026" (kiểu Mỹ) ở danh sách việc Artist; danh sách kịch bản Writer lẫn "2026-12-26" và "11/28/2026"; hạn Letterer Ch.1 hiện 27/12 ở Hub và /my-work nhưng 26/12 ở thẻ chương (lệch múi giờ). Số chương trong thông báo hiện "Chương 7.00", "Chương 1.00", "Bản thảo Chương 1.00". Không chạy i18n:check (quy tắc phiên); chỉ cần đủ khoá vi và en.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Tên công đoạn pipeline hiện bằng tiếng Việt ở chế độ VI và tiếng Anh ở chế độ EN trên mọi màn của ba vai
- [ ] #2 Vai hiển thị bằng nhãn đã dịch, không hiện mã enum viết hoa
- [ ] #3 Các nhãn còn tiếng Anh hoặc thuật ngữ nội bộ (Frozen, Gate 3, Lưới V3, Version, WORKSPACE) được thay bằng từ người dùng hiểu, có khoá vi và en
- [ ] #4 Ngày dùng một định dạng theo ngôn ngữ giao diện trên cả ba vai; cùng một hạn hiện cùng ngày ở mọi màn (không lệch múi giờ)
- [ ] #5 Số chương nguyên hiện không có phần thập phân trong thông báo và thẻ việc (Chương 7, không phải 7.00)
- [ ] #6 Test định dạng ngày và số chương cho cả vi và en
<!-- AC:END -->
