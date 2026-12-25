# Plan 27 — Giao diện có thứ bậc (bắt đầu từ Admin) · mã `UIH`

> **Đã lưu trữ 2026-12-25.** Dải nền mực và nền theo vùng đã bỏ; thay bởi quyết định nền trắng, không khung thẻ.

> Trạng thái: đề xuất 2026-12-10, chờ Kiên duyệt hướng. Chưa có code FE. Mọi API dashboard đã có ở BE `df81472b`.
> Minh hoạ: [27_UI_HIERARCHY_MOCKUP.html](27_UI_HIERARCHY_MOCKUP.html) (dữ liệu giả, đủ 18 màn Admin, bấm menu để chuyển).
> Minh hoạ `/my-work` (người đóng góp): [27_MY_WORK_MOCKUP.html](27_MY_WORK_MOCKUP.html). Báo cáo kiểm màn người đóng góp: [AUDIT_CREATOR_SCREENS_2026-12-10.md](../../../tracking/AUDIT_CREATOR_SCREENS_2026-12-10.md).
> Liên quan: plan 26 (Admin, §4 Hallmark, §9a chống AI slop), `docs/spec/DESIGN_RULES.md`, `.agents/AGENTS.md` §7.2.
> Backlog: DRAFT-9 (chuyển thành task và tạo subtask UIH-01..05 khi Kiên duyệt mockup).

## 1. Vấn đề

Màn hiện tại xếp lưới các thẻ trắng cùng cỡ, cùng viền, cùng chữ. Mắt không biết nhìn đâu trước, nên trang nào cũng giống trang nào. Ảnh tham khảo Kiên gửi (dashboard tông cam) cho thấy cách sửa: mỗi hàng có một khối chính, các chỉ số phụ gom vào một dải, nền đổi sắc theo vùng.

## 2. Lấy gì, bỏ gì từ ảnh tham khảo

| Ý trong ảnh | Áp vào PanelForge | Ghi chú |
|---|---|---|
| Mỗi hàng một khối chính lớn | Lấy | Khối chính là biểu đồ (doanh thu tháng). Đồng hồ điểm (gauge) **không lấy**: plan 26 §4 cấm gauge |
| Dải tóm tắt nền tối, 4 số lớn trong một khối | Lấy | Thay 4 `KpiCard` rời của "Tháng này" |
| Ô có icon + chip trạng thái + thanh tiến độ nhỏ | Lấy có điều kiện | Thanh chỉ khi có mẫu số thật (hạn mức). Ô không có mẫu số thì không vẽ thanh |
| Danh sách hoạt động gần đây, số tiền và ngày căn phải | Lấy | Giao dịch mới nhất từ sổ nền tảng |
| Nền đổi sắc theo vùng | Lấy | Màu phẳng theo vùng, không gradient |
| Mũi tên "+24 pts so tháng trước" | Không lấy | Chỉ khi BE trả con số đó. Plan 26 đã bỏ so kỳ trước |
| Thẻ ưu đãi có minh hoạ | Không lấy cho Admin | Admin không có ưu đãi. Để dành cho Reader nếu có khuyến mãi thật |
| Dòng mô tả dưới tiêu đề trang | Không lấy | Plan 26 §9a |

## 3. Thứ bậc dashboard Admin

Ba tầng, đọc từ trên xuống: **việc phải làm → tiền và tài nguyên → chi tiết**.

| Hàng | Khối chính (rộng) | Khối phụ (hẹp) | Nền vùng |
|---|---|---|---|
| 1 | **Doanh thu theo tháng** (8 cột): số tổng tháng hiện tại cỡ lớn + cột 12 tháng xếp chồng | **Việc chờ bạn** (4 cột): danh sách việc, mỗi dòng một nút | Giấy (`--admin-bg`) |
| 2 | **Dải tóm tắt tháng này** (12 cột, nền mực ấm): Nạp Ví · Bán gói · Token AI chữ · Dung lượng R2 | — | Giấy |
| 3 | **Sự cố 24 giờ** (12 cột): 6 ô có icon + chip (Ổn/Có lỗi); ô bằng 0 mờ | — | Cam nhạt (`--zone-tint`) |
| 4 | **Studio sắp hết hạn mức** (7 cột): ô có thanh tiến độ thật (đã dùng/hạn mức) + số ngày còn | **Giao dịch gần đây** (5 cột): 6 dòng, số tiền và ngày căn phải | Cam nhạt |

Không đổi nội dung so với plan 26 §6, chỉ đổi cách xếp và bề mặt. Giao dịch gần đây là khối mới.

## 4. Primitive (mở rộng theo OCP trong `src/shared/ui/`)

| Primitive | Cách làm | Dùng ở |
|---|---|---|
| `Card` thêm `surface?: 'paper' \| 'tint' \| 'ink'` (mặc định `paper`) | Prop mới, mặc định giữ nguyên mọi chỗ đang dùng. `ink` = nền mực ấm, chữ sáng; `tint` = nền cam nhạt | Dải tóm tắt, vùng nền |
| `SummaryBand` (mới, `dashboard/`) | Ghép `Card surface="ink"` + 2–4 mục `{icon, label, value, sub?}`, vạch chia giữa mục, xuống 2×2 ở màn hẹp | Dải tóm tắt |
| `KpiCard` thêm `icon?` và `status?: {label, tone}` | Prop mới. Đã có `bar` (thanh tiến độ) — chỉ truyền khi có mẫu số thật | Ô sự cố, ô hạn mức |
| `HeroChartPanel` (mới) | `Panel` + số chính cỡ `text-4xl` tabular-nums + nhãn kỳ + `SegTabs` chọn kỳ (chỉ khi API hỗ trợ) + biểu đồ con (`StatBarChart` xếp chồng / `StatLineChart`) | Doanh thu theo tháng; sau dùng cho Producer |
| `ActivityList` (mới) | Danh sách `{icon, tone, title, sub, amount?, date}`; số và ngày căn phải, `tabular-nums`; dòng cuối "Xem tất cả" | Giao dịch gần đây; sau dùng cho audit, thông báo |
| Token `--surface-ink`, `--surface-ink-text`, `--zone-tint` | Thêm vào `studio-tokens.css` và token Admin (DESIGN_RULES §1.6), có bản tối | Mọi primitive trên |

Màu `ink` là nâu mực ấm (gợi ý `#3B2F28`, chữ `#FAF7F2`, độ tương phản ≥ 7:1), không đen lạnh, không gradient. Icon Lucide `w-4`; số trong dải tóm tắt cỡ `text-2xl`.

## 4a. Điều hướng Admin

- **Thanh icon (rail) 64px**, nền mực ấm: 6 nhóm (Tổng quan, Người dùng & Studio, Kinh doanh, AI, Hệ thống, Giám sát). Icon Lucide `w-4`, nhãn hiện khi rê chuột hoặc focus, có `aria-label`. Nhóm đang mở nền cam.
- **Header tab** dính ở đầu vùng nội dung: tên nhóm + các màn của nhóm thành tab ngang; tab đang mở chữ đậm, gạch dưới cam. Nhóm chỉ có một màn (Tổng quan) thì ẩn header tab. Không còn cột sidebar thứ hai, nội dung rộng hơn 208px.
- **Màn hẹp (< 860px):** rail thành thanh dưới đáy (60px, chạm ≥ 44px); header tab cuộn ngang, tab đang mở tự cuộn vào khung, bỏ tên nhóm.
- FE: `Sidebar variant="rail"` (OCP) + dùng lại `Tabs`/`SegTabs` cho header tab; không đổi sidebar của các vai khác ở bước này.

## 5. Khối ↔ API

| Khối | API | Trạng thái |
|---|---|---|
| Doanh thu theo tháng | `GET /api/platform/payments/monthly?months=12` | Có (BE `df81472b`) |
| Việc chờ bạn | `GET /api/admin/system-health` | Có; tín hiệu mới của ADM-06/ADM-19 đã vào BE `df81472b` |
| Dải: Nạp Ví, Bán gói | `GET /api/platform/payments?from=&to=` (phần KPI của kỳ) | Có (BE `df81472b`) |
| Dải: Token AI chữ + USD | `GET /api/admin/ai-usage` | Có |
| Dải: Dung lượng R2 | `GET /api/admin/storage/usage` (bản đo R2 thật) | Có (BE `df81472b`) |
| Sự cố 24 giờ | `GET /api/admin/system-health` | Có |
| Studio sắp hết hạn mức | `GET /api/admin/system-stats` → `forecasts` | Có |
| Giao dịch gần đây | `GET /api/platform/payments?pageIndex=1&pageSize=6` | Có; FE cần xác nhận thứ tự mới nhất trước |
| Chip "Ổn/Có lỗi" của ô sự cố | Suy từ số đếm (> 0 = Có lỗi) | Không cần API mới |

Không khối nào hiện số mà API chưa trả. Khi API chưa có, khối hiện trạng thái lỗi/rỗng một dòng, không số giả.

## 5a. Các màn Admin khác (mockup có đủ 18 màn)

Cùng một khuôn: **tiêu đề → khối chính (biểu đồ hoặc bảng chính) → dải tóm tắt nền mực → vùng nền cam nhạt chứa bảng/danh sách chi tiết**. Màn cấu hình (Email, Chính sách) chỉ có form, không ép dải tóm tắt.

| Màn | Khối chính | Dải tóm tắt | Vùng chi tiết | Số cần API mới |
|---|---|---|---|---|
| Người dùng | Bảng lọc | Tổng · Chủ Studio · Chưa xác minh · Đang khoá | — | **Đếm theo trạng thái** (list hiện chỉ trả tổng trang) |
| Chi tiết người dùng | Kho tài nguyên + bảng chia theo Studio | Ví: số dư · đã nạp · đã chi gói · đã mua chương | Giao dịch Ví, audit | **Tổng Ví theo loại** (ADM-06 chỉ trả số dư + 10 giao dịch) |
| Studio | Bảng có thanh hạn mức | Đang hoạt động · Gần hết · Dung lượng đã cấp · Token tháng | — | **Đếm Studio theo mức dùng, tổng đã cấp** |
| Chi tiết Studio | Bảng hạn mức chỉ đọc | Doanh thu chương · Token · Dung lượng tháng | Thành viên | Doanh thu chương lấy từ studio-revenue lọc Studio; còn lại có |
| Gói Studio | Lượt mua theo gói (30 ngày) | Doanh thu gói · Studio mới | Bảng gói mở / gói thêm | Lượt mua theo gói: **cần thêm** (gom từ sổ giao dịch theo gói) |
| Giao dịch | Tiền vào theo ngày + cơ cấu | Nạp Ví · Bán gói · Doanh thu chương | Đối soát SePay, sổ giao dịch | Có (ADM-04, ADM-19) |
| Doanh thu Studio | Bảng có thanh doanh thu | Doanh thu chương · Lượt mua · Số Studio | — | Có (ADM-15) |
| Tài khoản ngân hàng | Dải tài khoản | — | Lịch sử đổi tài khoản | Lịch sử đổi lấy từ audit lọc hành động |
| API | Bảng cấu hình | Gemini · OpenAI · chức năng có tuyến | — | Có |
| Tuyến và dự phòng | Bảng chọn tuyến | — | — | Có |
| Báo cáo AI | Token chữ theo ngày | Chi phí · gọi dự phòng | Ký tự dịch, token theo Studio | Có (ai-usage) |
| Email | Form SMTP | Đã gửi · Lỗi 24 giờ | Mẫu email | Đếm 24 giờ lấy từ nhật ký email |
| Chính sách mặc định | Form | — | — | Có |
| Lưu trữ R2 | Dải bucket + cơ cấu | (khối chính là dải) | Bảng theo Studio | Có (ADM-18) |
| Tình trạng hệ thống | Phụ thuộc + tín hiệu | — | — | Có |
| Nhật ký email, Audit | Bảng/danh sách lọc | — | — | Có |

Số đánh **cần thêm** chưa có API thì khối đó không hiện số đến khi BE bổ sung; không dùng số đếm trên trang hiện tại thay cho tổng.

## 6. Task

| ID | Repo | Việc | Phụ thuộc |
|---|---|---|---|
| UIH-01 | FE | Token `surface-ink`, `zone-tint` (sáng + tối); `Card.surface` | — |
| UIH-02 | FE | `SummaryBand`, `HeroChartPanel`, `ActivityList`; `KpiCard.icon` + `status`; `Sidebar variant="rail"` + header tab (§4a); test primitive | UIH-01 |
| UIH-03 | FE | Dashboard Admin xếp theo §3 | UIH-02, TASK-76.13 |
| UIH-03b | FE+BE | 17 màn Admin còn lại theo §5a; BE thêm các số đánh "cần thêm" | UIH-02, các task ADM của từng màn |
| UIH-04 | FE | Áp cho Producer (bước 2, §7) | UIH-03 được duyệt |
| UIH-05 | FE | Áp cho contributor (bước 3, §7) | UIH-04 |

Map backlog: DRAFT-9 → task cha khi duyệt; UIH-01..05 thành subtask. UIH-03 làm chung lượt với ADM-13 (TASK-76.13) để không dựng dashboard hai lần.

## 7. Áp dần cho vai khác (sau khi Admin được duyệt)

- **Producer — Tổng quan Studio:** khối chính = tiến độ chương theo giai đoạn (đã có `StageStackBar`); dải tóm tắt = chương đang làm, chờ duyệt, quá hạn, kho Studio (số thật từ API overview hiện có); hoạt động gần đây = nộp/duyệt mới nhất.
- **Contributor — My Work:** khối chính = việc đang giao có hạn gần nhất; dải tóm tắt = việc mở, chờ duyệt, bị trả lại; hoạt động gần đây = phản hồi mới.
- Trước khi làm mỗi vai: liệt kê số nào có API, số nào cần thêm, như §5.

## 7a. Producer (UIH-04)

> Minh hoạ: `layout-html/producer-dashboard-plan27.html` (dữ liệu giả). Đo trên FE `trungkien` `35ade039`.
> Không đụng màn contributor (TASK-77) và `ContributorStudioOverview`.

### 7a.1. Tổng quan Studio (`ProducerStudioOverview.tsx`)

Hiện tại: tiêu đề + câu "bạn có N việc" → `NeedsYouPanel` → panel rủi ro → nhãn phạm vi + 4 `KpiCard` → panel tình trạng (`StageStackBar`) → panel "quá hạn theo bộ truyện" (`HBarList`, chuỗi vi/en ghi cứng) → `StudioDashboardTables` → thư viện bộ truyện. Bảy khối trắng cùng cỡ xếp dọc.

| Hàng | Khối chính | Khối phụ | Nền | Nguồn dữ liệu |
|---|---|---|---|---|
| 0 | Tiêu đề "Chào {tên}" + nút "Bộ truyện mới" | — | Giấy | Bỏ câu mô tả dưới tiêu đề (§9a plan 26); số việc nằm ở chip của "Việc chờ bạn" |
| 1 | **Tiến độ sản xuất** (8 cột): số chính = chương đang làm, dòng phụ tiền kỳ/sản xuất/hậu kỳ, `PhaseBar`, rồi `StageStackBar` từng bộ + `StageLegend`; ghi chú "chương nhiều sửa nhất" | **Việc chờ bạn** (4 cột): `NeedsYouPanel` hiện tại; Studio yên thì dải xanh một dòng | Giấy | `series/{id}/chapters`, `series/{id}/progress`, `assignments/series/{id}/review-stats`, `task-grid` (đã gọi) |
| 2 | **Dải tóm tắt nền mực** (`SummaryBand`): Việc quá hạn (+ yêu cầu sửa quá hạn) · Chờ duyệt · Chương sắp đến hạn (+ chưa đặt hạn) · Doanh thu chương tháng này. Mỗi ô mở màn tương ứng (bảng việc lọc, lịch, doanh thu) | — | Giấy | 3 ô đầu: `computeAttentionKpis` (đang có). Ô doanh thu: `GET /workspaces/{id}/studio-sales` (gom tháng hiện tại) |
| 3 | **Bộ truyện cần chú ý** (7 cột): danh sách rủi ro hiện tại | **Kho Studio** (5 cột): `StudioUsageChips` (dung lượng, token AI, ký tự dịch) có thanh khi có hạn mức thật | Cam nhạt (`--studio-zone-tint`) | `buildStudioSeriesRisks`; `GET /workspaces/{id}/usage` |
| 4 | `StudioDashboardTables` (tab Chương / Thành viên / Lượt mua) giữ nguyên | — | Giấy | Có |
| 5 | Thư viện bộ truyện giữ nguyên, bỏ chip kho ở đầu mục (đã lên hàng 3) | — | Giấy | Có |

Bỏ: nhãn phạm vi `overviewScope.producerStudio` trên hàng KPI, 4 `KpiCard` rời (thành dải), panel "Việc quá hạn theo bộ truyện" (trùng số việc quá hạn trong "Bộ truyện cần chú ý").
Không thêm: hoạt động gần đây. Studio chưa có API dòng hoạt động (nộp/duyệt) theo Studio; thông báo cá nhân không thay được. **Cần thêm** `GET /workspaces/{id}/activity` nếu Kiên muốn khối này.

Primitive (OCP, chỉ thêm prop tuỳ chọn):
- `SummaryBandItem.onActivate?` — có thì ô thành nút mở màn khác (không `aria-pressed`, khác `onSelect` là lọc tại chỗ).
- `Panel.headline?` + `headlineNote?` — số chính cỡ lớn `tabular-nums` ngay dưới thanh tiêu đề (thay `HeroChartPanel` dự kiến ở §4; Admin đang tự dựng bằng `AdminCard`).
- Token `--studio-zone-tint` (sáng + tối) cho vùng cam nhạt; dùng qua `Panel`/`section`, không ghi màu cứng.

### 7a.2. Các màn Producer khác

> Cập nhật 2026-12-10 (Kiên yêu cầu): dải tóm tắt Producer dùng `SummaryBand variant='tinted'`, mỗi ô một thẻ nền nhạt theo màu ngữ nghĩa (rose trễ, amber chờ duyệt, cam sắp hạn, xanh lam đang làm, ngọc doanh thu/đã xuất bản) thay khối nền mực nâu. Dải mực (`ink`, mặc định) giữ nguyên cho màn contributor.
> Đã làm: Tổng quan Studio (thêm biểu đồ cột chồng "Chương theo bộ truyện" đang sản xuất/đã xuất bản, theo bộ lọc bộ truyện của trang), Tổng quan bộ truyện, Nhân sự, Doanh thu Studio. Còn lại: Lịch phát hành, Đội bộ truyện, Doanh thu bộ truyện.

| Màn | Hiện tại | Khối chính | Dải tóm tắt (nền mực) | Vùng chi tiết | Số cần API mới |
|---|---|---|---|---|---|
| Tổng quan bộ truyện (`SeriesOverviewView`) | 6 `KpiCard` + 9 `Panel` | Chương theo giai đoạn (`ChapterPhaseTabs`) | Chương đang làm · chờ duyệt · quá hạn · lượt đọc | Rủi ro, Bible gate, tiến độ thành viên | Không |
| Sản xuất chương (`ChapterProductionView`) | Tab tiền kỳ/sản xuất/hậu kỳ | Lưới việc của tab đang mở | Không (màn làm việc, giữ mật độ) | — | Không |
| Lịch phát hành (`StudioScheduleView`) | Gantt + 3 panel | Gantt | Chương trễ · sắp đến hạn · chưa đặt hạn | Danh sách trễ | Không |
| Thành viên Studio (`StudioMembersView`) | 4 `KpiCard` + bảng | Bảng thành viên | Thành viên · lời mời chờ · việc mở · quá hạn (thay 4 KpiCard) | — | Không |
| Đội bộ truyện (`SeriesCrewView`) | 2 panel | Bảng vai theo bộ | — | — | Không |
| Doanh thu Studio (`StudioRevenueView`) | 4 `KpiCard` + biểu đồ cột | `StatBarChart` doanh thu tháng, số tổng tháng làm headline | Lượt mua · doanh thu chương · độc giả · theo ngôn ngữ | Bảng theo bộ truyện | Không |
| Doanh thu bộ truyện (`SeriesRevenueView`) | Bảng chương | Bảng chương có thanh trong ô | Doanh thu · lượt đọc · độc giả | — | Không |
| Cài đặt Studio / bộ truyện | Form | Form (không ép dải) | — | — | Không |

## 8. Kiểm tra

- Mỗi khối đối chiếu plan 26 §4 (Hallmark) và §9a (chống AI slop).
- Ảnh 1440 và 390, sáng và tối; dải tóm tắt xuống 2×2 không tràn.
- Màn hẹp (< 640px): biểu đồ tháng chỉ hiện 6 tháng gần nhất, chữ trục giữ `text-xs` (mockup thu nhỏ SVG nên chữ trục quá bé, không theo).
- Tương phản chữ trên `ink` và `tint` đạt AA.
- `npm run typecheck`, `i18n:check`, test primitive xanh.

## 9. Changelog

| Ngày | Thay đổi |
|---|---|
| 2026-12-10 | Tạo plan từ ảnh tham khảo của Kiên; mockup dashboard Admin |
| 2026-12-10 | Mockup đủ 18 màn Admin; thêm §5a khuôn từng màn và số cần API mới; thêm UIH-03b |
| 2026-12-10 | Sidebar tối giản: rail icon + side tab theo nhóm (§4a); sửa tràn bảng/biểu đồ ở 375–1440; biểu đồ tháng 6 cột trên màn hẹp |
| 2026-12-10 | Đổi side tab thành header tab dính đầu trang (§4a) |
| 2026-12-10 | Thêm §7a Producer: thứ bậc Tổng quan Studio, nguồn API từng khối, khuôn các màn Producer khác; mockup `layout-html/producer-dashboard-plan27.html` |
| 2026-12-10 | Producer: dải tóm tắt đổi sang thẻ màu ngữ nghĩa (`variant='tinted'`); biểu đồ chương theo bộ truyện; làm xong Tổng quan bộ truyện, Nhân sự, Doanh thu Studio |
| 2026-12-11 | Thêm mockup `/my-work` (27_MY_WORK_MOCKUP.html) và trỏ tới báo cáo kiểm màn người đóng góp |
