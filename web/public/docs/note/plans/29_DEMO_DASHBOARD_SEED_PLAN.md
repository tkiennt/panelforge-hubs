# 29 · SEED DỮ LIỆU DEMO CHO CÁC DASHBOARD (`DSD`)

> **Thay bởi [plan 41](41_SERIES_WORK_SLOTS_PLAN.md) (2026-12-26):** Chỗ nói Series theo `SeriesMember` vai Editor nay đọc là người giữ khe `Review`; seed ghi `series_work_slots`.

> **Rà ngày 2026-12-25** (đọc mã `trungkien`: BE `8efd29c1`, FE `f88a1d10`; không chạy test). Khối này đúng hơn các ô trạng thái cũ bên dưới.
> - **Đã xong:** DSD-01, 06. Công cụ là `tools/PanelForge.DemoSeed`, thay cho `DemoDashboardSeeder`.
> - **Bỏ:** DSD-09, 10, 11.
> - **Còn làm (PLR-5):** xem từng dashboard theo vai (DSD-13), chỉ bù chỗ trống nhìn thấy: lượt dùng AI (DSD-08), lịch phát hành và ấn bản tiếng Anh (DSD-05), ảnh trang (DSD-04), Bible có thời kỳ và Canon (DSD-03), thành viên thứ hai mỗi vai (DSD-02); một test chạy lại hai lần không đổi sổ Ví (DSD-12).

> **Nguồn:** Master Spec V2.6 BR-01 (append-only), BR-06 (luật 4 mắt), BR-22 (chủ Studio, gói), BR-32/33 (doanh thu, giá ấn bản), Q44 (Publisher là vai cấp Studio), Q57/Q58 (chỉ còn tài khoản nền tảng, mở khoá chương trừ Ví).
> **Liên quan:** [06](06_RELEASE_PLAN.md) (`REL`), [07](07_READER_PLAN.md) (`RDR`), [10](10_PLATFORM_OPS_PLAN.md) (`OPS`), [17](archive/17_CONTRIBUTOR_SCREENS_PLAN.md) (màn contributor), [26](archive/26_ADMIN_CONSOLE_PLAN.md) (`ADM`).
>
> **Lập ngày:** 2026-12-12.
> **Đo trên:** BE `PanelForge_FA26SE251` `trungkien` `4a48a9c2` (còn `Program.cs` sửa tạm chưa commit của phiên khác) · FE `panelforge-fe` `trungkien` `7c5bf999` · công cụ nhập truyện ở nhánh `trungkien-seed-import` `a056d996` (chưa merge).
> **Trạng thái:** Đã chạy trên main (2026-12-12) bằng công cụ `tools/PanelForge.DemoSeed` (BE `bf261b5d`..`5ade26cd`, nhánh `trungkien-demo-seed`, chưa merge). Giai đoạn 1 (độc giả, lượt đọc, đánh giá, Ví) và Studio demo đã có; chưa làm: AI usage (DSD-08 phần AI), purge (DSD-10), test (DSD-12), kiểm từng dashboard khi đăng nhập (DSD-13).

---

## 1. Vì sao

Kiên cần mọi dashboard (Admin, Producer, Editor, Publisher, contributor, Reader) có số liệu để demo. Khảo sát 2026-12-12 cho thấy:

- **Seeder hiện có chỉ nuôi một phần.** Sau khi chạy đủ các seeder lúc khởi động, Reader không có lượt đọc, đánh giá hay thư viện. Bảng xếp hạng và mục "Thịnh hành" trống. Editor không có ô nào chờ duyệt. Publisher không có chương nào trong hàng chờ phát hành. Lịch phát hành trống ở mọi màn, vì không chương nào có `TargetReleaseDate`.
- **Lệnh ghi thời điểm bằng `DateTime.UtcNow`.** `PanelForgeDbContext.SaveChangesAsync` (`:177-244`) cũng ghi đè `CreatedAt = now` cho mọi bản ghi mới. Nếu seed toàn bộ trong một lần chạy, "thời gian duyệt TB" gần 0 giờ, doanh thu dồn vào một ngày và biểu đồ tuần chỉ có một cột.
- **Có chỗ lệch bất biến.** Ví của `reader@` có số dư 50.000đ nhưng không có giao dịch nạp nào đã duyệt (`PaymentDemoSeeder`). Màn Ví tính ngược số dư sau từng giao dịch từ số dư hiện tại, nên các dòng cũ sẽ hiện sai.
- **Không có cờ dữ liệu demo.** Không handler nào lọc `IsDemo`, mã đơn `PFDEMO` hay email `demo.panelforge.local`. Truyện demo đã phát hành hiện ở catalog công khai và trong thống kê toàn hệ thống của môi trường đó.

Mục tiêu: một bộ seeder demo đi qua đúng lệnh MediatR hoặc method Domain, chạy lại không sinh trùng, trải thời gian hợp lý. Dữ liệu chỉ nằm trong các Studio và tài khoản demo.

## 2. Seeder hiện có

Gọi ở `src/PanelForge.API/Program.cs:296-331`:

- `MasterDataSeeder` luôn chạy.
- Các seeder demo chỉ chạy khi `IsDevelopment()` hoặc `Seed:Demo=true`.
- `StudioPlanCatalogSeeder` luôn chạy.
- Bản test (`api-dev`, `deploy/staging/docker-compose.yml:123`) bật `Seed__Demo: "true"` và dùng DB riêng `postgres-dev`. Bản main (`api-main`) không bật.

| Seeder | Tạo gì | Nhận biết "đã seed" | ID cố định | Nuôi dashboard |
|---|---|---|---|---|
| `MasterDataSeeder` | Loại phần tử, preset xuất, pipeline mẫu mặc định | Theo mã còn thiếu / bảng rỗng | Không | Không trực tiếp |
| `StudioPlanCatalogSeeder` | 3 gói mở Studio, 3 gói mua thêm | Theo Id gói | `5a3c0000-…-0001..0013` | Gói ở Admin; tên gói cho `PlanShareCard` |
| `DevUserSeeder` | 9 tài khoản theo vai `*@panelforge.com` (Admin chỉ khi có `Seed:AdminPassword`) và 1 tài khoản cá nhân của Kiên | Theo email | `1111…` → `9999…` | Đăng nhập các màn. `CreatedAt` = lúc seed, nên biểu đồ tăng trưởng 8 tuần trống |
| `PaymentDemoSeeder` | KomaForge Studio, truyện "Mặc Kiếm Lục" có 2 chương đã phát hành (chương 2 trả phí 10.000đ), Ví `reader@`, 1 đơn mở khoá VietQR đã duyệt, 1 đơn nạp đang chờ, 1 quyền mở khoá | Theo Id Studio `b1000000-…-0001` | `b1000000-…-0001..0008` | Catalog, Ví. Mở khoá VietQR là đường cũ, Q58 đã gỡ. Số dư Ví lệch sổ (§1) |
| `DemoPipelineSeeder` | Pipeline cho Series demo seed thẳng | `PipelineDefinitionId == null` | Không (tạo theo mẫu) | Điều kiện cho lưới ô |
| `DemoComicSeeder` | 4 bộ hoàn thành, 22 chương đã phát hành miễn phí, mỗi chương 4 trang ảnh nền trơn (CAS SHA-256 thật). Thêm Writer, Artist, Letterer, Editor, Publisher vào KomaForge | Theo Id bộ đầu `b2000000-…-0001` | `b2000000-…-0001..0004` (Series) | Catalog, Producer (danh sách Series). Không có `SeriesMember` cho 4 bộ này, nên Editor không thấy chúng |
| `DemoProductionSeeder` | "Hải Đăng Cuối Bãi". Ch.1 InProduction qua Gate 1 có lưới ô: Pencil p1 đã duyệt, Letter p1 và Pencil p2 bị trả sửa kèm CR. Ch.2 PreProduction | Theo Id Series `b3000000-…-0001` | Series | Contributor (lô của Artist/Letterer), Editor (2 CR mở). Mọi thời điểm = lúc seed, hạn lô +5 ngày nên không có lô quá hạn |
| `AdminDemoSeeder` | "Studio Mẫu Admin" và 3 Studio gần hết dung lượng. 3 người dùng không mật khẩu. Đơn `PFDEMO*` 4 tháng, `PFREV*` từ 1/1 năm nay. Ngoại lệ SePay, đối soát 7 ngày, ảnh chụp dung lượng, lượt gọi AI, log email. Lùi ngày bằng `ExecuteUpdate` | Theo Id Studio, tiền tố mã đơn | `ad000000-…` | Toàn bộ dashboard Admin. **Không chạy lúc khởi động**: chỉ gọi qua lệnh tạm `seed-admin-demo` (`Program.cs:287-294`) chưa commit của phiên khác |

**Công cụ `tools/PanelForge.FolderImport`** (nhánh `trungkien-seed-import`, chưa merge): nạp chương hoàn chỉnh từ `manifest.json`.

- Tạo Studio và Series qua `CreateWorkspaceCommand` và `CreateSeriesCommand`.
- Ảnh trang đi qua CAS, có giữ chỗ hạn mức (`TryReserveStorage`).
- Tạo `ChapterSnapshot` theo từng ấn bản, rồi `edition.Approve` và `Publish`.
- Mặc định chạy thử; chỉ ghi khi có `--apply`.

Tái dùng được hai phần: khung "chạy thử / `--apply`" và đường nạp ảnh có `Reserve`. Chương vẫn đi `SubmitScript → StartProduction → Approve → HandOff → Publish` trên entity, không qua lệnh. Dùng cho chương đã phát hành là chấp nhận được (§4.2).

## 3. Màn → dữ liệu cần

Ký hiệu: **Có** = đã có số khi chạy seeder lúc khởi động; **Thiếu** = trống hoặc gần trống; **Admin** = chỉ có khi chạy `seed-admin-demo`.

### 3.1. Admin

| Màn / khối | Endpoint → handler | Điều kiện lọc | Trống thì | Tối thiểu để "có sức sống" | Hiện tại |
|---|---|---|---|---|---|
| Dashboard "Cần xử lý" | `GET /api/Admin/system-health` → `GetSystemHealthQuery` | 24 giờ (`now-1d`): AI Failed/ProviderUnavailable, email lỗi, export lỗi, dự phòng. Không giới hạn thời gian: ngoại lệ thanh toán đang mở, run kẹt, ngày đối soát ≠ Matched | Dấu xanh "không có việc" | 2–3 tín hiệu trong 24 giờ, 2 ngoại lệ mở | Admin. Ngày lùi, nên sau 24 giờ hết tín hiệu |
| Studio gần hết hạn mức | `GET /api/Admin/resources`, `stats.forecasts` | `percentUsed ≥ 80`. Dự báo cần Studio tạo ≥ 28 ngày, asset trong ≥ 2 ngày khác nhau của 28 ngày gần nhất | `nearEmpty` | 2–3 Studio ≥ 80% | Admin (chỉ % dùng; không có dự báo) |
| Dải tháng: Nạp Ví / Gói | `GET /api/platform/payments/monthly` → `GetPlatformMonthlyRevenueQuery` | `Approved`, `!IsDeleted`, gom theo `ConfirmedAt ?? CreatedAt`, 12 tháng lịch UTC | 0 ₫ | ≥ 1 nạp, ≥ 1 gói trong tháng UTC hiện tại | Admin |
| Dải tháng: AI | `GET /api/Admin/ai-usage?from=<đầu tháng UTC>` | `OccurredAtUtc` trong [from, to) | 0 | ≥ 20 lượt trong tháng | Admin (6 lượt) |
| Dải tháng: R2 | `GET /api/admin/storage/usage` | `StorageUsageSnapshot` mới nhất | "Chưa đo" | 1 ảnh chụp | Admin |
| Giao dịch gần đây | `GET /api/platform/payments?pageSize=5` | Mọi trạng thái, `CreatedAt` giảm dần | `txEmpty` | 5 dòng | Có (2 dòng) / Admin |
| `SalesCharts`, `SalesInflowCard`, `PlanShareCard` | `GET /api/platform/payments?from=YYYY-01-01&to=…` (`GetWorkspacePaymentsQuery`, chỉ dựng `DailySeries` và `PackageSales` khi khoảng ≤ 366 ngày) | **Năm lịch hiện tại**. Gói cần `StudioPlanId` trỏ được tới tên gói | Biểu đồ phẳng 0. `emptyYearPlans` | ≥ 4–6 tháng trong năm, ≥ 2 gói khác nhau | Admin. Tháng 1 năm sau chỉ còn 1 tháng (Q3) |
| Audit log | `GET /api/Admin/audit-logs` → `GetAuditLogsQuery` | Không có cửa sổ thời gian. Công tắc "ẩn log hệ thống" giữ dòng có `UserId` hoặc `UserEmail` | `table.empty` | ~30 dòng có người thực hiện | Có, nhưng dòng do seeder sinh **không có người thực hiện** (không có `ICurrentUserService`) |
| AI "Báo cáo" | `GET /api/Admin/ai-usage` → `GetAiUsageReportQuery`; `GET /api/Admin/ai-usage/records` | Mặc định đầu tháng **giờ VN** (`AiMonth.Start`). % hạn mức đọc bộ đếm `WorkspaceAiConfig.UsedTokensCurrentMonth`, không cộng từ bản ghi | `reports.empty` | ≥ 20 lượt tháng VN hiện tại, ≥ 3 Studio, nhiều tính năng và trạng thái, có `CostUsd` | Admin (6 lượt, 1 Studio) |
| Người dùng: tăng trưởng 8 tuần | `GET /api/Admin/system-stats` → `GetSystemStatsQuery` | 8 tuần kết thúc ở thứ Hai tuần này (UTC), **bỏ tuần hiện tại**. Đếm `CreatedAt` của User, Studio, Asset; `OccurredAtUtc` của AI; `CreatedAt` của email | Cột 0 | Người dùng và Studio rải ≥ 6/8 tuần | Thiếu |
| Doanh thu theo Studio | `GET /api/admin/studio-revenue?month=` | `ChapterUnlock`, `Approved`, có `WorkspaceId`, tháng UTC | Bảng rỗng | ≥ 3 Studio có lượt mua trong tháng | Admin |
| Giao dịch: ngoại lệ, đối soát | `/admin/payment-exceptions`, `/admin/payment-reconciliation` | Ngoại lệ đang mở; 7 ngày đối soát | Rỗng | 3 ngoại lệ mở, 7 ngày đối soát có 1 ngày lệch | Admin |

### 3.2. Producer

Các màn Producer dùng chung hai endpoint lõi:

- `GET /api/series/{id}/editor/review-stats` → `GetSeriesReviewStatsQuery`.
- `GET /api/series/{id}/progress` → `GetSeriesProgressQuery`.

Lưới ô V3 gồm `StageTask`, `StageTaskLot` và `StageTaskSubmission`; không còn entity `Assignment`.

| Màn / khối | Nguồn | Điều kiện lọc | Tối thiểu | Hiện tại |
|---|---|---|---|---|
| `ProducerStudioOverview`: dải KPI | progress + review-stats từng Series; `shared/lib/schedule.ts` | Quá hạn = lô `DueDate < now` chưa Approved, cộng CR mở quá hạn. Chờ duyệt = ô Submitted/UnderReview. Sắp đến hạn = chương chưa phát hành có `TargetReleaseDate` trong 0–7 ngày | ≥ 1 lô quá hạn, ≥ 2 ô chờ duyệt, ≥ 1 chương đến hạn trong 7 ngày | Thiếu (không quá hạn, không chờ duyệt, không ngày phát hành) |
| "Cần bạn" (`buildStudioTodos`) | Chương PreProduction (bắt đầu sản xuất); chương sẵn sàng khoá; ChapterApproved chưa bàn giao; lô quá hạn; dung lượng ≥ 80%; lời mời đang chờ | — | Mỗi loại ≥ 1 | Có 1 (Hải Đăng ch.2) |
| Doanh thu 6 tháng | `GET /workspaces/{id}/studio-sales` → `GetStudioSalesQuery` | `ChapterUnlock` `Approved`, gom `ConfirmedAt ?? CreatedAt`, 6 tháng UTC | ≥ 4/6 tháng có lượt mua | Thiếu (1 đơn VietQR cũ) |
| Phase chương | `chapterProduction.ts:78-90` | Pre / Production / Post / Published theo `ChapterStatus` và `IsHandedOff` | Mỗi phase ≥ 1 chương | Thiếu Post (ChapterApproved) |
| `SeriesOverviewView`: `SeriesInsightsPanel`, `StageLoadChart`, `SeriesBiblePanel` | review-stats (`quality`, `schedule`, `weeklyPages`, `stageLoads`, `eras`), `GET /workspaces/{id}/reader-stats` | `weeklyPages` = trang `IsContentReady` có `ContentReadyAt` trong 8 tuần. Eras = revision mới nhất theo (entry, `StageName`), entry không phải stub | ≥ 5/8 tuần có trang, ≥ 2 Era, ≥ 3 nhân vật | Thiếu (không có Bible entry, không trang ContentReady) |
| `ChapterProductionView` và các tab | task-grid, `/readiness`, `/lock-gate`, editions, script versions | Lưới trống đến khi `StartChapterProductionCommand` sinh ô | 1 chương mỗi tab có dữ liệu | Có một phần (Hải Đăng ch.1) |
| `StudioMembersView` | `getMembers`, workload từ progress | Lời mời = `WorkspaceMember` Pending. Thẻ "cần quyết định" khi thành viên quá hạn hoặc quá tải | ≥ 6 thành viên Active có lô, 1 quá hạn, 1 lời mời chờ | Thiếu (không quá hạn, không lời mời) |

### 3.3. Editor

Editor chỉ thấy Series có `SeriesMember` vai Editor (`useEditorQueue.filterEditorSeries`).

| Thẻ | Nguồn | Điều kiện | Tối thiểu | Hiện tại |
|---|---|---|---|---|
| "Chờ bạn duyệt" | `GET /workspaces/{ws}/task-grid/review-queue`; hàng chờ thiết kế Bible `ConceptSubmitted`; chương `ScriptStatus == InReview`; ấn bản `InReview` | Ô Submitted/UnderReview của stage cổng duyệt. Bỏ ô của chính mình; ô Editor khác đã nhận vào `heldByOthers` | ≥ 3 ô, 1 kịch bản, 1 concept Bible, 1 ấn bản dịch | Thiếu (0) |
| "Yêu cầu sửa đang mở" | review-stats `chapters[].openChangeRequests` | CR `Open` (mọi người tạo) | ≥ 3, 1 quá hạn | Có (2, không quá hạn) |
| "Đang tranh luận" | FE `buildChangeRequestItems`; review-stats `DisputedCount` | CR `Open` có `ObjectedAt` (> `ResolvedAt`), do Editor hiện tại tạo | ≥ 1 | Thiếu |
| "Duyệt ngay lần nộp đầu" | review-stats `quality` | Quyết định 30 ngày, người duyệt ≠ người nộp, `AttemptNumber == 1` | ≥ 6 quyết định, tỉ lệ 60–80% | Có 1/3 (cùng thời điểm) |
| "Thời gian chờ duyệt" | review-stats: `AvgReviewHours = avg(DecidedAt − SubmittedAt)`; nhóm tuổi theo submission `Pending` | 30 ngày UTC | Trung bình 6–30 giờ; chờ có cả < 24 giờ, 1–3 ngày, > 3 ngày | Thiếu (≈ 0 giờ, không có Pending) |
| Lịch phát hành | review-stats `schedule` | Chương có `TargetReleaseDate`: OnTime/Late (đã phát hành), Overdue/Upcoming (chưa) | ≥ 1 mỗi loại | Thiếu |
| Canon theo Era | review-stats `eras` | Như Producer | ≥ 2 Era, một phần `CanonLocked` | Thiếu |

### 3.4. Publisher

Quyền: `[Authorize(Roles="Publisher")]`, claim cấp khi có `WorkspaceMember` Active vai Publisher (`Program.cs:129-135`). Phạm vi chỉ gồm Studio đó.

| Màn | Endpoint | Điều kiện | Tối thiểu | Hiện tại |
|---|---|---|---|---|
| `PublisherDeskView` (hàng chờ, lịch) | `GET /publisher/chapters?status=` | Đã bàn giao (`IsHandedOff` hoặc ấn bản có `HandedOverAt`), `ChapterApproved` hoặc `HandedOffAndPublished` | 2 chương ChapterApproved đã bàn giao; 1 chương hẹn giờ | Thiếu hàng chờ, thiếu hẹn giờ |
| `PublisherSeriesCatalogView` | `GET /publisher/series` | `needs_review` = ChapterApproved đã bàn giao; `scheduled` = đã phát hành, `PublishedAt > now` | Như trên | Thiếu |
| `PublisherSeriesInsightsView`, `ChapterManageView` | `GET /publisher/series/{id}/insights`, `/chapters/{id}/manage` | `ChapterViews`, quyền mở khoá `PricePaidVnd > 0`, đánh giá, ấn bản `Published` | Lượt đọc 30 ngày, ≥ 10 lượt mua, ≥ 5 đánh giá | Thiếu (lượt đọc 0) |
| `PublisherRevenueView` | `GET /publisher/revenue`, `/revenue/timeseries` | `ChapterUnlock` Approved/Pending, quyền mở khoá, lượt đọc | ≥ 3 tháng có doanh thu | Thiếu |

### 3.5. Contributor

`MyWorkHubView` và `ContributorStudioOverview` đọc các endpoint sau:

- `GET /me/work` → `GetMyWorkQuery`: lô của tôi chưa Closed/Completed và còn ô chưa xong; hàng duyệt nếu tôi là Editor; chương PreProduction nếu tôi là Writer; ô Bible của tôi.
- `GET /me/edition-tasks`: ấn bản đã mở, chưa Published, tôi được giao.
- `GET /me/series`: Series tôi là `SeriesMember`.

| Vai | Tối thiểu | Hiện tại |
|---|---|---|
| Writer | 1 chương nháp, 1 chương bị yêu cầu sửa kịch bản, 2 Series | Có 1 (Hải Đăng ch.2) |
| Artist | Lô có ô Assigned, InProgress, ReworkRequired, Submitted; 1 quá hạn, 1 đến hạn ≤ 7 ngày; 1 thiết kế Bible được giao | Có một phần (không quá hạn, không Bible) |
| Letterer | Như Artist, không cần Bible; 1 việc ấn bản dịch | Có một phần |
| Editor | Hàng duyệt như §3.3 | Thiếu |

### 3.6. Reader

| Màn | Endpoint | Điều kiện | Tối thiểu | Hiện tại |
|---|---|---|---|---|
| Catalog (`PublicCatalogView`) | `GET /api/catalog/series` → `PublicCatalogQueries` | Series có ≥ 1 chương `HandedOffAndPublished`, `PublishedAt ≤ now`. Lượt đọc tổng, 1/7/30 ngày theo `ViewedAt`. Hàng "top" cần `viewsLast7Days > 0`. Huy hiệu "Mới" khi phát hành ≤ 48 giờ | 8–12 bộ, ≥ 3 thể loại, ≥ 2 Studio, vài chương mới ≤ 48 giờ | Có 6 bộ, 1 Studio, lượt đọc 0 |
| Xếp hạng (`RankingBoard`) | `GET /api/catalog/rankings*` → `RankingQueries`, `RankingCore` | Cửa sổ lịch giờ VN (ngày, tuần từ thứ Hai, tháng). Mũi tên lên/xuống cần lượt đọc sớm nhất ≤ đầu kỳ trước. "Thịnh hành" cần lịch sử ≥ 14 ngày, ≥ 3 lượt 7 ngày gần nhất và nhiều hơn 7 ngày trước đó | Lượt đọc trải ≥ 35 ngày (tốt nhất 60), vài bộ tăng ở 7 ngày gần nhất | Thiếu |
| Ví (`ReaderWalletView`) | `GET /api/wallet/me` → `GetMyWalletQuery` | Lịch sử: 50 giao dịch Approved gồm Topup, Refund, hoặc `QrImageUrl == ""` (mở khoá trừ Ví). `BalanceAfter` tính ngược từ số dư hiện tại | 5–10 dòng trong 2–3 tháng, có dòng tháng này | Lệch sổ (§1) |
| Thư viện | `GET /api/users/me/library` | `ReaderLibraryItems` (Đọc sau / Theo dõi / Yêu thích), `ReaderReadingProgress` theo `ReadAt` | 3–5 mục, 5 lịch sử đọc | Thiếu |
| Đánh giá | `SeriesRatings`, `ChapterRatings` (chương phải đã phát hành) | `!IsDeleted` | ≥ 5 đánh giá mỗi bộ nổi bật | Thiếu |
| Bình luận độc giả | **Không có tính năng.** `PageComment` chỉ dùng cho duyệt nội bộ | — | Không seed | — |

## 4. Ràng buộc để không phá luồng

### 4.1. Đường ghi dữ liệu

1. **Ưu tiên lệnh MediatR.** Mọi chuyển trạng thái Chapter, StageTask, Lot, Submission, ChangeRequest, Edition và BibleEntryRevision đi qua lệnh, nếu lệnh có và chạy được trong seeder:
   - Kịch bản: `SubmitScriptCommand`, `StartChapterProductionCommand`.
   - Lưới ô: `AssignStageTaskLotsCommand` → `StartStageTaskCommand` → `SubmitStageTasksCommand` → `ClaimStageTaskReviewCommand` → `ApproveStageTaskCommand` hoặc `RequestStageTaskChangesCommand`.
   - Yêu cầu sửa: `ObjectChangeRequestCommand`, `ResolveChangeRequestCommand`, `VerifyChangeRequestCommand`.
   - Chương: `ApproveChapterCommand` → `HandOffChapterCommand`.
   - Ấn bản: `SetEditionMonetization`, `PublishChapterCommand`; bản dịch đi `OpenEditionCommand` … `PublishEditionCommand`.
   - Bible: `AddBibleEntryRevision` → … → `SubmitBibleConcept`, `ConfirmBibleEntryRevision`.
   - Đánh giá: lệnh trong `SeriesSettingsAndRatings.cs`, `ChapterRatings.cs`.
   - Tiền: `UnlockChapterCommand`, `PurchaseStudioPlanCommand`.
   - Thành viên: `AddWorkspaceMemberCommand`, `AcceptWorkspaceInvitationCommand`, `AddSeriesMemberCommand`.
2. **Method Domain khi không có lệnh phù hợp.** Ví dụ chương đã phát hành từ lâu: `PublishChapterCommand` không nhận `publishAt` trong quá khứ (`:30-32`), nên dùng `Chapter.Publish(at)` như `DemoComicSeeder`. Lượt đọc lùi ngày: `ChapterView.Create(..., viewedAt, ...)`, vì `RecordChapterViewCommand` luôn ghi `now`. Nạp Ví đã duyệt: `PaymentTransaction.Approve(by, at)` cùng `PaymentFulfillment.GrantAsync`, đúng đường webhook.
3. **Không gán thẳng cột trạng thái.** Chỉ được sửa sau lệnh bằng `ExecuteUpdate` với **cột thời điểm** trong danh sách cho phép (§4.3). Gán `Id` cố định bằng reflection chỉ dùng cho bản ghi gốc (Studio, tài khoản, Series), như các seeder hiện có.
4. **Ngữ cảnh chạy lệnh.** Mỗi bước chạy trong một scope con, với `ICurrentUserService` của seeder trỏ vào người thực hiện (Producer, Editor…), để `AuditLog` ghi đúng `UserId` và email. `IEmailService` thay bằng bản không gửi, vì `AddWorkspaceMemberCommand` gửi email mời thật. Thông báo (`Notification`) vẫn ghi, chỉ tới tài khoản demo.

### 4.2. Máy trạng thái

- **Chapter:** `PreProduction → InProduction → ChapterApproved → HandedOffAndPublished`, `Archived` riêng. Không tạo chương InProduction mà thiếu phiên bản kịch bản đã nộp và chốt (Gate 1). `StartChapterProductionCommand` kiểm Gate Bible, nên Bible phải seed trước chương.
- **StageTask:** `Unassigned → Assigned → InProgress → Submitted → UnderReview → Approved | ReworkRequired`.
  - Stage không phải cổng duyệt thì tự Approved khi nộp.
  - Người duyệt phải khác người nộp (BR-06).
  - Ô của Artist cần có phiên bản ảnh trước khi nộp (`ArtworkBlockReasonAsync`). Ô của Letterer cần có bóng thoại.
- **ChangeRequest:** `Open → Resolved → Verified`; tranh luận = `Object()` khi còn Open. Hạn sửa không được ở quá khứ lúc tạo. CR quá hạn chỉ có được bằng cách lùi `CreatedAt`/`DueDate` sau khi tạo (§4.3).
- **Edition:** `Draft → InReview → EditorApproved → Approved → Published`. Bàn giao ghi `HandedOverAt`, không phải một trạng thái. Publish đòi đã đặt giá (`EditionMonetizationGate`). Bản gốc được tạo `Approved` khi `ApproveChapterCommand`.
- **Chương đã phát hành dựng bằng method entity** (như `DemoComicSeeder` và FolderImport) chỉ dùng cho bộ "đã hoàn thành", vì các màn sản xuất không đọc lịch sử lưới ô của chúng. Chương nằm trên màn sản xuất phải đi đủ lệnh.

### 4.3. Thời điểm và bảng append-only

- **`SaveChangesAsync` ghi đè `CreatedAt`** của mọi bản ghi mới, trừ `BibleRevisionEvent`. Muốn lùi ngày thì sửa sau khi lưu bằng `ExecuteUpdate`, như `AdminDemoSeeder.SetCreatedAt`.
- **Cột được phép lùi:**
  - `CreatedAt`/`UpdatedAt` của entity không append-only;
  - `StageTaskSubmission.SubmittedAt`/`DecidedAt`;
  - `StageTaskLot.DueDate`;
  - `ChangeRequest.CreatedAt`/`DueDate`/`ObjectedAt`;
  - `Page.ContentReadyAt`;
  - `PaymentTransaction.ConfirmedAt`;
  - `ChapterEntitlement.UnlockedAt`;
  - `User.CreatedAt`, `StudioWorkspace.CreatedAt` (chỉ tài khoản và Studio demo).
- **Không được lùi** các bảng append-only trong `PanelForgeDbContext.AppendOnlyEntities`: `AuditLog`, `ChapterSnapshot`, `SubmittedScriptManifest`, `BibleRevisionEvent`, `ConsistencyFindingEvent`, `AssetReference`, `ScriptVersion` (trừ `SubmittedAt`/`SubmittedById`). `BibleRevisionEvent` băm cả `CreatedAt` vào `EventHash`, nên lùi ngày sẽ làm hỏng chuỗi băm. Bible và audit giữ thời điểm thật lúc seed.
- **Thứ tự thời gian phải khớp** trên mỗi chương:
  1. `Chapter.CreatedAt`
  2. kịch bản nộp
  3. bắt đầu sản xuất
  4. tạo lô
  5. nộp ô
  6. quyết định
  7. tạo CR, rồi phản đối hoặc giải quyết
  8. duyệt chương
  9. bàn giao
  10. phát hành

  Seeder dùng một bộ hẹn giờ (`DemoTimeline`) tính các mốc trước, rồi lùi theo đúng thứ tự đó.
- **Gỡ dữ liệu:** các bảng append-only không xoá được qua EF (`EnforceAppendOnly` ném lỗi). "Gỡ được" vì vậy nghĩa là xoá mềm Studio demo, hoặc làm lại DB của môi trường đó (Q5).

### 4.4. Ví, giao dịch, quyền mở khoá

- **Bất biến:** với mỗi Ví, số dư phải bằng tổng các khoản cộng trừ tổng các khoản trừ:
  - cộng: nạp đã duyệt + hoàn tiền;
  - trừ: mở khoá trừ Ví (`QrImageUrl == ""`) + gói mua bằng Ví.

  `GetMyWalletQuery` tính ngược `BalanceAfter`, nên lệch là thấy ngay trên màn.
- **Cộng tiền chỉ qua `PaymentFulfillment.GrantAsync`** hoặc `AdminRefundWalletCommand`. **Trừ tiền chỉ qua** `UnlockChapterCommand` và `PurchaseStudioPlanCommand`. Không tạo Ví với số dư khởi điểm khác 0.
- **Mỗi lượt mua có đúng một `ChapterEntitlement`** (theo người, chương, ngôn ngữ), trỏ về giao dịch của nó. Không tạo giao dịch `ChapterUnlock` không có chương như `AdminDemoSeeder` đang làm (§5, DSD-08).
- **Sau Q58 không còn mở khoá bằng VietQR.** Dữ liệu mới chỉ dùng đường trừ Ví.
- **Kiểm tra cuối mỗi lần seed:** tính lại sổ của mọi Ví demo. Lệch thì ném lỗi và huỷ transaction.

### 4.5. Asset và CAS

- Ảnh trang và ảnh concept tạo bằng SkiaSharp như `DemoComicSeeder`, băm SHA-256 thật.
- Ảnh đi qua lệnh upload artwork hoặc đường `Reserve` + `storage.SaveAsync` của FolderImport, để trừ vào hạn mức dung lượng của Studio.
- Không tạo `Asset` có hash giả hay không có file. Không ghi `UsedStorageBytes` bằng tay, trừ 3 Studio "gần hết hạn mức" của `AdminDemoSeeder`; các Studio đó không có file nào.

### 4.6. Bible

- Canon chỉ khoá qua `ConfirmCanon` (Editor xác nhận concept, BR-06): người xác nhận khác Artist nộp.
- Không sửa revision đã khoá; đổi thiết kế thì thêm revision mới.
- Era = `StageName` của revision.

### 4.7. Publisher và gói Studio

- **Quy tắc "một Publisher" đã thay bằng Q44** (2026-12-05): Publisher là vai cấp Studio (`WorkspaceRole.Publisher`), mỗi Studio có thể có nhiều Publisher. Index `ux_users_single_active_publisher` đã bị bỏ.
- **Seed mỗi Studio demo đúng một Publisher** cho dễ đọc. Publisher không được thêm vào Series với vai sản xuất (`AddSeriesMemberCommand` từ chối).
- **Hạn mức gói Studio:** chỉ có `MaxStudios`, kiểm ở `CreateWorkspaceCommand` theo kho của chủ Studio (`StudioResourceLedger`). Không có giới hạn Series, thành viên hay chương.
- **Chủ có hai Studio demo phải mua gói** qua `PurchaseStudioPlanCommand` (trừ Ví), trước khi tạo Studio thứ hai bằng lệnh. Không bỏ qua kiểm tra bằng cách tạo `StudioWorkspace` trực tiếp. Riêng Studio gốc có Id cố định của seeder cũ thì giữ nguyên.

### 4.8. Tách dữ liệu demo

- **Không có cờ demo trong schema.** Thêm cột cần migration, mà chạy migration phải có Kiên (Q2).
- **Cách tách theo kế hoạch này:**
  - **Theo môi trường:** local và bản test `:8443` (DB `postgres-dev` riêng) là môi trường demo hoàn toàn. Bản main `:443` cũng được seed (Q1, chốt 2026-12-12) nhưng chỉ phần ở §7.1, và dữ liệu thật nằm cùng DB.
  - **Theo định danh:** Studio, Series, tài khoản và mã đơn demo có tiền tố cố định, đủ để lọc hoặc gỡ:
    - Studio/Series: `b1…`, `b2…`, `b3…`, `ad…`, và `d5d…` mới;
    - tài khoản: email `*@demo.panelforge.local`;
    - mã đơn: `PFDEMO`, `PFREV`, `PFDSD`.
  - Tài khoản demo mới không có mật khẩu, nên không đăng nhập được. Chỉ tài khoản theo vai của `DevUserSeeder` đăng nhập để xem màn.
- **Hệ quả:** trong cùng một môi trường, catalog công khai và thống kê toàn hệ thống **có tính** dữ liệu demo. Trên main, nghĩa là độc giả thật thấy truyện demo, và doanh thu nền tảng của Admin cộng tiền giả vào tiền thật. Muốn tránh thì phải có cờ và bộ lọc (DSD-11, chờ Q2).

## 5. Seeder mới và mở rộng

Đặt ở `src/PanelForge.Infrastructure/Persistence/Seeders/DemoDashboard/`.

Một điểm vào `DemoDashboardSeeder.RunAsync(IServiceProvider, DemoSeedOptions)` chạy các bước theo thứ tự §6. Mỗi bước:

- tự kiểm "đã seed" bằng Id gốc cố định hoặc khoá tự nhiên dưới Id gốc (số chương trong Series có Id cố định, mã đơn `PFDSD#####`, khoá ngày của lượt đọc);
- chạy trong transaction riêng, lỗi thì bước đó không ghi gì.

Nội dung:

- **Studio:** dùng lại KomaForge (`b1000000-…-0001`) làm Studio chính. Thêm 1 Studio demo thứ hai, "Xưởng Mực Đêm" (`d5d00000-…-0001`), để catalog có ≥ 2 Studio và Admin có ≥ 3 Studio có doanh thu.
- **Series mới:** "Gió Ngược Đèo Hải Vân" (`d5d00000-…-0101`) trong KomaForge là bộ đang sản xuất chính. Thêm 2 bộ đã hoàn thành trong Studio thứ hai.
- **Tiền tố Id mới:** `d5d00000-0000-0000-0000-…`.

## 6. Task (`DSD-xx`)

Thứ tự chạy trong seeder:

1. DSD-02 Đội
2. DSD-03 Bible
3. DSD-04 Sản xuất
4. DSD-05 Phát hành
5. DSD-06 Đọc
6. DSD-07 Ví
7. DSD-08 Admin

Các bước sau đọc kết quả bước trước.

### DSD-01 — Khung chạy seeder demo — BE ❌
- [ ] [BE] `DemoDashboardSeeder.RunAsync`, `DemoSeedOptions`, gồm:
  - `Anchor` = mốc giờ UTC chạy, làm gốc mọi `DemoTimeline`;
  - `Random(2026)` cố định;
  - `DryRun` chỉ in kế hoạch như FolderImport.
- [ ] [BE] `SeedActorScope`: scope con có `ICurrentUserService` trỏ người thực hiện và `IEmailService` không gửi. Lấy `ISender` từ scope đó.
- [ ] [BE] `DemoTimeline`: tính trước các mốc theo §4.3 và lùi bằng `ExecuteUpdate` qua danh sách cột cho phép. Gặp entity append-only thì ném lỗi.
- [ ] [BE] Kiểm sổ Ví (§4.4) chạy cuối mỗi lần seed.
- **Phụ thuộc:** —. **Không** sửa `Program.cs` ở task này.

### DSD-02 — Đội ngũ và thành viên — BE ❌
- [ ] [BE] Thêm 4 tài khoản không mật khẩu `*@demo.panelforge.local`: Artist 2, Letterer 2, Writer 2, Editor 2. Mục đích: `StudioMembersView` có tải việc chia cho nhiều người, và Editor có ô do người khác nộp.
- [ ] [BE] Vào Studio bằng `AddWorkspaceMemberCommand`, rồi `AcceptWorkspaceInvitationCommand`. Để lại 1 lời mời Pending.
- [ ] [BE] `AddSeriesMemberCommand` cho Series mới, và cho 4 bộ của `DemoComicSeeder` (Editor `editor@`), để Editor thấy Series đã phát hành.
- [ ] [BE] Lùi `User.CreatedAt`/`StudioWorkspace.CreatedAt` của tài khoản và Studio demo rải 8 tuần, cho biểu đồ tăng trưởng Admin. Tài khoản theo vai của `DevUserSeeder` và tài khoản cá nhân thì giữ nguyên.
- [ ] [BE] Studio thứ hai: `producer@` nạp Ví (DSD-07 dùng chung hàm), mua gói "Cơ bản" bằng `PurchaseStudioPlanCommand`, rồi `CreateWorkspaceCommand`. Thêm 1 Publisher bằng lệnh mời.
- **Phụ thuộc:** DSD-01.

### DSD-03 — Bible có Era và Canon — BE ❌
- [ ] [BE] Series mới: 4 nhân vật và 2 bối cảnh qua lệnh Bible. Hai nhân vật có 2 Era (`StageName` "Thiếu niên", "Trưởng thành").
- [ ] [BE] Trạng thái:
  - 3 revision khoá Canon (Artist nộp concept, `editor@` xác nhận);
  - 1 revision `ConceptSubmitted` (hàng chờ Editor);
  - 1 revision giao thiết kế cho `artist@`, hạn +4 ngày (ô Bible của contributor);
  - 1 revision bị yêu cầu làm lại.
- [ ] [BE] Ảnh concept: PNG SkiaSharp qua đường upload có CAS.
- [ ] [BE] Không lùi ngày Bible (§4.3).
- **Phụ thuộc:** DSD-02.

### DSD-04 — Dòng sản xuất có thời gian — BE ❌
Series mới có 5 chương, đều có `TargetReleaseDate`:

| Ch. | Trạng thái đích | Ngày phát hành đích | Dùng cho |
|---|---|---|---|
| 1 | Đã phát hành (DSD-05) | −40 ngày, phát hành đúng hạn | Lịch: OnTime |
| 2 | Đã phát hành (DSD-05) | −12 ngày, phát hành trễ 3 ngày | Lịch: Late |
| 3 | ChapterApproved, đã bàn giao | +5 ngày | Hàng chờ Publisher, "sắp đến hạn" |
| 4 | InProduction, lưới ô đủ trạng thái | −2 ngày (chưa phát hành) | Lịch: Overdue; Producer, Editor, contributor |
| 5 | PreProduction, kịch bản đã nộp (`InReview`) | +20 ngày | Lịch: Upcoming; hàng duyệt kịch bản; "bắt đầu sản xuất" |

- [ ] [BE] Ch.1–3: kịch bản → Gate 1 → giao lô → nộp → duyệt hết → `ApproveChapterCommand` → `HandOffChapterCommand`. Trang `MarkContentReady`, `ContentReadyAt` rải 8 tuần.
- [ ] [BE] Ch.4, 6 trang, giao cho 2 Artist và 2 Letterer:
  - Pencil: 3 ô Approved (2 lần đầu, 1 lần hai);
  - 2 ô Submitted: 1 nộp 30 giờ trước, 1 nộp 4 ngày trước;
  - 1 ô UnderReview do `editor@` nhận;
  - 1 ô ReworkRequired có CR quá hạn;
  - 1 CR Open bị Artist phản đối (tranh luận);
  - 1 CR Resolved → Verified.

  Ink: 2 ô InProgress, 1 Assigned. Letter: 1 ô Submitted từ Letterer 2. Một lô có hạn −3 ngày (quá hạn), một lô +3 ngày.
- [ ] [BE] Ảnh ô: PNG SkiaSharp qua lệnh upload artwork (CAS, giữ chỗ hạn mức). Bóng thoại cho ô Letter qua lệnh phần tử canvas.
- [ ] [BE] Lùi `SubmittedAt`/`DecidedAt` để trung bình duyệt rơi khoảng 6–30 giờ và có quyết định trong 30 ngày. Tỉ lệ duyệt lần đầu khoảng 70%.
- [ ] [BE] Ch.5: Writer nộp kịch bản qua `SubmitScriptCommand`, Editor chưa duyệt.
- [ ] [BE] Không đụng "Hải Đăng Cuối Bãi" và "Mặc Kiếm Lục": giữ dữ liệu của seeder cũ.
- **Phụ thuộc:** DSD-03 (Gate Bible).

### DSD-05 — Phát hành, ấn bản, hẹn giờ — BE ❌
- [ ] [BE] Ch.1–2: `SetEditionMonetization` (ch.1 miễn phí, ch.2 trả phí 8.000đ, 3 trang xem trước). Phát hành bằng `Chapter.Publish(at)` với ngày quá khứ (§4.1.2).
- [ ] [BE] Một chương của bộ khác: `PublishChapterCommand` với `publishAt` = +3 ngày (Publisher: "đã hẹn giờ").
- [ ] [BE] Ấn bản tiếng Anh cho ch.1: mở ấn bản, nộp dịch theo trang, Editor duyệt, Producer duyệt, bàn giao, Publisher phát hành. Ấn bản tiếng Anh ch.2 dừng ở `InReview` (hàng duyệt dịch của Editor, việc ấn bản của Letterer).
- [ ] [BE] Studio thứ hai: 2 bộ hoàn thành, mỗi bộ 4–6 chương, rải `PublishedAt` trong 90 ngày, 1 chương phát hành trong 48 giờ (huy hiệu "Mới"). Nếu FolderImport đã merge thì dùng lại hàm nạp ảnh của nó; chưa merge thì dùng cách vẽ của `DemoComicSeeder`. Đặt giá trả phí cho một nửa số chương.
- **Phụ thuộc:** DSD-04.

### DSD-06 — Lượt đọc, đánh giá, thư viện — BE ❌
- [ ] [BE] `ChapterView.Create` trải 60 ngày cho mọi chương đã phát hành của Studio demo. Phân bố:
  - mỗi bộ có một đường cơ sở riêng, tăng dần;
  - 2 bộ tăng mạnh 7 ngày gần nhất ("Thịnh hành");
  - 1 bộ giảm (mũi tên xuống).

  `ViewerKey` là `u:{guid:N}` của khoảng 40 người đọc giả lập. Khoá tự nhiên theo (chương, ngày).
- [ ] [BE] **Chế độ nạp tiếp:** mỗi lần chạy chỉ thêm các ngày còn thiếu từ ngày cuối đã seed tới hôm qua, để cửa sổ 7/30 ngày không bị trống dần (Q4).
- [ ] [BE] Đánh giá qua lệnh: 5–15 đánh giá bộ và chương cho mỗi bộ, từ người đọc demo và `reader@`.
- [ ] [BE] `reader@`: 4 mục thư viện (đủ 3 loại danh sách), 6 lịch sử đọc (`ReadAt` rải 3 tuần).
- **Phụ thuộc:** DSD-05.

### DSD-07 — Ví và doanh thu đúng sổ — BE ❌
- [ ] [BE] Hàm chung "nạp Ví đã duyệt": `PaymentTransaction.Create(Topup, mã PFDSD#####)` → `Approve(null, at, ref)` → `PaymentFulfillment.GrantAsync`.
- [ ] [BE] `reader@` và 10 người đọc demo:
  - nạp 2–4 lần trong 6 tháng;
  - mở khoá chương trả phí bằng `UnlockChapterCommand`, rồi lùi `CreatedAt`/`ConfirmedAt` của giao dịch và `UnlockedAt` của quyền theo `DemoTimeline`;
  - tháng hiện tại có ≥ 3 lượt mua mỗi Studio.
- [ ] [BE] **Sửa lệch Ví `reader@`:** thêm một đơn nạp đã duyệt `PFDSD00000` bằng đúng phần số dư chưa có nguồn (50.000đ), đặt ngày trước mọi giao dịch khác. Không sửa dòng Ví hay giao dịch cũ (Q6).
- [ ] [BE] Sửa `PaymentDemoSeeder` cho DB mới: Ví bắt đầu 0, nạp qua `GrantAsync`; bỏ đơn mở khoá VietQR, thay bằng mở khoá trừ Ví. DB đã seed giữ nguyên (seeder dừng theo Id Studio).
- **Phụ thuộc:** DSD-05 (cần chương có giá).

### DSD-08 — Admin chính thức và đúng sổ — BE ❌
- [ ] [BE] Chuyển `AdminDemoSeeder` thành một bước của `DemoDashboardSeeder` (Q7). Lệnh tạm `seed-admin-demo` trong `Program.cs` là của phiên khác: chờ chủ của nó commit hoặc bỏ, task này không sửa.
- [ ] [BE] Doanh thu `PFREV`: đổi từ "1/1 năm nay" sang 12 tháng lăn (Q3), để tháng 1 vẫn có biểu đồ.
- [ ] [BE] **Đơn `ChapterUnlock` không có chương:** đổi sang mở khoá thật trên chương trả phí của Studio demo, qua Ví (DSD-07). Việc này chỉ có hiệu lực ở DB chưa seed `PFREV`; DB đã seed thì ghi chú trong Q6.
- [ ] [BE] Lượt gọi AI: ≥ 25 lượt tháng VN hiện tại, rải 8 tuần, 3 Studio, đủ trạng thái. `WorkspaceAiConfig.UsedTokensCurrentMonth` của Studio demo đặt bằng tổng token tháng của bản ghi.
- [ ] [BE] Tín hiệu 24 giờ (AI lỗi, email lỗi): nạp tiếp mỗi lần chạy như DSD-06, để dashboard "Cần xử lý" không tự hết sau một ngày.
- **Phụ thuộc:** DSD-07.

### DSD-09 — Bật seeder theo môi trường — BE ❌
- [ ] [BE] Đọc `Seed:DemoDashboard` (mặc định `false`). Gọi `DemoDashboardSeeder.RunAsync` sau `DemoComicSeeder` trong khối `IsDevelopment() || Seed:Demo` của `Program.cs`, chỉ khi cờ bật.
- [ ] [BE] Thêm lệnh `dotnet run --project src/PanelForge.API -- seed-dashboard-demo [--dry-run]` cho local.
- [ ] [BE] Tuỳ chọn `--profile main` theo §7.1: bỏ bước dữ liệu cấp nền tảng của DSD-08, chỉ tạo tài khoản đăng nhập khi có mật khẩu từ biến môi trường, chạy được trong container `api-main` mà không bật `Seed__Demo`.
- [ ] [BE] Ghi `Seed__DemoDashboard` vào `deploy/staging/docker-compose.yml` cho `api-dev`, mặc định tắt. Kiên bật khi đồng ý (§7).
- **Phụ thuộc:** DSD-01..08; sửa tạm `seed-admin-demo` trong `Program.cs` đã được chủ của nó xử lý.

### DSD-10 — Gỡ dữ liệu demo — BE ⏸️ (chờ Q5)
- [ ] [BE] Phương án A: không có lệnh gỡ. Muốn sạch thì làm lại DB của môi trường đó (local; `postgres-dev` của bản test).
- [ ] [BE] Phương án B: lệnh `purge-dashboard-demo` xoá mềm Studio demo, Series, thành viên và Ví theo tiền tố Id. Bảng append-only, audit và lượt đọc giữ nguyên. Lượt đọc vẫn được tính trong catalog nếu chương còn phát hành, nên trước đó phải lưu trữ chương.

### DSD-11 — Cờ demo và bộ lọc — DB + BE ⏸️ (bỏ theo Q2 2026-12-12)
- [ ] [DB] Cột `is_demo` trên `studio_workspaces` (và `users` nếu Q2 chọn).
- [ ] [BE] Catalog công khai, xếp hạng, system-stats, doanh thu nền tảng bỏ Studio `is_demo` khi người xem không phải tài khoản demo.
- Q1 đã cho seed lên main. Nếu Q2 chọn ẩn khỏi tài khoản thật thì task này phải xong (kể cả migration trên main, Kiên chạy) **trước** lần seed main đầu tiên. Tối thiểu, doanh thu và sổ giao dịch nền tảng của Admin phải tách được tiền demo.

### DSD-12 — Test seeder — QA ❌
- [ ] [QA] Chạy seeder hai lần trên DB test, số dòng theo từng bảng không đổi lần hai. Theo khuôn `DemoProductionSeederTests`.
- [ ] [QA] Bất biến:
  - sổ Ví khớp;
  - mỗi `ChapterEntitlement` trỏ giao dịch Approved cùng người, cùng chương;
  - mọi `Asset` demo có file và `Sha256` đúng nội dung;
  - không quyết định nào có người duyệt = người nộp;
  - thứ tự thời gian §4.3 trên từng chương;
  - không dòng append-only nào bị sửa.
- [ ] [QA] Không có dòng demo nào gắn vào Studio không có Id gốc demo.
- [ ] [QA] Chỉ chạy test liên quan: `run_module_tests.ps1 -Module assignment` / `release` / `reader`, cộng test seeder mới. Không chạy cả solution.
- **Phụ thuộc:** DSD-01..08.

### DSD-13 — Kiểm từng dashboard sau khi seed — QA ❌
- [ ] [QA] Chạy theo bảng §8 trên local, gọi API bằng tài khoản theo vai và chụp màn 1440. Admin đăng nhập theo quy định đăng nhập Admin local của Orchestrator; không in mật khẩu.
- [ ] [QA] Ghi kết quả vào notes của task; màn nào còn trống thì trả về task DSD tương ứng.
- **Phụ thuộc:** DSD-09.

Thứ tự làm: DSD-01 → DSD-02 → DSD-03 → DSD-04 → (DSD-05 → DSD-06, DSD-07) → DSD-08 → DSD-12 → DSD-09 → DSD-13. Một phiên BE làm lần lượt, vì các bước dùng chung `DemoTimeline` và đọc kết quả của nhau. Commit cục bộ từng task, không push.

## 7. Bật theo môi trường

| Môi trường | DB | Cách bật | Ai quyết |
|---|---|---|---|
| Local | `panelforge_dev` | `IsDevelopment()` đã chạy seeder cũ. Seeder mới chạy khi `Seed:DemoDashboard=true` trong `appsettings.Development.json` của từng máy, hoặc lệnh `seed-dashboard-demo` | Người chạy máy đó. Theo luật Orchestrator: ghi DB phải có Kiên, nên lần chạy đầu chờ Kiên cho phép |
| Test `:8443` (`api-dev`) | `postgres-dev` riêng | `Seed__Demo=true` (đã có), thêm `Seed__DemoDashboard=true` rồi deploy lại | Kiên |
| Main `:443` (`api-main`) | DB production | Q1 = được seed. **Không** bật `Seed__Demo` (nó kéo theo `DevUserSeeder`, `PaymentDemoSeeder`, `DemoComicSeeder` với các lỗi ở §2). Chỉ chạy lệnh `seed-dashboard-demo --profile main` trong container `api-main`, từng lần, theo §7.1 | Kiên, có mặt mỗi lần chạy |

Lần đầu ở mỗi môi trường: chạy `--dry-run`, Kiên xem kế hoạch in ra, rồi mới chạy thật.

### 7.1. Seed lên DB main (Q1, chốt 2026-12-12)

Main có người dùng thật và tiền thật trong cùng DB, nên profile `main` hẹp hơn local và test:

1. **Trước khi chạy:** sao lưu DB main; xong DSD-11 nếu Q2 chọn ẩn; chạy `--dry-run` và Kiên duyệt bản in ra. Mỗi lần chạy thật cần Kiên có mặt, đúng luật ghi DB production.
2. **Tài khoản đăng nhập:** không dùng mật khẩu mặc định ghi trong `DevUserSeeder` (nằm trong mã nguồn, ai đọc repo cũng biết). Profile `main` chỉ tạo tài khoản demo theo vai khi có mật khẩu lấy từ biến môi trường, như `Seed:AdminPassword` (Q10). Không seed tài khoản cá nhân của Kiên; tài khoản `admin@` đã có thì giữ.
3. **Không seed dữ liệu cấp nền tảng của `AdminDemoSeeder`:** đối soát SePay, ngoại lệ thanh toán, ảnh chụp dung lượng, log email, 3 Studio "gần hết hạn mức" không có file. Các dòng đó làm Admin thấy việc giả trong "Cần xử lý", lẫn vào đối soát tiền thật, và bị bản đo R2 thật thay ngay (Q11).
4. **Giữ:** Studio, Series, đội ngũ, Bible, sản xuất, phát hành, lượt đọc, đánh giá, Ví và lượt mua của tài khoản demo (DSD-02..07). Lượt gọi AI chỉ ghi bản ghi, không gọi provider thật.
5. **Tiền:** chỉ giao dịch nội bộ Ví của tài khoản demo, mã `PFDSD`, không có tiền ngân hàng thật đi kèm. Nếu chưa có DSD-11, doanh thu nền tảng trên dashboard Admin main sẽ cộng cả số này (Q2).
6. **Gỡ:** main không làm lại DB được, nên chỉ còn phương án B của DSD-10 (xoá mềm theo tiền tố Id, lưu trữ chương demo trước). Audit và các bảng append-only của dữ liệu demo ở lại vĩnh viễn.
7. **Ảnh:** ảnh demo ghi vào R2 của main và tính vào dung lượng Studio demo.

## 8. Kiểm tra sau khi seed

| Màn | Tài khoản | Kiểm |
|---|---|---|
| Admin dashboard | `admin@` | "Cần xử lý" ≥ 2 dòng; tháng này có nạp, gói, AI > 0; R2 có ảnh chụp; ≥ 2 Studio gần hết hạn mức |
| Admin doanh thu, gói | `admin@` | `SalesInflowCard` ≥ 6 tháng khác 0; `PlanShareCard` ≥ 2 gói có tên |
| Admin AI báo cáo | `admin@` | ≥ 3 Studio, có lỗi, dự phòng, hết hạn mức; % hạn mức khớp tổng token |
| Admin người dùng | `admin@` | Biểu đồ 8 tuần có ≥ 6 cột khác 0 |
| Admin audit | `admin@` | Bật "ẩn log hệ thống" vẫn còn dòng có email người thực hiện |
| Producer tổng quan | `producer@` | KPI quá hạn ≥ 1, chờ duyệt ≥ 2, sắp đến hạn ≥ 1; "Cần bạn" ≥ 4 loại; doanh thu 6 tháng ≥ 4 cột |
| Producer Series, chương | `producer@` | `SeriesInsightsPanel` có tuần trang, lịch phát hành, Era; lưới ch.4 đủ trạng thái |
| Producer thành viên | `producer@` | 1 lời mời chờ; 1 thành viên có việc quá hạn |
| Editor Studio, Series | `editor@` | Chờ duyệt ≥ 5 (ô, kịch bản, Bible, dịch); CR mở ≥ 3; tranh luận ≥ 1; duyệt lần đầu 60–80%; thời gian duyệt TB 6–30 giờ; lịch có đủ OnTime/Late/Overdue/Upcoming |
| Publisher | `publisher@` | Hàng chờ ≥ 1; hẹn giờ ≥ 1; insights có lượt đọc 30 ngày, lượt mua, đánh giá; doanh thu ≥ 3 tháng |
| Contributor | `writer@`, `artist@`, `letterer@` | `/my-work` có việc; Artist có 1 quá hạn, 1 sắp hạn, 1 Bible; Letterer có việc ấn bản dịch |
| Reader | `reader@` | Catalog có hàng top 7 ngày, huy hiệu "Mới"; xếp hạng tuần/tháng có mũi tên; "Thịnh hành" có ≥ 2 bộ; Ví có lịch sử và số dư sau từng dòng không âm; thư viện và lịch sử đọc có dữ liệu |
| Toàn bộ | — | Chạy seeder lần hai: không thêm dòng (trừ ngày nạp tiếp); kiểm sổ Ví không ném lỗi |

## 9. Câu hỏi cho Kiên

| # | Câu hỏi | Đề xuất |
|---|---|---|
| Q1 | Có seed dữ liệu demo lên bản main `:443` không? | **Chốt 2026-12-12: có**, được seed lên DB main. Cách làm và giới hạn ở §7.1 |
| Q2 | Trên main, độc giả thật có thấy truyện demo ở catalog và xếp hạng không, và doanh thu Admin có cộng tiền demo không? | **Chốt 2026-12-12: tính chung, không ẩn.** Không làm DSD-11, không migration |
| Q3 | Số liệu trải bao lâu? | Lượt đọc và vận hành **60 ngày**. Doanh thu **12 tháng lăn** thay cho "từ 1/1 năm nay" |
| Q4 | Có nạp tiếp lượt đọc, AI, tín hiệu 24 giờ mỗi lần khởi động để số liệu không cũ đi không? | **Có**, chỉ thêm ngày còn thiếu tới hôm qua. Ngày giờ vẫn khớp lịch thật |
| Q5 | "Gỡ được" nghĩa là gì? | **A:** làm lại DB của môi trường demo. Bảng append-only không xoá được qua EF, xoá mềm vẫn để lại audit và lượt đọc |
| Q6 | DB test `:8443` đã có dữ liệu seeder cũ lệch sổ (Ví `reader@`, đơn mở khoá VietQR, đơn `PFREV` không có chương): giữ và bù, hay làm lại DB test? | **Làm lại DB test** trước khi bật seeder mới, nếu không có dữ liệu nhập tay cần giữ. Không làm lại thì DSD-07 thêm đơn bù cho Ví `reader@` |
| Q7 | `AdminDemoSeeder` thành một bước chính thức (chạy khi bật `Seed:DemoDashboard`) thay cho lệnh tạm `seed-admin-demo`? | **Có.** Lệnh tạm do phiên khác giữ; chủ của nó commit hoặc bỏ trước DSD-09 |
| Q8 | Có thêm tài khoản demo không mật khẩu (Artist 2, Letterer 2, Writer 2, Editor 2, ~40 người đọc giả lập) không? | **Có.** Không đăng nhập được, chỉ để màn có nhiều người |
| Q10 | Mật khẩu cho tài khoản demo đăng nhập trên main (`producer@`, `editor@`…)? | Lấy từ biến môi trường của `api-main`, không dùng mật khẩu mặc định trong mã. Không đặt thì profile `main` không tạo tài khoản đăng nhập |
| Q11 | Trên main có seed dữ liệu cấp nền tảng của `AdminDemoSeeder` (đối soát SePay, ngoại lệ thanh toán, ảnh chụp dung lượng, log email) không? | **Không** (§7.1 bước 3) |
| Q9 | Nạp ảnh từ folder có tranh thật (FolderImport) cho bộ hoàn thành của Studio thứ hai, hay dùng ảnh nền trơn như `DemoComicSeeder`? | **Ảnh thật nếu Kiên có folder** và FolderImport đã merge, vì catalog trông thật hơn. Không thì dùng ảnh nền trơn |

## 10. Changelog

| Ngày | Việc |
|---|---|
| 2026-12-12 | Seed thêm "Kẻ săn bóng tối" (8 chương, lùi 2026-08-29 → 12-05; 58 lượt mua 290.000đ). Thêm `StudioPlanSales` (`5ade26cd`) theo yêu cầu Kiên cho Admin Doanh thu → Gói Studio: 14 người sáng tác demo `creatorNN@demo.panelforge.local` mở Studio rồi mua gói mua thêm qua `PurchaseStudioPlanCommand`, rải T1–T12/2026, 1.400.000đ; chạy thử trên bản sao main trước, sổ Ví khớp 36/36. "Mùa hoa năm ấy" chưa nhập vì 18 ảnh hỏng, 2 ảnh thiếu |
| 2026-12-12 | Chạy thêm 6 lần trên main, mỗi lần sau một bộ do phiên Manage nhập (Câu lạc bộ Thiên văn, Bếp ăn số 7, Mùa hoa gạo, Tiệm sách lúc nửa đêm, Thám tử lớp 10A, Cú đập cuối cùng), có sao lưu `pg_main_before_dsd_20261212_*.dump` trước mỗi lần. Sửa công cụ: chạy lại có thêm lượt mua cho bộ mới (`0b0d3010`), lệch ngày phát hành theo từng bộ (`c6325384`), sàn 25% cho xác suất đánh giá (`8eadfbd2`). Doanh thu mở chương (gộp, trước phần nền tảng): Astra 6 525.000đ, Mây Trắng Comics 220.000đ, Hải Đăng Studio 150.000đ, Gió Ngược Studio 125.000đ; sổ Ví khớp 22/22 |
| 2026-12-12 | Chạy trên main sau khi diễn tập trên bản sao DB (`panelforge_dsd`, đã xoá). Sao lưu trước: `/opt/panelforge/backups/pg_main_before_dsd_20261212_apply.dump`. Kiên chốt thêm: lùi ngày phát hành 3 bộ vừa nhập (CÚ NÉM CUỐI MÙA HÈ 29/10→10/12, Đội Robot 11B 06/11→04/12, Bản đồ dưới sân trường 09/11→07/12); tạo "Gió Ngược Studio" riêng; tài khoản theo vai mới có mật khẩu Kiên chọn, lưu ở `/opt/panelforge/secrets/demo_login_password` (chỉ root đọc), không ghi vào mã. Kết quả: 30 độc giả demo + 5 tài khoản theo vai (producer, writer, editor, reader, publisher; artist và letterer đã có nên giữ nguyên), 2.485 lượt đọc, 1.731 phiên đọc, 46 đánh giá bộ, 78 đánh giá chương, 33 theo dõi, 23 lần nạp 1.400.000đ và 70 chương mua 520.000đ (sổ Ví khớp 20/20). Studio demo: chương 1 đã duyệt và bàn giao chờ Publisher, chương 2 có ô chờ Editor duyệt và ô bị trả sửa, chương 3 trễ hạn, chương 4 chờ chốt kịch bản, chương 5 nháp; thêm nhân vật Minh, Chú Sáu vào Bible để qua cổng SPEAKER_UNKNOWN. Kiểm qua API công khai: xếp hạng tuần/tháng đủ 3 bộ, Thịnh hành 2 bộ. Còn khoảng 750 dòng Nhật ký do seed tạo (ghi đúng người thao tác) |
| 2026-12-12 | Lập plan: dò nguồn dữ liệu 6 nhóm dashboard, đối chiếu 8 seeder và FolderImport, ràng buộc §4, task DSD-01..13, Q1–Q9 |
| 2026-12-12 | Kiên chốt Q2 (tính chung, không ẩn; bỏ DSD-11), cho code và chạy luôn trên main, dùng cả bộ truyện đang có trong DB đích lẫn bộ seed cũ làm dữ liệu |
| 2026-12-12 | Kiên chốt Q1: được seed lên DB main. Thêm §7.1 (profile `main`), Q10 (mật khẩu tài khoản demo trên main), Q11 (không seed dữ liệu cấp nền tảng lên main); Q2 thành câu hỏi gấp |
