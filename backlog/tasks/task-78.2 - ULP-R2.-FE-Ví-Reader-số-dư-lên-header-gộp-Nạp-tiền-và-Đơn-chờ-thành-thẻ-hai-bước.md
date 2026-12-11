---
id: TASK-78.2
title: >-
  ULP-R2. [FE] Ví Reader: số dư lên header, gộp Nạp tiền và Đơn chờ thành thẻ
  hai bước
status: Done
assignee: []
created_date: '2026-12-10T18:21:33Z'
updated_date: '2026-12-11T07:05:22Z'
labels:
  - ui-loop
  - agy
  - reader
dependencies:
  - TASK-78.1
parent_task_id: TASK-78
priority: medium
type: enhancement
ordinal: 482000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Thực hiện theo bảng "Đề xuất giảm thẻ" trong `ui-loop-reader.md`, dòng Ví. File chính là `src/roles/reader/views/ReaderWalletView.tsx`. Kiên đã duyệt. Đổi từ 7 thẻ, trong đó có 3 thẻ lồng, xuống còn 2 thẻ và 1 SummaryBand.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Số dư hiện trên PageHeader, nút Nạp tiền nằm ở actions; bỏ thẻ giới thiệu và các câu mô tả
- [x] #2 SummaryBand gồm Số dư, Đã nạp tháng này, Đã chi tháng này; chỉ tính từ giao dịch có thật, ghi rõ khoảng thời gian
- [x] #3 Nạp tiền và Đơn chờ gộp thành một thẻ hai bước: chọn số tiền, rồi hiện QR; luồng tạo đơn và API giữ nguyên
- [x] #4 Bảng thông tin chuyển khoản không còn khung lồng; mã chuyển khoản vẫn chép được ở 375 px
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 lane-reader: làm xong trên `feature/ui-reader-fe` (`37fb0662`, sửa 375 `fed657e4`), CHƯA merge, chờ Orchestrator. Số dư + Nạp tiền ở PageHeader; SummaryBand 2 ô Tiền vào/Tiền ra tháng hiện tại (không lặp số dư; DTO không có loại giao dịch nên gọi là tiền vào/ra; API cắt 50 dòng thì ghi 'Chỉ tính từ <ngày>'); thẻ Nạp tiền hai bước có nút quay lại; bảng chuyển khoản phẳng; lịch sử phân trang 20 dòng. Báo cáo đầy đủ: side-session-notes ui-loop-reader.md, Vòng 4.

2026-12-11 đã merge vào trungkien tại `2e96d9c3` (range `37fb0662..0b04142c`). Orchestrator chấp nhận hai chỗ lệch so với AC #2: (1) SummaryBand chỉ có 2 ô, không lặp lại Số dư vì đã ở PageHeader; (2) nhãn là 'Tiền vào/Tiền ra tháng X' thay vì 'Đã nạp/Đã chi', vì WalletTransactionDto không có loại giao dịch. API phân trang lịch sử Ví (BE cắt 50) chuyển sang đợt 2.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Ví Reader: số dư và nút Nạp tiền ở PageHeader; SummaryBand Tiền vào/Tiền ra tháng hiện tại; thẻ Nạp tiền hai bước (chọn số tiền → QR, có nút quay lại); bảng chuyển khoản phẳng, chép mã được ở 375 px; lịch sử phân trang 20 dòng. Merge `2e96d9c3`.
<!-- SECTION:FINAL_SUMMARY:END -->
