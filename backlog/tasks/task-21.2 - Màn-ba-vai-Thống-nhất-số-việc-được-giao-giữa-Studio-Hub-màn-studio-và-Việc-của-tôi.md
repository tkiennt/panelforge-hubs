---
id: TASK-21.2
title: >-
  [Màn ba vai] Thống nhất số việc được giao giữa Studio Hub, màn studio và Việc
  của tôi
status: Done
assignee:
  - Codex
created_date: '2026-12-02T16:55:20Z'
updated_date: '2026-12-05T09:00:00Z'
labels:
  - writer
  - artist
  - letterer
  - fe
dependencies: []
parent_task_id: TASK-21
priority: high
type: bug
ordinal: 209000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12 (Toei Animation › Dragonball). Cùng một người, mỗi màn đếm việc một kiểu nên không tin được con số nào: Artist thấy "Việc của bạn 10 · 2 làm được" ở Studio Hub, "Việc được giao 0" ở thẻ Dragonball màn studio, KPI "36 Công việc được giao" và danh sách "Của tôi 24" ở /series/.../my-work. Letterer thấy 3 việc ở Hub và /my-work nhưng thẻ Dragonball ghi 0. Writer có Ch.2 đang viết nhưng thẻ series ghi "Việc được giao 0", KPI "0 Chương được giao" cạnh "1 Đang sáng tác", và /my-work (gộp nhiều studio) trống. Thẻ chương ở màn Sản xuất chương của Letterer ghi "Đang: Pencil" cho Ch.3 dù Trang 1 đã duyệt chữ. Studio Hub ghi "1 bài chờ duyệt" cho Writer và Letterer, là việc của Editor. Mỗi con số phải có một nguồn và một định nghĩa (việc chưa xong của tôi), giống cách KPI Producer đã làm.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Studio Hub, thẻ series ở màn studio, KPI và danh sách ở màn việc của vai hiện cùng một số việc chưa xong cho cùng người, cùng series
- [x] #2 Việc của Writer (kịch bản chương chưa chốt mà Writer được viết) được đếm ở cả Hub, thẻ series và /my-work
- [x] #3 Việc đã duyệt không tính vào số việc được giao; nếu cần hiện thì tách thành số riêng có nhãn
- [x] #4 Nhãn "bài chờ duyệt" chỉ hiện với vai có quyền duyệt; Writer, Artist, Letterer thấy số việc của mình
- [x] #5 Trạng thái "Đang: …" trên thẻ chương phản ánh công đoạn thật sự đang chạy, không dừng ở Pencil khi trang đã sang chữ
- [x] #6 Có test cho hàm/adapter đếm dùng chung với dữ liệu có việc đã duyệt lẫn việc chưa xong
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng API /me/work làm nguồn việc mở thống nhất cho Studio Hub, thẻ Series và KPI. Dùng lô Task Grid đang mở và chương kịch bản chưa chốt của Writer theo phân vai Series. Tách hàng chờ duyệt của Editor. Giữ tương thích DTO bằng trường tùy chọn. Kiểm thử số đếm khi lô có ô đã duyệt và chương chưa chốt.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đồng nhất việc chưa xong theo lô Task Grid và chương kịch bản chưa chốt. Playwright 1440×900 xác nhận kết quả từ API, thẻ Dragonball và My Work: Writer 2, Artist 10, Letterer 3. Dashboard không hiện hàng chờ duyệt của Editor cho ba tài khoản. Backend assignment qua 305 test. Hai chương Writer đang InReview là Ch.2 và Ch.8.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Nguồn việc dùng chung gồm lô có ô chưa duyệt và kịch bản chưa chốt của Writer. Seed 1440×900 xác nhận đúng 2/10/3 giữa API, thẻ series và My Work, không lẫn hàng chờ duyệt. Test xác nhận số đếm lô hỗn hợp và nhãn khi Chữ đã bắt đầu.
<!-- SECTION:FINAL_SUMMARY:END -->
