# 10 · VẬN HÀNH NỀN TẢNG (ADMIN): HẠN MỨC, VÍ/VIETQR, PHÂN QUYỀN (`OPS`)

> **Thay bởi [plan 41](41_SERIES_WORK_SLOTS_PLAN.md) (2026-12-26):** Chặn Publisher ở `AddSeriesMember`/`UpdateSeriesMemberRole` nay nằm ở `assignable-members` và `SetWorkSlotCommand` (Publisher không nhận khe).

> **Nguồn:** `VAN_HANH_PHAT_HANH_DOC_TRUYEN.html` (27/11/2026, brainstorm team + báo cáo agy + Claude kiểm code), Master Spec V2.6 (Q12, Q13, BR-07, BR-22, BR-32, BR-33, D1, D4).
> **Nhánh:** `feature/admin-b2b` (hub: plan này; BE `PanelForge_FA26SE251` tách từ `dev` @ `35fb6f6`). FE/MO tạo nhánh cùng tên khi tới task có `[FE]`/`[MO]`.
> **Repo:** `PanelForge_FA26SE251`, `panelforge-fe`, `panelforge-mobile`.
> **Trạng thái:** đã làm gần hết, xem §0 (đối chiếu 30/11/2026).

**Phạm vi.** Tài liệu nguồn (mục 4.1) ghi B2B, gói thuê bao, nhiều Publisher và chia doanh thu là **ngoài phạm vi**; Admin **cấp tài nguyên và vận hành**. Ngoại lệ đã chốt 28/11 (C0, spec D11): độc giả mua **gói mở Studio** một lần bằng Ví (OPS-40).

**Ranh giới với plan khác.** Vòng đời ấn bản (5A) thuộc `06_RELEASE_PLAN.md` (`REL`); link ảnh ký ngắn hạn và Flutter đọc trả phí (6A) thuộc `07_READER_PLAN.md` (`RDR`). Plan này chỉ ghi các việc đó ở dạng phụ thuộc, không nhân đôi task.

---

## 0. Trạng thái trên `deploy` (đối chiếu code 30/11/2026)

Phần lớn plan đã được làm trên `feature/admin-b2b` và nhánh kho tài nguyên D12, rồi gộp vào `deploy` (BE `28d11fb`, FE `8db6010`). Các checkbox ở §3 bên dưới là bản gốc 28/11; bảng này là trạng thái thật.

| Task | Trạng thái | Bằng chứng |
|---|---|---|
| OPS-01 server đặt hạn mức khi tạo Studio | ✅ Lấy từ chính sách Admin; có kho D12 thì Producer chia từ kho (thiếu → 409 `INSUFFICIENT_STUDIO_RESOURCES`) | BE `5ea5994`, `04b3001` · `CreateWorkspaceCommand.cs` |
| OPS-02 giữ chỗ dung lượng mọi luồng ghi | ✅ Bible, bìa chương/Series/Studio, ảnh Series dùng `StorageQuota.TryReserveAsync`; AI sinh ảnh (trước đây gắn `AiAgents/RunThumbnail`, chuyển sang Editor AI Studio theo Q45 / Plan 19) kiểm còn ≥ 2 MB trước khi gọi AI, giữ chỗ thật khi lưu. C3 đã chốt theo code: file export và `thumbs/*.webp` là dữ liệu dẫn xuất, **không** tính vào dung lượng Studio (`StorageScan`) | `Assets/Common/StorageQuota.cs` |
| OPS-03 trừ token AI nguyên tử | ✅ Giữ chỗ token trước khi gọi, chốt theo `usage`, trả phần thừa, retry khi đụng `xmin` | BE `64d6a16` · `AiUsageService.cs` |
| OPS-04 thanh hạn mức cho Producer | ✅ `StudioGovernanceBar` đã render trong `StudioOverviewView` | FE `StudioOverviewView.tsx` |
| OPS-05 khoá route Studio với Admin | ✅ `isRoleAllowed` chỉ cho Admin khi route khai báo rõ Admin (BR-07), có test | FE `workspaceRoleGuard.ts`, `RequireWorkspaceRole.test.tsx` |
| OPS-06 loại giao dịch Hoàn tiền | ✅ BE `PaymentTransactionType.Refund` + migration chuyển dữ liệu cũ; FE bảng giao dịch nền tảng hiện đúng nhãn Hoàn tiền / gói Studio / tài nguyên Studio (30/11) | BE `03b62bd` · FE `4580254` |
| OPS-11 gỡ VIP | ✅ BE từ chối tạo đơn VIP, bỏ nhánh VIP ở quyền đọc; giữ enum `VipSubscription` và bản ghi cũ (hiện "đã ngừng"). FE bỏ `vipRevenueVnd` | BE `1438dff` · FE `4580254` |
| OPS-20 chính sách hạn mức mặc định | ✅ Bảng chính sách append-only, Admin sửa | BE `80b6a7a` |
| OPS-21 Producer xin tăng hạn mức | ✅ Gửi/duyệt/từ chối, thông báo, audit; FE nút xin thêm | BE `80b6a7a`, `a8f36a4` · FE `929c653` |
| OPS-22 reset AI và file mồ côi | ✅ Token mua một lần (D12) **không** reset; Studio cũ (cấp theo chính sách) vẫn reset token theo tháng. Ảnh AI và lượt gọi AI/tháng vẫn reset đầu tháng cho mọi Studio (giới hạn chống lạm dụng, không phải tài nguyên bán). Admin chạy đối soát dung lượng và xoá file mồ côi (không có job tự chạy) | BE `ec91d21`, `e1110f5` · `WorkspaceAiConfig.ResetMonthlyUsage` |
| OPS-23 màn Admin Resources | ✅ | FE `a0358ae`, `76e221f` |
| OPS-10, OPS-12 | Ngoài phạm vi đợt này (Q13 đã có tài khoản ngân hàng nền tảng `PlatformBank`) | — |

## 1. Đối chiếu tài liệu nguồn với `dev` (28/11/2026)

Tài liệu nguồn viết theo `feature/assign-automation` ngày 27/11. Cùng ngày, THBMinh đã đẩy loạt vá P0 (TASK-5..14, 23 · AUD-BE-01..10, BE PR #20, FE PR #22) vào `dev`. Kết quả kiểm lại:

| Phát hiện trong tài liệu | Trên `dev` hiện tại | Bằng chứng |
|---|---|---|
| `RequireWorkspaceRole` cho Admin đi tắt (BR-07) | ✅ đã gỡ | `4f8e39c` |
| Publisher đi qua endpoint không ghi vai trò | ✅ chỉ qua khi khai báo `Publisher` hoặc `[AllowPublisherRead]` | `5500e00` |
| Q12: tạo được Publisher thứ hai / tắt Publisher duy nhất | ✅ `SinglePublisherGuard` + migration `EnforceSingleActivePublisher` | `9792db3` |
| Publisher được thêm vào Series/Studio | ✅ `AddSeriesMember`, `UpdateSeriesMemberRole` chặn `Publisher` | — |
| Doanh thu Studio cộng tiền nạp | ✅ tách `totalTopupsVnd` / `totalUnlockRevenueVnd` | `4c8af7d` |
| API trạng thái giao dịch `[AllowAnonymous]`, mã 6 số | ✅ cần đăng nhập + chủ đơn, mã 10 số | `bb6b9f8`, `bce4697` |
| Mua được ấn bản chưa phát hành / đang hẹn giờ | ✅ chặn, trả `EDITION_NOT_PUBLISHED` 404 | `caeaf79` |
| ReopenEdition kéo bản đã phát hành về nháp | ✅ chặn | `6de7f5b` |
| Publisher thấy chương chưa bàn giao | ✅ chỉ trả chương đã bàn giao | `6ab3f3c` |
| Quyền ghi thanh toán mở cho `Publisher,Admin` | 🟡 ghi chỉ còn Publisher; `GET` vẫn `Publisher,Admin` (`WorkspacePaymentsController.cs:43`). Duyệt VietQR do Publisher là **trái BR-32**, chờ Q1 | `06dba3b` |
| Client tự gửi dung lượng khi tạo Studio, 0 = không giới hạn | ❌ còn nguyên | `CreateWorkspaceCommand.cs:16`, `StudioWorkspace.HasStorageCapacity` |
| Chỉ 2 luồng giữ chỗ dung lượng | ❌ còn nguyên: 9 luồng gọi `IAssetStorage.SaveAsync`, 2 luồng giữ chỗ | §2, OPS-02 |
| AI trừ token sau khi gọi | ✅ 28/11: mọi lối gọi AI giữ chỗ token và đếm lượt trước khi gọi (OPS-03, OPS-24) | `IAiUsageService.TryStartRequestAsync` |
| `StudioGovernanceBar` import nhưng không hiển thị | ❌ còn nguyên | FE `StudioOverviewView.tsx:38` |
| Publisher không tải được file export | ❌ `Download` chỉ Producer, Editor | `ExportsController.cs` (`{jobId}/file`) |
| Phát hành không thu hồi PreviewLink | ❌ không thấy thu hồi trong `PublishEdition*Command` | `Features/Chapters/Commands/Editions/` |
| Hoàn tiền ghi sai loại giao dịch | ❌ enum chỉ có `Topup`, `ChapterUnlock`, `VipSubscription` | `PaymentTransactionType.cs` |
| VIP còn ở Backend, cấp quyền đọc 0đ | ❌ còn `SubscribeVipCommand`, `HasActiveVipAsync` | `ChapterReadAccess.cs:194` |
| Số tài khoản ngân hàng theo từng Studio (trái Q13) | ❌ `StudioWorkspace.UpdateBankInfo` | `StudioWorkspace.cs:45` |
| FE `workspaceRoleGuard.ts` vẫn cho Admin vào mọi route | ❌ ghi chú ở Workboard 27/11 | FE `workspaceRoleGuard.ts` |
| Flutter: token chữ thường, không xoá dữ liệu khi đăng xuất | 🔍 `main` 27/11 đã có `SecureCookieStorage` và `clearUserScopedData()`; cần kiểm lại luồng thanh toán giả | MO `api_client.dart:316`, `auth_service.dart:577` |

Phần còn mở được chia thành các task dưới đây.

## 2. Danh sách luồng ghi file (đầu vào cho OPS-02)

Đếm theo `IAssetStorage.SaveAsync`, không theo `SaveChangesAsync`:

| Luồng | Giữ chỗ? |
|---|---|
| `Assets/UploadArtwork` | ✅ |
| `AiAgents/RunThumbnail` | 🟡 có, nhưng kiểm dung lượng **sau** khi gọi AI |
| `Bible/UploadBibleReferenceImage` | ❌ |
| `Chapters/SetChapterCover` | ❌ |
| `Series/SetSeriesCover` | ❌ |
| `Series/SetSeriesImage` | ❌ |
| `Workspaces/SetWorkspaceCover` | ❌ |
| `Exports/ProcessNextExportJob` | ❌ (cần chốt: gói export có tính vào dung lượng Studio không, câu C3) |
| `Assets/DownloadAsset` | 🔍 ghi bản `webp` dẫn xuất; cần xác định là cache của nền tảng hay dữ liệu Studio |

---

## 3. Lộ trình

Quy ước theo `README.md` §2: mỗi task một PR có test hồi quy, sub-task gắn tiền tố repo. Không ghi thời lượng.

### GĐ0 · Vá phần P0 còn lại (không cần đổi spec)

#### OPS-01 · Server tự đặt hạn mức khi tạo Studio — BE + FE ✅ (28/11)
BR-22.
- [x] [BE] `CreateWorkspaceCommand(OwnerId, Name)`; quota lấy từ `WorkspaceDefaults:StorageQuotaBytes` (mặc định 5 GB, âm thì báo lỗi khi khởi động).
- [x] [BE] 0 = không giới hạn chỉ đặt qua lệnh Admin `UpdateWorkspaceQuota`.
- [x] [FE] Bỏ ô chọn dung lượng ở `CreateWorkspaceModal`.
- [x] [QA] `WorkspaceHandlerTests`.
- Commit: BE `5ea5994`, FE `bb0c4ef`.

#### OPS-02 · Giữ chỗ dung lượng cho mọi luồng ghi file — BE ✅ (28/11)
- [x] [BE] `Features/Assets/Common/StorageQuota.TryReserveAsync` (bỏ qua khoá CAS đã có) dùng ở bìa Series, ảnh Series, bìa Studio, bìa Chương, ảnh tham chiếu Bible; lưu xung đột `xmin` → 409.
- [x] [BE] Sinh ảnh AI (`AiImageDraft` / trước đây `RunThumbnail`; chuyển về Editor AI Studio theo Q45 / [Plan 19](archive/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md)): kiểm còn ≥ 2 MB trước khi gọi AI.
- [ ] [BE] Trả lại dung lượng ảnh bị thay thế: chuyển sang OPS-22 (tính lại từ asset còn tham chiếu). Export/DownloadAsset chờ C3.
- [x] [QA] SeriesCoverTests, SeriesImageTests, BibleReferenceAccessTests, ThumbnailTests.
- Commit: BE `d383e3d`.

#### OPS-03 · Trừ token AI nguyên tử — BE ✅ (28/11, một phần)
- [x] [BE] `WorkspaceAiConfig` có `xmin`; `TryReserveTokens` / `SettleReservedTokens`; `AiUsageService` thử lại khi xung đột (3 lần). Migration `AddWorkspaceAiConfigConcurrencyToken`.
- [x] [BE] Copilot giữ chỗ `AiAgentSettings.CopilotReservedTokens` (4000) trước khi gọi, chốt số thật sau.
- [x] [BE] RunWorkflow giữ chỗ `WorkflowReservedTokens` (20000) ở cổng cuối, giữ trên run; step đầu có số token thật chốt lại; run không chạy được, xong mà không có step token, hoặc treo thì trả lại phần còn giữ. Migration `AddAiWorkflowRunReservedTokens`. BE `64d6a16`.
- [x] [BE] Gộp giữ chỗ và đếm lượt vào `IAiUsageService.TryStartRequestAsync(workspaceId, reserveTokens)` (thay `TryReserveTokensAsync`), xem OPS-24. BE `f46c0b2`.
- [x] [QA] `AiUsageServiceTests` (3 test mới).
- Commit: BE `2be8323`.

#### OPS-04 · Hiện thanh hạn mức cho Producer — FE ✅ (28/11, agy)
- [x] [FE] `StudioGovernanceBar` ở tab Series của `StudioOverviewView`; quota 0 hiện "không giới hạn". Nút "Xin tăng hạn mức" (OPS-21) gắn ở `931a0d9`.
- [x] [FE] i18n VI/EN, `StudioOverviewView.test.tsx`.
- Commit: FE `403eac8`.

#### OPS-05 · Rà màn Admin rồi khoá route FE — FE + BE ✅ (28/11, agy, FE)
BR-07.
- [x] [BE] Danh sách endpoint Admin được đọc trong Studio: chỉ `GET /api/workspaces/{id}/reader-stats` (BR-32), đánh dấu `[AllowAdminOversight]`; mọi endpoint Workspace khác Admin nhận 403 kèm thông báo BR-07. `UpdateSeriesLanguages` bỏ ngoại lệ Admin. Gộp từ nhánh Danh (28/11), test `RequireWorkspaceRoleAdminTests`, `QuotaEndpointAuthorizationTests`.
- [x] [FE] `workspaceRoleGuard.ts`: Admin chỉ vào route ghi rõ ADMIN/ADMINISTRATOR; bị từ chối thì về `/admin`. Bỏ ADMINISTRATOR khỏi `allowedRoles` của mọi route sản xuất Studio trong `routes.tsx`.
- [x] [QA] `RequireWorkspaceRole.test.tsx`.
- Commit: FE `35a62ed`.

#### OPS-06 · Tách loại "Hoàn tiền" — DB + BE ✅ (28/11)
- [x] [DB] `PaymentTransactionType.Refund = 4`; migration `ReclassifyAdminRefundTransactions` chuyển bản ghi `bank_bin = 'ADMIN_REFUND'`.
- [x] [BE] `admin/refund` ghi Refund; Ví hiện "Hoàn tiền vào Ví"; `CreateTopup` từ chối Refund.
- Commit: BE `03b62bd`.

#### Phụ thuộc sang plan khác (GĐ0)
- `REL`: thu hồi PreviewLink khi phát hành + watermark ở server; Publisher tải được export (`ExportsController` `Download`).
- `RDR`/MO: kiểm lại luồng thanh toán giả và token Google giả trên Flutter (🔍 ở §1).

### GĐ1 · Chuẩn hoá tài chính Q13 (cần trả lời C1, C2)

#### OPS-10 · Tài khoản ngân hàng của nền tảng — DB + BE + FE ✅ (28/11, C1 = Publisher cấu hình và duyệt)
- [x] [DB] Bảng `platform_bank_accounts` append-only (bản ghi mới nhất là tài khoản đang dùng), migration `AddPlatformBankAccounts`. Cột ngân hàng cũ trên `studio_workspaces` đã bỏ ở migration `DropStudioBankColumns` (`0a3df74`); giá trị cũ được lưu vào `audit_logs` với action `STUDIO_BANK_INFO_ARCHIVED` trước khi bỏ.
- [x] [BE] Nạp ví không gắn Studio (`workspace_id = null`); mở chương bằng VietQR vẫn gắn Studio của chương. `SePay:DefaultBank` là giá trị dùng khi chưa có bản ghi.
- [x] [BE] `PUT /api/platform/payments/bank-account` bắt Publisher đã bật 2FA + mã TOTP/mã khôi phục, ghi audit `PLATFORM_BANK_ACCOUNT_CHANGED` (chỉ 4 số cuối).
- [x] [BE] Quyền theo C1 (giữ đúng V2.6): ghi/duyệt chỉ Publisher; Admin chỉ đọc (`GET /api/platform/payments`, `GET .../bank-account`). Duyệt/từ chối toàn nền tảng: `POST /api/platform/payments/{id}/approve|reject`. Bỏ `GET/PUT /api/workspaces/{id}/payments/bank-settings`.
- [x] [FE] `/publisher/revenue/payments`: cấu hình tài khoản nền tảng (ô mã 2FA, lịch sử, cảnh báo đang dùng tài khoản mặc định) + giao dịch toàn nền tảng; `/publisher/revenue/workspaces/:id` lọc theo Studio. Producer không còn màn ngân hàng.
- Commit: BE `6d8544d`, FE `2a97d2d` trên `feature/admin-b2b`.

#### OPS-11 · Gỡ VIP khỏi Backend — BE + FE ✅ (28/11)
C2 (Q6 nguồn). Flutter đã gỡ 20/11.
- [x] [BE] Bỏ `SubscribeVip` và endpoint `subscribe-vip`, bỏ VIP trong `ChapterReadAccess` và catalog; `CreateTopup` từ chối VipSubscription; đơn VIP cũ được duyệt thì cộng Ví; `GetMyWallet` luôn `IsVip = false`. Giữ bản ghi giao dịch cũ.
- [x] [FE] Bỏ dòng VIP ở KPI doanh thu Publisher.
- Commit: BE `1438dff`, FE `50f5fcf`.

#### OPS-12 · Chống webhook SePay trùng — BE ✅
- [x] [BE] Kiểm khoá duy nhất theo mã giao dịch ngân hàng; nhận trùng thì trả 200 không cộng lần hai. BE `55f6952`: cột `payment_transactions.provider_reference` (`sepay:{Id}`, unique có lọc, migration `AddPaymentProviderReference`). Cùng giao dịch gửi lại hoặc đơn đã duyệt tay → `IgnoredAlreadyProcessed`; giao dịch khác cho đơn đã xong → `IgnoredPaidTwice` + log cảnh báo để đối soát, không cộng.

### GĐ2 · Quản trị tài nguyên đầy đủ (phương án 1B, nhịp 2)

#### OPS-20 · Chính sách hạn mức mặc định — DB + BE + FE ✅
- [x] [DB] Bảng `quota_policies` (dung lượng, token AI/tháng, ảnh AI/tháng, người sửa), append-only: mỗi lần sửa thêm một dòng, dòng mới nhất là bản đang dùng. Migration `AddQuotaPoliciesAndIncreaseRequests`. Chưa có dòng nào thì dùng `WorkspaceDefaults:{StorageQuotaBytes,MonthlyTokenQuota,MonthlyImageQuota}`.
- [x] [BE] `CreateWorkspace` lấy cả 3 mức từ chính sách (OPS-01 cũ chỉ lấy dung lượng). Mọi mức trong chính sách phải > 0 (check constraint): "0 = không giới hạn" chỉ đặt riêng từng Studio. Không đổi Studio đã có. BE `80b6a7a`.
- [x] [FE] Thẻ "Hạn mức cho Studio mới" ở màn Tài nguyên (OPS-23). FE `c344704`.
- [x] [DB+BE+FE] Thêm "bật AI cho Studio mới" và ngưỡng cảnh báo "Gần hết" (1..99%, mặc định 80) vào chính sách, lấy từ nhánh Danh. Migration `AddQuotaPolicyAiDefaultAndWarning` chỉ thêm 2 cột vào `quota_policies`. Tab "Chính sách mặc định".

#### OPS-21 · Producer xin tăng hạn mức, Admin duyệt — DB + BE + FE ✅
- [x] [DB] `quota_increase_requests` (loại `Storage|AiTokens|AiImages`, mức đang cấp, mức xin tuyệt đối, lý do, `Pending|Approved|Rejected`, người/lúc duyệt, ghi chú, mức cấp thật, `xmin`). Index unique có lọc: một yêu cầu đang chờ cho mỗi (Studio, loại).
- [x] [BE] Gửi (Producer, 409 nếu trùng loại đang chờ; loại đang không giới hạn hoặc Studio chưa cấp AI → 400), duyệt (cấp đúng mức xin hoặc mức Admin chọn, đổi hạn mức trong cùng lần lưu), từ chối (bắt lý do). Thông báo `QuotaIncreaseRequested` cho mọi Admin, `QuotaIncreaseApproved/Rejected` cho Producer. Audit tự ghi. 16 test `QuotaGovernanceTests`. BE `80b6a7a`, `8f16fda`.
- [x] [FE] `StudioGovernanceBar` có prop tuỳ chọn `onRequestQuotaIncrease` (hiện nút "Xin tăng hạn mức") + `QuotaIncreaseRequestModal` (chọn loại, mức mới, lý do, lịch sử 5 yêu cầu gần nhất). Hàng chờ duyệt ở màn Admin. FE `c344704`.
- [x] [FE] Nối vào `StudioOverviewView`: chỉ Producer có nút, render `QuotaIncreaseRequestModal` với Studio đang mở. FE `931a0d9` (trên OPS-04 `403eac8`).

**Hợp đồng API (OPS-20..23)** — enum gửi dạng chuỗi.

| Endpoint | Vai trò | Body / kết quả |
|---|---|---|
| `GET /api/workspaces/{id}/quota-requests` | Producer | `QuotaIncreaseRequestDto[]` (50 mới nhất) |
| `POST /api/workspaces/{id}/quota-requests` | Producer | `{ resourceType, requestedQuota, reason }` → 201 `QuotaIncreaseRequestDto`; 409 trùng |
| `GET/PUT /api/admin/quota-policy` | Admin | `{ storageQuotaBytes, monthlyTokenQuota, monthlyImageQuota, aiEnabledByDefault, warningThresholdPercent }` → `QuotaPolicyDto` (+ `isFromSettings`, `updatedAt`, `updatedByName`) |
| `GET /api/admin/quota-requests?status=&resourceType=&search=` | Admin | `QuotaIncreaseRequestDto[]` (search: tên Studio hoặc người gửi) |
| `POST /api/admin/quota-requests/{id}/approve` | Admin | `{ grantedQuota?: number, note?: string }`; 409 nếu đã xử lý |
| `POST /api/admin/quota-requests/{id}/reject` | Admin | `{ note }` (bắt buộc) |
| `GET /api/admin/resources` | Admin | `AdminResourceOverviewDto`: tổng (`totalStorageUsedBytes`, `totalTokensUsedThisMonth`, `totalImagesThisMonth`, `nearLimitStudios`, `exhaustedStudios`, `pendingRequests`, `warningThresholdPercent`) + `studios[]` (`storage`/`aiTokens`/`aiImages` dạng `UsageMeterDto`, `memberCount`, `seriesCount`, `aiNextResetAt`, `pendingRequestCount`, `health` = `Ok\|NearLimit\|Exhausted`) |
| `PUT /api/admin/workspaces/{id}/resources` | Admin | `{ storageQuotaBytes?, monthlyTokenQuota?, monthlyImageQuota?, aiEnabled?, reason }`; null = giữ, 0 = không giới hạn; `reason` bắt buộc, audit `RESOURCE_ALLOCATION_UPDATED` ghi cũ/mới/lý do. Trả `AdminWorkspaceResourceDto` |
| `POST /api/admin/storage/reconcile?apply=false` | Admin | `StorageReconcileReportDto`: từng Studio `recordedBytes`, `computedBytes`, `orphanFiles/Bytes`, `derivedBytes`, `missingFiles`; file không thuộc Studio nào; tối đa 200 khoá mồ côi mẫu. `apply=true` ghi `UsedStorageBytes = computedBytes`; 409 nếu Studio vừa upload trong lúc quét. Không xoá file |
| `POST /api/admin/storage/orphans/delete` | Admin | `DeleteOrphanFilesResultDto` (`deletedFiles/Bytes`, `skippedRecentFiles`, `skippedUnattributedFiles`, `skippedReferencedFiles`, `failedFiles`, `minAgeDays` = 7). Không khôi phục được |

#### OPS-22 · Reset AI đầu tháng và đối soát file mồ côi — BE + FE ✅
- [x] [BE] Reset lười trong `AiUsageService` đủ cho việc chặn quota (mỗi lượt gọi đều kiểm tháng). Thiếu sót chỉ ở màn đọc: tháng mới chưa gọi AI thì còn hiện số tháng trước. Đã sửa: `GetWorkspaceUsage` và `GetAdminResources` coi bộ đếm của tháng cũ là 0 (`WorkspaceAiConfig.IsCountedThisMonth`). Không cần job. BE `687f503`.
- [x] [BE] Admin bấm chạy (không phải job định kỳ): `ReconcileStorageCommand` quét kho một lần (`IAssetStorage.ListAsync`, R2 + local), gán file cho Studio theo khoá CAS, so với bản ghi còn tham chiếu (asset kể cả xoá mềm, ảnh bìa Studio/Series/avatar/banner/chương hiện tại, ảnh Bible theo SHA trong mọi cột Bible kể cả lịch sử). Ảnh `thumbs/` và `exports/` báo riêng, không tính vào hạn mức. Theo C6: **không xoá file nào**. 3 test `ReconcileStorageTests`. BE `e1110f5`.
- [x] [FE] Thẻ "Đối soát dung lượng" cuối màn Tài nguyên (`StorageReconcileCard`): quét chỉ đọc, bảng Studio lệch số / có file mồ côi / thiếu file, danh sách khoá mồ côi, "Cập nhật dung lượng" phải xác nhận. FE `9e16ce0`.
- [x] [BE+FE] Xoá file mồ côi theo lệnh Admin (user yêu cầu 28/11): `DeleteOrphanFilesCommand` dùng chung `StorageScan`, chỉ xoá file thuộc Studio đang hoạt động, cũ hơn 7 ngày, và đọc lại tham chiếu ngay trước khi xoá. Giữ file không rõ Studio (có thể của môi trường khác dùng chung bucket) và file của Studio đã xoá mềm. Chỉ xoá file, không đụng bản ghi; audit `DELETE_ORPHAN_FILES` mỗi Studio. FE nút "Xoá file mồ côi" xác nhận 2 bước, xoá xong quét lại. BE `ec91d21`, FE `e3d531d`.

#### OPS-23 · Màn Admin Resources — FE ✅
- [x] [FE] Tab `?tab=storage` của Admin thành "Tài nguyên & hạn mức" (`AdminResourcesView`, thay `StorageBackupSettings`): hàng chờ yêu cầu, chính sách cho Studio mới, bảng Studio với dung lượng/token/ảnh đã dùng so với mức cấp, số yêu cầu chờ, sửa nhanh 3 mức. FE `c344704`.
- [x] [BE+FE] Thay bằng màn của nhánh Danh (28/11): `?tab=resources` (`?tab=storage` tự chuyển), `modules/resources/ResourcesView.tsx` 4 tab Cấp phát theo Studio / Chính sách mặc định / Yêu cầu tăng / Đối soát dung lượng. Trạng thái Bình thường / Gần hết / Đã hết, tìm kiếm, lọc "Cần chú ý", hộp thoại cấu hình bắt lý do và cảnh báo khi thấp hơn mức đang dùng, bật/tắt AI từng Studio. Duyệt yêu cầu vẫn cấp được mức thấp hơn mức xin. Overview có 4 chỉ số tài nguyên và danh sách "Cần xử lý". Xem §6.

#### OPS-24 · Giới hạn lượt gọi AI theo tháng và theo phút — DB + BE + FE ✅ (28/11)
- [x] [DB] `workspace_ai_configs` thêm `monthly_request_quota`, `used_requests_current_month`, `requests_per_minute_limit`, `rate_window_started_at`, `requests_in_rate_window` (0 = không giới hạn). `quota_policies` thêm `monthly_request_quota` (mặc định 5000), `requests_per_minute` (20), cả hai > 0. Migration `AddAiRequestLimits`.
- [x] [BE] `WorkspaceAiConfig.TryStartRequest`: kiểm token, lượt/tháng, lượt/phút (cửa sổ cố định 60 giây) rồi mới ghi cả ba, trong cùng lần lưu có `xmin`; lượt bị từ chối không tốn gì, trả 429 `AI_QUOTA_EXCEEDED` kèm lý do (có số giây chờ khi vượt lượt/phút). Một lượt = một lần người dùng gọi: workflow nhiều agent tính 1 lượt; Copilot, thumbnail, so ảnh nhất quán mỗi lần 1 lượt; step nội bộ của AI service không tính. Bộ đếm tháng về 0 cùng token.
- [x] [BE] Studio mới lấy 2 mức từ chính sách; Studio có từ trước giữ không giới hạn tới khi Admin đặt. `PUT /api/admin/quota-policy` và `PUT /api/admin/workspaces/{id}/resources` nhận `monthlyRequestQuota`, `requestsPerMinute` (resources: null = giữ, audit ghi cũ/mới). `GET /api/admin/resources` thêm `aiRequests` (`UsageMeterDto`), `requestsPerMinuteLimit`, `totalRequestsThisMonth`; lượt/tháng tính vào trạng thái Gần hết/Đã hết. 9 test mới. BE `f46c0b2`.
- [x] [BE+FE] Bỏ ô sửa quota token và ảnh trùng ở màn Cấu hình AI: Tài nguyên là nơi duy nhất. `PUT /api/admin/workspaces/{id}/ai-config` không bắt `monthlyTokenQuota` nữa (null = giữ). FE thêm cột "Lượt gọi AI" và 2 ô ở hộp thoại Studio, 2 ô ở Chính sách mặc định. FE `a0358ae`.
- [x] [BE+FE] Producer xin tăng lượt gọi AI/tháng: enum `QuotaResourceType.AiRequests = 4` (lưu dạng chuỗi, không cần migration); duyệt nâng `MonthlyRequestQuota`, giữ lượt/phút. `GET /api/workspaces/{id}/usage` thêm `aiRequests`, `requestsPerMinuteLimit`; thanh hạn mức của Producer có ô thứ 4 "Hạn mức lượt gọi AI". BE `a8f36a4`; FE `929c653`.

#### OPS-30..32 · Trang chi tiết User / Studio và System Health — BE + FE ✅ (28/11)
Spec V2.6 không đặc tả riêng các trang này; làm theo UC-01, UC-15, BR-07 (chỉ siêu dữ liệu vận hành, không đọc kịch bản/Bible/ảnh), BR-18 (nhật ký). Tất cả chỉ đọc; thay đổi vẫn đi qua các màn đã có.
- [x] [BE] OPS-30 `GetAdminUserDetailQuery`: hồ sơ, phiên còn hiệu lực (cùng điều kiện `SessionPolicy` với màn Thiết bị đăng nhập), Studio tham gia (vai trò, chủ sở hữu), Ví (số dư, tổng nạp đã duyệt, số ấn bản mở khoá, đơn nạp chờ), token/lượt gọi AI tháng này theo người, 20 dòng nhật ký gần nhất. Không trả mật khẩu, khoá 2FA, token.
- [x] [BE] OPS-31 `GetAdminWorkspaceDetailQuery`: dòng tài nguyên lấy từ `GetAdminResourcesQueryHandler.LoadAsync` (không lệch với bảng Tài nguyên), nhà cung cấp AI, chính sách phiên, thành viên, Series (tên, số chương, số chương đã phát hành, hoàn thành), 10 yêu cầu tăng hạn mức gần nhất, AI 30 ngày (token, lượt, lượt lỗi, luồng AI lỗi), nhật ký Studio.
- [x] [BE] OPS-32 `GetSystemHealthQuery` + port `ISystemHealthProbe` (`SystemHealthProbe` ở Infrastructure): gọi thử DB (`CanConnect`), kho file (đọc trang đầu `ListAsync`), AI service (`GET /health/ai`, không retry, timeout 4 giây); mỗi thành phần timeout 5 giây, chậm hơn 1,5 giây là Degraded, AI sống mà Backend thiếu `AiService:ServiceKey` cũng là Degraded. Đếm việc nền từ DB: luồng AI kẹt (Queued/Running im lặng > 15 phút), luồng AI lỗi 24 giờ, lượt gọi AI lỗi 24 giờ (không tính hết hạn mức), export kẹt (> 30 phút), export lỗi 24 giờ, đơn nạp chờ (cảnh báo > 24 giờ), yêu cầu hạn mức chờ (cảnh báo > 3 ngày). DB hỏng thì bỏ phần đếm. Luôn 200. 6 test `AdminDetailPagesTests`.
- [x] [FE] `?tab=users&user=<id>` thay hộp thoại "Chi tiết" cũ; `?tab=resources&studio=<id>` mở từ tên Studio ở bảng Tài nguyên, nút cấu hình dùng lại `ConfigureStudioModal`; menu Giám sát thêm "Tình trạng hệ thống" (`?tab=system-health`, tự kiểm tra lại mỗi phút, nút mở màn xử lý). Nhật ký nhận `?userEmail=`. Chi tiết Studio hiện cả lượt gọi AI của OPS-24. FE `76e221f`, `79c2215`.

| Endpoint | Vai trò | Kết quả |
|---|---|---|
| `GET /api/admin/users/{id}` | Admin | `AdminUserDetailDto` (`activeSessions[]`, `memberships[]`, `wallet` null nếu chưa có, `aiUsageThisMonth`, `recentActivity[]` = `AuditLogDto`); 404 |
| `GET /api/admin/workspaces/{id}` | Admin | `AdminWorkspaceDetailDto` (`resources` = `AdminWorkspaceResourceDto`, `members[]`, `series[]`, `quotaRequests[]`, `aiLast30Days`, `recentActivity[]`); 404 |
| `GET /api/admin/system-health` | Admin | `SystemHealthDto`: `status` = mức xấu nhất `Healthy\|Degraded\|Down`, `dependencies[]` (`key` database/storage/ai, `provider`, `latencyMs`, `reason` SLOW/TIMEOUT/UNREACHABLE/SERVICE_KEY_MISSING, `queueDepth`), `signals[]` (`key`, `count`, `warning`, `oldestAt`), `serverStartedAt`, `version` |

#### OPS-25 · Giới hạn kích thước một file tải lên — DB + BE + FE ✅ (28/11)
Kéo từ GĐ3. Admin đặt cho toàn nền tảng, **áp ngay cho mọi Studio** (khác chính sách hạn mức chỉ áp cho Studio mới). File đã lưu không bị ảnh hưởng.
- [x] [DB] Bảng `upload_limit_policies` append-only (`artwork_max_bytes`, `reference_image_max_bytes`, `cover_image_max_bytes`, người sửa; dòng mới nhất là bản đang dùng). Check constraint mỗi mức trong (0, trần]: trần 50 MB cho artwork, 20 MB cho ảnh, bằng `RequestSizeLimit` ở controller (không đổi lúc chạy). Chưa có dòng nào thì dùng mặc định cũ 25 / 10 / 5 MB. Migration `AddUploadLimitPolicies` (chỉ thêm bảng).
- [x] [BE] `Quotas/Common/UploadLimits.CheckAsync` chạy trước khi giữ chỗ dung lượng ở cả 7 luồng nhận file của người dùng: artwork (`UploadArtwork`), ảnh trang gửi tách panel (`SplitArtwork`, dùng mức artwork, trước đây cố định 20 MB), ảnh tham chiếu Bible, bìa Series, avatar/banner Series, bìa Chương, bìa Studio. Vượt mức → mã `FILE_TOO_LARGE`, HTTP 413, không ghi file, không trừ dung lượng. Thumbnail AI, export và bản `webp` dẫn xuất do server tạo nên không tính.
- [x] [BE] `GET /api/assets/upload-limits` (mọi người đã đăng nhập), `PUT /api/admin/upload-limits` (Admin). 9 test `UploadLimitTests` + test mới ở `ArtworkUploadTests`, `SplitArtworkQueryTests`. BE `9c0f7f6`.
- [x] [FE] `useUploadLimit(kind)` đọc giới hạn một lần mỗi phiên, thay các mức ghi cứng 5/10/20/25 MB ở 8 màn upload (artwork, nhận diện panel, Bible thêm mục / chi tiết / bản sửa, bìa Studio, avatar/banner Series); chuỗi i18n dùng `{max}`. Axios đổi lỗi 413 / `FILE_TOO_LARGE` thành câu vi/en. Thẻ "Giới hạn kích thước file tải lên" ở tab Chính sách mặc định của màn Tài nguyên. FE `7e64ca9`.

| Endpoint | Vai trò | Body / kết quả |
|---|---|---|
| `GET /api/assets/upload-limits` | Đã đăng nhập | `UploadLimitsDto` (`artworkMaxBytes`, `referenceImageMaxBytes`, `coverImageMaxBytes`, `artworkCeilingBytes`, `imageCeilingBytes`, `isDefault`, `updatedAt`, `updatedByName`) |
| `PUT /api/admin/upload-limits` | Admin | `{ artworkMaxBytes, referenceImageMaxBytes, coverImageMaxBytes }` → `UploadLimitsDto`; 400 nếu ≤ 0 hoặc vượt trần |

**Mobile:** app chưa có luồng tải file lên (góp ý review gửi qua JSON), nên chưa cần đổi. Khi thêm upload thì đọc `GET /api/assets/upload-limits` và xử lý 413.

### GĐ4 · Gói mở Studio cho độc giả (C0 đổi 28/11, spec D11)

#### OPS-40 · Gói mở Studio — DB + BE + FE ✅ (28/11, BE `d41bf5d`, FE `7d11a55`)
Độc giả (User chưa thuộc Studio, chưa có `CanCreateStudio`) mua gói một lần bằng Ví → được `CanCreateStudio` vĩnh viễn → tự tạo Studio làm Producer.
- [x] [DB] Bảng append-only `studio_package_prices` (`id`, `price_vnd` int > 0, `changed_by_user_id`, `created_at`, `is_deleted`); giá hiện hành = bản ghi mới nhất. Enum `PaymentTransactionType.StudioPackage = 5`.
- [x] [BE] `SetStudioPackagePriceCommand` (Admin): 1.000 ≤ giá ≤ 50.000.000, ghi Audit `STUDIO_PACKAGE_PRICE_CHANGED`.
- [x] [BE] `PurchaseStudioPackageCommand`: chỉ `SystemRole.User`; đã có quyền → 409 `ALREADY_OWNED`; chưa đặt giá → 404; `expectedPriceVnd` khác giá hiện hành → 409 `PRICE_CHANGED`; thiếu tiền → 400; trừ Ví, ghi giao dịch `StudioPackage` (Approved, không gắn Workspace), `GrantStudioCreation()`, Audit `STUDIO_PACKAGE_PURCHASED`. Lịch sử Ví hiện "Mua gói mở Studio".
- [x] [FE] `/catalog/open-studio`: giá, số dư, nút mua / nạp thêm; mua xong chuyển sang tạo Studio. Admin: ô đặt giá gói ở tab Người dùng & quyền. Migration `AddStudioPackagePrices`.

Hợp đồng API:

| Endpoint | Ai gọi | Request / Response |
|---|---|---|
| `GET /api/catalog/studio-package` | Ẩn danh | `StudioPackageDto { isOnSale, priceVnd (null nếu chưa bán) }` |
| `POST /api/wallet/studio-package` | Đăng nhập (User) | `{ expectedPriceVnd }` → `PurchaseStudioPackageResponse { priceVnd, remainingBalanceVnd, orderCode, canCreateStudio: true }`; 400 thiếu tiền, 403 Admin/Publisher, 404 chưa bán, 409 `ALREADY_OWNED` / `PRICE_CHANGED` |
| `GET /api/admin/studio-package` | Admin | `AdminStudioPackageDto { priceVnd?, changedAt?, changedByName?, purchaseCount }` |
| `PUT /api/admin/studio-package/price` | Admin | `{ priceVnd }` → `AdminStudioPackageDto`; 400 ngoài khoảng |

#### OPS-41 · Kho tài nguyên Producer (D12): mua dung lượng và token AI bằng Ví — DB + BE + FE ✅ (28/11, nhánh `deploy-b2b`, BE `04b3001` + `b2b76b4`, FE `5f8fd19` + `c77f956`)
Producer có một **kho** dung lượng và token AI (token mua một lần, không reset đầu tháng) rồi tự chia cho các Studio mình sở hữu. Tổng phần đã chia không vượt kho.
- [x] [DB] `studio_resource_pools` (một kho mỗi `owner_id`, `storage_bytes`, `tokens`, `xmin`), bảng giá append-only `studio_resource_prices` (`price_per_gb_vnd`, `price_per_million_tokens_vnd`), cột `workspace_ai_configs.is_prepaid_token_budget`, enum `PaymentTransactionType.StudioResources = 6`. Migration `AddStudioResourcePools`.
- [x] [BE] Mua gói Mở Studio (OPS-40) kèm kho đủ cho **1 Studio** theo chính sách hạn mức mặc định (OPS-20). Gói cho tạo nhiều Studio; muốn thêm thì mua tài nguyên.
- [x] [BE] Tạo Studio khi có kho: client chọn phần chia (mặc định = chính sách), kho không đủ → 409 `INSUFFICIENT_STUDIO_RESOURCES`. Producer cấp quyền trước D12 (chưa có kho) giữ cách cũ.
- [x] [BE] Chủ Studio chia lại tài nguyên: không thấp hơn phần đã dùng, không vượt kho, chỉ chủ sở hữu (Producer được mời thì không).
- [x] [BE] Mua thêm bằng Ví: giá do server tính theo đơn giá Admin đặt, `expectedTotalVnd` khác → 409 `PRICE_CHANGED`; giao dịch `StudioResources` (Approved, không gắn Workspace, là doanh thu nền tảng), Audit `STUDIO_RESOURCES_PURCHASED`.
- [x] [BE] **Admin không cộng tài nguyên miễn phí** (user chốt 28/11, C7): bỏ `POST /api/admin/users/{id}/studio-resources`. Màn Tài nguyên, duyệt yêu cầu tăng hạn mức (OPS-21) và `PUT /api/admin/workspaces/{id}/quota` trên Studio có kho: mức mới phải > 0 và nằm trong kho, vượt → 409 `INSUFFICIENT_STUDIO_RESOURCES` (yêu cầu tăng giữ trạng thái Chờ duyệt).
- [x] [BE+FE] Báo cáo doanh thu Publisher có thêm `studioPackageRevenueVnd`, `studioResourcesRevenueVnd` (cộng vào tổng; chỉ có khi không lọc theo Studio / tên truyện) và thẻ "Bán gói & tài nguyên Studio".
- [x] [FE] Màn Tài nguyên Studio cho Producer (kho, phần đã chia, chia lại, mua thêm); Admin chỉ còn ô đặt đơn giá.

Hợp đồng API:

| Endpoint | Ai gọi | Request / Response |
|---|---|---|
| `GET /api/workspaces/resources` | Đăng nhập | `StudioResourcesDto { hasPool, storage?, tokens? ({ total, allocated, remaining }), studios[{ workspaceId, name, storageQuotaBytes, usedStorageBytes, tokenQuota, usedTokens }], suggestedStorageBytes, suggestedTokens, pricePerGbVnd?, pricePerMillionTokensVnd? }` |
| `PUT /api/workspaces/{id}/resources` | Chủ Studio | `{ storageQuotaBytes, tokenQuota }` → `StudioResourcesDto`; 403 không phải chủ, 409 `INSUFFICIENT_STUDIO_RESOURCES` |
| `POST /api/workspaces` | User có `CanCreateStudio` | thêm `storageQuotaBytes?`, `tokenQuota?` (chỉ dùng khi có kho); 409 `INSUFFICIENT_STUDIO_RESOURCES` |
| `POST /api/wallet/studio-resources` | Producer | `{ storageGb, tokenMillions, expectedTotalVnd }` (0..1.000 mỗi loại) → `{ totalVnd, remainingBalanceVnd, orderCode, resources }`; 400 thiếu tiền, 403 chưa mua gói, 404 chưa bán, 409 `PRICE_CHANGED` |
| `GET /api/admin/studio-resources/price` | Admin | `{ pricePerGbVnd?, pricePerMillionTokensVnd?, changedAt?, changedByName?, minPriceVnd, maxPriceVnd }` |
| `PUT /api/admin/studio-resources/price` | Admin | `{ pricePerGbVnd, pricePerMillionTokensVnd }`, append-only, Audit |
| `GET /api/publisher/revenue` | Publisher, Admin (đọc) | `summary` thêm `studioPackageRevenueVnd`, `studioResourcesRevenueVnd` |

#### OPS-42 · Danh mục gói Studio (D13) và trang Bảng giá — DB + BE + FE ✅ (28/11, nhánh `deploy-b2b`, BE `82daa9c`, FE `159aec4` + `a827de8` + `98aac4f`)
User chốt 28/11: thay **một giá** gói mở Studio (OPS-40) bằng **danh mục nhiều gói** do Admin cấu hình. Mua lần đầu → `CanCreateStudio` + tài nguyên của gói vào kho (OPS-41); mua tiếp → chỉ cộng tài nguyên. Admin, Publisher không mua được. Admin chỉ đặt giá và nội dung gói (C1, C7 giữ nguyên).
- [x] [DB] Bảng `studio_plans` (`name` ≤ 80, `description` ≤ 500, `price_vnd` 1.000–50.000.000, `storage_bytes`, `ai_tokens` (ít nhất một > 0), `is_highlighted`, `sort_order`, `is_active`, `changed_by_user_id`), cột `payment_transactions.studio_plan_id`. Migration `AddStudioPlans` tạo sẵn "Gói Khởi đầu" từ giá cũ `studio_package_prices` (bảng cũ giữ làm lịch sử).
- [x] [BE] Admin tạo/sửa/ẩn gói, Audit `STUDIO_PLAN_CREATED` / `STUDIO_PLAN_UPDATED` (trước → sau). Mua: Audit `STUDIO_PLAN_PURCHASED`, giao dịch `StudioPackage` gắn `studioPlanId`. Bỏ endpoint `studio-package` cũ.
- [x] [FE] Xoá hẳn mock mode (`?mock=1`, token `mock-*`, dữ liệu mẫu).
- [x] [FE] `/catalog/pricing` (`ReaderPricingView`): thẻ gói, gói nổi bật, xác nhận mua, thiếu tiền → nạp Ví đúng số còn thiếu, giá đổi → tải lại; mua lần đầu mở `/workspaces?create=1`. `/catalog/open-studio` chuyển hướng về đây. Trang chủ đọc truyện có banner "Bạn muốn làm truyện?" kèm giá gói rẻ nhất.
- [x] [FE] Thẻ "Danh mục gói Studio" ở tab Người dùng & quyền của Admin (`StudioPlansCard`).

Hợp đồng API:

| Endpoint | Ai gọi | Request / Response |
|---|---|---|
| `GET /api/catalog/studio-plans` | Công khai | `StudioPlanDto[] { id, name, description, priceVnd, storageBytes, aiTokens, isHighlighted, sortOrder }` (chỉ gói đang bán, theo `sortOrder` rồi giá) |
| `GET /api/admin/studio-plans` | Admin | `{ plans: AdminStudioPlanDto[] (+ isActive, purchaseCount, updatedAt, changedByName), minPriceVnd, maxPriceVnd, nameMaxLength, descriptionMaxLength }` |
| `POST /api/admin/studio-plans` · `PUT /api/admin/studio-plans/{id}` | Admin | `SaveStudioPlanRequest { name, description, priceVnd, storageBytes, aiTokens, isHighlighted, sortOrder, isActive }` → `AdminStudioPlansDto`; 400 sai giới hạn |
| `POST /api/wallet/studio-plans/{id}/purchase` | User (không phải Admin/Publisher) | `{ expectedPriceVnd }` → `{ planId, planName, priceVnd, storageBytesAdded, aiTokensAdded, remainingBalanceVnd, orderCode, openedStudio, canCreateStudio }`; 400 thiếu tiền, 403 sai vai trò, 404 gói ẩn, 409 `PRICE_CHANGED` |

#### OPS-43 · Gói mở Studio, gói Miễn phí và gói mua thêm (spec Q51) — DB + BE + FE ✅ (08/12, TASK-64, BE `bd946701` merge `ba0d6228`, FE `a28c7143` merge `52d22499`)
> **22/12 (Q67):** Kiên chốt "không cho free mở 1 studio nữa". Ngừng cấp gói Miễn phí, muốn mở Studio phải mua gói trả phí; các mô tả gói 0đ bên dưới giữ làm lịch sử. Đã gộp vào `trungkien` 22/12: BE `cae12b24` merge `066d1cf0`, FE `41cf3c3c` merge `c6edb61e`; triển khai cùng lúc hai repo. Không có migration: ràng buộc `ck_studio_plans_price_valid` vẫn cho 0đ vì dòng gói cũ còn trong DB.
>
> | Endpoint | Thay đổi so với OPS-43 |
> |---|---|
> | `GET /api/catalog/studio-plans` | Không trả gói 0đ |
> | `GET /api/admin/studio-plans` | Vẫn trả gói 0đ cũ, `purchaseCount` gồm lượt nhận cũ |
> | `POST/PUT /api/admin/studio-plans` | Giá 0đ → 400; gói 0đ có sẵn chỉ lưu được khi `isActive = false` hoặc khi đặt giá từ 1.000đ |
> | `POST /api/wallet/studio-plans/{id}/purchase` | Gói 0đ → 404 "Gói Miễn phí đã ngừng cấp", không cấp quyền, không cộng kho |

Kiên chốt 08/12: bậc giá Miễn phí / 50.000đ / 100.000đ; số Studio theo gói cao nhất; gói mua thêm cộng thật vào kho; token trong gói dành cho AI kịch bản, AI dịch và AI ảnh ngoài phạm vi; tính theo token, không theo lượt gọi AI.
- [x] [DB] `studio_plans.kind` (`OpenStudio` / `TopUp`, gói cũ = `OpenStudio`), `studio_plans.max_studios` (gói mở Studio 1–100, gói mua thêm null; gói cũ = 1), `studio_resource_pools.max_studios` (null = không giới hạn, kho có trước OPS-43). Ràng buộc giá đổi thành `price_vnd > 0 OR (price_vnd = 0 AND kind = 'OpenStudio')`. Migration `AddStudioPlanKindAndStudioLimit`.
- [x] [BE] Gói 0đ chỉ cho gói mở Studio. Nhận gói Miễn phí khi chưa có quyền tạo Studio: cấp quyền, cộng kho, đặt giới hạn Studio, không trừ Ví, không tạo giao dịch, audit `STUDIO_PLAN_FREE_CLAIMED` (EntityId = id gói); đã có quyền → 409 `ALREADY_OWNED`. Gói mua thêm khi chưa có quyền → 403. Gói mở Studio nâng `max_studios` của kho lên số của gói (không cộng dồn); kho null giữ null. Tạo Studio vượt giới hạn → 409 `STUDIO_LIMIT_REACHED`. Lượt mua ở Admin cộng lượt nhận Miễn phí.
- [x] [BE] `StudioPlanCatalogSeeder` chạy mỗi lần khởi động, chèn 6 gói mặc định còn thiếu theo Id cố định (`5a3c0000-…`), người tạo là Admin seed hoặc Admin đầu tiên; gói cũ giữ nguyên để Admin tự ẩn.
- [x] [FE] `StudioPlansCard` tách "Gói mở Studio" / "Gói mua thêm", chọn loại khi tạo, số Studio tối đa, giá 0đ hiện "Miễn phí". Bảng giá, landing, banner trang đọc chỉ hiện gói mở Studio; gói 0đ có nút "Dùng miễn phí" (ẩn với tài khoản đã có quyền). Màn Tài nguyên Studio hiện "Đã tạo x/y Studio" và thẻ `TopUpPlansCard` mua gói mua thêm; thẻ đơn giá mua lẻ giữ nguyên.
- [x] [QA] BE `StudioPlanTests`, `StudioResourcePoolTests` (57/57). FE `StudioPlansCard`, `ReaderPricingView`, `TopUpPlansCard`, `ReaderWalletView`, `CreatorPlansBanner` (38/38). `PublicPreviewView`, `StudioOverviewView` đỏ sẵn trên `trungkien`, không liên quan.

Hợp đồng API (thay đổi so với OPS-42):

| Endpoint | Thay đổi |
|---|---|
| `GET /api/catalog/studio-plans` | Mỗi gói thêm `kind` (`OpenStudio` / `TopUp`), `maxStudios` (null với gói mua thêm). Trả cả hai loại; client tự lọc |
| `GET /api/admin/studio-plans` | Mỗi gói thêm `kind`, `maxStudios`; thêm `maxStudiosLimit` (100). `purchaseCount` gồm lượt nhận Miễn phí |
| `POST/PUT /api/admin/studio-plans` | Request thêm `kind` (chỉ dùng khi tạo), `maxStudios` (bắt buộc 1–100 với gói mở Studio) |
| `POST /api/wallet/studio-plans/{id}/purchase` | Gói 0đ: `orderCode` rỗng; response thêm `maxStudios`. 403 gói mua thêm khi chưa có quyền; 409 `ALREADY_OWNED` khi nhận lại gói Miễn phí |
| `GET /api/workspaces/resources` | Thêm `maxStudios` (null = không giới hạn) |
| `POST /api/workspaces` | 409 `STUDIO_LIMIT_REACHED` khi đã tạo đủ số Studio của gói |

`CreateWorkspaceModal` (FE `14fc7dae`): đã đủ số Studio thì hiện thông báo kèm nút "Xem gói mở Studio" và khoá nút tạo; server trả `STUDIO_LIMIT_REACHED` cũng hiện thông báo này. Phần chia mặc định cho Studio mới (BE `1f5149d1`) = min(chính sách Admin, phần kho còn lại), cả khi client không gửi phần chia lẫn giá trị gợi ý trong `GET /api/workspaces/resources`; kho gói Miễn phí (1 GB, 200.000 token) tạo được Studio đầu tiên ngay với toàn bộ kho. Gói Miễn phí nhận một lần cho mỗi tài khoản (BE `2beb6d1a`): đã có kho hoặc đã có audit `STUDIO_PLAN_FREE_CLAIMED` thì trả `ALREADY_OWNED` (409), kể cả sau khi Admin thu hồi quyền tạo Studio.

#### OPS-44 · Tài khoản Studio nhận tiền mở khoá và dashboard tiền (spec Q52) — DB + BE + FE ✅ (09/12, BE `f82b300e` `336962ec`, FE `6b236533` `74b93a4b`) — **đã gỡ 10/12 theo Q57**
> **10/12 (Q57):** Kiên chốt theo nhánh `payment` của Danh (BE `3eac3db3`, FE `a0009fbc`, merge vào `trungkien` BE `99033e19`, FE `bd0da267`). Gỡ tài khoản Studio, `paid_to_studio`, API `payments/bank-account` và duyệt cấp Studio; sổ giao dịch Studio chỉ xem cho Producer/Owner và Publisher (`StudioLedgerAccess`); mọi tiền vào tài khoản nền tảng; Admin chỉ duyệt tay gói Studio và tài nguyên, nạp Ví và mở khoá chờ SePay tự xác nhận. Migration `RemoveStudioBankAccounts` chưa chạy trên máy deploy. Phần dưới giữ làm lịch sử.
Cập nhật ngày 09/12 theo TASK-65.1. Phạm vi đối soát dưới đây thay thế các mô tả trước về quyền Admin xem doanh thu ấn bản, duyệt nạp ví và hoàn ví thủ công.

- Khi trừ ví thành công hoặc SePay xác nhận đơn mua truyện, hệ thống ghi doanh thu cho Studio sở hữu truyện và cấp quyền đọc đúng chương, đúng ngôn ngữ trong cùng lần lưu. Thông báo lặp cho cùng đơn không tạo doanh thu hoặc quyền đọc lần hai.
- Producer/Owner đối soát thủ công các đơn vào tài khoản Studio. Publisher của Studio xem giao dịch, quản lý giá và phát hành. Admin không xem dữ liệu doanh thu ấn bản, kể cả qua báo cáo độc giả.
- Giữ cấu hình tài khoản hiện có. Đơn mở khóa qua tài khoản nền tảng và đơn nạp ví chờ xác nhận tự động. Ghi nhận doanh thu không thực hiện chuyển khoản từ nền tảng sang Studio.

- [x] [DB] Bảng `studio_bank_accounts` (append-only, theo `workspace_id`), cột `payment_transactions.paid_to_studio`. Migration `AddStudioBankAccounts` (chưa chạy trên máy deploy).
- [x] [BE] `CreateTopup` đơn mở khoá dùng tài khoản Studio nếu đã khai (`paid_to_studio = true`). Duyệt / từ chối tay: tiền vào tài khoản Studio chỉ Producer/Owner Studio, Admin chỉ duyệt hoặc từ chối giao dịch mua gói Studio và gói tài nguyên (`StudioBank.ReviewDeniedReasonAsync`). Quyền theo Studio kiểm trong handler (một người có thể là Publisher ở Studio này, Producer ở Studio khác). Tổng hợp giao dịch thêm `studioAccountRevenueVnd`, `pendingStudioCount`, `byLanguage`.
- [x] [FE] `shared/features/payments`: `StudioBankAccountCard`, `PaymentLedger`, `StudioPaymentsView` ở `/workspaces/:id/revenue/payments` cho Producer và Publisher (thay `PublisherBankSettingsView` gọi API nền tảng chỉ Admin và bị 403). Tab Thanh toán của Admin chỉ hiện đơn mua gói Studio và tài nguyên. Doanh thu Publisher hiện thêm doanh thu theo ngôn ngữ ấn bản; đổi giá ấn bản đang hẹn giờ bắt buộc lý do như máy chủ.
- [x] [QA] BE Payments, Publisher, ApiSecurityRatchet, ChapterPublishFlow (184/184). FE payments, publisher, Admin PaymentSettings, StudioRevenueView (52/52). `controllers.service.test.ts` (elementService) lỗi sẵn, không liên quan.

Hợp đồng API:

| Endpoint | Thay đổi |
|---|---|
| `GET /api/workspaces/{id}/payments/bank-account` | Mới. `{ current \| null, history[], canEdit }`; Producer/Owner hoặc Publisher của Studio |
| `PUT /api/workspaces/{id}/payments/bank-account` | Mới. Body như tài khoản nền tảng (`bankBin, bankName, accountNo, accountName, twoFactorCode`); chỉ Producer/Owner, 403 khi chưa bật 2FA |
| `GET /api/workspaces/{id}/payments` | Bỏ vai toàn cục `Publisher,Admin`: Admin, Producer/Owner, Publisher của Studio. Item thêm `paidToStudio`; summary thêm `studioAccountRevenueVnd`, `pendingStudioCount`, `byLanguage[]` |
| `POST /api/workspaces/{id}/payments/{tx}/approve\|reject` | Bỏ `[Authorize(Roles=Admin)]`: handler kiểm theo nơi tiền về (403 khi sai người) |
| `GET /api/platform/payments` | Summary thêm các trường như trên |

Còn mở: màn Doanh thu Studio của Producer (`StudioRevenueView`, `SeriesRevenueView`) vẫn đọc `revenuePending.adapter` (chưa nối API doanh thu); API doanh thu theo thời gian chưa tách ngôn ngữ; chưa có đặt giá hàng loạt theo Series / ngôn ngữ (spec không bắt buộc).

#### TASK-69 · Quản trị nền tảng và doanh thu gói (09/12/2026)

Admin có 5 nhóm điều hướng gồm Tổng quan, Quản lý nền tảng, Kinh doanh, Cấu hình và Giám sát. Màn Người dùng giữ bộ lọc khi quay lại từ chi tiết. Danh sách chính sách phiên lấy từ các Studio trong Tài nguyên, kể cả Studio chưa dùng AI.

| Đường dẫn | Nội dung |
| --- | --- |
| /admin?tab=plans | Gói mở Studio, gói mua thêm và đơn giá tài nguyên |
| /admin?tab=payments | Doanh thu gói theo ngày, từng gói, cơ cấu và trạng thái. Bảng phân trang 30 đơn |
| /admin?tab=bank | Tài khoản nền tảng, xác thực 2FA và lịch sử thay đổi |
| /admin?tab=payments&status=Pending | Tất cả đơn gói chờ xử lý, không giới hạn ngày |
| /admin?tab=resources&view=requests | Yêu cầu tài nguyên |
| /admin?tab=ai-config&view=reports | Báo cáo AI |
| /admin?tab=email-logs&result=failed | Nhật ký email thất bại |

Báo cáo dùng UTC. GET /api/platform/payments lọc packageType, from bao gồm và to loại trừ theo thời điểm xác nhận hoặc thời điểm tạo nếu chưa xác nhận. Tổng hợp theo kỳ và loại gói trước khi lọc trạng thái, từ khóa và phân trang bảng. Chỉ tính tiền các đơn Approved thuộc StudioPackage và StudioResources. Không cộng nạp ví hoặc mở khóa truyện.

GET /api/admin/system-stats mặc định dùng 8 tuần đã khép lại. Khi truyền start và end, cả hai ngày đều được tính và tối đa 366 ngày. Dự báo kho vẫn dựa trên 28 ngày gần đây. Cả danh sách và CSV audit áp dụng hideSystemLogs trước khi đếm hoặc giới hạn kết quả.

### GĐ3 · Để sau
Tách dung lượng sản xuất và phát hành; link R2 ký trực tiếp, CDN (thuộc `RDR`). Gói thuê bao, nhiều Publisher, chia doanh thu: ngoài phạm vi (gói mở Studio một lần làm ở OPS-40).

---

## 4. Thứ tự và phụ thuộc

```
OPS-01 ─► OPS-02 ─► OPS-03 ─► OPS-04      (GĐ0, làm tuần tự vì cùng chạm quota)
OPS-05, OPS-06                             (GĐ0, độc lập, làm song song được)
C1 + C2 ─► OPS-10, OPS-11, OPS-12          (GĐ1)
OPS-01..04 ─► OPS-20 ─► OPS-21 ─► OPS-23   (GĐ2)
OPS-22 độc lập sau OPS-02
```

Đề xuất bắt đầu: **OPS-01** (nhỏ, nối tiếp phần quota Admin đang làm dở đã gỡ khỏi `e79e061`).

## 5. Câu hỏi cần chốt trước khi code

| # | Câu hỏi | Chặn task | Gợi ý |
|---|---|---|---|
| C0 | Nhánh tên "admin-b2b" có nghĩa là muốn làm B2B (bán gói cho Studio) không? | Toàn plan, OPS-40 | ✅ Đổi 28/11 (spec D11): bán **gói mở Studio** cho độc giả, mua một lần vĩnh viễn bằng Ví, Admin đặt giá. Thuê bao, nhiều Publisher, chia doanh thu vẫn ngoài phạm vi |
| C1 | Ai nắm tài khoản ngân hàng và duyệt VietQR: 2A (đúng V2.6) hay 2B (Admin nắm hết, sửa spec)? | OPS-10 | ✅ Chốt 28/11: Publisher cấu hình và duyệt (đúng BR-32 V2.6), Admin chỉ đọc |
| C7 | Admin có được cộng dung lượng / token vào kho Producer mà không thu tiền không? | OPS-41 | ✅ Chốt 28/11: **Không**, Producer chỉ có thêm tài nguyên bằng cách mua bằng Ví. Admin vẫn đặt đơn giá (như giá gói OPS-40) |
| C2 | Gỡ VIP khỏi Backend, giữ lịch sử giao dịch? | OPS-11 | Gỡ |
| C3 | Gói export và ảnh `webp` dẫn xuất có tính vào dung lượng Studio không? | OPS-02 | Export: có, vì Studio tạo ra; `webp` cache: không |
| C4 | Danh sách màn/endpoint Admin được đọc trong Studio | OPS-05 | Lập danh sách ở OPS-05 rồi chốt |
| C6 | Dọn file mồ côi (OPS-22): chỉ tính lại `UsedStorageBytes` và báo cáo, hay xoá luôn file không còn tham chiếu khỏi R2 (không khôi phục được)? | OPS-22 | ✅ Chốt 28/11: tính lại + báo cáo; cùng ngày user yêu cầu làm cả xoá, Admin bấm và xác nhận mới xoá |
| C5 | Phần quota Admin đang làm dở (gỡ khỏi `e79e061`) có đi theo hướng giữ chỗ ở OPS-02 không? | OPS-01..03 | Đọc OPS-02 trước khi commit tiếp |

## 6. Gộp nhánh `Danh` (28/11/2026)

Nhánh `Danh` (BE `4ad3b7a`, `98584e5`; FE `3082b92`, `ea4301a`) làm song song phần quản lý tài nguyên của Admin, trùng với OPS-01, OPS-05, OPS-20..23. Đã merge vào `feature/admin-b2b` ở BE và FE. Chọn theo từng phần:

| Phần | Nhánh Danh | `feature/admin-b2b` | Giữ |
|---|---|---|---|
| Bảng dữ liệu | `resource_policies` (1 dòng, sửa tại chỗ), `resource_requests`, migration `AdminResourceManagement` | `quota_policies` append-only, `quota_increase_requests` có `xmin` và index một yêu cầu chờ mỗi loại | Của mình: giữ lịch sử chính sách, không có 2 bảng trùng nghĩa. **Bỏ migration `AdminResourceManagement`**; thêm `AddQuotaPolicyAiDefaultAndWarning` |
| Chính sách | Thêm bật AI mặc định, ngưỡng cảnh báo; cho phép 0 | 3 mức > 0 (0 chỉ đặt riêng từng Studio) | Gộp: thêm 2 trường của Danh, giữ ràng buộc > 0 |
| Duyệt yêu cầu | Cấp đúng mức xin; audit riêng | Cấp đúng mức xin hoặc thấp hơn; thông báo cho Admin và Producer; 409 khi duyệt lần hai | Của mình, thêm ô "Mức cấp" vào hộp thoại của Danh |
| Admin sửa từng Studio | Bắt lý do, audit cũ/mới, bật/tắt AI, cảnh báo dưới mức dùng | Sửa nhanh, chỉ audit tự động | Của Danh, chạy trên endpoint của mình |
| Bảng Studio + Overview | Trạng thái Bình thường/Gần hết/Đã hết, tìm kiếm, "Cần chú ý", KPI Overview, "Cần xử lý" | Bảng đơn giản | Của Danh |
| Producer xin tăng | `RequestResourcesModal` | `QuotaIncreaseRequestModal` (đã nối, có lịch sử) | Của mình |
| Tạo Studio | Bỏ ô quota, lấy theo chính sách | Giống (OPS-01) | Của mình (đã có token, ảnh) |
| BR-07 | `[AllowAdminOversight]` cho GET reader-stats, 403 rõ ràng; bỏ ngoại lệ Admin ở `UpdateSeriesLanguages` | Đã gỡ đi tắt (`4f8e39c`) nhưng không có ngoại lệ reader-stats | Của Danh |
| Màn Thanh toán Admin | Admin sửa tài khoản ngân hàng từng Studio, xem cấu hình SePay | Cột ngân hàng Studio đã bỏ (OPS-10), Publisher cấu hình tài khoản nền tảng (C1) | **Bỏ** màn và `GET /api/admin/payment-config` vì trái C1 |
| Đối soát dung lượng | Không có | OPS-22 | Của mình, thành tab thứ 4 |

**Ai đã chạy nhánh `Danh` trên DB dev:** DB có thể còn 2 bảng `resource_policies`, `resource_requests` và dòng `20261128033023_AdminResourceManagement` trong `__EFMigrationsHistory`. Không ảnh hưởng chạy app; muốn sạch thì xoá 2 bảng và dòng đó bằng tay rồi `dotnet ef database update`. Chính sách đã lưu ở bảng cũ cần nhập lại ở tab "Chính sách mặc định".

Commit: BE `a41f232` (merge), `a0c2591` (port); FE `1022c6a` (merge).

