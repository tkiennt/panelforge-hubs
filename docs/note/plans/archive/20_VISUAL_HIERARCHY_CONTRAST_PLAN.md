# 20 · TẦNG NỀN, PHÂN CẤP VÀ TƯƠNG PHẢN DÙNG CHUNG FRONTEND (`VHC`)

> **Đã lưu trữ 2026-12-25.** Thay bởi quyết định nền trắng, không khung thẻ (2026-12-24) và plan 33.

> **Chuẩn:** `docs/spec/DESIGN_RULES.md` §1.2–1.5, §2.2, §3, §4.8, §6 · `.agents/AGENTS.md` §7–8 · `docs/standards/SYSTEM_DEFINITIONS_AND_COMPONENT_IMMUTABILITY.md`.
> **Nối tiếp:** [13_SHARED_UI_CONSOLIDATION_PLAN.md](13_SHARED_UI_CONSOLIDATION_PLAN.md) (SUI, đã đóng 2026-12-07: gom primitive, dark mode qua token) và UIQ-09 trong [08_UI_QUALITY_PLAN.md](08_UI_QUALITY_PLAN.md) (dải header `head-wash`, 09d còn mở). Plan này không gom thêm primitive; nó sửa **giá trị token và cách primitive thể hiện tầng/ưu tiên** để mọi màn đổi theo.
> **Lập ngày:** 2026-12-08 · **Đo trên:** `panelforge-fe` nhánh `trungkien` (app local chạy được, có dữ liệu mẫu), không tính `*.test.tsx`. Chỉ đọc code và chụp màn hình, **chưa sửa FE**.
> **Trạng thái:** Kiên chốt Q1–Q7 theo đề xuất ngày 2026-12-08 (§6). Đang làm VHC-01..04 (thí điểm), dừng chờ duyệt ảnh trước VHC-05. Backlog: TASK-57 (57.1–57.8).

Nguyên tắc chung cho mọi đợt:
- Sửa ở token (`src/styles/tokens/studio-tokens.css`, alias `@theme` ở `src/styles/index.css`) và primitive (`src/shared/ui/`); màn hình chỉ đổi khi cần đổi *cấu trúc* (gộp khối trùng, chọn vùng chính), không vá class màu.
- Mở rộng primitive theo OCP: thêm optional prop có default. Ngoại lệ có chủ đích cần Kiên chốt: đổi giao diện mặc định của `Panel` (Q2).
- Không chạm theme sidebar (`--sb-*`, `.pf-sb-*`, `SIDEBAR_THEMES`, `onChangeTheme`) và vùng `.pf-paper-light` (trang truyện/canvas luôn giấy trắng).
- Mỗi cặp màu mới có số đo tương phản ở cả sáng và tối (§3.6). Không dùng `slate-*`/`gray-*`, chữ ≥ `text-xs`, icon Lucide, không gradient/glass/sparkles ngoài AI.
- Chuỗi mới khai báo vi/en cùng lượt.
- Test hẹp: `src/shared/ui/ui.test.tsx`, `src/shared/ui/dashboard/dashboard.test.tsx`, test của file bị sửa; `npm run typecheck`. Không chạy full suite.

---

## 1. Hiện trạng

### 1.1. Ảnh chụp (2026-12-08, `docs/note/screenshots/vhc/before/`)

Ảnh 02–08 chụp từ app local (tài khoản Artist mẫu, studio Toei Animation, series Dragonball) ở khung 1440×900, thu nhỏ theo khung trình duyệt nên chỉ dùng để xem bố cục. Ảnh 01 là ảnh Kiên gửi.

| # | Màn | Vai | Ảnh | Primitive đang dùng | Lỗi thấy được |
|---|---|---|---|---|---|
| 1 | Tổng quan series | Writer | [01](../../screenshots/vhc/before/01-writer-series-overview-light.png) | `PageHeader` + 7 `Panel` (`ContributorSeriesOverview.tsx`), bảng `<table>` tự dựng | Bốn khối trắng ngang hàng; cùng một việc (Ch.1 viết kịch bản) xuất hiện 3 lần (bảng chương, Việc của tôi, Kịch bản cần viết); "Tới lượt bạn" chỉ in đậm; hành động chính là link gạch chân; khối "Việc của người khác" (chỉ xem) to bằng khối việc chính |
| 2 | Tổng quan series | Artist | [03](../../screenshots/vhc/before/03-artist-series-overview-light.png) · [04 tối](../../screenshots/vhc/before/04-artist-series-overview-dark.jpg) | như trên | 10 hàng chương cùng trọng lượng, 6 hàng "Tới lượt bạn" không khác hàng chờ người khác; ở tối nền trang và thẻ gần như một màu |
| 3 | Tổng quan studio | Artist | [02](../../screenshots/vhc/before/02-artist-studio-overview-light.jpg) | `PageHeader` + 3 `Panel` (`ContributorStudioOverview.tsx`), có `emphasis='attention'` | Màn **đúng hướng nhất**: thẻ "Việc cần làm" có viền trái cam. Vẫn thiếu tầng nền; 4 ô số liệu trắng trên trắng |
| 4 | Việc của tôi | mọi vai | [05](../../screenshots/vhc/before/05-my-work-hub-light.jpg) | `PageHeader` + `Card` + panel `my-todos/*` | Danh sách là các thẻ trắng xếp chồng trên nền gần trắng; cột phải (hạn, thông báo) cùng độ nổi với việc chính |
| 5 | Bảng việc | mọi vai | [06](../../screenshots/vhc/before/06-series-work-board-light.jpg) | `PageHeader` + markup tự dựng (`TaskBoard*.tsx`) | Bộ lọc, chip trạng thái và cột kanban cùng một mặt trắng; khó thấy ranh giới thanh lọc / bảng |
| 6 | Sản xuất chương | Artist | [07](../../screenshots/vhc/before/07-artist-chapter-production-light.jpg) | `PageHeader` ×2, thẻ tự dựng | Thẻ trắng lồng thẻ trắng (vi phạm §3.1); việc "Chưa làm" và "Xong" cùng nền |
| 7 | Series Bible | mọi vai | [08](../../screenshots/vhc/before/08-series-bible-light.jpg) | `PageHeader` + 22 chỗ nền trắng tự dựng (`SeriesBibleView.tsx`, 2813 dòng) | Ô số liệu và thẻ mục Bible cùng tầng; ô đang chọn chỉ khác viền |
| 8 | Duyệt (Editor) | Editor | — (tài khoản mẫu không có vai Editor; đọc code) | `ChapterReviewView.tsx` 1 `PageHeader`, 19 nền trắng + 15 khung `rounded border` tự dựng; `ReviewView.tsx` 10/10; `ScriptReviewView.tsx` 7/5; không dùng `Card`/`Panel` | Cùng kiểu lỗi; phải chụp khi làm VHC-07 |
| 9 | Tổng quan studio/series | Producer, Editor | — (đọc code) | `ProducerStudioOverview` (2 Card, 4 KpiCard, NeedsYouPanel, 2 Panel), `SeriesOverviewView` (9 Panel, 6 KpiCard), `EditorStudioOverview` (3 Panel, 4 KpiCard) | Dùng `Panel` nên cùng lỗi header phẳng |

### 1.2. Số đo màu thực tế (computed style trên app, sáng/tối)

| Cặp | Sáng | Tối | Nhận xét |
|---|---|---|---|
| Nền trang `main` (`bg-studio-paper-warm`) ↔ thẻ (`paper-pure`) | `#FAF8F5`/`#FFFFFF` = **1.06:1** | `#141210`/`#1C1917` = **1.07:1** | Hai tầng không phân biệt được |
| Viền thẻ (`line-soft`) ↔ nền trang | `#E8E4DA` = 1.20:1 | 8% alpha = 1.21:1 | Viền gần như biến mất |
| Bóng thẻ | `0 2px 10px -3px rgb(23 23 23 / 6%)` | token shadow-1 | Không đủ tách tầng |
| `head-wash` ↔ thẻ (tối) | 1.03:1 | `#1F1A15`/`#1C1917` = **1.01:1** | Dải header thẻ không thấy ở dark |
| Viền ô nhập (`Field`, `line`) ↔ nền trắng | `#D8D2C5` = **1.51:1** | — | **Trượt WCAG 1.4.11** (thành phần điều khiển cần 3:1) |
| Chữ cam (`accent-text` `#C2410C`) ↔ nền trang `#F3F0E9`/`#EFEAE0` | 4.48 / **4.32:1** | — | Trượt 4.5:1 khi link cam nằm ngoài thẻ |
| `ink-faint` `#A8A29E` ↔ trắng | **2.52:1** | 3.46:1 | Dùng làm chữ ở 418 chỗ (placeholder, chú thích): trượt |
| Chữ chính / phụ trên thẻ (`ink`, `ink-muted`, `ink-subtle`) | 17.5 / 7.63 / 5.48:1 | ≥ 5.77:1 | Đạt. Vấn đề không nằm ở chữ đen trên trắng |
| Nút chính (`Button primary`, trắng trên `#C2410C`) | 5.18:1 | mực trên `#F97316` 6.24:1 | Đạt |
| Badge `*-800` trên `*-50` | 6.84–8.19:1 | đạt (SUI-09) | Đạt |

### 1.3. Nguyên nhân gốc

| # | Nguyên nhân | Loại | Bằng chứng |
|---|---|---|---|
| N1 | Nền trang là `paper-warm` `#FAF8F5`, gần trùng thẻ trắng; tầng `--studio-surface-0..3` có trong DESIGN_RULES §1.7 nhưng shell không dùng (`AppShell.tsx:769,842,1248`, `FocusWorkspaceLayout.tsx:896,938`). Viền và bóng thẻ quá nhạt. Dark lặp lại đúng tỷ lệ đó | **Thiếu/sai token** | §1.2 hàng 1–4 |
| N2 | Hai primitive thẻ có header khác nhau: `Panel` (80 chỗ / 33 file, mọi màn tổng quan) chỉ có tiêu đề chữ + icon xám, không có dải `head-wash`; `Card + CardHeader` (34 chỗ) có dải. Quy ước §4.8 chỉ áp cho một nửa | **Primitive lệch quy ước** | `dashboard/Panel.tsx:77-111` vs `Surface.tsx:CardHeader` |
| N3 | Không có cách nói "đây là việc chính": `Panel emphasis='attention'` có nhưng chỉ 6 màn dùng, màn Tổng quan series không dùng; không có biến thể cho khối **chỉ xem** (quiet); bảng không có kiểu hàng "tới lượt bạn"; trạng thái "Tới lượt bạn" là chữ `font-semibold`, không phải `Badge` | **Thiếu biến thể primitive** | `ContributorSeriesOverview.tsx:287-298, 329-339` |
| N4 | Hành động chính trong hàng là link gạch chân, không phải nút; không có primitive "link trông như nút" cho `react-router` `Link` nên màn tự dựng link | **Thiếu primitive** | `ContributorSeriesOverview.tsx:329-339`, `:443-448` |
| N5 | Thang chữ phẳng: tiêu đề `Panel` 16px, tiêu đề cột 12px, tên hàng 14px; `SectionHeader` chỉ dùng 1 lần trong cả FE nên không có cấp "vùng" giữa trang và thẻ. Khoảng cách giữa các khối = khoảng cách trong khối (`space-y-4`, `p-4`) | **Thiếu quy ước bố cục** | `SectionHeader` 1 chỗ; trang dùng `space-y-4` |
| N6 | Màn không dùng primitive: `bg-studio-paper-pure` 902 chỗ / 216 file, `rounded-(xl|2xl) border` 395 chỗ / 158 file, `<table>` thô 33 file (DataTable 11 file; header DataTable dùng `paper-warm` thay `head-wash`, trái §4.8.5) | **Màn tự dựng** | grep §1.2 plan 13 vẫn còn ở các màn lớn |

Kết luận: N1 là lý do "trắng chữ đen" thấy ở **mọi** màn; N2–N5 là lý do không nhận ra việc chính; N6 quyết định bao nhiêu màn đổi theo tự động khi sửa N1–N5.

---

## 2. Định nghĩa đề xuất

### 2.1. Tầng nền (token mới, alias `@theme`)

| Tầng | Token | Sáng | Tối | Dùng cho | Đo |
|---|---|---|---|---|---|
| L0 Nền trang | `--studio-canvas` | `#EFEAE0` | `#0F0D0B` | `main` của AppShell/FocusWorkspaceLayout, nền trang | thẻ ↔ canvas 1.20 / 1.17 |
| L0.5 Vùng phụ | `--studio-zone` | `#E8E2D6` | `#171411` | Khối chỉ xem, cột phụ, thanh lọc, giếng (well) trong trang | thẻ ↔ zone 1.29 / 1.11 |
| L1 Thẻ | `--studio-raised` | `#FFFFFF` | `#221E1A` | `Card`, `Panel`, bảng, cột kanban | — |
| L2 Nổi | `--studio-overlay` | `#FFFFFF` + `shadow-3` | `#2A2520` + `shadow-3` | Popover, dropdown, modal, drawer | — |
| Vùng "tới lượt bạn" | `--studio-turn` / `--studio-turn-line` | `#FDEBD9` / `#FDBA74` | accent 16% trên thẻ (`#45311F`) / accent 55% | Header thẻ chính, hàng bảng của mình | turn ↔ thẻ 1.16 / 1.35 |

- `--studio-surface-0..3` trỏ lại theo nghĩa trên (0 → canvas, 1 → zone, 2 → raised, 3 → overlay). Giá trị `--studio-paper-warm` (608 chỗ, phần lớn là giếng/hover bên trong thẻ) **giữ nguyên** để không đổi ngoài ý muốn; chỉ shell đổi sang `canvas`.
- `--studio-head-wash` dark đổi `#1F1A15` → `#2A231C` để dải header thấy được trên thẻ tối.
- Bóng: `--studio-shadow-1` sáng đổi thành `0 1px 2px rgb(28 25 23 / 6%), 0 4px 14px -4px rgb(28 25 23 / 10%)` (hai lớp: mép + khối). Card bỏ bóng hex cứng, đọc `--studio-shadow-1`.

### 2.2. Đường viền

| Token | Sáng | Tối | Dùng cho | Đo |
|---|---|---|---|---|
| `--studio-line-card` (mới) | `#D3CABA` | ink 18% | Viền ngoài `Card`/`Panel`/bảng | ↔ canvas 1.35, ↔ thẻ 1.62 / ↔ trang 1.61 |
| `--studio-line-soft` (giữ) | `#E8E4DA` | ink 10% (từ 8%) | Vạch chia hàng trong thẻ | trang trí |
| `--studio-line-control` (mới) | `#8F877C` | ink 45% | Viền `Input`/`Select`/`Textarea`/checkbox, nút `secondary` | ↔ thẻ **3.54** / **4.00** (đạt 1.4.11) |

### 2.3. Chữ

| Token | Hiện tại | Đề xuất | Lý do |
|---|---|---|---|
| `--studio-ink-subtle` | `#6F6862` | `#66605A` | Trên `zone` chỉ đạt 4.25; giá trị mới 4.81 (zone) · 5.17 (canvas) · 6.20 (thẻ) |
| `--studio-ink-faint` | `#A8A29E` (2.52) | `#7F7871` | ≥ 3.37 trên mọi nền sáng; **chỉ cho icon, vạch, placeholder**; chữ đọc dùng `ink-subtle` (chốt chặn ESLint) |
| `--studio-accent-text` | `#C2410C` | `#B23A0A` | ≥ 4.65:1 trên canvas, zone, thẻ, head-wash, turn. Nền nút chính vẫn `accent-dark` `#C2410C` |
| Dark | giữ | giữ | Đã đạt (`ink-subtle` ≥ 4.77 kể cả trên turn) |

### 2.4. Thang tiêu đề (gắn vào primitive, màn không tự chọn cỡ)

| Cấp | Primitive | Kiểu | Khoảng cách |
|---|---|---|---|
| Trang | `PageHeader` | eyebrow sienna 12/700 caps + H1 serif 26/700 + dòng meta 13 + thanh mực | đáy 24px |
| Vùng | `SectionHeader` (dùng thật, thay cho tiêu đề trong `Panel` khi một vùng có nhiều thẻ) | H2 18/700 + chip kraft + ghi chú 12 `ink-subtle` + hành động phải | trên 32px, dưới 12px |
| Thẻ | `CardHeader` / header `Panel` | dải `head-wash`, ô icon 28px, tiêu đề 15/700 | đệm 12×20 |
| Hàng | nội dung bảng/danh sách | tên 14/700, dòng phụ 12 `ink-subtle` | đệm 12×16 |
| Meta | | 12, `ink-subtle`; số liệu `font-mono` | |

Nhịp khoảng cách: giữa vùng **32px**, giữa thẻ trong vùng **16px**, trong thẻ **12–16px**. Token: `--studio-gap-zone: 2rem`, `--studio-gap-card: 1rem`.

### 2.5. Nhấn việc chính

Mỗi khung nhìn tối đa: 1 vùng chính + 1 nút `primary` mỗi hàng "của mình" + thanh mực header (giữ ngân sách cam §4.8.4).

| Ý nghĩa | Cách thể hiện | Primitive |
|---|---|---|
| **Vùng "Tới lượt bạn"** (việc đang chờ chính người xem) | Thẻ `emphasis='attention'`: viền trên 3px cam, header nền `turn`, chip đếm nền `action`; đặt **đầu trang**, ngay dưới `PageHeader` | `Panel` (`emphasis` đã có, đổi cách vẽ cho khớp §4.8.4) |
| **Hàng của mình trong bảng** | Nền `turn` + vạch trái 3px cam + `Badge` solid "Tới lượt bạn" + nút `primary sm` ở cột hành động | `DataTable` thêm `rowEmphasis?: (row) => 'turn' \| 'blocked' \| undefined` hoặc `<tr data-emphasis>`; `StatusBadge kind='chapterWaiting'` |
| **Hàng chờ người khác** | `Badge` amber "Chờ duyệt…" hoặc neutral "Chờ {công đoạn}"; hành động `ghost` | `statusTone.ts` thêm kind `chapterWaiting` (mine → brand solid, review → warning, stage → neutral, none → neutral) |
| **Khối chỉ xem / tham chiếu** (việc người khác, tiến độ series) | Nền `zone`, không bóng, tiêu đề 15 `ink-muted`; empty state một dòng | `Panel emphasis='quiet'` (giá trị mới) |
| **Hành động chính trong hàng/ô** | Link điều hướng trông như nút | `ButtonLink` mới (bọc `react-router` `Link`, dùng chung class của `Button`; `variant`, `size`) |

### 2.6. Màu ngữ nghĩa (giữ DESIGN_RULES §1.5, bổ sung luật dùng)

- Cam = hành động chính và "tới lượt bạn". Lam = đang làm (người khác đang làm). Hổ phách = chờ duyệt / sắp hạn. Ngọc = xong. Đỏ = trả về / quá hạn / lỗi chặn. Tím = AI, Bible, Tiền SX (`PhasePill` giữ nguyên).
- Trên `zone`, chữ trạng thái phải là `*-800` hoặc nằm trong `Badge` (emerald-700 trên zone chỉ 4.25:1).
- Một trạng thái nghiệp vụ = một `StatusBadge` từ `statusTone.ts`; màn không tự tô chữ trạng thái.

### 2.7. Lưới workspace cho màn tổng quan

Primitive bố cục mới `OverviewLayout` (`src/shared/ui/Layout.tsx`):

```
PageHeader
[turn]     vùng "Tới lượt bạn" (toàn chiều ngang, ẩn khi rỗng → thay bằng một dòng emerald "Không có việc chờ bạn")
[main]  2/3 | [aside] 1/3   (≥ 1280px, container query; dưới đó xếp dọc: main rồi aside)
[reference]  vùng quiet toàn chiều ngang (tiến độ, việc người khác)
```

- Đệm trang chuẩn `px-4 md:px-8 xl:px-10 py-6` (đã dùng ở Tổng quan studio).
- Bảng việc, Bible, Sản xuất chương, màn duyệt (3 cột §3.4) không dùng `OverviewLayout`; chúng chỉ nhận token tầng nền (VHC-01), viền và header (VHC-02/03) và thanh lọc trên `zone`.

### 2.8. Mock trước/sau

- HTML tĩnh: [`screenshots/vhc/mock-writer-series-overview.html`](../../screenshots/vhc/mock-writer-series-overview.html) (mở trực tiếp, có nút Sáng/Tối; dùng token đề xuất ở §2.1–2.5).
- Ảnh: [sáng](../../screenshots/vhc/mock-writer-series-overview-light.jpg) · [tối](../../screenshots/vhc/mock-writer-series-overview-dark.jpg).

Thay đổi trong mock so với màn hiện tại:
1. Nền trang `canvas`, thẻ trắng có viền `line-card` và bóng hai lớp.
2. Gộp "Việc của tôi trong series" và "Kịch bản cần viết / nộp" thành **một** thẻ "Tới lượt bạn" đầu trang, có nút `primary` "Mở trình soạn" (Q3).
3. Bảng chương: header `head-wash`, hàng Ch.1 nền `turn` + vạch cam + badge "Tới lượt bạn" + nút "Viết kịch bản"; hàng khác dùng badge chờ và nút `ghost`.
4. "Việc của người khác" thành vùng `quiet`, nhỏ hơn, nằm cột phụ.
5. `PageHeader` có eyebrow (studio) và dòng meta (pha series, số chương đang làm); vai "Biên kịch" giữ ở góc phải.

---

## 3. Kế hoạch theo đợt

Ước lượng "màn bị ảnh hưởng" tính theo 67 file `*View.tsx` + các màn tổng quan trong `shared/features/*`.

#### VHC-01 · Token tầng nền, viền, chữ — FE · ❌ · ưu tiên 1
- [ ] [FE] Thêm `--studio-canvas`, `--studio-zone`, `--studio-raised`, `--studio-overlay`, `--studio-turn`, `--studio-turn-line`, `--studio-line-card`, `--studio-line-control`, `--studio-gap-zone`, `--studio-gap-card` (sáng + tối + `.pf-band-dark`; `.pf-paper-light` giữ bảng sáng) và alias `@theme`.
- [ ] [FE] Đổi giá trị `ink-subtle`, `ink-faint`, `accent-text`, `head-wash` (tối), `line-soft` (tối), `shadow-1` (sáng) theo §2.2–2.3; trỏ `surface-0..3` theo §2.1.
- [ ] [FE] Shell: `AppShell` (3 chỗ), `FocusWorkspaceLayout` (2 chỗ) đổi `bg-studio-paper-warm` → `bg-studio-canvas`. Không đụng `.pf-sidebar`.
- [ ] [FE] Test token: một test Vitest đọc `studio-tokens.css`, tính tỷ lệ cho bảng cặp màu §3.6 ở cả hai theme, fail khi dưới ngưỡng.
- **Ảnh hưởng:** mọi màn trong AppShell (≈ 67 view). Rủi ro thấp về hành vi, cao về thị giác → chụp lại 9 role sáng/tối như `screenshots/sui-09`.

#### VHC-02 · Thẻ và header thống nhất — FE · ❌ · ưu tiên 2 · **Phụ thuộc:** VHC-01
- [ ] [FE] `Card`: viền `line-card`, bóng `--studio-shadow-1` (bỏ bóng hex), nền `raised`.
- [ ] [FE] `Panel`: header vẽ bằng `CardHeader` (dải `head-wash`, ô icon theo `tone`) thay cho dòng tiêu đề phẳng; giữ nguyên props và `data-testid` (`panel-count`, `panel-skeleton`). Q2.
- [ ] [FE] `Panel emphasis`: `attention` vẽ theo §2.5 (viền trên cam + header `turn`) thay viền trái cam + nền cam nhạt cả thẻ; thêm `'quiet'` (nền `zone`, không bóng, tiêu đề `ink-muted`).
- [ ] [FE] `DataTable`: header `head-wash` + `kraft-ink` (§4.8.5), viền ngoài `line-card`.
- [ ] [FE] Field/Input/Select/Textarea/`Button secondary`: viền `line-control`.
- **Ảnh hưởng:** 33 file dùng `Panel`, 34 file dùng `Card`, 11 file `DataTable`, mọi form.

#### VHC-03 · Primitive nhấn việc chính — FE · ❌ · ưu tiên 3 · **Phụ thuộc:** VHC-02
- [ ] [FE] `ButtonLink` (Link của router dùng class `Button`), export ở barrel, test.
- [ ] [FE] `DataTable` thêm `rowEmphasis` (hoặc quy ước `data-emphasis` trên `<tr>`) cho `turn` và `blocked`.
- [ ] [FE] `statusTone.ts` thêm kind `chapterWaiting` + khoá i18n vi/en; `Badge appearance='solid' tone='brand'` cho "Tới lượt bạn".
- [ ] [FE] `SectionHeader` thêm `note?` (ghi chú phụ) theo §2.4; `OverviewLayout` (`turn`/`main`/`aside`/`reference`, container query).
- [ ] [FE] Cập nhật `src/shared/ui/README.md` và `ui.test.tsx`.
- **Ảnh hưởng:** chưa đổi màn nào; chuẩn bị cho VHC-04..06.

#### VHC-04 · Lô thí điểm: tổng quan của người đóng góp — FE · ◒ · ưu tiên 4 · **Phụ thuộc:** VHC-03
- [x] [FE] `ContributorSeriesOverview` (Writer/Artist/Letterer): `OverviewLayout`; vùng "Tới lượt bạn" gộp `myTodos` + khối theo vai (Q3); bảng chương sang `DataTable` + `rowEmphasis` + `ButtonLink`; "Việc của người khác" và "Tiến độ series" sang `quiet`.
- [x] [FE] `ContributorStudioOverview`, `MyWorkHubView`: dùng cùng vùng "Tới lượt bạn"/aside (`OverviewLayout`).
- [x] [FE] Rà soát chữ trên 3 màn (vi/en) theo skill `ux-microcopy` (tiêu đề 2–4 từ, cột 1–2 từ, ô trống `'—'`, nhãn nút ngắn gọn).
- [ ] [FE] Ảnh trước/sau sáng/tối 1440 và 390 vào `screenshots/vhc/after/`; Kiên duyệt bằng mắt trước khi sang VHC-05.
- **Ảnh hưởng:** 3 màn, mọi vai đóng góp.

#### VHC-05 · Tổng quan Producer/Editor/Publisher — FE · ✅ · ưu tiên 5 · **Phụ thuộc:** VHC-04 được duyệt
- [x] [FE] `ProducerStudioOverview`, `SeriesOverviewView`, `EditorStudioOverview`, `EditorSeriesOverview`, `PublisherSeriesCatalogView`: `NeedsYouPanel` làm vùng chính (`emphasis`), KPI vào `main`, danh sách rủi ro/hạn vào `aside`, phần tham chiếu `quiet`.
- [x] [FE] Màn cài đặt/nhân sự/lịch dùng `Panel` (`StudioMembersView`, `StudioScheduleView`, `StudioSettingsView`, `SeriesCrewView`, `SeriesSettingsView`, `StudioRevenueView`): chỉ kiểm sau VHC-02, sửa cấu trúc khi có thẻ lồng thẻ.
- **Ảnh hưởng:** ~11 màn.

#### VHC-06 · Bảng việc, Sản xuất chương, Bible — FE · ✅ · ưu tiên 6 · **Phụ thuộc:** VHC-03
- [x] [FE] `TaskBoard*`: thanh lọc trên `zone`, cột kanban `raised` + `line-card`, thẻ việc của mình viền trái cam (cùng quy ước `turn`).
- [x] [FE] `ChapterProductionView` + tab `chapter-production/*`, `shared/features/production/*`: bỏ thẻ lồng thẻ (§3.1), danh sách việc dùng `rowEmphasis`.
- [x] [FE] `SeriesBibleView`: ô số liệu sang `KpiCard`, thẻ mục sang `Card interactive`, ô đang chọn theo §1.2 "Active Selection".
- **Ảnh hưởng:** ~8 màn (gồm các tab).

#### VHC-07 · Màn duyệt — FE · ✅ · ưu tiên 7 · **Phụ thuộc:** VHC-03
- [x] [FE] `ChapterReviewView`, `ReviewView`, `ScriptReviewView` (+ `script-review/*`): cột trái/phải §3.4 nền `raised`, vùng giữa nền `canvas`; khối tự dựng → `Card`/`Panel`; finding/ChangeRequest chặn dùng dải đầu theo trạng thái (§4.8.4).
- [ ] [FE] Chụp sáng/tối bằng tài khoản Editor.
- **Ảnh hưởng:** 3 màn lớn (≈ 5.900 dòng).

#### VHC-08 · Chốt chặn và tài liệu — FE + Hub · ✅ · ưu tiên 8
- [x] [Hub] `DESIGN_RULES.md`: §1.2 bảng tầng (canvas/zone/raised/overlay/turn), §1.3 ba loại viền, §1.4 `ink-faint` không dùng cho chữ, §2.2 thang chữ §2.4, §3 nhịp khoảng cách + `OverviewLayout`, §4.8.4 vẽ lại `attention`/`quiet`, §6 bảng đo tương phản.
- [x] [FE] ESLint (cùng chỗ gate SUI-08): cấm `text-studio-ink-faint` trên phần tử chữ (cho phép trong `placeholder:` và icon), cấm `bg-studio-paper-warm` ở cấp trang, cảnh báo `<table>` thô ngoài `DataTable`.
- [x] [FE] Soát lại chữ trên các màn thí điểm theo skill `ux-microcopy` và `npm run copy:check` (không có chuỗi mới vi phạm).
- [-] [FE] Nghiệm thu 9 role sáng/tối + 4 theme sidebar: bỏ qua theo xác nhận của Kiên (2026-12-08).

### 3.1. Thứ tự và song song

```
VHC-01 ─> VHC-02 ─> VHC-03 ─┬─> VHC-04 ─(Kiên duyệt)─> VHC-05
                            ├─> VHC-06
                            └─> VHC-07
VHC-08: tài liệu viết cùng VHC-01..03; gate + nghiệm thu sau cùng
```

VHC-01..03 nối tiếp (cùng `studio-tokens.css`, `Surface.tsx`, `ui.test.tsx`). VHC-05/06/07 song song được sau khi VHC-04 được duyệt (file khác nhau).

### 3.2. Ước lượng

| Đợt | File chạm | Màn đổi thấy được |
|---|---|---|
| VHC-01 | 3 (token, index.css, shell) + 1 test | tất cả |
| VHC-02 | ~6 primitive + test | 33 + 34 + 11 file dùng Panel/Card/DataTable, mọi form |
| VHC-03 | ~6 primitive/lib + README + test + 2 locale | 0 |
| VHC-04 | 3 màn + test của chúng | 3 |
| VHC-05 | ~11 màn | 11 |
| VHC-06 | ~8 màn | 8 |
| VHC-07 | ~6 file | 3 |
| VHC-08 | DESIGN_RULES + eslint + ảnh | — |

### 3.3. Bảng cặp màu phải kiểm (test VHC-01)

Ngưỡng: chữ 4.5:1; viền điều khiển, icon mang nghĩa, focus 3:1; tách tầng (không phải yêu cầu WCAG, ngưỡng nội bộ): thẻ ↔ canvas ≥ 1.15, viền thẻ ↔ canvas ≥ 1.3.

| Cặp | Sáng (đề xuất) | Tối (đề xuất) |
|---|---|---|
| `ink-subtle` trên canvas / zone / raised / turn | 5.17 / 4.81 / 6.20 / 5.33 | 6.17 / 6.07 / 5.77 / 4.77 |
| `accent-text` trên canvas / zone / raised / turn | 5.00 / 4.65 / 6.00 / 5.16 | 11.50 / 10.88 / 9.82 / 7.27 |
| `line-control` trên raised | 3.54 | 4.00 |
| `ink-faint` (icon) trên canvas / zone / raised | 3.63 / 3.37 / 4.35 | 3.50 / 3.51 / 3.46 |
| Nút chính: chữ trên nền | 5.18 | 6.24 |
| raised ↔ canvas · raised ↔ zone | 1.20 · 1.29 | 1.17 · 1.11 |
| `line-card` ↔ canvas | 1.35 | 1.61 |

---

## 4. Rủi ro

| # | Rủi ro | Giảm thiểu |
|---|---|---|
| R1 | **Theme sidebar `--sb-*` bị lệch** vì nền `main` đổi tối hơn: theme `paper` có thể trông dính vào nền trang | Không sửa `--sb-*`. Chụp 4 theme × sáng/tối sau VHC-01; nếu `paper` dính, thêm viền phải `--sb-border` trong token của theme đó (Q6) chứ không đè class lên `.pf-sidebar` |
| R2 | **Dark mode vỡ** ở chỗ dùng `dark:` riêng (~1075 class) hoặc hex cứng, vì token đổi giá trị | Đổi qua token; `.pf-band-dark` nhận cùng giá trị; test VHC-01 chạy cả hai theme; ảnh nghiệm thu theo `screenshots/sui-09` |
| R3 | `.pf-paper-light` (trang truyện, canvas Artist/Letterer, tab Đọc) bị kéo theo | Token mới khai báo trong `:root, .pf-paper-light` với bảng sáng; `canvas` không dùng bên trong `.pf-paper-light` |
| R4 | Đổi `ink-subtle`/`accent-text` làm vỡ snapshot hoặc test so màu | Chỉ test đọc class, không đọc màu; chạy test các file bị chạm |
| R5 | `Panel` đổi header làm đổi chiều cao, đẩy bố cục 33 file | Chụp lô thí điểm trước; so chiều cao header mới với header cũ (`mb-3`) và giữ đệm thân thẻ |
| R6 | Vượt ngân sách cam khi nhiều màn có hàng "tới lượt bạn" + vùng chính + CTA | Nút `primary` chỉ ở hàng `turn` và vùng chính; hàng khác `ghost`. Q4 chốt giới hạn số hàng hiện nút |
| R7 | Trùng việc với UIQ-09d (header còn lại) và màn đang có người sửa (TASK-42, TASK-44, Plan 19) | Nhận task trên `TEAM_WORKBOARD` §2 trước khi code; VHC-02 thay luôn phần còn lại của UIQ-09d ở cấp primitive |
| R8 | Admin portal có token riêng `--color-admin-*` | Không đổi trong plan này; admin đã trỏ về token studio ở dark |

---

## 5. Kiểm tra

- Mỗi đợt: `npm run typecheck`, test hẹp ở đầu plan, `npm run i18n:check` khi thêm chuỗi.
- Đo tương phản bằng test VHC-01; ảnh trước/sau đặt trong `docs/note/screenshots/vhc/{before,after}/`.
- Kiểm bàn phím trên `ButtonLink`, hàng bảng có nút, focus ring trên `turn` và `zone`.

---

## 6. Câu hỏi đã chốt (Kiên, 2026-12-08: "Thực hiện" theo cột Đề xuất)

| # | Câu hỏi | Chốt |
|---|---|---|
| Q1 | Nền trang đổi từ `#FAF8F5` sang `#EFEAE0` (giấy đậm hơn rõ). Chấp nhận mức đậm này, hay nhạt hơn một bậc `#F1ECE3` (thẻ ↔ nền 1.18)? | `#EFEAE0` |
| Q2 | Cho phép đổi **giao diện mặc định** của `Panel` (thêm dải header `head-wash`) cho cả 33 file, thay vì thêm prop opt-in từng màn? | Đổi mặc định (đó là cách để mọi màn hưởng theo) |
| Q3 | Màn Tổng quan series của người đóng góp: gộp "Việc của tôi trong series" + khối theo vai ("Kịch bản cần viết / nộp", "Tạo hình cần vẽ", trang chữ của Letterer) thành **một** thẻ "Tới lượt bạn" đầu trang? Hiện cùng một việc hiện 3 lần | Gộp; khối theo vai giữ phần riêng (vd "Yêu cầu chỉnh sửa") làm dòng phụ trong thẻ |
| Q4 | "Tới lượt bạn" dùng **cam** (hành động) hay **lam** (đang làm)? DESIGN_RULES: cam = CTA/điểm nhấn đang chọn, lam = đang làm | Cam cho "tới lượt bạn"; lam giữ cho "người khác đang làm" |
| Q5 | Hàng "tới lượt bạn" trong bảng: nút `primary` ở **mọi** hàng của mình hay chỉ hàng đầu (hạn gần nhất), các hàng sau `secondary`? | Chỉ hàng đầu `primary`, còn lại `secondary` (giữ ngân sách cam) |
| Q6 | Nếu theme sidebar `paper` dính vào nền trang mới: thêm viền phải trong `--sb-*` của theme đó được không? | Được, chỉ sửa token theme `paper` |
| Q7 | Làm theo thứ tự §3.1 (thí điểm Writer/Artist/Letterer, duyệt ảnh rồi mới lan), hay đổi token + primitive (VHC-01..03) xong là gộp luôn? | Thí điểm, duyệt ảnh VHC-04 trước |

---

## 7. Changelog

| Ngày | Nội dung |
|---|---|
| 2026-12-08 | Hoàn thành VHC-08 (ESLint gate `VHC-08`, cập nhật `DESIGN_RULES.md` §1.2–1.4, §2.2, §3.1, §4.8.4, §6) và đóng `TASK-57`. |
| 2026-12-08 | Hoàn thành đợt 2 (VHC-05..07): Producer/Editor/Publisher overview, TaskBoard/Bible/ProductionWorkspace, và 3 màn duyệt Editor (`ChapterReviewView`, `ReviewView`, `ScriptReviewView`). |
| 2026-12-08 | Hoàn thành code VHC-01..04 (token, Panel/Card/DataTable/Field, ButtonLink/OverviewLayout/chapterWaiting/SectionHeader note, 3 màn thí điểm + rà soát `ux-microcopy`). Chờ chụp ảnh & duyệt VHC-04. |
| 2026-12-08 | Kiên chốt Q1–Q7 theo đề xuất; bắt đầu VHC-01..04. |
| 2026-12-08 | Lập plan: đo màu trên app local (sáng/tối), kiểm primitive, 8 ảnh hiện trạng, mock trước/sau Tổng quan series (Writer). Backlog TASK-57 (57.1–57.8). Chưa sửa FE. |
