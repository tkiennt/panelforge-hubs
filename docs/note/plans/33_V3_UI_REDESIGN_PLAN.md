# 33 · V3 — THIẾT KẾ LẠI TOÀN BỘ GIAO DIỆN (`RDS`)

> **Nguồn:** Plan tổng [30](30_V3_MASTER_PLAN.md) V3-D5 (bản sắc mới hoàn toàn), Q66. AGENTS §3.8, §7.2, §8.
> **Thay thế:** phần còn mở của [08](08_UI_QUALITY_PLAN.md) (UIQ-02/03/06/08/09d/10), [20](20_VISUAL_HIERARCHY_CONTRAST_PLAN.md) (phần token và giá trị màu), [23](23_UI_BADGE_DIET_PLAN.md) (phần đổi viên tự viết sang primitive), [27](27_UI_HIERARCHY_PLAN.md) (toàn bộ). Giữ làm yêu cầu: UIQ-01 (trung thực dữ liệu, nhãn AI), UIQ-04 (i18n theo vai), quy tắc badge của DESIGN_RULES §4.11, phần copy của [21](21_UI_COPY_SKILL_REFACTOR_PLAN.md) UXC-04..06, ràng buộc kỹ thuật của [09](09_MODERN_WEB_PLAN.md) (`<dialog>`, Popover, IME).
> **Lập ngày:** 2026-12-14.
> **Đo trên:** FE `panelforge-fe` `trungkien` `b2a0fc5b`. Có 466 file `.tsx` không phải test, tổng 169.455 dòng.
> **Trạng thái:** Kế hoạch, chưa code. Kiến trúc đổi bộ UI (§2A) chốt 2026-12-14. Kiên đang vẽ bản sắc trên Figma (RDS-01, RDS-Q5). Backlog: TASK-90 và 90.1–90.24; RDS-00 là TASK-87.7.

---

## 1. Hiện trạng cần biết

**Token**
- Tailwind v4, cấu hình bằng `@theme` trong `styles/index.css`, không có `tailwind.config`.
- Có ba lớp token chồng nhau:
  - `--color-*` trong `@theme`, gồm 130 khai báo và nhiều họ cũ gần như không dùng;
  - `--studio-*` trong `styles/tokens/studio-tokens.css`, kèm ~166 dòng vá palette Tailwind cho dark mode;
  - `--ux-*` alias sang `--studio-*`.
- Admin có token riêng `--color-admin-*` và bộ primitive riêng (`AdminUi.tsx`, 406 dòng).
- Sidebar có 4 theme `--sb-*`.
- 36 file CSS module Lucian (~5.400 dòng), class kiểu `u###-*`.

**Mã ghi cứng (đếm thô, file không phải test)**

| Loại | Số lần |
|---|---|
| Palette thô: `stone` 1.815, `orange` 842, màu khác 3.754 | ~6.400 |
| `bg-[`, `text-[`, `border-[` | ~690 |
| Hex trong TS/TSX | 720 |
| Hex trong CSS | 570 |
| Token chuẩn `studio-*` | 8.123 |

**Phần tử thô so với primitive**

| Phần tử | Thô | Primitive |
|---|---|---|
| Nút | `<button>` 1.080 | `<Button>` 453 |
| Ô nhập | `<input>` 235 | `<Input>` 9 |
| Ô chọn | `<select>` 98 | `<Select>` 7 |
| Bảng | `<table>` 47 | — |

Chưa có primitive Menu, Popover, Tooltip.

**Font**
- `index.html` nạp 11 họ Google Fonts.
- **Font lettering** (Mali, Bangers, Patrick Hand, Be Vietnam Pro, M PLUS Rounded) là dữ liệu đồng bộ với `TextStyle.cs` ở BE. Phải giữ, tách khỏi font giao diện.

**Canvas**
- **Không dùng Konva.** Canvas là DOM, CSS absolute, SVG, cộng `<canvas>` để xuất ảnh.
- Redesign đổi chrome quanh canvas và màu handle/overlay.
- Không đổi: nền trang truyện (`.pf-paper-light`, phải trắng) và code render (`balloonRender.ts`, `compositePageRenderer.ts`, `panelDetection.ts`).

**Điều hướng**
- `app/nav/buildNav.ts` dựng 3 cấp sidebar: tài khoản → Studio → Series. Chương nằm trong query và `ChapterFrame`.
- Admin dựng nav riêng trong `AppShell.tsx`.
- Có ba bộ breadcrumb riêng theo vai.

**Test**
- 355 file test, 1.664 `data-testid`.
- 12 file bám class Tailwind; `contrast.test.ts` đọc giá trị token.
- Không có test so ảnh.
- 10 spec E2E, trong đó `10-ctr07-four-levels.spec.ts` kiểm 4 cấp điều hướng.

**Chốt chặn** gắn với bảng màu cũ, phải viết lại theo bản sắc mới: `ui:check` (luật `offPaletteNeutral` bắt `stone-*`), ESLint, `badge:check`, `copy:check`.

**Tài liệu lệch code**
- DESIGN_RULES §2.1 (font body) và §1.6 (token Admin).
- `UI_CURRENT_SCREENS_REPORT.md` còn nhắc Konva và `ExportView`.
- Plan 20 và 27 đánh dấu cũ.

## 2. Nguyên tắc

1. **Token trước, màn sau.** Không màn nào dùng giá trị màu, font, cỡ, bo góc, bóng đổ ghi cứng. Mọi giá trị đi qua một lớp token ngữ nghĩa duy nhất (ví dụ `surface`, `ink`, `accent`, `status-*`, `stage-*`, `ai`).
2. **Một bộ primitive.** Gộp `AdminUi`, các badge, tab, menu, avatar, biểu đồ tự viết vào `shared/ui`. Thêm Menu, Popover, Tooltip, DataTable đầy đủ.
3. **Giữ `data-testid` và hành vi.** Redesign đổi hình, không đổi luồng. Test theo `data-testid` phải còn chạy. Test bám class được viết lại.
4. **Vẫn theo quy tắc chống slop.** Bỏ bảng ghi đè cũ của DESIGN_RULES §10 vì gắn với bản sắc cũ; viết lại cho bản sắc mới.
5. **Song ngữ, chữ studio** như hiện nay. Đồng thời dọn ~2.000 dòng chữ tiếng Việt ghi cứng ở 125 file.

## 2A. Kiến trúc để đổi bộ UI nhanh và đồng bộ

Mục tiêu của v3 không chỉ là có giao diện mới. Mục tiêu là **lần đổi sau (v4, theme riêng cho một Studio) chỉ cần thay hai lớp dưới cùng**, còn màn hình giữ nguyên. Chốt 2026-12-14.

```
Màn hình (Producer, Artist, Reader…)   → chỉ dùng primitive + layout; không có màu, cỡ, bo góc
        ↓
Primitive (shared/ui)                   → API (props) cố định; ruột thay được
        ↓
Token ngữ nghĩa                         → surface, ink, accent, status-*, stage-*, ai…
        ↓
Token gốc                               → bảng màu, font, thang cỡ của từng bộ UI
```

### 2A.1. Token ba tầng, một nguồn

| Tầng | Ví dụ | Ai được dùng |
|---|---|---|
| Gốc (`--ref-*`) | `--ref-orange-500`, `--ref-paper-50`, `--ref-font-ui`, `--ref-radius-2` | Chỉ file token |
| Ngữ nghĩa (`--sys-*`, xuất ra Tailwind qua `@theme`) | `surface`, `surface-raised`, `surface-sunken`, `ink`, `ink-muted`, `line`, `accent`, `accent-ink`, `focus`, `status-{ok,warn,danger,info}`, `stage-{script,pencil,ink,letter,review}`, `ai` | Primitive và màn |
| Component (`--cmp-*`, chỉ khi cần) | `--cmp-button-radius`, `--cmp-card-shadow`, `--cmp-sidebar-bg` | Chỉ primitive tương ứng |

- Mỗi bộ UI là một file token gốc, cộng bảng trỏ từ ngữ nghĩa xuống gốc: `styles/themes/<tên>.css`. Tầng ngữ nghĩa giữ nguyên tên qua mọi bộ.
- Dark mode là một bộ trỏ khác của cùng tầng ngữ nghĩa, không phải lớp vá riêng. Bỏ ~166 dòng vá palette Tailwind hiện có.
- Font giao diện (`--ref-font-ui`, `--ref-font-display`) tách hẳn khỏi font lettering. Font lettering là dữ liệu đồng bộ với BE và không thuộc bộ UI nào.

- **Áp vào code hiện tại (2026-12-14):** tên `--studio-*` đã dùng khoảng 8.100 chỗ và đã là tầng ngữ nghĩa trên thực tế, nên giữ tên này thay vì đổi sang `--sys-*`. Tầng gốc là giá trị nằm trong file bộ. Tên `--sys-*`/`--ref-*` ở bảng trên chỉ dùng nếu bản sắc v3 cần thêm token ngữ nghĩa mới.

### 2A.2. Đổi bộ bằng `data-kit`

- `data-theme` đã dùng cho sáng/tối (`app/colorMode.ts`), nên bộ UI chọn bằng thuộc tính riêng `data-kit`. Bộ v2 là mặc định trên `:root`; bộ khác đặt dưới `:root[data-kit='<tên>']` và `:root[data-kit='<tên>'][data-theme='dark']`. Muốn đổi bộ chỉ cần đổi thuộc tính, không build lại.
- Trong lúc chuyển: giữ song song `v2` (token cũ ánh xạ vào tầng ngữ nghĩa) và `v3`. Có công tắc dev để so hai bộ trên cùng màn.
- Theme theo Studio (sau v3) dùng đúng cơ chế này.

### 2A.3. Primitive kiểu adapter

- Màn **chỉ** gọi primitive bằng props ngữ nghĩa, ví dụ `<Button variant="primary" size="md">`, `<Badge tone="warn">`. Màn không truyền class màu.
- Ruột primitive được phép đổi: tự viết, hoặc bọc một thư viện headless (Radix, React Aria) cho Menu, Popover, Tooltip, Select. Đổi ruột không đổi props, nên màn không biết.
- Mỗi primitive có: kiểu props cố định, trang gallery, test hành vi, ảnh chụp trong test so ảnh.
- `className` chỉ dùng cho layout (khoảng cách, lưới). Lint cấm truyền class màu vào primitive.

### 2A.4. Chuyển code cũ bằng codemod có bảng ánh xạ

- Bảng ánh xạ `docs/spec/RDS_TOKEN_MAP.md` có người duyệt. Ví dụ: `bg-stone-50 → bg-surface-sunken`, `text-stone-500 → text-ink-muted`, `bg-orange-600 → bg-accent`, `text-emerald-700 → text-status-ok`, `<button className=…> → <Button variant=…>`.
- Script (jscodeshift hoặc ts-morph) đọc bảng, chạy theo thư mục. Chỗ không ánh xạ chắc được thì gắn chú thích `RDS-REVIEW` để người xem; script không đoán.
- Mỗi đợt một commit, kèm test của thư mục đó và ảnh so trước/sau.

### 2A.5. Đồng bộ với thiết kế (RDS-Q5, chốt 2026-12-14)

Bản sắc được vẽ trên Figma, nên token đi thẳng từ Figma vào code: Tokens Studio xuất token ra JSON lưu trong repo FE, rồi Style Dictionary sinh `styles/themes/<tên>.css` theo tầng gốc và tầng ngữ nghĩa của §2A.1. Designer đổi token thì code nhận qua một lệnh build, không ai chép tay giá trị (RDS-01a).

## 3. Giai đoạn

### Giai đoạn A — Bản sắc (không đụng code app)

| ID | Việc | Kết quả |
|---|---|---|
| RDS-01 | Kiên vẽ bản sắc trên Figma (màu, font giao diện, chất liệu, mật độ, biểu tượng), kèm bảng token sáng và tối. Thay cho phương án nhóm làm 3 hướng mockup (Q66) | File Figma, link ghi vào plan này. Đang làm |
| RDS-01a | Nối Figma vào code theo §2A.5: Tokens Studio xuất JSON, Style Dictionary sinh file theme, một lệnh npm | Đổi một màu trong Figma, chạy lệnh thì CSS đổi đúng một chỗ |
| RDS-02 | Viết `DESIGN_RULES` v3 cho bản sắc trên Figma: token ngữ nghĩa, thang chữ, khoảng cách, bo góc, bóng đổ, chuyển động, màu trạng thái và màu giai đoạn, dark mode, tương phản AA | `docs/spec/DESIGN_RULES_V3.md`. Bản cũ chuyển archive khi xong |
| RDS-03 | Thiết kế các khung (AppShell, Focus, Reader, Admin) và 10 màn đại diện. Làm trên Figma cùng RDS-01, trong Backlog gộp vào TASK-90.1 | Kiên duyệt trước khi code |

### Giai đoạn B0 — Nền đồng bộ, chưa đổi giao diện

Làm được ngay, không cần chờ bản sắc trên Figma. Mọi task ở đây giữ nguyên hình của app; đổi màu chỉ bắt đầu từ RDS-04.

**Kiểm tra 2026-12-16 trên `trungkien` `53dcc287`:** chưa sẵn sàng đổi bộ UI. 8.544 chỗ dùng token `studio-*` sẽ đổi theo bộ; còn 6.782 class palette thô, 730 giá trị tuỳ ý, 703 mã hex và 1.479 phần tử thô (398 file) không đổi theo. Lớp vá tối, họ token cũ trong `@theme`, `--ux-*`, `--sb-*` và 51 file CSS riêng cũng chưa đi qua file bộ. RDS-S6..S11 xử lý phần làm được mà không đổi hình; phần còn lại (ánh xạ không trùng giá trị, phần tử thô sang primitive) chờ bộ v3 ở RDS-07a, RDS-08.

**Chốt 2026-12-14 (Kiên):** chỉ làm giai đoạn B0, chưa chỉnh sửa giao diện. Backlog gom B0 vào milestone "V3 · Gom và đồng bộ"; mọi task từ Giai đoạn B trở đi mang nhãn `hold` và không nhận cho tới khi Kiên mở. RDS-01 (Figma) vẫn chạy song song.

| ID | Backlog | Việc |
|---|---|---|
| RDS-S1 | TASK-90.25 | Tách giá trị `--studio-*` sáng/tối ra `styles/themes/v2.css`, test hợp đồng cho mọi bộ, contrast.test chạy trên mọi bộ, công tắc dev `?kit=` (§2A.2). Bản thử: `SEP490/_handoff/rds-s1-kit-v2.patch` |
| RDS-S2 | TASK-90.26 | Menu, Popover, Tooltip trong `shared/ui`, chưa thay vào màn. Chờ Kiên chốt thư viện: `@floating-ui/react` có sẵn trong FE (chưa dùng) hay thêm Radix |
| RDS-S3 | TASK-90.27 | `ui:debt`: đếm nợ UI theo file và loại, baseline chỉ được giảm, chạy trong CI |
| RDS-S4 | TASK-90.28 | Kiểm kê class thô theo tần suất, bản nháp `RDS_TOKEN_MAP.md` với cột token đích để trống |
| RDS-S5 | TASK-90.29 | Trang gallery chỉ có ở dev và ảnh mốc Playwright của bộ v2 |
| RDS-06 | TASK-90.6 | Gộp `AdminUi`, `DetailUi`, `ResourceUi` vào `shared/ui`, giữ nguyên hình. Màu Admin thành vùng token trong `themes/v2.css` thay cho `--color-admin-*`; primitive chỉ thêm prop tuỳ chọn. Kéo lên B0 theo Kiên 2026-12-14. Gộp biểu đồ chuyển sang RDS-19 |
| RDS-00 | TASK-87.7 | Gỡ Konva (FE không còn import, chỉ còn trong `package.json` và chunk `vendor-konva`) |
| RDS-S6 | TASK-90.30 | Sửa phần hở của `53dcc287`: màu Admin lệch (`#ffffff` thành `#fcfbf8`), test StudioPlansCard, AC chưa tick, README Admin cũ |
| RDS-S7 | TASK-90.31 | Đưa lớp vá màu tối (~50 luật), các họ token cũ trong `@theme` và `--ux-*` vào `themes/v2.css`; nơi cũ chỉ còn `var()` |
| RDS-S8 | TASK-90.32 | Đưa `--sb-*` của 4 theme sidebar và màu trong 51 file CSS riêng về token khi trùng đúng giá trị |
| RDS-S9 | TASK-90.33 | Codemod an toàn: thay class màu thô có giá trị trùng đúng token v2 ở cả sáng và tối |
| RDS-S10 | TASK-90.34 | Gom mã hex trong TS/TSX (biểu đồ, overlay, handle) về module đọc token |
| RDS-S11 | TASK-90.35 | Bộ dò lỗi `data-kit='probe'` và `ui:debt --readiness` để đo phần chưa đổi theo bộ UI |

**Mốc đo sẵn sàng đầu tiên (RDS-S11, 2026-12-16, FE `trungkien` `0150f54f`):** `npm run ui:debt -- --readiness` đếm chỗ tô màu qua token (`studio-*`, `var(--studio-*)`) so với chỗ ghi cứng (class palette thô, giá trị tuỳ ý, mã hex) trong `.ts`/`.tsx`. Chưa đếm file `.css` (RDS-S8 bổ sung). Các task gom sau so với bảng này.

| Thư mục | Token | Ghi cứng | % token |
|---|---:|---:|---:|
| `src/app` | 211 | 125 | 62.8% |
| `src/roles/admin` | 419 | 139 | 75.1% |
| `src/roles/artist` | 577 | 778 | 42.6% |
| `src/roles/editor` | 759 | 1183 | 39.1% |
| `src/roles/guest` | 465 | 157 | 74.8% |
| `src/roles/letterer` | 226 | 133 | 63.0% |
| `src/roles/producer` | 692 | 795 | 46.5% |
| `src/roles/publisher` | 306 | 78 | 79.7% |
| `src/roles/reader` | 225 | 238 | 48.6% |
| `src/roles/writer` | 421 | 290 | 59.2% |
| `src/shared/components` | 97 | 138 | 41.3% |
| `src/shared/features` | 2904 | 2647 | 52.3% |
| `src/shared/lib` | 16 | 65 | 19.8% |
| `src/shared/modals` | 217 | 325 | 40.0% |
| `src/shared/ui` | 285 | 792 | 26.5% |
| `src/shared/utils` | 12 | 26 | 31.6% |
| `src/shared/views` | 680 | 302 | 69.2% |
| **Tổng** (kể cả `src`, `src/lib`, `src/services`) | **8531** | **8215** | **50.9%** |

Ảnh dò lỗi: chạy dev server rồi `npm run ui:probe` (mặc định `/`, `/catalog`, `/login`; màn cần đăng nhập truyền `--storage <storageState.json> --routes ...`), mở `_scratch/kit-probe/<ngày>/index.html`. Chỗ còn màu thật trong ảnh probe là chỗ chưa đi qua token.

### Giai đoạn B — Nền

| ID | Việc |
|---|---|
| RDS-00 | Dọn trước: bỏ deps `konva`/`react-konva` và chunk `vendor-konva`; bỏ CSS chết (`.badge-status-*`, họ token cũ không dùng). Làm được ngay ở v2.x |
| RDS-04 | Lớp token ba tầng theo §2A.1: `styles/themes/v2.css` (ánh xạ token cũ), `styles/themes/v3-light.css`, `v3-dark.css`; `@theme` chỉ xuất tầng ngữ nghĩa; chuyển bộ qua `data-kit` (§2A.2) cùng công tắc dev. Tạm giữ alias từ tên cũ để app vẫn chạy trong lúc chuyển. Viết lại `contrast.test.ts` để kiểm mọi cặp chữ/nền ngữ nghĩa trên **mọi** bộ |
| RDS-05 | Primitive kiểu adapter theo §2A.3: Button, Field, Input, Select, Textarea, Badge, Tabs, Modal, Drawer, Toast, DataTable, EmptyState, Skeleton, Avatar, Menu, Popover, Tooltip, Card/Surface, PageHeader. Chốt props trước, ruột sau. Ruột của Menu, Popover, Tooltip, Select bọc thư viện headless (Radix hoặc React Aria, RDS-Q6). Mỗi primitive có trang gallery, test hành vi và ảnh chụp trên cả bộ `v2` và `v3` |
| RDS-06 | Đã kéo lên giai đoạn B0 (giữ nguyên hình) |
| RDS-07 | Viết lại chốt chặn: `ui:check`, ESLint (cấm palette thô, cấm arbitrary value, cấm phần tử thô khi đã có primitive), `badge:check`. Baseline đặt theo số lần hiện có và chỉ được giảm |
| RDS-07a | Bảng ánh xạ `docs/spec/RDS_TOKEN_MAP.md` (§2A.4): mọi lớp palette thô, arbitrary value và phần tử thô đang dùng → token ngữ nghĩa hoặc primitive. Kiên hoặc người phụ trách UI duyệt trước khi chạy codemod |
| RDS-08 | Codemod đọc bảng RDS-07a: đổi palette thô và arbitrary value sang token; đổi `<button>`/`<input>`/`<select>` thô sang primitive; chỗ không chắc gắn `RDS-REVIEW`. Chạy theo từng thư mục, mỗi đợt một commit, kèm test của thư mục đó |

### Giai đoạn C — Khung và điều hướng

| ID | Việc |
|---|---|
| RDS-09 | AppShell, sidebar, header, breadcrumb mới. Gộp ba bộ breadcrumb, đưa nav Admin vào `buildNav`. Quyết định có giữ 4 theme sidebar không (RDS-Q2) |
| RDS-10 | Khung Focus cho bàn làm việc (Artist, Letterer, Dịch, Kịch bản). Khung chương (`ChapterFrame`, `ChapterRail`) |
| RDS-11 | Khung Reader và Auth |

### Giai đoạn D — Màn theo nhóm

Thứ tự gợi ý theo mức hiện diện khi demo. Mỗi nhóm là một đợt: code → test của nhóm → Kiên duyệt bằng ảnh chụp.

| ID | Nhóm | File lớn nhất |
|---|---|---|
| RDS-11a | Reader, catalog, Ví, hồ sơ | `PublicCatalogView` 822, `UserProfileView` 908 + CSS 1517 |
| RDS-12 | Producer: tổng quan Studio, Series, sản xuất chương, thành viên, doanh thu | `ProducerStudioOverview` 1461, `SeriesOverviewView` 1119 |
| RDS-13 | Writer: soạn kịch bản | `ScriptEditorView` 3626, `ScreenplayFlowEditor` 1412 |
| RDS-14 | Artist: bàn vẽ (chỉ chrome) | `ArtistDeskView` 4092, `ArtistCanvaSidebar` 1994 |
| RDS-15 | Letterer và Dịch: bàn chữ (chỉ chrome) | `LettererTranslationMode` 1304, `TranslationCellList` 1148 |
| RDS-16 | Editor: hàng duyệt, duyệt chương, duyệt trang | `ChapterReviewView` 3290, `ChapterReviewTab` 1835, `PageReviewPanel` 1546 |
| RDS-17 | Bible | `BibleEntityDetailModal` 3302, `SeriesBibleView` 2760 |
| RDS-18 | Publisher | `PublisherChapterManageView` 847 |
| RDS-19 | Admin, kèm gộp hai hệ biểu đồ (Recharts và SVG) | `AdminSalesView` 751, `AdminAuditLogView` 614 |
| RDS-20 | Dùng chung: Việc của tôi, thông báo, bảng việc, modal toàn cục | `MyWorkView` 1755, `NotificationCenterView` 877 |

Khi đụng các file trên 1.500 dòng, tách thành component nhỏ trong cùng đợt. Không làm thay đổi hành vi.

### Giai đoạn E — Dọn và khoá

| ID | Việc |
|---|---|
| RDS-21 | Gỡ alias token cũ, bộ `v2`, 36 module CSS Lucian, CSS riêng theo màn đã thay. Baseline chốt chặn về 0, không còn `RDS-REVIEW` |
| RDS-22 | Thêm test so ảnh (Playwright `toHaveScreenshot`) cho 10 màn đại diện, sáng và tối, 390px và 1440px. Ảnh gốc chụp ở bộ `v2` trước RDS-08 để so từng đợt codemod; sau RDS-21 chụp lại ở `v3` |
| RDS-22a | Diễn tập đổi bộ: dựng một bộ token thử (ví dụ tương phản cao), chỉ thêm file `styles/themes/*.css`. Đạt khi không phải sửa file màn nào và test so ảnh chỉ đổi màu, không đổi bố cục |
| RDS-23 | Viết lại `UI_CURRENT_SCREENS_REPORT.md`, cập nhật `CODEBASE_MAP`, đóng plan 08/20/23/27 |

## 4. Rủi ro

| Rủi ro | Giảm thiểu |
|---|---|
| Đổi ~7.000 chỗ, dễ vỡ luồng | Codemod theo thư mục, giữ `data-testid`, chạy test của thư mục sau mỗi đợt |
| Kéo dài, app nửa cũ nửa mới | Alias token ở RDS-04 giúp màn chưa chuyển vẫn nhận màu mới ở mức cơ bản. Ưu tiên màn demo |
| Bàn vẽ và bàn chữ lệch overlay so với canvas | Chỉ đổi chrome và màu overlay, không đổi toạ độ. Test hiện có của bàn vẽ (37 test) phải xanh |
| Font lettering bị đổi theo | Tách hẳn biến font giao diện và font lettering ở RDS-04 |
| Dark mode | Làm trong RDS-04 cùng token, không vá sau |

## 5. Câu hỏi chờ Kiên

Đã chốt 2026-12-14:

| # | Câu hỏi | Quyết định |
|---|---|---|
| Q66 | Ai đề xuất bản sắc | Kiên vẽ bản sắc trên Figma (RDS-01) |
| RDS-Q5 | Bản sắc có vẽ trên Figma để nối Tokens Studio và Style Dictionary không | Có. Kiên đang vẽ; nối theo §2A.5 (RDS-01a) |
| RDS-Q6 | Ruột của Menu, Popover, Tooltip, Select | Bọc thư viện headless (Radix hoặc React Aria) |

Còn chờ:

| # | Câu hỏi | Gợi ý |
|---|---|---|
| RDS-Q1 | Giữ dark mode ở v3 không | Giữ, làm cùng token |
| RDS-Q2 | Giữ 4 theme sidebar và nền tranh sidebar không | Bỏ, chỉ giữ sáng/tối theo bản sắc mới |
| RDS-Q3 | App mobile (Flutter) có theo bản sắc mới trong v3 không | Có, sau khi web xong giai đoạn C |
| RDS-Q4 | Có giữ cấu trúc điều hướng 4 cấp hiện tại không, hay xem lại cùng đợt | Giữ 4 cấp, chỉ đổi hình |
