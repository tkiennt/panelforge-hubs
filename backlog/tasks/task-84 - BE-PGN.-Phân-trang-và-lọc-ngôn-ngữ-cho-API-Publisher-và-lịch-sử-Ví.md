---
id: TASK-84
title: '[BE] PGN. Phân trang và lọc ngôn ngữ cho API Publisher và lịch sử Ví'
status: Done
assignee: []
created_date: '2026-12-11T07:14:59Z'
updated_date: '2026-12-16T07:13:21Z'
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
modified_files:
  - PanelForge_FA26SE251/src/PanelForge.API/Controllers/PublisherController.cs
  - PanelForge_FA26SE251/src/PanelForge.API/Controllers/WalletController.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Payments/Models/PaymentDtos.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Payments/Queries/GetMyWallet/GetMyWalletQuery.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Publisher/Queries/GetPublisherChapters/GetPublisherChaptersQuery.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Publisher/Queries/GetPublisherRevenue/GetPublisherRevenueQuery.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Publisher/Queries/GetPublisherSeries/GetPublisherSeriesQuery.cs
  - >-
    PanelForge_FA26SE251/test/PanelForge.UnitTests/Application/Publisher/PublisherPagingAndLanguageTests.cs
  - >-
    PanelForge_FA26SE251/test/PanelForge.UnitTests/Application/Payments/WalletHistoryTests.cs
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
- [x] #1 /api/publisher/chapters nhận language tuỳ chọn; /publisher/series và /publisher/revenue nhận page/pageSize và trả tổng số dòng; không truyền tham số thì hành vi giữ nguyên
- [x] #2 Lịch sử Ví có page/pageSize, bỏ giới hạn cứng 50, DTO có trường loại giao dịch lấy từ dữ liệu có sẵn
- [x] #3 Hợp đồng API (route, tham số, DTO, ví dụ JSON) ghi vào notes để FE nối
- [x] #4 dotnet build xanh; test module publisher/reader/wallet liên quan xanh qua run_module_tests.ps1
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11: Kiên yêu cầu ưu tiên chuẩn bị deploy; phần UI và logic nhỏ để phiên sau. Task này hoãn tới sau deploy.

2026-12-16: Bắt đầu. Worktree D:\FPT-STUDY\10_FALL-2026\SEP490\panelforge-agent-task-84\PanelForge_FA26SE251, nhánh feature/task-84-be (từ trungkien e733808c).

2026-12-16 — Xong BE trên nhánh `feature/task-84-be` (worktree `panelforge-agent-task-84/PanelForge_FA26SE251`), commit `15cbef33`. Chưa merge vào trungkien, chưa push. Không migration, không đổi shape khi không truyền tham số mới.

Test: `dotnet test test/PanelForge.UnitTests/PanelForge.UnitTests.csproj --filter "FullyQualifiedName~UnitTests.Application.Publisher|FullyQualifiedName~WalletHistoryTests|FullyQualifiedName~GooglePlayTopupTests|FullyQualifiedName~EditionHandoverTests"` → 51/51 pass (mới: `PublisherPagingAndLanguageTests` 3 test, `WalletHistoryTests.History_IsPaged_WithTotalCountTypeAndRunningBalanceAcrossPages`).

## Hợp đồng API (TASK-84) cho FE

### 1. GET /api/publisher/chapters
Tham số cũ giữ nguyên (`status`, `workspaceId`, `seriesId`, `search`, `pageIndex`=1, `pageSize`=50, tối đa 100). Mới: `language` tuỳ chọn (`vi`|`en`|`ja`, không phân biệt hoa thường).
- Có `language`: chỉ lấy chương có ấn bản ngôn ngữ đó đã bàn giao (`HandedOverAt != null`); chương bàn giao kiểu cũ (`IsHandedOff`) tính theo ngôn ngữ gốc của Series.
- Mã không hỗ trợ → 400 `{ "error": "Ngôn ngữ 'xx' không được hỗ trợ.", "code": "<Validation>" }`.
- Response không đổi: `PagedResult<PublisherChapterDto>` `{ items, totalCount, pageIndex, pageSize, totalPages }`.
Ví dụ: `GET /api/publisher/chapters?language=en&pageIndex=1&pageSize=20`.

### 2. GET /api/publisher/series
Mới: `page`, `pageSize` (tuỳ chọn; `pageSize` mặc định 20, tối đa 100).
- KHÔNG truyền cả hai: trả mảng `PublisherSeriesListItemDto[]` như cũ.
- Truyền `page` hoặc `pageSize`: trả envelope giống /chapters:
```json
{ "items": [ { "seriesId": "…", "title": "Gamma", "…": "…" } ],
  "totalCount": 3, "pageIndex": 2, "pageSize": 2, "totalPages": 2 }
```
Lọc/sắp xếp (`filter`, `workspaceId`, `search`, `sortBy`) áp dụng trước khi cắt trang.

### 3. GET /api/publisher/revenue
Mới: `page`, `pageSize` (tuỳ chọn; `pageSize` mặc định 20, tối đa 100). Shape vẫn là `PublisherRevenueDto`, thêm 3 trường (luôn có):
- `totalCount`: tổng số bộ truyện sau lọc.
- `page`, `pageSize`: `null` khi không phân trang.
`series` chỉ chứa trang hiện tại (sắp theo doanh thu giảm dần rồi tên); `summary` và `byLanguage` vẫn tính trên toàn bộ.
```json
{ "summary": { "totalRevenueVnd": 15000, "chapterRevenueVnd": 15000, "pendingCount": 0, "totalViews": 3, "…": 0 },
  "series": [ { "seriesId": "…", "seriesTitle": "Alpha", "totalRevenueVnd": 15000, "…": "…" } ],
  "language": null, "byLanguage": [ … ],
  "totalCount": 3, "page": 1, "pageSize": 2 }
```

### 4. GET /api/wallet/me
Mới: `page` (mặc định 1), `pageSize` (mặc định 50, tối đa 100). Không truyền = 50 dòng mới nhất như cũ, nhưng giờ xem được các trang sau.
`UserWalletDto` thêm: `transactionsTotalCount`, `transactionsPage`, `transactionsPageSize`.
`WalletTransactionDto` thêm `type` (tên enum `PaymentTransactionType`): `Topup` | `Refund` | `ChapterUnlock` | `VipSubscription` | `StudioPackage` | `StudioResources`. Nguồn nạp (VietQR/Google Play) vẫn nằm trong `title`. `balanceAfter` đúng cả ở trang 2+.
```json
{ "balanceVnd": 60000, "balanceCoins": 600, "isVip": false, "vipExpiresAt": null,
  "unlockedChapterIds": [],
  "transactions": [ { "id": "…", "title": "Hoàn tiền vào Ví (PF300003)", "amountVnd": 10000,
      "createdAt": "2026-11-01T10:00:00Z", "balanceAfter": 60000, "orderCode": "PF300003", "type": "Refund" } ],
  "transactionsTotalCount": 3, "transactionsPage": 1, "transactionsPageSize": 50 }
```

Ghi chú: /publisher/revenue cắt trang trong bộ nhớ sau khi tính doanh thu (thứ tự theo doanh thu), đủ cho số bộ truyện hiện tại. Không cần index mới.

2026-12-16 Orchestrator: merged into BE trungkien 55cc8249 (15cbef33). FE not wired yet; contract in notes above.
<!-- SECTION:NOTES:END -->
