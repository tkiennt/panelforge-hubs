---
id: TASK-21.5
title: >-
  [Màn ba vai] Writer: Việc của tôi đưa chương cần viết lên đầu, có hạn và bước
  tiếp theo
status: Done
assignee:
  - Codex
created_date: '2026-12-02T16:56:26Z'
updated_date: '2026-12-05T09:00:10Z'
labels:
  - writer
  - fe
  - ui
dependencies:
  - TASK-21.1
parent_task_id: TASK-21
priority: high
type: enhancement
ordinal: 205000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12 (writer@ seed, Dragonball). Việc duy nhất Writer cần làm là kịch bản Ch.2 (tiền sản xuất), nhưng: danh sách /script xếp Ch.2 giữa 6 chương đã khoá, mọi thẻ có cùng một nút cam to ngang nhau, thẻ Ch.1 đã khoá lại có viền cam nổi; KPI "Đang viết 1" nhưng bộ lọc cùng nghĩa ghi "Đang sản xuất 1", "Đã duyệt 1" trong khi 6 chương đã khoá; tiêu đề phụ là đoạn mô tả dài ngôi thứ ba về "Writer". Màn tổng quan /my-work (chỉ tới được qua mục Góp ý) có khối "Tiếp tục sáng tác" tốt nhưng không có hạn, KPI "Chờ bạn duyệt" không phải việc của Writer, khối "Cần bạn xử lý" ghi 3 mà liệt kê 2 mục. Không có cảnh báo trễ/sắp đến hạn như Producer. Hạn kịch bản: BE chưa có trường riêng (ARTIST_WRITER_SPEC §4.5), mặc định dùng targetReleaseDate của chương cho tới khi Kiên chốt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Màn đầu của Writer trong series (theo TASK-21.1) hiện trước tiên các chương kịch bản chưa chốt, xếp theo hạn gần nhất; chương đã khoá nằm nhóm riêng phía dưới hoặc thu gọn
- [x] #2 Chỉ chương cần viết có nút chính màu cam; chương đã khoá dùng nút phụ Xem kịch bản
- [x] #3 Thẻ Tiếp tục sáng tác hiện hạn và cảnh báo khi trễ hoặc còn ≤ 7 ngày, cùng quy tắc với màn Producer
- [x] #4 KPI chỉ gồm số liệu của Writer (đang viết, chờ duyệt kịch bản, góp ý chưa xử lý, đã khoá); nhãn KPI và nhãn bộ lọc cùng nghĩa thì cùng chữ và cùng số
- [x] #5 Số đếm trên tiêu đề khối Cần bạn xử lý bằng số mục liệt kê
- [x] #6 Có trạng thái tải, lỗi (có nút thử lại) và rỗng ("Chưa có chương cần viết")
- [x] #7 Test cho thứ tự sắp xếp và trạng thái rỗng
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng chương chưa chốt từ dữ liệu Writer, ưu tiên hạn gần, tách chương đã chốt, sửa KPI, trạng thái tải/lỗi/rỗng và số dòng cần xử lý.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chương cần xử lý sắp theo hạn, chương đã chốt thu gọn, hạn và cảnh báo hiện trên thẻ tiếp tục. Có trạng thái tải, lỗi và rỗng. Seed hiện không có Draft, nhưng thấy 2 chương chờ duyệt trong màn đầu.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Writer thấy chương chưa chốt theo hạn, cảnh báo hạn gần và chương đã chốt thu gọn. KPI và hàng cần xử lý dùng dữ liệu Writer. Kiểm tra seed cho thấy Ch.2, Ch.8 đang chờ duyệt; test mô phỏng Draft kiểm tra ưu tiên hạn.
<!-- SECTION:FINAL_SUMMARY:END -->
