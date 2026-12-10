---
id: TASK-78.2
title: >-
  ULP-R2. [FE] Ví Reader: số dư lên header, gộp Nạp tiền và Đơn chờ thành thẻ
  hai bước
status: To Do
assignee: []
created_date: '2026-12-10T18:21:33Z'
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
- [ ] #1 Số dư hiện trên PageHeader, nút Nạp tiền nằm ở actions; bỏ thẻ giới thiệu và các câu mô tả
- [ ] #2 SummaryBand gồm Số dư, Đã nạp tháng này, Đã chi tháng này; chỉ tính từ giao dịch có thật, ghi rõ khoảng thời gian
- [ ] #3 Nạp tiền và Đơn chờ gộp thành một thẻ hai bước: chọn số tiền, rồi hiện QR; luồng tạo đơn và API giữ nguyên
- [ ] #4 Bảng thông tin chuyển khoản không còn khung lồng; mã chuyển khoản vẫn chép được ở 375 px
<!-- AC:END -->
