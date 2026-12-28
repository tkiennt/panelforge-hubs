# 33 · V3 — THIẾT KẾ LẠI TOÀN BỘ GIAO DIỆN (`RDS`)

> **Thay bởi [plan 41](41_SERIES_WORK_SLOTS_PLAN.md) (2026-12-26):** RDS-V02 (popup Ê-kíp, `SeriesCrewView`, `SeriesCrewList`) đã thay bằng hộp *Phân việc* `SeriesWorkSlotsDialog`.

> **Nguồn:** Plan tổng [30](30_V3_MASTER_PLAN.md) V3-D5 (bản sắc mới hoàn toàn), Q66. AGENTS §3.8, §7.2, §8.
> **Thay thế:** phần còn mở của [08](archive/08_UI_QUALITY_PLAN.md) (UIQ-02/03/06/08/09d/10), [20](archive/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md) (phần token và giá trị màu), [23](archive/23_UI_BADGE_DIET_PLAN.md) (phần đổi viên tự viết sang primitive), [27](archive/27_UI_HIERARCHY_PLAN.md) (toàn bộ). Giữ làm yêu cầu: UIQ-01 (trung thực dữ liệu, nhãn AI), UIQ-04 (i18n theo vai), quy tắc badge của DESIGN_RULES §4.11, phần copy của [21](archive/21_UI_COPY_SKILL_REFACTOR_PLAN.md) UXC-04..06, ràng buộc kỹ thuật của [09](09_MODERN_WEB_PLAN.md) (`<dialog>`, Popover, IME).
> **Lập ngày:** 2026-12-14.
> **Đo trên:** FE `panelforge-fe` `trungkien` `b2a0fc5b`. Có 466 file `.tsx` không phải test, tổng 169.455 dòng.
> **Trạng thái (2026-12-25):** Giai đoạn B0 xong. **Kiên chốt 2026-12-25: bỏ Figma.** Bản sắc lấy từ giao diện đã chốt trên code (§2B), nên RDS-01, 01a, 03 bỏ và RDS-07a gộp vào RDS-08. Các đợt còn lại viết lại ở §3 theo số đo ngày 2026-12-25. Task đổi giao diện vẫn mang nhãn `hold` cho tới khi Kiên mở. Backlog: TASK-90.

---

## 1. Hiện trạng cần biết

**Token**
- Tailwind v4, cấu hình bằng `@theme` trong `styles/index.css`, không có `tailwind.config`.
- Có ba lớp token chồng nhau:
  - `--color-*` trong `@theme`, gồm 130 khai báo và nhiều họ cũ gần như không dùng;
  - `--studio-*` trong `styles/tokens/studio-tokens.css`, kèm ~166 dòng vá palette Tailwind cho dark mode;
  - `--ux-*` alias sang `--studio-*` (đã xoá 2026-12-23, TASK-96).
- Admin có token riêng `--color-admin-*` và bộ primitive riêng (`AdminUi.tsx`, 406 dòng).
- Sidebar có 4 theme `--sb-*`.
- 36 file CSS module Lucian (~5.400 dòng), class kiểu `u###-*` (đã gỡ hết 2026-12-23, plan 35 / TASK-96).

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
- Ruột primitive được phép đổi: tự viết, hoặc bọc thư viện headless Base UI (`@base-ui/react`, Kiên chốt 2026-12-23, xem `UI_LIBRARY_REVIEW.md`) cho Menu, Popover, Tooltip, Select, Combobox. Đổi ruột không đổi props, nên màn không biết.
- Mỗi primitive có: kiểu props cố định, trang gallery, test hành vi, ảnh chụp trong test so ảnh.
- `className` chỉ dùng cho layout (khoảng cách, lưới). Lint cấm truyền class màu vào primitive.

### 2A.4. Chuyển code cũ bằng codemod có bảng ánh xạ

- Bảng ánh xạ `docs/spec/RDS_TOKEN_MAP.md` có người duyệt. Ví dụ: `bg-stone-50 → bg-surface-sunken`, `text-stone-500 → text-ink-muted`, `bg-orange-600 → bg-accent`, `text-emerald-700 → text-status-ok`, `<button className=…> → <Button variant=…>`.
- Script (jscodeshift hoặc ts-morph) đọc bảng, chạy theo thư mục. Chỗ không ánh xạ chắc được thì gắn chú thích `RDS-REVIEW` để người xem; script không đoán.
- Mỗi đợt một commit, kèm test của thư mục đó và ảnh so trước/sau.

### 2A.5. Nguồn của bộ token

Bỏ đường Figma → Tokens Studio → Style Dictionary (Kiên chốt 2026-12-25). File `styles/themes/<tên>.css` là nguồn duy nhất, sửa tay. `kitContract.test.ts` kiểm mọi bộ có đủ token, `contrast.test.ts` kiểm tương phản ở cả sáng và tối.

## 2B. Bản sắc đã chốt

Chi tiết và giá trị nằm ở [DESIGN_RULES](../../spec/DESIGN_RULES.md). Bảng này chỉ ghi quyết định.

| Phần | Quyết định | Chốt |
|---|---|---|
| Nền | Nền trang trắng ở mọi màn (§1.2) | 2026-12-23 |
| Khung | Không dùng khung thẻ. Mục tách nhau bằng tiêu đề, đường kẻ 1px và khoảng trắng (§4.8.0) | 2026-12-23 |
| Bóng | Không đổ bóng (§1.7) | 2026-12-21 |
| Nút | Phẳng, màu cam cho việc chính | 2026-12 |
| Font | Inter cho toàn bộ giao diện (§2.1). Font lettering là dữ liệu trang truyện, không đổi | 2026-12-20 |
| Thành phần | Lõi Base UI, bọc trong `shared/ui` | 2026-12-23 |
| Chữ | Trần 100 chữ mỗi màn thường, 140 cho bàn làm việc và màn duyệt (§9.10) | 2026-12 |
| Trang độc giả | Trắng cam (bản `tam`), dùng bộ `v2`. Studio dùng bộ `v3` | 2026-12 |

## 3. Giai đoạn

**Đo lại ngày 2026-12-25** (FE `trungkien` `f88a1d10`):

| Mục | Mốc cũ | Hiện tại |
|---|---:|---:|
| Chỗ tô màu dùng token (`ui:debt --readiness`) | 50,9% (2026-12-16) | 78,8% (11.166 token, 3.013 ghi cứng) |
| `<Button>` so với `<button>` thô | 453 / 1.080 (2026-12-14) | 777 / 908 |

Thấp nhất: `roles/reader` 31,6%, `shared/lib` 41,8%, `shared/components` 50,4%, `shared/ui` 56,8%. `ui:debt` lúc đo **đỏ** (15 file vượt baseline); đã xanh trên nhánh `feature/rds-07`, chờ gộp.

### Giai đoạn A — Bản sắc

| ID | Backlog | Việc |
|---|---|---|
| RDS-01, 01a, 03 | 90.1, 90.2 | **Bỏ 2026-12-25.** Không vẽ và không nối Figma |
| RDS-02 | 90.3 | **Xong 2026-12-25.** `DESIGN_RULES.md` khớp §2B và giá trị của `v3.css`, `v2.css`; sửa cùng nội dung ở `AGENTS.md` §3.8, §7.2, `AI_READING_AND_EDITING_GUIDE.md`, `CODEBASE_MAP.md` và `.claude/agents/frontend-expert.md` |

### Giai đoạn B0 — Nền đồng bộ, chưa đổi giao diện

Đã xong. Mọi task ở đây giữ nguyên hình của app; đổi màu chỉ bắt đầu từ RDS-04.

**Kiểm tra 2026-12-16 trên `trungkien` `53dcc287`:** chưa sẵn sàng đổi bộ UI. 8.544 chỗ dùng token `studio-*` sẽ đổi theo bộ; còn 6.782 class palette thô, 730 giá trị tuỳ ý, 703 mã hex và 1.479 phần tử thô (398 file) không đổi theo. Lớp vá tối, họ token cũ trong `@theme`, `--ux-*`, `--sb-*` và 51 file CSS riêng cũng chưa đi qua file bộ. RDS-S6..S11 xử lý phần làm được mà không đổi hình; phần còn lại (ánh xạ không trùng giá trị, phần tử thô sang primitive) chờ bộ v3 ở RDS-07a, RDS-08.

**Chốt 2026-12-14 (Kiên):** chỉ làm giai đoạn B0, chưa chỉnh sửa giao diện. Backlog gom B0 vào milestone "V3 · Gom và đồng bộ"; mọi task từ Giai đoạn B trở đi mang nhãn `hold` và không nhận cho tới khi Kiên mở.

| ID | Backlog | Việc |
|---|---|---|
| RDS-S1 | TASK-90.25 | Tách giá trị `--studio-*` sáng/tối ra `styles/themes/v2.css`, test hợp đồng cho mọi bộ, contrast.test chạy trên mọi bộ, công tắc dev `?kit=` (§2A.2). Bản thử: `SEP490/_handoff/rds-s1-kit-v2.patch` |
| RDS-S2 | TASK-90.26 | Menu, Popover, Tooltip trong `shared/ui`, chưa thay vào màn. Thư viện: Base UI (Kiên chốt 2026-12-23, UL-1). `Popover` của LUC-2 (TASK-96.3) giữ API, thay ruột sang Base UI sau LUC-4 |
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

| ID | Backlog | Đã có | Còn làm |
|---|---|---|---|
| RDS-04 | 90.4 | Bộ `v2`, `v3` sáng và tối trong `styles/themes`, chuyển bằng `data-kit`, `contrast.test.ts` chạy trên cả hai bộ | Dọn các luật vá màu tối còn trong `studio-tokens.css`; kiểm `@theme` chỉ còn trỏ tới token |
| RDS-05 | 90.5 | Menu, Popover, Tooltip, Select, Combobox trên Base UI, cùng Button, Field, Tabs, Modal, Drawer, Toast, DataTable… | Avatar dùng chung; gallery và ảnh mốc cho bộ `v3` (ảnh hiện chỉ chụp `v2`) |
| RDS-07 | 90.7 | `ui:check`, `ui:debt` có baseline chỉ giảm, chạy trong CI | Xong, đã gộp vào `trungkien` (`2130182b`): `ui:debt` xanh, thêm loại `primitiveColor` (75 chỗ cũ ở 28 file) |
| RDS-08 | 90.9 | Codemod đợt đầu (RDS-S9) cho chỗ trùng đúng giá trị | Gồm cả RDS-07a (90.8): điền cột token đích trong `RDS_TOKEN_MAP.md`, Kiên duyệt, rồi đổi 3.013 chỗ ghi cứng và phần tử thô theo từng thư mục |

### Giai đoạn C — Khung và điều hướng

| ID | Việc |
|---|---|
| RDS-09 | AppShell, sidebar, header, breadcrumb mới. Gộp ba bộ breadcrumb, đưa nav Admin vào `buildNav`. Quyết định có giữ 4 theme sidebar không (RDS-Q2). Giữ đủ mục 4 cấp ([spec V3 §13](../../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md), chốt 2026-12-16); thêm: 1 Studio thì vào thẳng cấp 2; bỏ mục sidebar `crew`, thay bằng nút `Users` trên thanh tiêu đề Series mở popup Ê-kíp, route cũ chuyển hướng. Cập nhật `10-ctr07-four-levels.spec.ts` cho mục `crew` (đo lại 2026-12-16: test không nhắc `crew`; phần bị ảnh hưởng là đoạn đi 4 cấp và breadcrumb Series, xem §6.5) |
| RDS-10 | Khung Focus cho bàn làm việc (Artist, Letterer, Dịch, Kịch bản). Khung chương (`ChapterFrame`, `ChapterRail`) |
| RDS-11 | Khung Reader và Auth |

### Giai đoạn D — Màn theo nhóm

Thứ tự gợi ý theo mức hiện diện khi demo. Mỗi nhóm là một đợt: code → test của nhóm → Kiên duyệt bằng ảnh chụp. Chuẩn so là §2B và `DESIGN_RULES.md`. Nhiều màn đã sang nền trắng, bỏ khung thẻ; mỗi đợt mở màn thật xem trước, chỉ sửa chỗ còn lệch. Cỡ file ở bảng dưới đo ngày 2026-12-14.

| ID | Nhóm | File lớn nhất |
|---|---|---|
| RDS-11a | Reader, catalog, Ví, hồ sơ | `PublicCatalogView` 822, `UserProfileView` 908 + CSS 1517 |
| RDS-12 | Producer: tổng quan Studio, Series, sản xuất chương, thành viên, doanh thu. Theo spec V3 §13: popup Ê-kíp (vai Series độc lập, chọn sẵn vai Studio), hộp tạo Series chỉ Thủ công, nhãn và icon Lucide theo bảng §13. Không làm cờ At Risk, chia việc 1 chạm, người phụ trách mặc định (UIP-3) | `ProducerStudioOverview` 1461, `SeriesOverviewView` 1119 |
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
| RDS-21 | Gỡ alias token cũ và CSS riêng theo màn đã thay. Baseline chốt chặn về 0, không còn `RDS-REVIEW`. **Giữ bộ `v2`** vì trang độc giả và trang vào cửa đang dùng (`app/uiKit.ts`). Phần Lucian đã xong qua TASK-96 (2026-12-23) |
| RDS-22 | Test so ảnh cho 10 màn đại diện, sáng và tối, 390px và 1440px. Đã có `e2e/visual/v2.spec.ts` cho gallery và vài trang độc giả ở bộ `v2`; còn thiếu màn Studio ở bộ `v3`. Chụp mốc trước RDS-08 |
| RDS-22a | Diễn tập đổi bộ: dựng một bộ token thử (ví dụ tương phản cao), chỉ thêm file `styles/themes/*.css`. Đạt khi không phải sửa file màn nào và test so ảnh chỉ đổi màu, không đổi bố cục |
| RDS-23 | Viết lại `UI_CURRENT_SCREENS_REPORT.md`, cập nhật `CODEBASE_MAP`. Plan 08, 20, 23, 27 đã lưu trữ 2026-12-25 |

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
| Q66 | Ai đề xuất bản sắc | ~~Kiên vẽ trên Figma~~ → **2026-12-25: bỏ Figma**, lấy giao diện đã chốt trên code (§2B) |
| RDS-Q5 | Nối Figma với code bằng Tokens Studio và Style Dictionary không | ~~Có~~ → **2026-12-25: không.** Token sửa thẳng trong `styles/themes` (§2A.5) |
| RDS-Q6 | Ruột của Menu, Popover, Tooltip, Select | **Đã chốt 2026-12-23: Base UI** (`UI_LIBRARY_REVIEW.md`), thêm Combobox; dự phòng React Aria |

Còn chờ:

| # | Câu hỏi | Gợi ý |
|---|---|---|
| RDS-Q1 | Giữ dark mode ở v3 không | Giữ, làm cùng token |
| RDS-Q2 | Giữ 4 theme sidebar và nền tranh sidebar không | Bỏ, chỉ giữ sáng/tối theo bản sắc mới |
| RDS-Q3 | App mobile (Flutter) có theo bản sắc mới trong v3 không | Có, sau khi web xong giai đoạn C |
| RDS-Q4 | Có giữ cấu trúc điều hướng 4 cấp hiện tại không, hay xem lại cùng đợt | Giữ 4 cấp, chỉ đổi hình |

## 6. Refactor UI hiện có theo luồng V3 (`RDS-V`)

> **Lập ngày:** 2026-12-16. **Đo trên:** FE `panelforge-fe` `trungkien` `2c4f1c3d`.
> **Nguồn:** [Master Spec V3](../../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md) §3, §5, §6.3, §7, §12, §13, §14; plan [31](31_V3_UNHAPPY_CASE_PLAN.md) UHC-07, UHC-08; plan [32](32_V3_STORYLINE_PLAN.md) STY-10, STY-11, STY-14, STY-15, STY-16.
> **Trạng thái (2026-12-25):** Xong: V01–V03, V10–V12, V16, V20–V23, V43. Còn: V15 (PLR-2). Tạm giữ theo UHC-07/08: V04, V13, V14, V40. Có phần trong mã nhưng chưa nghiệm thu theo vai: V30–V32, V41, V42, V50 (PLR-5). `/story` đang mở cho mọi vai Studio.

### 6.1. Phạm vi và quan hệ với §3

- §3 (RDS-01..23) đổi **hình**: token, primitive, bản sắc ở §2B. Mục này đổi **luồng và bố cục chức năng** để UI khớp spec V3: tab mới, popup mới, hộp thoại mới, quyền theo vai mới.
- RDS-V làm trên bộ `v3` của Studio, chỉ dùng primitive đang có ở `src/shared/ui/` (`Modal`, `ConfirmDialog`, `Tabs`, `Badge`, `CountChip`, `Alert`, `DataTable`, `Field`, `MemberSelect`, `Surface`). Khi RDS-08 chạy codemod, các màn RDS-V đổi hình theo cùng đợt, không phải làm lại.
- Màn hoặc component mới viết trong RDS-V phải đạt luật §2A.3 ngay: không palette thô, không giá trị tuỳ ý, không mã hex. `ui:debt` (RDS-S3) không được tăng ở file đụng tới.
- Ràng buộc đã chốt: giữ 4 cấp và mọi mục của `buildNav` (UIP-1); Ê-kíp Series thành popup, icon Lucide `Users` (UIP-2); hộp tạo Series chỉ Thủ công (X12); không làm At Risk, chia việc 1 chạm, người phụ trách mặc định theo công đoạn (UIP-3). Chỉ icon Lucide, không emoji, không `slate-*`/`gray-*`, chữ tối thiểu `text-xs`, mọi chuỗi song ngữ vi/en. Chữ trên màn theo skill `ux-microcopy` và Sổ nhãn `panelforge-fe/scripts/copy-labels.json` (`startProduction`, `canonLocked`, `scriptFrozen`, `unassigned`, `requestChanges`).

### 6.2. Hiện trạng code liên quan

| Chỗ | Hiện có | Lệch V3 |
|---|---|---|
| `app/nav/buildNav.ts` (590 dòng) | Cấp series có mục `crew` (icon `Users`) cho mọi vai trừ Publisher | §13: bỏ mục `crew`, thay bằng nút trên thanh tiêu đề |
| `app/routes.tsx:1148` | Route `crew` chọn màn theo vai: `SeriesCrewView` (Producer, 457 dòng), `EditorSeriesCrewView`, `SeriesMembersView` | Route chuyển hướng về Tổng quan Series kèm mở popup |
| `app/memberLanding.ts` | Producer luôn vào `/workspaces`; vai khác 1 Studio thì vào thẳng | §13 cấp 1: Producer có 1 Studio cũng vào thẳng |
| `SeriesOverviewView.tsx` (1.119 dòng) | Không có thanh tiêu đề hay tab cấp trang; `h1` ẩn, tên Series nằm ở `SeriesSwitcher` trong header AppShell | Cần chỗ cho tab Kho kịch bản, Cốt truyện và nút Ê-kíp |
| `shared/modals/StartProductionModal.tsx` (678 dòng) | Hộp Gate 1, còn nhánh `DraftPerStep` (dòng 147) | Thêm cảnh báo lệch thứ tự có ô lý do, góp ý mở, PG-4; bỏ `DraftPerStep` |
| `chapter-production/PreProductionTab.tsx` | Danh sách mục sẵn sàng (`CheckRow`), nút mở Gate 1 | Thêm mục `MANIFEST_IN_SYNC`; nút *Bắt đầu sản xuất* chỉ bật ở tầng Sẵn sàng |
| `services/series.service.ts:12` | `AiImageLevel = 'Off' \| 'SuggestOnly' \| 'DraftPerStep'` | STY-15 bỏ `DraftPerStep` |
| `StudioMembersView.tsx:284` | Xoá thành viên bằng `confirm()` danger, chữ "Xóa thành viên", "Bạn có chắc…" | §12.1: `Modal` xem trước việc dở, giao tại chỗ |
| `ProducerStudioOverview.tsx` (1.461 dòng) | Không có thẻ việc mồ côi | §12.1: thẻ *Việc chưa giao* |
| `editor/views/production/PageReviewPanel.tsx` (1.546 dòng) | Nút *Yêu cầu sửa* gửi thẳng | §12.2: hộp chọn người sửa khi người nộp đã rời |
| `writer/views/ScriptChapterSelectionView.tsx:110` | `canCreateChapter={isProducer}` | X1: Writer là thành viên Series tạo được chương |
| Hai bản `CreateChapterModal` (`roles/producer/modals/`, `shared/features/script-list/`) | Trùng chức năng | Gộp một bản dùng chung, thêm ô số trang mục tiêu (PG-3) |
| `ScriptEditorView.tsx` (3.626 dòng) | Thêm trang không giới hạn phía UI | PG-2 trần 100 trang, "x trên y trang" |

### 6.3. Đợt và việc

Mỗi đợt: code → test đơn vị của file đụng tới → E2E liên quan → Kiên duyệt bằng ảnh chụp. Một đợt một commit FE (hoặc vài commit theo task), không gộp đợt.

#### Đợt V0 · Khung và điều hướng

| ID | Việc | File đích | Phụ thuộc BE | Tiêu chí xong |
|---|---|---|---|---|
| RDS-V01 | Thanh tiêu đề Series dùng chung cho cấp 3: tên Series, dải tab (Tổng quan · Kho kịch bản · Cốt truyện), nút Ê-kíp bên phải. Tab theo quyền: Kho kịch bản cho Producer, Writer, Editor (V-Q1 chốt 2026-12-16); Cốt truyện cho mọi vai trừ Publisher chỉ đọc (spec §3). Tab là route con (`/series/:id/overview`, `/script-pool`, `/story`), không phải mục sidebar; `markActiveNavItem` giữ mục *Tổng quan Series* sáng ở cả ba tab | Component mới `shared/features/series-header/SeriesHeader.tsx` dựng từ `PageHeader` + `Tabs`; `SeriesOverviewView.tsx`, `ContributorSeriesOverview.tsx`; `routes.tsx`, `routePaths.ts`; `buildNav.ts` (`isActive` của `seriesOverview`); `producerBreadcrumb.ts` (nhãn tab) | — | Ba tab mở bằng URL trực tiếp; sidebar không thêm mục; `buildNav.test.ts`, `routes.producer.test.tsx`, `routes.contributor.test.tsx`, `producerBreadcrumb.test.ts` xanh |
| RDS-V02 | Ê-kíp Series thành popup (UIP-2): nút `Users` + `Badge` số thành viên trên `SeriesHeader`, mở `Modal` cỡ `lg` chứa danh sách hiện có. Producer thêm, bớt người; ô vai chọn sẵn vai Studio, đổi được (D10). Vai khác chỉ xem. Bỏ mục `crew` trong `buildNav`; route `crew` chuyển hướng về Tổng quan Series với `?crew=1` để mở popup | Rút thân của `SeriesCrewView.tsx`, `EditorSeriesCrewView.tsx`, `SeriesMembersView.tsx` về một `SeriesCrewDialog` trong `shared/features/series-crew/` (dùng lại `SeriesCrewList`); `buildNav.ts`; `routes.tsx`; `legacyRedirectTargets.ts`; `navSwitchTargets.ts`; `routePrefetch.ts`; `AppShellSidebar.tsx` | Không (API `series_members` có sẵn). Kiểm `SeriesMembersController` đã nhận vai riêng khi thêm người | Mục `crew` không còn trong sidebar mọi vai; `/series/:id/crew` vào Tổng quan và popup mở; ba màn crew cũ xoá, test của chúng chuyển sang `SeriesCrewDialog.test.tsx`; focus trả về nút `Users` khi đóng Popup và mọi màn khác đọc chung một endpoint thành viên Series; bỏ bảng phân công trùng ở màn Thiết lập Series cũ (lưu ý từ mock, 2026-12-16) |
| RDS-V03 | Producer có đúng 1 Studio vào thẳng cấp 2 sau đăng nhập (§13 cấp 1). Từ 2 Studio trở lên hoặc chưa có Studio giữ `/workspaces`. Mục *Tất cả Studio* trong sidebar vẫn mở danh sách (lối tạo Studio mới) | `memberLanding.ts`, `memberLanding.test.ts` | — | `resolveMemberLanding` trả `/workspaces/{id}` cho Producer 1 Studio; E2E `04-studio-workspace-producer` cập nhật nếu đang chờ `/workspaces` |
| RDS-V04 | Thẻ *Việc chưa giao* trên Tổng quan Studio của Producer (§12.1 báo cáo hậu kiểm): tiêu đề + `Badge` đếm, chữ phụ "Từ người đã rời Studio", mỗi dòng một người đã rời ("6 ô việc · 2 phiếu sửa"), nút *Giao việc* mở lưới việc lọc Chưa giao. Ẩn thẻ khi không có dòng | `ProducerStudioOverview.tsx` (tách thẻ ra `roles/producer/components/UnassignedWorkCard.tsx`) | UHC-07 (API danh sách việc chưa giao theo người đã rời) | Thẻ hiện đúng số; không có màu cảnh báo khi rỗng vì thẻ ẩn |

#### Đợt V1 · Producer

| ID | Việc | File đích | Phụ thuộc BE | Tiêu chí xong |
|---|---|---|---|---|
| RDS-V10 | Tab **Kho kịch bản** ba tầng (STY-14): ba nhóm Sẵn sàng · Chờ Bible · Cần Writer, đầu nhóm có `Badge` đếm. Mỗi dòng: *Chương 5* và arc, ngày gửi, số góp ý mở, Bible x/y *Đã khoá Canon* (`Lock`), "x trên y trang" (PG-3), lý do tầng, nút *Bắt đầu sản xuất* chỉ bật ở tầng Sẵn sàng. Đầu tab: cảnh báo chung khi trượt `PIPELINE_STAGE_READY` (`Alert` warning, mọi nút tắt) và ô "Nhắc sau N ngày" (0 là tắt, X9) | View mới `roles/producer/views/ScriptPoolView.tsx` dùng `DataTable`; service `chapter.service.ts` thêm truy vấn lô | STY-12 (truy vấn lô, `MANIFEST_IN_SYNC`), STY-13 (`PoolReminderDays`), STY-16 (`TargetPageCount`) | Ba tầng khớp luật xếp tầng §5.3 (chương trượt cả mục Writer lẫn Canon nằm ở Cần Writer); test đơn vị cho hàm xếp tầng nếu FE tự xếp, hoặc test render theo dữ liệu BE |
| RDS-V11 | Hộp Gate 1 (§5.4): thêm khối cảnh báo không chặn trên hàng nút. Lệch thứ tự (WQ3): `Alert` warning + `Textarea` lý do bắt buộc, tối đa 500 ký tự, nút chính khoá tới khi có lý do. Góp ý mở (WQ4): một dòng đếm. PG-4: "Chương có 2 trang, mục tiêu 20 trang." Không thêm câu hỏi xác nhận. Xử lý `409` có bản mới (Q26) và manifest lệch (D2) bằng danh sách thay đổi, không gửi lại mù (luật FE số 9). Bỏ nhánh `DraftPerStep` | `StartProductionModal.tsx` + test; `PreProductionTab.tsx` (thêm `CheckRow` `MANIFEST_IN_SYNC`, mở hộp từ đây hoặc từ Kho kịch bản) | STY-13 (lý do, `400` khi thiếu), STY-12, STY-16 | Thiếu lý do thì nút khoá và BE `400` hiện lỗi tại ô; ba cảnh báo hiện độc lập; `StartProductionModal.test.tsx`, `PreProductionTab.test.tsx` xanh |
| RDS-V12 | Ẩn `DraftPerStep` (X12, STY-15 phần FE): bỏ khỏi kiểu `AiImageLevel`, chuỗi `levelDraftPerStep` ở `features.json` vi/en, mọi nhánh UI. Hộp tạo Series kiểm lại: chỉ Thủ công, không hiện chế độ AI | `series.service.ts`, `StartProductionModal.tsx`, `SeriesModals.tsx` (`CreateSeriesModal`, `EditSeriesModal`), `StudioOverviewView.tsx`, `locales/*/features.json` | STY-15 (BE trả `400`) | `npm run typecheck` không còn `DraftPerStep`; Series cũ đang `DraftPerStep` vẫn hiện được (X12a): đọc giá trị lạ thì hiện nhãn trung tính, không vỡ màn |
| RDS-V13 | Hộp gỡ thành viên (UHC-07, §12.1): `Modal` `md`/`lg`, tiêu đề *Gỡ Minh Anh khỏi Studio?*, dòng mô tả ở slot `description`, 4 nhóm việc dở thu gọn được (Ô việc · Phiếu sửa · Ấn bản dịch · Thiết kế Bible) có `Badge` đếm, mỗi dòng một `MemberSelect` mặc định *Chưa giao*, nút *Giao tất cả cho…*. Nút *Giữ lại* · *Gỡ thành viên* / *Giao việc và gỡ* (`.btn-cta-danger`), focus đầu vào *Giữ lại*. Ba toast theo bảng §12.1 | Component mới `roles/producer/modals/RemoveMemberDialog.tsx`; `StudioMembersView.tsx` thay `confirm()`; locales `producer` vi/en (thay "Xóa thành viên", "Bạn có chắc…") | UHC-07 (API xem trước 4 nhóm, lệnh giao và gỡ một transaction), UHC-P6 (giao lại ấn bản, chưa có) | Nhóm rỗng ẩn; không có việc dở thì chữ phụ "Không còn việc dở."; `aria-label` ô chọn nêu tên việc; `StudioMembersView.test.tsx` cập nhật |
| RDS-V14 | Hàng đợi Chưa giao trong lưới việc (UHC-08 phần Producer): ô bị trả sửa không người nhận hiện badge *Cần sửa* (rose) + `Badge` số phiếu sửa mở, tooltip "2 phiếu sửa mở". Không thêm badge "Chưa có người nhận" | `shared/features/production/GridTab.tsx`, `TaskGridWorkCards.tsx` | UHC-08 | Mỗi dòng tối đa 1 badge trạng thái + 1 số đếm (DESIGN_RULES §4.11) |
| RDS-V15 | PG-4 ở Gate 3: `Alert` warning trong hộp khoá chương khi số trang ngoài ±20% mục tiêu; nút giữ nhãn cũ | `chapter-production/PostProductionTab.tsx` | STY-16 (`ChapterLockGate` trả cảnh báo) | Chương đã qua Gate 1 chỉ báo ở Gate 3 |
| RDS-V16 | Gộp hai `CreateChapterModal` thành một ở `shared/features/script-list/`, thêm ô *Số trang mục tiêu* (mặc định 20, 1–100, `400` hiện tại ô). Producer và Writer cùng dùng | Xoá `roles/producer/modals/CreateChapterModal.tsx`; sửa `SeriesOverviewView.tsx`, `ChapterProductionView.tsx`, `ScriptChapterList.tsx` | STY-16 | Một file modal; test của hai nơi gọi xanh |

#### Đợt V2 · Writer

| ID | Việc | File đích | Phụ thuộc BE | Tiêu chí xong |
|---|---|---|---|---|
| RDS-V20 | Writer tạo chương (X1, STY-11): bỏ điều kiện `isProducer` ở nút *Thêm chương*; Writer xoá chương trống do mình tạo; đổi số chương khi `PreProduction` hiện cảnh báo liệt kê tuyến trỏ số cũ (N2) | `ScriptChapterSelectionView.tsx`, `ScriptChapterList.tsx`, `ScriptEditorView.tsx:1712` | STY-11 | Writer ngoài ê-kíp Series không thấy nút (BE vẫn chặn); E2E `07-script-flow-typing-experience` thêm bước tạo chương |
| RDS-V21 | Số trang trong màn soạn (PG-2, PG-3): "x trên y trang" ở thanh trên; thêm trang thứ 101 bị khoá ở UI và xử lý `409` từ BE | `ScriptEditorView.tsx`, `ScreenplayFlowEditor.tsx` (tách phần thanh trên ra component riêng khi đụng, theo §3 Giai đoạn D) | STY-16 | Thêm trang khi đủ 100 hiện lý do, không gửi request |
| RDS-V22 | Tab **Cốt truyện** (STY-10) và cột bối cảnh trong màn soạn. Writer sở hữu; Editor, Producer sửa có ghi revision; Artist, Letterer đọc và góp ý; Publisher chỉ đọc (§3). Chỉ Writer có nút đổi trạng thái tuyến, đóng/mở lại arc (STY-Q2). Nhãn dấu mốc theo §7.4 (Thiết lập, Gợi ý, Leo thang, Trả tuyến, Đánh lạc hướng) | View mới `shared/features/story/StoryView.tsx` (route `/series/:id/story` từ RDS-V01); `ScriptEditorView.tsx` thêm cột | STY-02..05 (chưa có BE) | Làm sau V1. Quyền hiển thị theo bảng §3; mọi `409` RowVersion có luồng tải lại |
| RDS-V23 | Nhãn trạng thái kịch bản dùng Sổ nhãn: *Kịch bản đã khoá* + `Snowflake` ở màn soạn và danh sách chương | `ScriptEditorView.tsx`, `ScriptChapterList.tsx` | — | `copy:check` không báo bí danh |

#### Đợt V3 · Artist, Letterer

Sau Gate 1 giữ V2.6 (spec §1), nên đợt này nhỏ.

| ID | Việc | File đích | Phụ thuộc BE | Tiêu chí xong |
|---|---|---|---|---|
| RDS-V30 | Tab Cốt truyện chỉ đọc + góp ý (`StoryComment`) cho Artist, Letterer qua `SeriesHeader` | Dùng lại `StoryView` của RDS-V22 ở chế độ đọc | STY-05 | Không có nút sửa, đổi trạng thái |
| RDS-V31 | Nhãn *Kịch bản đã khoá* + `Snowflake`, *Đã khoá Canon* + `Lock` trong panel kịch bản và Bible của bàn vẽ, bàn chữ (thay emoji hoặc bí danh nếu còn) | `ArtistDeskView.tsx`, `ArtistCanvaSidebar.tsx`, `LettererDeskView.tsx`, `BibleProductionStatus.tsx` | — | `copy:check` xanh; không còn 🔒 ❄️ |
| RDS-V32 | Popup Ê-kíp chỉ xem từ `SeriesHeader` (đã làm ở RDS-V02); kiểm luồng nhận phiếu sửa mới được giao (§12.2) hiện đúng trong Việc của tôi | `MyWorkHubView.tsx`, `shared/features/my-todos/` | UHC-08 | Người được giao thay thấy việc ngay sau toast của Editor |

#### Đợt V4 · Editor

| ID | Việc | File đích | Phụ thuộc BE | Tiêu chí xong |
|---|---|---|---|---|
| RDS-V40 | Hộp *Yêu cầu sửa* khi người nộp đã rời (UHC-08, §12.2): giữ nhận xét, panel, lớp đã nhập; `Alert` warning *Người nộp đã rời Studio* + ba radio (người gợi ý có chữ phụ lý do · người khác qua `MemberSelect` lọc vai, chưa chọn thì nút khoá · *Để Producer giao*). Nút *Quay lại* · *Yêu cầu sửa* (nhãn cố định). Hai toast theo §12.2 | `PageReviewPanel.tsx`, `ChapterReviewTab.tsx`; component mới `roles/editor/modals/RequestChangesReassignDialog.tsx` | UHC-08 (gợi ý người nhận, lệnh giao + trả sửa, sửa `HolderOf`) | Người nộp còn trong Studio thì luồng cũ không đổi; `aria` radio đúng nhóm |
| RDS-V41 | Tab Cốt truyện: Editor sửa nội dung có báo Writer, góp ý, triage finding (§3). Không có nút đổi trạng thái tuyến | `StoryView` (RDS-V22) | STY-05, STY-08 | Theo bảng quyền §3 |
| RDS-V42 | Tab Kho kịch bản cho Editor và Writer (V-Q1, spec V3 §5.3): cùng danh sách, không có nút Gate 1. Editor có *Góp ý kịch bản*; Writer có *Viết kịch bản* và *Rút về bản thảo*. *Rút về bản thảo* mở `ConfirmDialog` trước khi gọi lệnh, vì dòng chương biến mất khỏi kho ngay sau khi rút (chốt 2026-12-16): tiêu đề *Rút Chương 5 về bản thảo?* (en *Move Chapter 5 back to draft?*), mô tả "Producer chưa bắt đầu sản xuất được chương này cho tới khi bạn gửi duyệt lại." (en "Producer can't start production on this chapter until you resubmit it."), nút *Giữ lại* · *Rút về bản thảo*, focus đầu vào *Giữ lại* | `ScriptPoolView` với nút theo vai; dùng `ConfirmDialog` có sẵn ở `shared/ui` | STY-12 | Editor, Writer thấy tab; không có nút *Bắt đầu sản xuất*, không có ô "Nhắc sau N ngày"; *Rút về bản thảo* hỏi xác nhận rồi mới đưa chương ra khỏi kho; bấm *Giữ lại* thì không gửi request |
| RDS-V43 | Góp ý kịch bản (spec V3 §5.7): thẻ góp ý hiện "trên bản vX" (GY-2); nút *Mở lại* cho người góp ý, một lần, có ô lý do (GY-4); Producer góp ý được trong `ScriptTab` như Editor (GY-5, bỏ điều kiện `isEditor` ở `ScriptTab.tsx:161`); khi `Draft` đọc bản gửi gần nhất kèm dải "Đang hiển thị bản gửi gần nhất (vX)…", chương chưa gửi thì trạng thái trống "Writer chưa gửi bản thảo đầu tiên" (GY-1); so nhanh dòng giữa bản lúc góp ý và bản gửi sau (GY-2); *Mở lại* ẩn hẳn sau lần xử lý thứ hai (GY-4); sau `Frozen` ẩn mọi nút góp ý (GY-6); nút *Góp ý kịch bản* ở Kho mở cùng một route `SubmittedScriptPane` cho Producer và Editor (GY-7) | `ScriptCommentCard.tsx`, `ScriptReviewSidePanel.tsx`, `SubmittedScriptPane.tsx`, `ScriptTab.tsx`, `ScriptEditorView.tsx`, `chapter.service.ts`, locales `vi`/`en` | STY-17 | Producer, Editor góp ý ở cả hai màn; *Mở lại* chỉ hiện một lần; không có nút góp ý khi `Frozen` |

#### Đợt V5 · Publisher

CF5 không đổi (spec §1). Chỉ kiểm.

| ID | Việc | File đích | Phụ thuộc BE | Tiêu chí xong |
|---|---|---|---|---|
| RDS-V50 | Tab Cốt truyện chỉ đọc trên Tổng quan Series của Publisher; nav Publisher giữ nguyên (không có `crew`, không có Kho kịch bản) | `buildNav.ts` nhánh `PUBLISHER`, `SeriesHeader` | STY-02..04 | `PublisherSeriesDetailView`, `PublisherChapterManageView` test xanh |

### 6.4. Rủi ro

| Rủi ro | Giảm thiểu |
|---|---|
| FE làm trước BE thì gọi API chưa có | Mỗi task ghi phụ thuộc BE; chỉ nhận task khi Hợp đồng API đã ghi vào plan 31/32 (plan README §2). V0 và RDS-V12, V16, V20 (phần UI), V23, V31 làm được ngay |
| Bỏ ba màn crew làm vỡ deep link và test | Route `crew` chuyển hướng + `?crew=1`; `legacyRedirectTargets` thêm ca; chuyển test sang dialog trước khi xoá màn |
| Tab cấp Series làm sáng sai mục sidebar | Ghi `isActive` tường minh cho `seriesOverview` ở ba route con; thêm ca vào `buildNav.test.ts` |
| Hộp Gate 1 và hộp gỡ thành viên phình to (đã 678 dòng) | Tách khối cảnh báo, khối việc dở thành component con trong cùng đợt; không đổi hành vi cũ |
| Đụng file lớn (`ScriptEditorView` 3.626, `PageReviewPanel` 1.546) cùng lúc với RDS-13, RDS-16 | Làm RDS-V trước codemod RDS-08 của thư mục đó, hoặc cùng một worktree; không để hai agent cùng sửa một file |
| Series cũ còn `DraftPerStep` (X12a) | Đọc giá trị không còn trong kiểu thì hiện nhãn trung tính, không ném lỗi |
| Chữ ghi cứng tiếng Việt trong file đụng tới (vd `StudioMembersView` có fallback "Xóa", "Hủy") | Đụng file nào thì chuyển chuỗi của phần đó sang locales vi/en; `i18n:check` chạy khi nghiệm thu đợt |

### 6.5. Test bị ảnh hưởng

**Đơn vị (Vitest):** `buildNav.test.ts`, `routes.producer.test.tsx`, `routes.contributor.test.tsx`, `producerBreadcrumb.test.ts`, `legacyRedirectTargets.test.ts`, `navSwitchTargets.test.ts`, `memberLanding.test.ts`, `SeriesCrewView.test.tsx`, `EditorSeriesCrewView.test.tsx`, `SeriesCrewList.test.tsx`, `SeriesOverviewView.test.tsx`, `ProducerStudioOverview.test.tsx`, `StudioMembersView.test.tsx`, `StartProductionModal.test.tsx`, `PreProductionTab.test.tsx`, `GridTab.test.tsx`, `ScriptEditorView.test.tsx`, test của `PageReviewPanel`/`ChapterReviewTab`.

**E2E (Playwright, `e2e/specs/`):**
- `10-ctr07-four-levels.spec.ts`: không nhắc `crew` (đo 2026-12-16), nên chú thích "cập nhật cho mục `crew`" ở RDS-09 chỉ còn nghĩa là chạy lại. Phần bị ảnh hưởng thật là C1 đi 4 cấp (sidebar cấp 3 bớt một mục) và C3 breadcrumb Series (thêm nhãn tab). Người dùng CTR07 ở 2 Studio nên RDS-V03 không đổi luồng vào.
- `04-studio-workspace-producer.spec.ts`: Producer 1 Studio vào thẳng cấp 2 (RDS-V03).
- `07-script-flow-typing-experience.spec.ts`: Writer tạo chương, trần trang (RDS-V20, V21).
- `05-series-bible-collaboration.spec.ts`: nhãn *Đã khoá Canon* (RDS-V31).
- `01-landing-and-navigation.spec.ts`: chạy lại sau V0.
- **Kho kịch bản theo 3 vai (lưu ý từ mock, 2026-12-16):** mỗi vai một case riêng. Producer: nút *Bắt đầu sản xuất* chỉ ở tầng Sẵn sàng, sửa được ô N. Writer: *Viết kịch bản*, *Rút về bản thảo*, khối *Kịch bản ngoài kho*, N chỉ đọc. Editor: xem kho, *Góp ý kịch bản*, không thấy *Bắt đầu sản xuất* và *Rút về bản thảo*, N chỉ đọc.
- **Một cấu trúc điều hướng (lưu ý từ mock):** tab trên thanh tiêu đề Series và mục sidebar cùng dựng từ `buildNav`, không tách bộ riêng như tab Planner của mock.

Chạy theo `run_module_tests.ps1` của module đụng tới, không chạy cả bộ.

### 6.6. Tiêu chí xong chung

- Mọi task: `npm run typecheck`, `npm run i18n:check`, `copy:check`, `ui:debt` không tăng ở file đụng tới; test đơn vị của file đụng tới xanh.
- Không còn mục `crew` trong sidebar; Kho kịch bản và Cốt truyện là tab, không phải mục sidebar; mọi mục còn lại của `buildNav` giữ nguyên.
- Không còn `DraftPerStep` trong FE; không có At Risk, chia việc 1 chạm, người phụ trách mặc định.
- Chữ trên màn khớp bảng nhãn §12, §13, §14 của spec V3.
- Mỗi đợt có ảnh chụp sáng và tối, 1440px, Kiên duyệt.

### 6.7. Câu hỏi chờ Kiên

| # | Câu hỏi | Gợi ý |
|---|---|---|
| V-Q1 | Writer, Editor có thấy tab Kho kịch bản không (spec §3, §10) | **Đã chốt 2026-12-16:** cả hai thấy, nút theo vai (spec V3 §5.3). Gợi ý cũ: Editor xem, Writer không |
| V-Q2 | RDS-V có thuộc nhãn `hold` của Giai đoạn B trở đi không | Không. RDS-V là luồng V3, làm trên bộ `v2` với primitive sẵn có, song song B0 |
| V-Q3 | Tab cấp Series là route con (`/script-pool`, `/story`) hay `?tab=` trên Tổng quan | Route con: deep link rõ, thông báo X9 trỏ thẳng được, `markActiveNavItem` không phải đọc query |
| V-Q4 | Nút Ê-kíp đặt ở `SeriesHeader` trong trang hay ở header AppShell cạnh `SeriesSwitcher` | `SeriesHeader` trong trang, cùng hàng với dải tab; header AppShell giữ cho breadcrumb |
| V-Q5 | Producer 1 Studio bấm *Tất cả Studio* trên sidebar có bị chuyển thẳng vào Studio không | Không. Chỉ chuyển ở lần vào sau đăng nhập; danh sách vẫn mở được để tạo Studio mới |
| V-Q6 | `PIPELINE_STAGE_READY` là cảnh báo chung đầu tab (spec §5.3 [Chờ chốt]) | **Đã chốt 2026-12-16 (spec MK-9):** không cảnh báo đầu tab, không tắt nút. Hộp Gate 1 hiện `Alert` warning khi Ê-kíp chưa có Artist hoặc Letterer. Gợi ý cũ: có |
| V-Q7 | Thứ tự làm: V0 → V1 (phần không chờ BE: V12, V16) → V2 (V20, V23) trước khi BE STY-12/13, UHC-07/08 xong | Có. Phần phụ thuộc BE nhận khi Hợp đồng API đã ghi |
