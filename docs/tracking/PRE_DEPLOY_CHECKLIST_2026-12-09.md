# Checklist trước deploy — 2026-12-09

> Rà soát chỉ đọc theo yêu cầu của Kiên (09/12). Không sửa code, không chạy migration, không push.
> Kiên chốt khi rà: **deploy dùng DB mới**, nên không đối chiếu dữ liệu DB cũ, chỉ rà chuỗi migration.
> Backlog: TASK-67. Nhánh nguồn: `trungkien` (BE `336962ec`, FE `74b93a4b`, mobile `ed00769`, hub `9d7e5a5`).

Mức độ: **Chặn** = phải xong trước khi deploy · **Nên làm** = làm trong đợt deploy · **Theo dõi** = kiểm sau deploy.

---

## 1. Chặn deploy

| # | Vấn đề | Bằng chứng | Việc cần làm |
|---|---|---|---|
| C1 | BE trên máy đang **build đỏ** vì thay đổi chưa commit của phiên khác (TASK-65 STAT). Dòng 433 của `WorkspacesController.cs` bị dán hỏng (`['    [HttpGet(...)]', ...`). HEAD đã commit thì build sạch. | `dotnet build PanelForge.slnx` trên thư mục làm việc: lỗi CS1012/CS1010/CS1003 tại `WorkspacesController.cs(433..444)`. `git archive HEAD` rồi build: 0 lỗi. `git status`: 5 file BE và 3 file FE (`ReaderStatsView`, `workspace.service.ts`) đang sửa dở. | Phiên STAT sửa xong hoặc bỏ thay đổi trước khi merge. Deploy từ commit, không từ thư mục làm việc. Build lại sau khi phiên STAT commit. |
| C2 | Nhánh `deploy` **có commit mà `trungkien` chưa có**. Nếu đẩy `trungkien` lên `deploy` không merge trước thì push bị từ chối (không fast-forward). Force push bị cấm. Commit nào bị bỏ thì mất luôn bản sửa nóng. | `git cherry trungkien origin/deploy` — BE: `0f833ab2` (Admin đặt tài khoản nền tảng), `e4934a01`, `9ba96e33` + `7a488f82` (Admin demo có 2FA và mật khẩu chung), `2c4364a4` (SePay khớp mã đủ; `trungkien` có `4f902c82` cùng tiêu đề nhưng patch khác). FE: `b934bb82`, `3f2bf092`, `265bece4` (làm mới ví giữa thiết bị). | Merge `origin/deploy` vào `trungkien` từng repo. Với mỗi commit trên: giữ, hoặc ghi rõ đã có bản thay thế (vd `PlatformPaymentsController` đã có trên `trungkien`). Build và test payments lại sau merge. |
| C3 | Commit **chưa push** của Q52 (tài khoản ngân hàng Studio). | BE `f82b300e`, `336962ec`; FE `6b236533`, `74b93a4b` (`git log origin/trungkien..HEAD`). | Push `trungkien` khi Kiên đồng ý, rồi mới merge sang `deploy`. |
| C4 | **DB mới chạy toàn bộ 184 migration từ đầu.** Chưa phiên nào chạy cả chuỗi trên DB trống. API tự gọi `MigrateAsync()` lúc khởi động, migration lỗi thì API không lên. | `dotnet ef migrations script` từ HEAD sinh 190 KB SQL, 184 dòng `__EFMigrationsHistory`, không lỗi. `has-pending-model-changes`: model khớp snapshot. Bản cũ trên VM để tham khảo: pg_dev dừng ở `20261129052959_AddLanguageEditionBranch` (133 migration), pg_main dừng ở `20261125025309_AddWorkspaceAiImageProvider` (98). Từ đó HEAD có thêm 47 migration (so với dev) và 86 (so với main). | Trước deploy, chạy thử cả chuỗi trên một Postgres 17 trống ở máy cục bộ (`dotnet ef database update` với DB tạm, hoặc chạy API trỏ vào DB tạm). Xác nhận API lên được và `/health` trả lời. |
| C5 | **Bỏ DB cũ** thì mất user, ví, giao dịch, Studio đang có. | VM có `pg_main` (Up 12 ngày) và `pg_dev` (16 MB). `deploy.sh` chỉ dump khi build bản mới, không dump khi xoá volume. | Kiên xác nhận được bỏ dữ liệu cũ. Trước khi xoá volume, chạy `pg_dump` tay cho cả hai DB và kiểm file dump mở được. |
| C6 | **DB mới không có Admin**, nên gói Studio không được seed. Máy chủ không chạy `DevUserSeeder` (trừ `Seed:Demo`). `StudioPlanCatalogSeeder` thấy chưa có Admin thì bỏ qua, chờ lần khởi động sau. | `Program.cs:283-313`, `StudioPlanCatalogSeeder.cs:46-49` (`if (adminId is null) return 0`). `deploy/staging/README.md` §"Tạo tài khoản Admin đầu tiên". | Sau lần khởi động đầu: tạo Admin bằng SQL theo README, rồi **khởi động lại api-main**. Kiểm `GET /api/catalog/studio-plans` trả 6 gói (3 gói mở Studio, 3 gói mua thêm). |
| C7 | **AI không chạy cho tới khi Admin cấu hình tuyến.** DB mới chưa có API key, chưa có tuyến, nên mọi tính năng AI chữ, ảnh, dịch trả 503 `AI_NOT_CONFIGURED`. | `Result.cs:72`, `AiRouteDtos.cs:11` (Primary null = AI_NOT_CONFIGURED). TASK-61: Gemini chính, OpenAI dự phòng. | Admin → Cấu hình AI → API: thêm key Gemini và OpenAI. Tab Tuyến & dự phòng: đặt Chữ, Ảnh, Dịch = Gemini chính + OpenAI dự phòng, model ảnh OpenAI (vd `gpt-image-2`). Bật tuyến Ảnh nếu cần (`is_enabled`). |
| C8 | **Tài khoản nhận tiền nền tảng.** `docker-compose.yml` không đặt `SePay__DefaultBank__*`, nên QR dùng tài khoản giả nếu Admin chưa khai tài khoản nền tảng trong app. Độc giả có thể chuyển tiền thật vào số tài khoản giả. | `Program.cs:290` chỉ log cảnh báo. `deploy/staging/docker-compose.yml` không có khoá `SePay__DefaultBank`. `PlatformPaymentsController` có API cập nhật tài khoản nền tảng. | Một trong hai: đặt `SePay__DefaultBank__{Bin,Name,AccountNo,AccountName}` trong `.env`/compose, hoặc Admin khai tài khoản nền tảng ngay sau khi tạo (cần 2FA). Sau khởi động, log API không còn dòng "SePay:DefaultBank vẫn là tài khoản giả". |

## 2. Nên làm

| # | Vấn đề | Bằng chứng | Việc cần làm |
|---|---|---|---|
| N1 | `Seed:Demo=true` ở api-dev tạo Admin với mật khẩu ghi trong repo public (TASK-66 mục 2). DB mới chạy lại seeder. | `docker-compose.yml:123` `Seed__Demo: "true"`; `Program.cs:295`. | Bản chính (`main`) **không** bật `Seed__Demo`. Bản test thì đổi mật khẩu Admin demo ngay, hoặc chờ TASK-66 chốt. |
| N2 | Test đỏ đã biết. | `EditionBalloonChangeRequestTests.ApproveEdition_WhenAllPagesApproved_DoesNotRequireChapterApproved` (1/519 trong bộ lọc dưới). | Sửa hoặc ghi lý do bỏ qua trước khi promote `dev → stg`. |
| N3 | Khoảng cách nhánh lớn. Promote theo mô hình 4 cấp cần merge `trungkien` vào `dev` trước. | `trungkien` hơn `origin/dev`: BE 395, FE 1167, mobile 11 commit (dev không có gì mà trungkien thiếu). Hơn `origin/main`: BE 497, FE 1398. `main` có commit mà `trungkien` chưa có: BE 3 (backup R2 offsite, `371f75b6`…), FE 1 (`fb2fe8b5` netlify), mobile 28 (motion, CI, `b487885` 08/12). | Merge `origin/main` vào `trungkien` (đặc biệt mobile, 28 commit) trước khi promote, để tránh xung đột lúc `stg → main`. |
| N4 | Hub đang ở nhánh `trungkien` (không phải `main`), chưa có remote tracking, hơn `origin/main` 1 commit (`9d7e5a5` Q52/OPS-44). Thư mục làm việc còn file của phiên khác (`web/public/*`, `task-65*`). | `git -C panelforge-hub status -sb`. | Push hub theo quy tắc khi Kiên yêu cầu. Phiên STAT commit `task-65*` của mình. |
| N5 | Ảnh lưu `Local` trong volume trên VM, không phải R2. R2 chỉ dùng cho backup offsite và bản sao ảnh. | `docker-compose.yml:23-24` `AssetStorage__Provider: Local`, `AssetStorage__RootPath: /data/assets`. README §"Backup ra ngoài VM (R2)". Ổ VM 78% (48/61 GB). | Giữ `Local` (hiện chạy được) hoặc chuyển R2 (`migrate-assets-to-r2`, khoá `AssetStorage:R2:*`): quyết định trước deploy. DB mới thì ảnh cũ trong volume và R2 thành ảnh mồ côi. Dọn trước khi ổ đầy. |
| N6 | Khoá webhook SePay dùng chung cho main và dev (TASK-66 mục 14). Một webhook gửi nhầm môi trường có thể duyệt đơn sai DB. | `docker-compose.yml:70,115` cùng `MAIN_SEPAY_WEBHOOK_API_KEY`. | Tách khoá cho dev, hoặc chấp nhận vì mã đơn khác nhau giữa 2 DB. |
| N7 | Cấu hình trong `.env` cần có trên VM cho bản mới. | `appsettings.Production.Example.json` chỉ có ConnectionStrings, Jwt, Cors, AssetStorage, Firebase, Email. Code đọc thêm `AiService:ServiceKey`, `SePay:*`, `DataProtection:KeysPath`, `Seed:Demo`, `MaintenanceMode`, `Database:Target`. Compose đã đặt `AiService__*`, `SePay__WebhookApiKey`, `Cors__*`, volume DataProtection. | Đối chiếu `.env` trên VM với README §biến môi trường (`MAIN_*`, `DEV_*`, `SMTP_*`, `R2_*`). Không cần key AI trong `.env`: key nằm trong DB, mã hoá bằng Data Protection. Mất volume `dp_main` thì phải nhập lại key. |
| N8 | Biến build FE trên Cloudflare Pages. | `src` đọc `VITE_API_URL`, `VITE_API_BASE_URL`, `VITE_APP_URL`, `VITE_FIREBASE_*`, `VITE_DEV_MODE`, `VITE_PENDING_API_MOCK`, `VITE_ENABLE_DARK_MODE`, `VITE_FEATURE_CR_KEEP`. | Bản chính: `VITE_DEV_MODE` và `VITE_PENDING_API_MOCK` không bật. `VITE_API_URL` và `VITE_APP_URL` trỏ đúng :443 hoặc :8443. |

## 3. Theo dõi (chạy tay sau deploy)

| # | Kịch bản | Nguồn |
|---|---|---|
| T1 | **AI dự phòng.** Tắt hoặc làm sai key Gemini, gọi AI chữ: phải sang OpenAI và hiện "Đã dùng API dự phòng". Lượt gọi chỉ trừ hạn mức 1 lần. Đo thời gian chuyển, vì đã ghi nhận API chính chậm khoảng **4,5 phút** mới chuyển dự phòng. Nếu vẫn chậm, xem timeout và retry của API chính (TASK-61: API có dự phòng không retry, 429 bỏ qua ngay). 401/403 của Gemini phải báo Admin (`AiPrimaryKeyRejected`, tối đa 1 lần/giờ). Tắt tuyến Ảnh thì nháp ảnh trả 403 `AI_DISABLED`. | TASK-61 |
| T2 | **Gói Studio.** Tài khoản mới nhận gói Miễn phí đúng 1 lần (lần 2 trả 409 `ALREADY_OWNED`). Mua gói 50k và 100k qua VietQR rồi webhook SePay. Số Studio theo gói cao nhất; tạo vượt giới hạn trả 409 `STUDIO_LIMIT_REACHED`. Gói mua thêm (+1 triệu token, +5 GB, Combo) cộng vào kho; mua khi chưa có quyền trả 403. Bảng giá, landing, banner chỉ hiện gói mở Studio. | plan 10 OPS-43, TASK-64 |
| T3 | **Tài khoản ngân hàng Studio.** Producer chưa bật 2FA thì không lưu được (403). Đã khai thì QR mở khoá chương in tài khoản Studio (`paidToStudio=true`). Nạp Ví vẫn về tài khoản nền tảng. Publisher chỉ xem. Admin không duyệt được đơn tiền vào tài khoản Studio, Producer không duyệt được đơn tiền vào tài khoản nền tảng. Đổi tài khoản thì đơn Pending cũ giữ tài khoản cũ. Có audit `STUDIO_BANK_ACCOUNT_CHANGED` (4 số cuối). | spec Q52, plan 10 OPS-44 |
| T4 | **IDOR và URL.** Mời một email lạ (Pending): không thấy phiên, không thu hồi được phiên của người đó, không thấy email hay số điện thoại (người không phải Producer). Cast revision với `entryId` series khác không lộ tên mục Bible. Bảng việc dùng `?assignee=me`. Nhật ký Admin không ghi `userEmail` lên URL. Header `Referrer-Policy` có trên bản deploy. | TASK-63 (Done), TASK-63.1 |
| T5 | **Bảo mật còn mở.** Chiếm tài khoản qua Firebase khi bật Email/Password provider: kiểm Firebase chỉ bật Google. Image bomb ở avatar. | TASK-66 (To Do, mục CAO 1, TRUNG BÌNH 3–4) |
| T6 | **Chữ giao diện chống AI-slop.** Đi qua các màn đã sửa ở đợt UCA-04..06 (tổng quan Producer/Editor/Publisher, Bảng việc, Sản xuất chương, Bible, màn duyệt của Editor): không còn chuỗi " / ", không mã nội bộ, nhãn hành động thống nhất. `i18n:check` hiện báo 0 chuỗi mới vi phạm luật cứng; luật độ dài chỉ cảnh báo (slashJoin 173/164, longTitle 70/114). | TASK-58, TASK-58.11 |
| T7 | **Dữ liệu thử trên R2.** Bucket `panelforge-assets` khoảng 235 MB (08/12), có dữ liệu `connectivity-test` và `_selftest`. Phiên này không có khoá R2 nên chưa kiểm. | ghi chú điều phối 08/12 |
| T8 | **Doanh thu Producer.** `StudioRevenueView` và `SeriesRevenueView` còn đọc `revenuePending.adapter`, chưa nối API. Không nhầm số liệu mẫu là số thật khi demo. | plan 10 OPS-44 "Còn mở" |

## 4. Kết quả kiểm tra trong phiên

| Kiểm tra | Kết quả |
|---|---|
| `dotnet build` (thư mục làm việc) | ❌ lỗi do WIP STAT chưa commit (C1) |
| `dotnet build` (bản HEAD sạch) | ✅ 0 lỗi |
| `dotnet ef migrations has-pending-model-changes` | ✅ không có thay đổi model chưa có migration |
| `dotnet ef migrations script` (HEAD) | ✅ 184 migration, sinh SQL không lỗi (chưa chạy trên DB) |
| Test BE lọc AI (AiConfig, TextRouteFallback, Gateway, WorkflowRouting), auth/account/API ratchet, Payments, Quotas | 518/519 đạt. 1 đỏ đã biết: `EditionBalloonChangeRequestTests` (N2). Chưa chạy test tích hợp Postgres. |
| `npm run typecheck` (FE) | ✅ |
| `npm run i18n:check` (FE) | ✅ không có chuỗi mới vi phạm luật cứng |
| `flutter analyze` (mobile) | chưa chạy. Mobile không đổi từ `origin/trungkien`. |

## 5. Thứ tự deploy đề xuất

1. Khoá nguồn: phiên STAT commit hoặc bỏ WIP. Merge `origin/deploy` vào `trungkien` (C2). Merge `origin/main` vào `trungkien` (N3). Build BE, typecheck và i18n FE, test Payments.
2. Chạy cả chuỗi migration trên Postgres 17 trống ở máy cục bộ (C4).
3. Push `trungkien`, rồi đưa lên nhánh deploy theo mô hình (`dev` → `stg` → `main`, hoặc nhánh `deploy` cho bản test :8443).
4. **Backup DB cũ** (`pg_dump` tay cả `pg_main` và `pg_dev`) và kiểm file dump (C5). Kiên xác nhận được bỏ dữ liệu.
5. Tạo DB mới (xoá volume Postgres của môi trường). API khởi động sẽ tự áp 184 migration.
6. Tạo Admin đầu tiên bằng SQL, khởi động lại API, kiểm 6 gói Studio (C6).
7. Admin: bật 2FA, khai tài khoản nhận tiền nền tảng hoặc đặt `SePay__DefaultBank__*` (C8). Cấu hình SMTP.
8. Admin: thêm key Gemini và OpenAI, đặt tuyến Chữ, Ảnh, Dịch (C7).
9. Smoke test: đăng nhập, tạo Studio bằng gói Miễn phí, tạo Series và chương, gọi 1 lượt AI chữ, mở khoá 1 chương bằng VietQR (số tiền nhỏ), rồi chạy T1–T6.

---

## 6. Rà lại 2026-12-11

> Rà chỉ đọc theo yêu cầu Orchestrator (đợt 2, ưu tiên deploy). Không SSH, không push, không chạy migration.
> Đã `git fetch origin` ở BE và FE. Nguồn rà: BE `trungkien` `a2645973`, FE `trungkien` `2e96d9c3`. `origin/deploy`: BE `2c4364a4` (04/12), FE `cbac4845` (09/12).

### 6.1 Trạng thái C1–C8

| # | Trạng thái | Ghi chú 11/12 |
|---|---|---|
| C1 | **Đã xử lý** | Lỗi `WorkspacesController.cs` không còn. Thư mục làm việc BE chỉ còn 1 thay đổi chưa commit: `Program.cs` thêm lệnh `seed-admin-demo`, có ghi chú "TẠM (local, không commit)". Lệnh này gọi `AdminDemoSeeder.cs`, file bị gitignore. FE sạch. Build từ commit (`git archive trungkien`) cho kết quả ở §6.4. Deploy phải đi từ commit, không đi từ thư mục làm việc, và không commit `Program.cs` này. |
| C2 | **Đã xử lý** | `origin/deploy` đã nằm trọn trong `trungkien` ở cả BE và FE: `git cherry` không còn commit `+`, merge-base = đỉnh `deploy`. Đẩy `trungkien` sang `deploy` sẽ là fast-forward. |
| C3 | **Đã xử lý, có việc mới** | Commit Q52 (BE `f82b300e`, `336962ec`; FE `6b236533`, `74b93a4b`) đã có trên `origin/trungkien`. Q52 đã bị gỡ sau đó: migration `RemoveStudioBankAccounts`, tiền chỉ về tài khoản nền tảng. Việc mới: BE `trungkien` local hơn `origin/trungkien` **6 commit** (AI unify, cux seed). FE local hơn **45**, nhưng **thiếu 2** commit MinhTHB đã đẩy lên `origin/trungkien` (`ffd085c6`, `5b1df83a`). Cần merge 2 commit này trước khi push FE. |
| C4 | **Còn chặn** | Chuỗi migration nay là **197** (09/12: 184). `deploy` có 133 nên cần áp thêm **64**. Chưa chạy thử trên Postgres trống: Kiên chưa cho chạy (11/12). Kế hoạch và lệnh ở §6.5. |
| C5 | **Cần Kiên** | Không đổi. Kiên đã chốt dùng DB mới, nhưng vẫn cần `pg_dump` tay `pg_main` và `pg_dev`, kiểm file mở được, rồi mới xoá volume. |
| C6 | **Còn, làm sau deploy** | Code không đổi: `StudioPlanCatalogSeeder` chưa có Admin thì bỏ qua (`StudioPlanCatalogSeeder.cs:49`). Vẫn phải tạo Admin bằng SQL theo `deploy/staging/README.md` §"Tạo tài khoản Admin đầu tiên", rồi khởi động lại API. |
| C7 | **Còn, làm sau deploy** | Không đổi: chưa có tuyến thì gọi AI trả `AI_NOT_CONFIGURED`. TASK-81 (AIU) đã gộp dịch và SFX vào tuyến AI chung (`17b3cafa`, chưa push), nên sau deploy chỉ cần đặt tuyến Chữ và Ảnh. Cần đối chiếu lại khi TASK-81 merge. |
| C8 | **Cần Kiên** | Compose vẫn chưa có `SePay__DefaultBank__*`. API chỉ log cảnh báo khi môi trường không phải Development (`Program.cs:287`). `80a78f1c` đặt tên người nhận mặc định theo nền tảng. Kiên chọn: đặt biến trong `.env`, hoặc Admin khai tài khoản nền tảng ngay sau khi tạo. |

Nhánh khác:
- `origin/dev` có commit `trungkien` chưa có. BE: `db759710` và `6b424a62` (catalog ranking, MinhTHB), **kèm migration `20261210070945_AddChapterViewsViewedAtIndex`, chỉ tạo index**. FE: `02a3ba65` (nối tab xếp hạng).
- `origin/main` có commit `trungkien` chưa có: BE `371f75b6` (backup R2 offsite, standby), FE `fb2fe8b5` (netlify). Không đổi so với N3.

### 6.2 Migration trên `trungkien` mà `deploy` chưa có (64, theo thứ tự)

Ký hiệu: ⚠ = xoá hoặc đổi dữ liệu có sẵn. Deploy dùng DB mới nên các lệnh UPDATE/DELETE chạy trên bảng rỗng; ⚠ chỉ gây mất dữ liệu nếu áp lên DB cũ.

| # | Migration | Làm gì |
|---|---|---|
| 1 | `20261128091610_AddPlatformEmailSettings` | Bảng cấu hình email nền tảng |
| 2 | `20261128095114_AddEmailDeliveryLogs` | Bảng nhật ký gửi email |
| 3 | `20261128100036_AddPlatformEmailTemplates` | Bảng mẫu email |
| 4 | `20261128125401_SplitEmailTemplateIntoPlainTextParts` ⚠ | Tách mẫu email thành phần chữ thường; xoá mềm mọi mẫu HTML cũ |
| 5 | `20261129161803_ConsistencyFindingHistoryAndPanel` ⚠ | Lịch sử và Panel cho phát hiện nhất quán; UPDATE findings, chèn lịch sử từ dữ liệu cũ |
| 6 | `20261130025520_NotificationSeriesAndBibleEntry` | Thêm cột series, mục Bible cho thông báo |
| 7 | `20261130034912_AddBibleGlossaryTerms` | Bảng thuật ngữ Bible |
| 8 | `20261130112302_AddReadershipMetricsAndChapterRatings` | 3 bảng chỉ số đọc và đánh giá chương |
| 9 | `20261130112830_AddEditionLocalizedMetadata` | Metadata theo ngôn ngữ của ấn bản |
| 10 | `20261130120441_AddChangeRequestDisputeRoundAndKeep` | Vòng phản đối, giữ yêu cầu sửa |
| 11 | `20261130124728_AddPageTranslationReview` | Bảng duyệt bản dịch theo trang |
| 12 | `20261130145142_AddEditionLocalizedCover` | Bìa theo ngôn ngữ |
| 13 | `20261130153516_AddChapterArchive` | Lưu trữ chương |
| 14 | `20261201035829_AddPageTranslationAssignee` | Người dịch được giao theo trang |
| 15 | `20261202032909_AddTranslationGovernance` | 2 bảng quản trị dịch |
| 16 | `20261202044904_AddTranslationProviderFlags` | Bảng cờ nhà cung cấp dịch (bị xoá ở #57) |
| 17 | `20261203090600_AddSeriesAiImageLevelAndArtworkAiSource` ⚠ | Mức AI ảnh của Series; UPDATE `asset_references` điền nguồn AI từ tên file |
| 18 | `20261203091558_AddPipelineStageAiImageTool` ⚠ | Công cụ AI ảnh theo công đoạn; UPDATE `pipeline_stages` |
| 19 | `20261203093248_AddAiImageDrafts` | Bảng nháp ảnh AI |
| 20 | `20261203094839_AddAiImageDailyQuotaAndPreviousPanel` | Hạn mức ảnh/ngày, panel trước |
| 21 | `20261203115845_AddAccountSecurity` | Bảo mật tài khoản |
| 22 | `20261203120000_EnforcePencilApprovalGate` ⚠ | UPDATE: bật cổng duyệt cho mọi công đoạn Pencil |
| 23 | `20261203130000_AddChapterSplitPlan` | Kế hoạch tách chương (bị xoá ở #63) |
| 24 | `20261203131323_UniquePageArtworkVersion` | Index unique phiên bản artwork; dữ liệu cũ trùng thì lỗi |
| 25 | `20261203140000_AddChapterEditionDueDate` | Hạn của ấn bản |
| 26 | `20261203160000_AddScriptLineSfxHint` | Gợi ý SFX cho dòng kịch bản |
| 27 | `20261203173000_AddEditionHandover` ⚠ | Bàn giao ấn bản; UPDATE `chapter_editions` từ dữ liệu cũ |
| 28 | `20261203190000_AddStudioPublisherGrants` ⚠ | Bảng quyền Publisher theo Studio; chèn từ dữ liệu cũ |
| 29 | `20261203200000_AddEditionBalloonChangeRequests` | Yêu cầu sửa bóng thoại theo ấn bản |
| 30 | `20261204021722_AddAiImageDraftDownloads` | Lượt tải nháp ảnh AI |
| 31 | `20261204030152_AddAiReviewMode` | Chế độ duyệt AI |
| 32 | `20261204034613_AddAssetReferenceAiMarkClearance` | Xác nhận dấu AI trên artwork |
| 33 | `20261204035907_AddAssetReferenceAiBackgroundKept` | Giữ nền AI |
| 34 | `20261204041252_AddAiImageDraftContentFingerprint` | Vân tay nội dung nháp ảnh |
| 35 | `20261204042024_AddWorkspaceAiImageBlockedTerms` | Từ cấm khi sinh ảnh |
| 36 | `20261204042948_AddAiProviderCredentialDataPolicy` | Chính sách dữ liệu của khoá AI |
| 37 | `20261204044429_AddAiImageModelPinFallbackSeed` | Ghim model ảnh, dự phòng, seed |
| 38 | `20261204050336_AddChangeRequestReason` | Lý do yêu cầu sửa |
| 39 | `20261205040823_ChapterEditionXminConcurrency` | Khoá lạc quan xmin cho ấn bản |
| 40 | `20261205084851_PublisherStudioMemberRole` ⚠ | Chuyển Publisher thành vai thành viên Studio: chèn `workspace_members`, đổi `users.role` Publisher thành User |
| 41 | `20261205091733_AddBibleArtistAssignment` | Giao Artist cho mục Bible |
| 42 | `20261206075006_AddAiPageReviews` | Bảng AI duyệt trang |
| 43 | `20261206080713_AddBibleModelSheetAiDrafts` | Nháp AI cho model sheet; đổi kiểu 3 cột |
| 44 | `20261206091125_AddAiChapterSubmissions` | Bảng bài nộp chương cho AI |
| 45 | `20261206093336_AddAiChapterSubmissionPageVersions` | Phiên bản trang của bài nộp AI |
| 46 | `20261207042610_AddPageTranslationReviewFingerprint` | Vân tay duyệt bản dịch |
| 47 | `20261207043404_AddSeriesColorMode` ⚠ | Kiểu màu Series; UPDATE `color_mode` theo định dạng |
| 48 | `20261208064358_AddAiRoutes` ⚠ | Bảng `ai_routes`; bỏ FK và index cũ; nới NOT NULL cột cấu hình AI cũ |
| 49 | `20261208161337_AddStudioPlanKindAndStudioLimit` ⚠ | Loại gói và giới hạn Studio; UPDATE `studio_plans` |
| 50 | `20261208163823_AddAiRouteIsEnabled` | Bật/tắt tuyến AI |
| 51 | `20261208175347_AddStudioBankAccounts` | Bảng tài khoản ngân hàng Studio (bị xoá ở #55) |
| 52 | `20261209062350_RemoveBibleSupersedeAddDefaultStage` ⚠ | **Xoá cột** `bible_entry_revisions.supersedes_revision_id`; thêm công đoạn mặc định |
| 53 | `20261209074639_SplitReadingDirectionAndReaderLayout` ⚠ | Tách hướng đọc và bố cục đọc; UPDATE `series` |
| 54 | `20261209083938_SplitAiImageAndShareTokenPool` ⚠ | Sao lưu mức AI ảnh vào `series_ai_image_backup` rồi **đặt mọi Series về Off**; tính lại `used_tokens` của kho; đặt `workspace_ai_configs` thành trả trước, quota 0; chèn `ai_routes` từ khoá AI cũ |
| 55 | `20261209085727_RemoveStudioBankAccounts` ⚠ | **Xoá bảng** `studio_bank_accounts` và cột `payment_transactions.paid_to_studio` |
| 56 | `20261209090904_RemoveScenesMoveToChapter` ⚠ | Chuyển dòng kịch bản từ Scene sang Chương, đánh lại số `content_revisions`; **xoá bảng** `scenes` và cột `scene_id` ở 7 bảng |
| 57 | `20261210054743_RemoveUnusedLegacyTables` ⚠ | **Xoá bảng** `chapter_scripts`, `studio_package_prices`, `translation_provider_flags` |
| 58 | `20261210062256_FixSeriesReleaseLanguages` ⚠ | **Ghi đè** `release_languages` mọi Series = vi, en, ja |
| 59 | `20261210062805_RemoveLegacyAssignmentWorkflow` ⚠ | **DELETE** `change_requests` không gắn ô; **xoá bảng** `assignments`, `submissions`, `stage_progress` |
| 60 | `20261210074913_DropPerSeriesFlowSettings` ⚠ | **Xoá bảng** `consistency_rules`, `series_translation_configs`, `typography_presets`, `workspace_automation_settings` |
| 61 | `20261210083211_RemoveUnreadAiAndSplitModeColumns` ⚠ | Xoá 3 cột không dùng (`workspace_ai_configs.is_enabled`, `quota_policies.ai_enabled_by_default`, `chapters.split_mode`) |
| 62 | `20261210090052_RemoveChapterSplitPlan` ⚠ | Xoá `series.default_split_mode`, `chapters.split_plan` |
| 63 | `20261210102414_AddAdminPaymentExceptionTables` | 3 bảng ngoại lệ thanh toán cho Admin |
| 64 | `20261210120000_EnableChapterReviewStage` ⚠ | Bật công đoạn Review cấp chương; chèn ô `stage_tasks` cho chương đang sản xuất |

Sắp có thêm:
- **TASK-81 (AIU-12)** sẽ thêm migration xoá bảng và cột dịch. Hiện chưa merge vào `trungkien` (worktree `panelforge-agent-aiu`, nhánh `feature/aiu-be`). Nếu merge trước deploy thì danh sách thành 65+ và phải chạy thử lại.
- `origin/dev` có `20261210070945_AddChapterViewsViewedAtIndex` (chỉ index). Mã thời gian nằm giữa #62 và #63. Trên DB mới thứ tự không gây lỗi.

### 6.3 So nhánh `deploy` với `trungkien`

| Repo | `deploy..trungkien` | `trungkien..deploy` | Ghi chú |
|---|---|---|---|
| BE | 388 | 0 | Đỉnh `deploy` `2c4364a4` là tổ tiên của `trungkien` |
| FE | 1323 | 0 | Đỉnh `deploy` `cbac4845` là tổ tiên của `trungkien` |

Không có commit nào chỉ nằm trên `deploy`. `trungkien` local còn lệch so với `origin/trungkien`: xem C3.

### 6.4 Build BE `trungkien`

✅ `dotnet build PanelForge.slnx` từ `git archive trungkien` (`a2645973`) vào thư mục scratch: **0 lỗi**, 35 cảnh báo. Không build tại chỗ được vì API dev đang khoá DLL. Bản build này không gồm `Program.cs` sửa dở trong thư mục làm việc. Chưa chạy test.

### 6.5 Kế hoạch chạy thử chuỗi migration trên Postgres trống

**AC #2 của TASK-67: chưa chạy thử, Kiên chưa cho (11/12).** Phần dưới chỉ là kế hoạch và lệnh: không tạo DB tạm, không chạy `dotnet ef database update` trên DB nào.

Dùng Postgres 17 để giống VM (`postgres:17-alpine`), cần bật Docker Desktop. Chạy từ bản archive của commit, không chạy từ thư mục làm việc. Chuỗi kết nối truyền qua biến môi trường, nên DB dev `panelforge` không bị đụng.

```powershell
docker run -d --name pf-migtest -e POSTGRES_PASSWORD=migtest -p 5439:5432 postgres:17-alpine
$src = "$env:TEMP\pf-migtest-src"; New-Item -ItemType Directory -Force $src | Out-Null
git -C D:\FPT-STUDY\10_FALL-2026\SEP490\PanelForge_FA26SE251 archive trungkien -o "$src\be.tar"; tar -xf "$src\be.tar" -C $src
Set-Location $src
$env:Database__Target = "Local"
$env:ConnectionStrings__PostgreSQL = "Host=localhost;Port=5439;Database=pf_migtest;Username=postgres;Password=migtest"
dotnet ef database update --project src/PanelForge.Infrastructure --startup-project src/PanelForge.API
docker exec pf-migtest psql -U postgres -d pf_migtest -tAc 'select count(*), max("MigrationId") from "__EFMigrationsHistory"'   # mong đợi 197 | 20261210120000_EnableChapterReviewStage
# Tuỳ chọn: API trỏ vào DB tạm, áp seed như lần khởi động đầu, kiểm swagger (deploy.sh cũng kiểm đường này)
$env:ASPNETCORE_ENVIRONMENT = "Development"; $env:ASPNETCORE_URLS = "http://localhost:5099"
dotnet run --project src/PanelForge.API --no-launch-profile   # cửa sổ khác: curl http://localhost:5099/swagger/v1/swagger.json
# Dọn
Remove-Item Env:ConnectionStrings__PostgreSQL, Env:Database__Target, Env:ASPNETCORE_URLS, Env:ASPNETCORE_ENVIRONMENT
docker rm -f pf-migtest; Remove-Item -Recurse -Force $src
```

Ghi chú:
- Không có Docker thì có thể dùng Postgres 18 cài trên máy (cổng 5432) với DB tạm: `CREATE DATABASE pf_migtest_1211`, chạy như trên, rồi `DROP DATABASE pf_migtest_1211`. Bản này khác bản trên VM (18 thay vì 17).
- Bước API tuỳ chọn chạy ở môi trường Development, nên sẽ chạy cả seed demo. `DemoComicSeeder` ghi ảnh vào thư mục ảnh của dev (lưu theo hash, không ghi đè). Repo không có endpoint `/health`: kiểm bằng swagger như `deploy.sh`.
- Nếu TASK-81 merge trước deploy, chạy lại kế hoạch này sau khi merge.
