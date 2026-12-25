# 26 · XÂY LẠI CỔNG ADMIN: MÀN, BIỂU ĐỒ VÀ DASHBOARD (`ADM`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Nguồn:** Master Spec V2.6 BR-07, BR-22, BR-32, BR-33, D11–D13, Q43, Q44, Q50, Q51, Q56, Q57; core-flows §7, lệch L12, L16.
> **Liên quan:** [10](../10_PLATFORM_OPS_PLAN.md) (`OPS`, hạn mức, System Health), [24](24_AI_PROVIDER_CONFIG_PLAN.md) (`AIP`, tuyến AI), [22](22_UI_SLOP_AUDIT_PLAN.md)/[23](23_UI_BADGE_DIET_PLAN.md) (kiểm tra giao diện, badge).
> **Giao diện:** `docs/spec/DESIGN_RULES.md` (§1.6 token Admin, §4, §10 bảng ghi đè). Biểu đồ theo skill **Hallmark** `references/data-viz.md` (§4 dưới đây). Phần tử tương tác dùng primitive `src/shared/ui` (Lucian UX/UI đã gỡ 2026-12-23, plan 35; không port thêm). Chuỗi song ngữ vi/en (`locales/*/admin.json`).
>
> **Minh hoạ:** [26_ADMIN_CONSOLE_MOCKUP.html](26_ADMIN_CONSOLE_MOCKUP.html) (HTML tĩnh, dữ liệu giả).
>
> **Lập ngày:** 2026-12-10.
> **Đo trên:** BE `PanelForge_FA26SE251` `trungkien` `4948662b` · FE `panelforge-fe` `trungkien` `97889265`.
> **Trạng thái:** Đã triển khai BE + FE + QA (2026-12-10). Backlog: TASK-76 (xem §9).

---

## 1. Vì sao

Cổng Admin hiện là một route `/admin?tab=` với 12 tab dồn trong `AdminDashboard.tsx`. Khảo sát 2026-12-10 thấy:
- **API có mà không có màn:** khoá/mở khoá người dùng (`AdminController.cs:191`), cấp/thu quyền tạo Studio (`:586-628`), hoàn tiền Ví (`AdminRefundWalletCommand`, không controller), 15 endpoint danh mục hệ thống (`element-types`, `export-presets`, `pipeline-templates`).
- **Màn có mà không còn việc:** duyệt/từ chối gói Studio. Gói trừ Ví và duyệt ngay (`PurchaseStudioPlanCommand.cs:75-89`), không bao giờ có đơn gói `Pending`; tín hiệu `pendingPackages` luôn 0.
- **Hạn mức sửa tay ở 3 chỗ:** Cấu hình AI theo Studio, modal Tài nguyên, duyệt yêu cầu tăng hạn mức. Theo Q8 (§2) hạn mức chỉ đến từ gói đã mua, nên cả 3 chỗ bị gỡ.
- **Tiền vào mà Admin không thấy:** webhook SePay bỏ qua đơn trả hai lần, sai tài khoản, thiếu tiền chỉ ghi log (`ProcessSePayWebhookCommand.cs:96-106`); độc giả bấm "báo lỗi giao dịch" chỉ ghi audit `PAYMENT_DISPUTE`.
- **Dashboard:** số liệu đều thật, nhưng có khối lối tắt lặp sidebar, biểu đồ trùng màn Tài nguyên, thiếu tiền nạp Ví (summary nền tảng ghi cứng `TotalTopupsVnd: 0m`), `OperationsInsights.tsx` ghi cứng chuỗi vi/en.

Mục tiêu: **Admin chỉ làm cấu hình, quyết định theo ca và xử lý ngoại lệ; mọi việc theo quy tắc chạy tự động** (§3). Mỗi màn có đường dẫn riêng, biểu đồ đọc được trong một lần nhìn.

## 2. Quyết định (Spec `Q58`)

| # | Câu hỏi | Kiên chốt 2026-12-10 | Hệ quả |
|---|---|---|---|
| Q1 | Q57(3) tiền mở khoá và gói | Tự trừ Ví và mở chương | Gỡ VietQR mở khoá (`CreateTopupCommand` nhận `ChapterUnlock`). Gỡ duyệt/từ chối gói, `pendingPackages`. Chỉ còn nạp Ví đi qua ngân hàng |
| Q2 | BR-22 cấp quyền tạo Studio tay | Cho; đã cấp thì không thu hồi | Chỉ có nút Cấp ở chi tiết người dùng; gỡ API thu hồi (`revoke-studio-permission`). Không cộng tài nguyên (C7) |
| Q3 | D12 bán lẻ theo đơn giá | Chỉ bán gói mua thêm | Gỡ `studio-resources/price`, `POST /wallet/studio-resources`, `StudioResourcePriceCard`, khối mua lẻ ở `StudioResourcesView` |
| Q4 | L16 từ cấm ảnh AI | Bỏ | Gỡ code đọc/ghi `ImageBlockedTerms`; cột DB giữ, xoá ở task dọn DB |
| Q5 | Đơn nạp Ví SePay không khớp | SePay khoá cứng nội dung chuyển khoản | Không có nút duyệt tay nạp Ví. Thay bằng: lưu ca "tiền vào không cộng được Ví" + hoàn Ví |
| Q6 | Q57(4) tiền mở khoá thuộc Studio nằm ở tài khoản nền tảng | B: màn doanh thu theo Studio chỉ đọc, xuất CSV; không làm sổ chi trả | ADM-15 |
| Q7 | Dùng skill | Hallmark cho biểu đồ, Lucian cho phần tử | §4, §5 |
| Q8 | Studio xin tăng hạn mức, Admin duyệt hoặc sửa tay | Bỏ. Hạn mức chỉ có được bằng cách mua gói | Gỡ yêu cầu tăng hạn mức (BE, màn Producer, màn Admin, tín hiệu `pendingQuotaRequests`) và mọi chỗ Admin sửa hạn mức một Studio. Chi tiết Studio chỉ hiện hạn mức và gói tạo ra nó. ADM-17 |

## 3. Tự động và thủ công

| Nhóm | Việc |
|---|---|
| Tự động | Nạp Ví (SePay khớp mã); mở khoá chương, mua gói (trừ Ví); gói Miễn phí; hạn mức mặc định cho Studio mới; chặn khi hết hạn mức; chuyển API AI dự phòng; audit; email hệ thống; tín hiệu sức khoẻ, dự báo hết hạn mức |
| Cấu hình một lần | Tài khoản ngân hàng (2FA); API AI và tuyến; SMTP và mẫu email; danh mục gói; hạn mức mặc định, giới hạn upload, chính sách phiên |
| Quyết định theo ca | Cấp quyền tạo Studio (không thu hồi); khoá/mở khoá; đổi vai hệ thống; xác minh email tay |
| Ngoại lệ | Tiền vào không cộng được Ví → hoàn Ví; báo lỗi giao dịch; API AI hỏng khoá; run AI kẹt; email/export lỗi; xoá file mồ côi R2 |

Dashboard khối "Việc chờ bạn" = hai nhóm cuối; "Sự cố 24 giờ" = tự động bị hỏng.

## 4. Biểu đồ theo Hallmark (áp vào token Admin)

Hallmark `data-viz.md` áp dụng như sau; chỗ khác `DESIGN_RULES` thì `DESIGN_RULES` thắng (§10).

| Luật Hallmark | Ở Admin |
|---|---|
| Chọn dạng trước khi vẽ: 1 giá trị → ô số; 2–5 giá trị → hàng số hoặc thanh ngang; chuỗi thời gian → đường; > 7 nhóm → bảng; phần của tổng → thanh ngang xếp chồng. **Không** tròn, donut, đồng hồ, vòng | Bảng chọn dạng §4.1. Bỏ mọi donut/vòng nếu còn |
| Một chuỗi nhấn, còn lại trung tính | Chuỗi chính `--color-admin-accent` (#F97316); chuỗi phụ cùng sắc cam, sáng hơn ~12–15% L; chuỗi tham chiếu `--color-admin-muted` |
| Chữ không mang màu dữ liệu | Nhãn, giá trị, trục: `admin-ink` / `admin-muted`; chuỗi nhận diện bằng ô màu cạnh nhãn |
| Thanh ≤ 24px, khe 2–4px, gốc 0, bo ≤ 2px phía đầu dữ liệu | `HBarList`, `StackedBarChart`, `BulletBar` kiểm lại các số này |
| Đường 2px; điểm đánh dấu chỉ ở điểm có chú thích | `StatLineChart`: `strokeWidth=2`, `dot={false}`, `activeDot` khi hover |
| Lưới 1px liền, 3–5 đường ngang, không nét đứt | `CartesianGrid` liền, `vertical={false}`, `stroke` = `admin-line` |
| Một trục y. Hai đơn vị → hai biểu đồ nhỏ | Token chữ / ký tự dịch là hai biểu đồ nhỏ, không chung trục |
| Số dạng bảng (`tabular-nums`) mọi chỗ có số | Ô số, trục, bảng |
| Số thật, hoặc ô chữ khi thiếu; không bịa chuỗi | Thiếu dữ liệu → `—` và câu "Chưa có dữ liệu", không vẽ đường 0 giả |
| Dashboard: một số chính, một biểu đồ hỗ trợ, một bảng; không tường KPI | Dashboard §6 |
| Có `prefers-reduced-motion` | Mọi chuyển động Lucian có nhánh giảm chuyển động |

Ghi đè giữ nguyên: header cột bảng chữ hoa và eyebrow của `PageHeader` (DESIGN_RULES §10 Q4), Lucide icon (Q2), `recharts` trong `StatLineChart` (primitive đã có, AGENTS §8, không viết lại bằng SVG tay).

### 4.1. Bảng chọn dạng

| Dữ liệu | Dạng | Primitive |
|---|---|---|
| Một con số tháng này (tiền nạp, bán gói, token, dung lượng) | Ô số, không kèm đường xu hướng | `KpiCard` |
| Số việc / sự cố (2–6 số) | Hàng số, số 0 để màu mờ | `KpiRow` |
| Dùng / hạn mức của một Studio | Thanh thực tế + vạch mục tiêu | `BulletBar` (Lucian #163, có sẵn) |
| Kho của chủ Studio: đã dùng / đã chia / còn trống | Thanh ngang xếp chồng | `StorageMeter` mới (Lucian #472) |
| Tiền theo ngày trong kỳ | Đường một chuỗi | `StatLineChart` |
| Doanh thu theo tháng, 12 tháng (nạp Ví + bán gói) | Cột theo tháng, xếp chồng 2 phần, gốc 0, cột ≤ 24px; tháng hiện tại ghi "đến hôm nay" | `StatBarChart` (+ xếp chồng, OCP) |
| Cơ cấu tiền trong kỳ (nạp Ví / gói / mở khoá) | Thanh ngang xếp chồng | `StackedBarChart` |
| Lượt mua theo gói (2–6 gói) | Thanh ngang | `HBarList` |
| Doanh thu theo Studio (> 7) | Bảng có thanh trong ô | `DataTable` + `HBarList` thu nhỏ |
| Token chữ / ký tự dịch theo ngày | Hai đường nhỏ, mỗi cái một trục | `StatLineChart` ×2 |

## 5. Lucian UX/UI

> **Hết hiệu lực 2026-12-23:** Lucian đã gỡ toàn bộ (plan 35 / TASK-96). Các component dưới đây đã viết lại trên `shared/ui` (`DashboardEmptyState` → `EmptyState`, `Odometer` hiện số tĩnh); bảng giữ làm lịch sử, không port thêm.

`src/shared/ui/dashboard` đã có phần tử Lucian: #163 `BulletBar`, #426 `Odometer`, #439 khung xương, #090 `DashboardErrorState`, #440 `DashboardEmptyState`, #047/#416 `SegTabs`. Dùng lại. Port mới (ADM-08), giữ dòng license đầu file. Không dùng #098 (đường xu hướng) vì dashboard bỏ phần 8 tuần (§11):

| ID | Phần tử | Dùng làm | Đổi gì |
|---|---|---|---|
| #472 | Storage meter | `StorageMeter` cho kho chủ Studio và R2 | Đoạn: đã dùng / đã chia chưa dùng / còn trống; nhãn theo §4 |
| #269 | Type-the-name delete confirmation | Tuỳ chọn `confirmText` của `ConfirmDialog` (OCP) | Dùng cho xoá file mồ côi R2 |

Không dùng: #097 donut, #099 vòng (Hallmark cấm), các phần tử động trang trí.

## 6. Dashboard `/admin`

Thứ tự trên xuống, khung 1600px, lưới 12 cột:

1. **Việc chờ bạn** (8 cột) — danh sách, mỗi dòng: nhãn, số, nút mở màn xử lý. Chỉ hiện dòng > 0; trống hết thì một dòng "Không có việc chờ". Dòng: Tiền vào không cộng được Ví*, Lệch đối soát SePay*, Báo lỗi giao dịch*, Chức năng AI chưa có tuyến*, API AI lỗi xác thực*.
   **Tháng này** (4 cột) — 4 `KpiCard` xếp dọc: Tiền nạp Ví*, Doanh thu bán gói, Token AI chữ (+ chi phí USD), Dung lượng R2 (đo thật từ bucket, ghi kèm thời điểm đo; không có mẫu số dung lượng tối đa vì R2 không giới hạn). Chỉ số của tháng hiện tại, không so kỳ trước.
2. **Sự cố 24 giờ** (12 cột) — `KpiRow` 6 ô: lỗi gọi AI, run AI kẹt, dùng API dự phòng*, export lỗi/kẹt, email lỗi, Studio hết hạn mức. Ô 0 mờ, ô > 0 viền trạng thái và link.
3. **Doanh thu theo tháng** (12 cột) — cột 12 tháng gần nhất, mỗi cột xếp chồng Nạp Ví (cam) + Bán gói (cam nhạt), tổng ghi trên đầu cột; tháng hiện tại ghi "đến hôm nay". Chỉ tiền thật vào tài khoản nền tảng; mở khoá chương trả bằng Ví nên không cộng thêm (tránh đếm hai lần).
4. **Sắp hết hạn mức** (12 cột) — bảng: Studio, `BulletBar`, số ngày còn lại (dự báo theo 28 ngày gần nhất, đã có trong API).

(*) cần API (§8). Bỏ: khối lối tắt, biểu đồ top Studio theo %, thẻ số admin/thành viên, khối xu hướng 8 tuần (`OperationsInsights`).

## 7. Màn và cấu trúc

Đường dẫn thật `/admin/<mục>`; `/admin?tab=x` chuyển hướng 1 bước (theo TASK-20). Menu 6 nhóm trong `AppShell`:

| Nhóm | Màn | Đường dẫn |
|---|---|---|
| Tổng quan | Bảng điều khiển | `/admin` |
| Người dùng & Studio | Người dùng · chi tiết | `/admin/users`, `/admin/users/:id` |
| | Studio · chi tiết | `/admin/studios`, `/admin/studios/:id` |
| Kinh doanh | Gói Studio | `/admin/plans` |
| | Giao dịch | `/admin/transactions` |
| | Doanh thu Studio | `/admin/studio-revenue` |
| | Tài khoản ngân hàng | `/admin/bank-account` |
| AI | API · Tuyến và dự phòng · Báo cáo | `/admin/ai/providers`, `/admin/ai/routes`, `/admin/ai/usage` |
| Hệ thống | Email · Chính sách mặc định · Lưu trữ R2 | `/admin/email`, `/admin/policies`, `/admin/storage` |
| Giám sát | Tình trạng hệ thống · Nhật ký email · Audit | `/admin/health`, `/admin/email-logs`, `/admin/audit` |

Mọi màn: `PageHeader` (tiêu đề + 1 câu + hành động chính) → thanh lọc (nếu là danh sách) → nội dung. Danh sách dùng `DataTable`; chi tiết dùng `Card` theo khối; lỗi `DashboardErrorState`; trống `EmptyState`.

**7.1 Người dùng.** Lọc: tìm email/tên, vai hệ thống, trạng thái (hoạt động/khoá/chưa xác minh), có quyền tạo Studio, chủ Studio (Producer: đang là chủ / chưa có Studio). Cột: người dùng, vai, trạng thái, quyền tạo Studio, số Studio làm chủ, ngày tạo. Hành động: Tạo người dùng.
**7.2 Chi tiết người dùng.** Đầu: tên, email, trạng thái; hành động: Khoá/Mở khoá, Cấp quyền tạo Studio (không có thu hồi), Đổi vai, Gửi lại xác minh, Xem audit. Khối: Studio tham gia và vai · Kho tài nguyên (`StorageMeter` tổng: đã dùng / đã chia chưa dùng / còn trống; bảng chia theo Studio: Studio, đã chia, đã dùng bằng `BulletBar`; áp cho dung lượng, token AI, ký tự dịch; gói đã mua) · Ví: số dư + 10 giao dịch gần nhất · Audit gần nhất.
**7.3 Studio.** Lọc: tên, chủ Studio (Producer), sức khoẻ. Cột: Studio, chủ, thành viên, dung lượng (`BulletBar`), token tháng (`BulletBar`), ngày tạo.
**7.4 Chi tiết Studio.** Khối: Hạn mức chỉ đọc (token AI chữ, lượt AI/tháng, ký tự dịch, dung lượng; mỗi dòng `BulletBar` và gói tạo ra mức đó) · Thành viên và vai · Chính sách phiên · Gói đã mua (lấy từ sổ giao dịch).
**7.6 Gói Studio.** Hai bảng: Gói mở Studio, Gói mua thêm (giá, số Studio, GB, token, đã bán, hiện/ẩn); `HBarList` lượt mua theo gói 30 ngày. Tạo/sửa trong `Modal`; loại không đổi sau khi tạo.
**7.7 Giao dịch.** Ô số kỳ: Nạp Ví, Bán gói, Doanh thu chương (kèm lượt mua); `StackedBarChart` cơ cấu; `StatLineChart` tiền theo ngày. Lọc: loại, trạng thái, kỳ, mã đơn/email. Bảng: mã đơn, người, loại, số tiền, trạng thái, thời điểm; Xuất CSV theo bộ lọc đang xem. Khối Đối soát SePay: mỗi ngày, tổng nạp Ví trong hệ thống so với tổng SePay báo về, ngày lệch hiện số lệch và danh sách giao dịch chênh. Tab **Cần xử lý**: tiền vào không cộng được Ví (trả hai lần, sai tài khoản, thiếu tiền) + báo lỗi giao dịch; hành động Hoàn vào Ví (ghi lý do, audit) / Đánh dấu đã xử lý.
**7.8 Doanh thu Studio.** Chọn tháng, lọc theo chủ Studio (Producer); `DataTable`: Studio, chủ Studio, lượt mua, doanh thu chương, theo ngôn ngữ ấn bản, thanh trong ô; xuất CSV.
**7.9 Tài khoản ngân hàng.** Giữ `PaymentSettings`.
**7.10 AI.** Giữ 3 view (plan 24). API: khoá chỉ hiện 4 ký tự cuối, mỗi lần thêm/đổi/xoá khoá ghi audit (ai, lúc nào, cấu hình nào; không ghi khoá). Tuyến: mỗi chức năng chọn API chính và dự phòng trong các cấu hình API đã khai báo (Gemini, OpenAI), không gõ tay tên model; băng cảnh báo khi một chức năng chưa có tuyến. Báo cáo: 2 đường nhỏ theo §4.1 (token chữ, ký tự dịch), ô chi phí USD; không có thống kê sinh ảnh.
**7.11 Hệ thống.** Email = cài đặt + mẫu; Chính sách mặc định = hạn mức mặc định + giới hạn upload + phiên mặc định; Lưu trữ = dung lượng thật đọc từ R2 (liệt kê object qua `IAssetStorage.ListAsync`): tổng, số file, theo Studio, mồ côi, thời điểm đo; nút Đo lại; xoá mồ côi (xác nhận gõ chữ). Không dùng số ước tính từ DB.
**7.12 Tình trạng hệ thống.** Phụ thuộc (DB, R2, SMTP, AI) + tín hiệu; thêm tín hiệu mới §8, bỏ `pendingPackages`.

Bỏ: tab `session-policy` riêng (thành khối trong chi tiết Studio + chính sách mặc định), màn Yêu cầu tăng hạn mức, `StudioAiPanel` ở Cấu hình AI, `ConfigureStudioModal`, `StudioResourcePriceCard`, khối lối tắt.

## 8. Hợp đồng API cần thêm / đổi (BE ghi chi tiết vào đây trước khi FE nối)

| API | Việc | Task |
|---|---|---|
| `GET /api/platform/payments` | Trả mọi loại giao dịch (lọc `type`), summary: `totalTopupsVnd`, `totalPackagesVnd`, `totalUnlocksVnd` theo kỳ, chuỗi theo ngày | ADM-04 |
| `GET /api/platform/payments/monthly?months=12` | Mỗi tháng: `month`, `topupsVnd`, `packagesVnd`, `unlocksVnd` (chỉ Approved), tháng hiện tại tính đến hôm nay | ADM-04 |
| `POST /api/platform/payments/{id}/approve\|reject` | Gỡ | ADM-02 |
| `GET /api/admin/payment-exceptions` | Danh sách tiền vào không cộng được Ví + báo lỗi giao dịch, trạng thái mở/đã xử lý | ADM-05 |
| `POST /api/admin/users/{id}/wallet-refund` | Hoàn Ví (số tiền, lý do, liên kết ngoại lệ), audit | ADM-05 |
| `GET /api/admin/system-health` | Tín hiệu mới: `paymentExceptions`, `paymentDisputes`, `aiRoutesMissing`, `aiAuthFailing`, `aiFallback24h`; bỏ `pendingPackages` | ADM-06 |
| `GET /api/admin/system-stats` | Gỡ `weeks[]`, `planSales` và tham số `start`/`end` (không màn nào còn dùng); giữ `forecasts`. Lượt mua theo gói 30 ngày ở màn Gói lấy từ sổ giao dịch (ADM-04) | ADM-13 |
| `GET /api/admin/users/{id}` | Thêm ví: số dư, 10 giao dịch gần nhất; kho của chủ: tổng từ gói, phần chia cho từng Studio (đã chia, đã dùng) theo dung lượng, token AI, ký tự dịch | ADM-06 |
| `GET /api/admin/storage/usage` | Bản đo R2 gần nhất: `measuredAt`, `totalBytes`, `objectCount`, theo Studio (`usedBytes` thật), `orphanBytes`, `unattributedBytes`. Đo bằng liệt kê bucket thật, lưu bản đo; `POST .../storage/usage/refresh` đo lại (chạy nền, chặn đo chồng) | ADM-18 |
| `GET /api/platform/payments/export?...` | CSV theo cùng bộ lọc với sổ giao dịch | ADM-04 |
| `GET /api/admin/payment-reconciliation?from=&to=` | Theo ngày: tổng nạp Ví trong hệ thống, tổng SePay báo về, chênh lệch, giao dịch chỉ có một bên; job chạy mỗi ngày | ADM-19 |
| `GET /api/admin/studio-revenue?month=` | Doanh thu mở khoá theo Studio trong tháng; tổng khớp sổ giao dịch | ADM-15 |

## 9. Task (`ADM-xx` ↔ backlog TASK-76)

Backlog: ADM-01..14 = TASK-76.1..76.14 · ADM-15 = TASK-76.16 · ADM-16 = TASK-76.15 · ADM-17 = TASK-76.17 · ADM-18 = TASK-76.18 · ADM-19 = TASK-76.19.

| Mã | Vai | Việc | Phụ thuộc |
|---|---|---|---|
| ADM-01 | Docs | Ghi Q58 (quyết định 2026-12-10) vào spec, sửa core-flows L12, L16, CF5 bước 16; đóng/huỷ TASK-68 (Studio nhận tiền riêng, đã bị Q57 thay) | — |
| ADM-02 | BE | Gỡ VietQR mở khoá, duyệt/từ chối gói, `pendingPackages`, bán lẻ tài nguyên | ADM-01 |
| ADM-03 | BE | Gỡ từ cấm ảnh AI | ADM-01 |
| ADM-04 | BE | Sổ giao dịch nền tảng mọi loại + tóm tắt kỳ | ADM-02 |
| ADM-05 | BE | Lưu ngoại lệ tiền vào + API hoàn Ví | ADM-02 |
| ADM-06 | BE | Tín hiệu mới, Ví trong chi tiết người dùng | ADM-05 |
| ADM-07 | FE | Route `/admin/*`, menu 6 nhóm, chuyển hướng `?tab=` | — |
| ADM-08 | FE | Primitive `StorageMeter` (#472), `ConfirmDialog.confirmText` (#269); chỉnh biểu đồ có sẵn theo §4 | — |
| ADM-09 | FE | Người dùng: danh sách + chi tiết | ADM-06, ADM-07, ADM-08 |
| ADM-10 | FE | Studio: danh sách + chi tiết, hạn mức chỉ đọc | ADM-07, ADM-08, ADM-17 |
| ADM-11 | FE | Giao dịch + Cần xử lý + hoàn Ví | ADM-04, ADM-05, ADM-07 |
| ADM-12 | FE | Gói Studio; gỡ đơn giá lẻ ở Admin và mua lẻ ở Producer | ADM-02, ADM-07 |
| ADM-13 | FE+BE | Dashboard §6; gỡ `OperationsInsights` và `weeks[]` của system-stats | ADM-04, ADM-06, ADM-08 |
| ADM-14 | FE | AI, Hệ thống, Giám sát vào route mới; tín hiệu mới | ADM-06, ADM-07 |
| ADM-15 | BE+FE | Doanh thu theo Studio, chỉ đọc, xuất CSV | ADM-04, ADM-07, ADM-08 |
| ADM-17 | BE+FE | Gỡ yêu cầu tăng hạn mức và sửa hạn mức tay của Admin (Q8) | ADM-01 |
| ADM-18 | BE+FE | Đo dung lượng thật từ R2, lưu bản đo, dashboard và màn Lưu trữ đọc bản đo | ADM-07 |
| ADM-19 | BE+FE | Đối soát tiền nạp Ví với SePay mỗi ngày, ngày lệch thành việc chờ | ADM-05 |
| ADM-16 | QA | Kiểm tra cuối: test module payments/admin, i18n, `ui:check`, ảnh 1440/390 sáng/tối | ADM-09..15 |

Thứ tự: ADM-01 → (BE ADM-02..06) song song với (FE ADM-07, 08) → FE ADM-09..14 → ADM-16. Có thể chạy 2 phiên (BE / FE) sau khi §8 ghi đủ hợp đồng. Commit cục bộ từng bước, không push.

## 9a. Luật chống AI slop (mọi task ADM)

Áp `.agents/AGENTS.md` §7 và skill `antislop`, `antislop-ui`, `antislop-copywriting`, `antislop-code`. Riêng cổng Admin:

- Không dòng mô tả dưới tiêu đề trang, không chú thích giải thích cách hoạt động. Tiêu đề, nhãn cột, số liệu tự nói. Chỉ thêm chữ khi Admin cần nó để quyết định (vd "đo lúc 07:00", "đến hôm nay").
- Chữ phụ của card tối đa vài từ (đơn vị, kỳ). Không câu trọn vẹn, không "vì sao".
- Trạng thái rỗng một dòng: "Không có việc chờ". Không minh hoạ, không lời động viên.
- Toast một câu ngắn: việc đã xảy ra ("Đã hoàn 50.000 ₫ vào Ví"). Lỗi: việc gì hỏng + làm gì tiếp.
- Không số ảo, không xu hướng, không % so kỳ trước khi API không có. Không icon Sparkles ngoài chức năng AI thật. Không gradient, glass, glow.
- Code: không comment kể lại tên hàm hay các bước; chỉ comment "vì sao" khi có luật nghiệp vụ không thấy từ code. Không TODO, không code chết, không try/catch nuốt lỗi, không helper bọc một dòng.
- Commit, PR, ghi chú task: ngắn, nói việc đã làm. Không đoạn giải thích dài; lý do nằm ở plan này.
- QA (ADM-16) soát từng màn theo danh sách này; chỗ vi phạm sửa trước khi đóng task.

## 10. Kiểm tra

- BE: `dotnet build`, `run_module_tests.ps1 -Module auth` (admin) và module payments; `ApiSecurityRatchetTests`, `ControllerAuthorizationCoverageTests` sau khi gỡ/thêm route.
- FE: `npm run typecheck`, `npm run i18n:check`, test các view đổi; ảnh chụp `/admin*` ở 1440 và 390, sáng và tối.
- Biểu đồ: đối chiếu từng biểu đồ với bảng §4 (trục 0, một trục y, màu chữ, `tabular-nums`, giảm chuyển động).

## 11. Changelog

| Ngày | Việc |
|---|---|
| 2026-12-10 | Lập plan từ khảo sát Admin; Kiên chốt Q1–Q5, Q7 |
| 2026-12-10 | Kiên chốt Q6 = B; ADM-15 thành TASK-76.16 |
| 2026-12-10 | Kiên bỏ phần 8 tuần: dashboard không còn đường xu hướng và sparkline; bỏ primitive `Sparkline` (#098); gỡ `weeks[]` khỏi system-stats ở ADM-13. Không thêm biểu đồ cho duyệt tăng hạn mức |
| 2026-12-10 | Kiên chốt Q8: không có yêu cầu tăng hạn mức, hạn mức chỉ mua qua gói; Admin không sửa hạn mức tay; thêm ADM-17 |
| 2026-12-10 | Kiên thêm biểu đồ doanh thu theo tháng (12 tháng) vào dashboard; API tháng ở ADM-04 |
| 2026-12-10 | Chi tiết người dùng thêm bảng chia kho theo Studio (dung lượng, token, ký tự dịch) |
| 2026-12-10 | Gọi mở khoá chương là "doanh thu chương" và "lượt mua"; thêm lọc theo chủ Studio (Producer) ở Người dùng, Studio, Doanh thu Studio |
| 2026-12-10 | Bỏ thống kê sinh ảnh ở Báo cáo AI |
| 2026-12-10 | Quyền tạo Studio đã cấp không thu hồi; dung lượng R2 đo thật từ bucket (ADM-18); Tuyến chọn từ cấu hình API Gemini/OpenAI |
| 2026-12-10 | Thêm đối soát SePay mỗi ngày (ADM-19), xuất CSV giao dịch, che khoá API + audit đổi khoá. Không làm: cảnh báo ẩn gói đang dùng, lý do bắt buộc khi cấp quyền tạo Studio |
| 2026-12-10 | Thêm §9a luật chống AI slop; bỏ chú thích giải thích trong bản minh hoạ |
| 2026-12-10 | Triển khai xong ADM-01..ADM-19 (TASK-76): spec Q58, BE API mới, route `/admin/*`, dashboard Hallmark, StorageMeter, StudioRevenue, StorageUsage R2, SepayReconciliation |
