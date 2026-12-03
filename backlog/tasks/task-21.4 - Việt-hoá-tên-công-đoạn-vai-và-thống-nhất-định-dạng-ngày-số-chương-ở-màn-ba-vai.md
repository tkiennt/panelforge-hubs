---
id: TASK-21.4
title: >-
  Việt hoá tên công đoạn, vai, và thống nhất định dạng ngày, số chương ở màn ba
  vai
status: Done
assignee:
  - Codex
created_date: '2026-12-02T16:55:22Z'
updated_date: '2026-12-02T18:57:06Z'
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
ordinal: 206000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12 ở giao diện tiếng Việt. Chữ tiếng Anh và định dạng lẫn lộn: tên công đoạn "Pencil, Ink, Color, Letter, Review, Approved" ở Studio Hub, Việc của tôi Artist, thanh công đoạn bàn vẽ; vai thô "LETTERER" ở /my-work; nhãn "WRITER WORKSPACE", "ARTIST WORKSPACE", "Version", "(Script Editor)", "(Frozen)", "(Gate 3)", "Mở Lưới V3"; tiêu đề viết hoa từng chữ "Chọn Chương Để Thực Hiện Kịch Bản". Ngày: cùng một hạn hiện "Hạn 9/12/2026" ở Hub nhưng "12/09/2026" (kiểu Mỹ) ở danh sách việc Artist; danh sách kịch bản Writer lẫn "2026-12-26" và "11/28/2026"; hạn Letterer Ch.1 hiện 27/12 ở Hub và /my-work nhưng 26/12 ở thẻ chương (lệch múi giờ). Số chương trong thông báo hiện "Chương 7.00", "Chương 1.00", "Bản thảo Chương 1.00". Không chạy i18n:check (quy tắc phiên); chỉ cần đủ khoá vi và en.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tên công đoạn pipeline hiện bằng tiếng Việt ở chế độ VI và tiếng Anh ở chế độ EN trên mọi màn của ba vai
- [x] #2 Vai hiển thị bằng nhãn đã dịch, không hiện mã enum viết hoa
- [x] #3 Các nhãn còn tiếng Anh hoặc thuật ngữ nội bộ (Frozen, Gate 3, Lưới V3, Version, WORKSPACE) được thay bằng từ người dùng hiểu, có khoá vi và en
- [x] #4 Ngày dùng một định dạng theo ngôn ngữ giao diện trên cả ba vai; cùng một hạn hiện cùng ngày ở mọi màn (không lệch múi giờ)
- [x] #5 Số chương nguyên hiện không có phần thập phân trong thông báo và thẻ việc (Chương 7, không phải 7.00)
- [x] #6 Test định dạng ngày và số chương cho cả vi và en
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Rà hai locale trong danh sách chương, lịch hạn, bảng phân công, việc đời cũ, góp ý và bàn làm việc. Áp dụng formatter nhãn công đoạn, vai, ngày hạn ở lớp hiển thị; giữ nhãn tùy chỉnh. Kiểm tra bằng test DOM song ngữ, test theo module và typecheck.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đã chuẩn hóa nhãn công đoạn/vai và những nhãn kỹ thuật được audit, số chương nguyên trong thông báo, ngày hạn giữa Studio Hub, My Work và các bàn/phiên làm việc. Dùng múi giờ Asia/Ho_Chi_Minh cho hạn và test vi/en.

133 test FE đích và typecheck đã qua. Giữ mở đối chiếu toàn bộ nhãn song ngữ ở các ngữ cảnh ít dùng.

Đã rà và kiểm tra giao diện VI/EN cho danh sách chương Writer, hộp thoại trang Artist, lịch hạn Letterer, lưới phân công và các màn góp ý/tiến độ dùng chung. Đã đồng bộ nhãn công đoạn, vai và ngày hạn trong múi giờ Asia/Ho_Chi_Minh, giữ tên công đoạn tùy chỉnh của studio.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Hoàn tất trong commit FE c46c1260. Typecheck đạt. Module script đạt 143/143 test, các suite Artist, Letterer và thành phần dùng chung đạt 107/107 test. Đã kiểm tra khoá dịch VI/EN và tham số nội suy được thêm.
<!-- SECTION:FINAL_SUMMARY:END -->
