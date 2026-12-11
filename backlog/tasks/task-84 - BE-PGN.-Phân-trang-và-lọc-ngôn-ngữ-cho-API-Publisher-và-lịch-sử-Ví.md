---
id: TASK-84
title: '[BE] PGN. Phân trang và lọc ngôn ngữ cho API Publisher và lịch sử Ví'
status: To Do
assignee: []
created_date: '2026-12-11T07:14:59Z'
updated_date: '2026-12-11T07:15:59Z'
labels:
  - be
  - publisher
  - reader
  - pagination
  - after-deploy
dependencies: []
references:
  - TASK-79
  - TASK-78.2
  - TASK-78.6
priority: medium
type: enhancement
ordinal: 496000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Gom từ báo cáo vòng 4 của làn Editor/Publisher và làn Reader (2026-12-11). Các danh sách sau đang lấy toàn bộ dữ liệu hoặc bị cắt cứng:

- `GET /api/publisher/chapters` chưa có tham số `language`, nên FE phải lọc ấn bản theo ngôn ngữ ở phía client.
- `/publisher/series` và `/publisher/revenue` chưa có `page`/`pageSize`.
- Lịch sử giao dịch Ví của Reader bị cắt cứng ở 50 dòng và không có phân trang. `WalletTransactionDto` cũng không có loại giao dịch, nên FE chỉ ghi được "Tiền vào/Tiền ra".

Tham số mới đều tuỳ chọn và có giá trị mặc định, để FE hiện tại vẫn chạy như cũ. Không có migration, trừ khi phải thêm index (khi đó báo Orchestrator).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 /api/publisher/chapters nhận language tuỳ chọn; /publisher/series và /publisher/revenue nhận page/pageSize và trả tổng số dòng; không truyền tham số thì hành vi giữ nguyên
- [ ] #2 Lịch sử Ví có page/pageSize, bỏ giới hạn cứng 50, DTO có trường loại giao dịch lấy từ dữ liệu có sẵn
- [ ] #3 Hợp đồng API (route, tham số, DTO, ví dụ JSON) ghi vào notes để FE nối
- [ ] #4 dotnet build xanh; test module publisher/reader/wallet liên quan xanh qua run_module_tests.ps1
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11: Kiên yêu cầu ưu tiên chuẩn bị deploy; phần UI và logic nhỏ để phiên sau. Task này hoãn tới sau deploy.
<!-- SECTION:NOTES:END -->
