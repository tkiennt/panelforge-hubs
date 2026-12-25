# 35 · Gỡ toàn bộ Lucian UX/UI (`LUC`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Yêu cầu:** Kiên, 2026-12-23: "gỡ bỏ toàn bộ lucianlab, thay thế bằng component thường".
> **Liên quan:**
> - [33](../33_V3_UI_REDESIGN_PLAN.md) RDS-21 ("gỡ 36 module CSS Lucian") đang xếp cuối đợt V3, sau khi có Figma. Plan này kéo phần Lucian lên làm ngay trên bản sắc phẳng hiện tại; RDS-21 chỉ còn phần token `v2` và CSS riêng theo màn.
> - [IDENTITY_REVIEW](IDENTITY_REVIEW.md) Q-J: yêu cầu này chọn "gỡ toàn bộ", rộng hơn J1/J2.
> - [13](13_SHARED_UI_CONSOLIDATION_PLAN.md) QĐ-1 đã xoá 9 component Lucian chết; D4 (gộp ba EmptyState) và D10 (gộp ConfirmDialog) vẫn đúng hướng.
> **Lập ngày:** 2026-12-23. **Trạng thái:** Kiên duyệt 2026-12-23, chọn đúng khuyến nghị LQ-1..6 (§5). LUC-0..5 đã merge vào `trungkien` (§6); còn xem bằng mắt toàn app (TASK-96.5).
> **Đo trên:** FE `trungkien` @ `1d76b86e`, tính cả thay đổi chưa commit. Đếm bằng một script Node đọc các file đã được git theo dõi trong `src` (bỏ test). Script kiểm tra file nào import từng file CSS và class nào của nó xuất hiện trong TSX/TS; các class tên chung chung (`on`, `ok`, `active`, `open`…) được loại riêng.

---

## 1. Hiện trạng

| Mục | Số |
|---|---|
| File CSS `src/styles/modules/lucian/lucian-*.css` | 34 file, 4.681 dòng |
| … đang chạy (component import thẳng, có class được dùng) | 24 file, khoảng 3.120 dòng |
| … chết (không được nạp, hoặc chỉ component không ai dùng import) | 10 file, khoảng 1.560 dòng |
| `modules/lucian/index.css` | 12 dòng, **không ai import** |
| `styles/tokens/lucian-tokens.css` (`--ux-*`) | 79 dòng, nạp qua `tokens/index.css:1`. 221 lần `var(--ux-*)` trong 26 file, gần như chỉ trong CSS Lucian; ngoài đó còn 1 chỗ ở `SegTabs.tsx:83` |
| Component `shared/components/lucian/` | `CollapsibleNavRail` (chết), `LucianInlineAlert`, `TypeToConfirmModal` + 3 test + `index.ts` |
| Component port thẳng bằng TSX | `LucianPanelSelect` (#031), `ArtworkVersionStrip` (#176), `InkStageWorkspaceBar` và `PencilStageWorkspaceBar` (#039, 0 nơi dùng), `ArtistAuxiliaryRadialMenu` (#011, 0 nơi dùng) |
| File `src` có nhắc "lucian" | 96 (gồm CSS, comment, tên test) |
| Skill | `panelforge-fe/.agents/skills/lucian-uxui/`, `panelforge-hub/.agents/skills/lucian-uxui/`, `panelforge-hub/.claude/skills/lucian-uxui/` |
| Tài liệu hub có nhắc | `RDS_TOKEN_MAP.md` 16, `13_…` 12, `DESIGN_RULES.md` 8, `26_…` 7, `AGENTS.md` 3 (dòng 6, 22, 53 ghi "Lucian UX/UI" là một phần stack FE), các plan khác 1–4 |

### 1.1. Phần đang chạy: ai dùng, thay bằng gì

"Dùng bởi" là số file khác import component đó (độ rộng ảnh hưởng). ✎ = file đang có thay đổi chưa commit của phiên khác.

| Phần tử | CSS (dòng) | Component | Dùng bởi | Thay bằng |
|---|---|---|---|---|
| #072 Alert | 213 | `shared/ui/Alert.tsx` (+ `LucianInlineAlert`) | 157 | Viết lại `Alert` bằng Tailwind + token `studio-*` theo quy tắc phẳng của FEEDBACK §1 (viền 1px theo tone, nền tint, `radius-md`). Xoá `LucianInlineAlert`, 2 nơi dùng đổi sang `Alert` |
| #269 ConfirmDialog | 232 | `shared/ui/ConfirmDialog.tsx` (2 class `pf-delete-*`), `TypeToConfirmModal` | 16 + 3 | Bỏ 2 class sang Tailwind. Xoá `TypeToConfirmModal`: `ScriptEditorModals.tsx` gọi `ConfirmDialog variant="type-to-confirm"` (đã có sẵn) |
| #439 Skeleton shimmer | 67 | `dashboard/Skeleton.tsx` (`SkeletonBone`) | 65 | `SkeletonBone` chỉ bọc lại `shared/ui/Skeleton`. Bỏ lớp `u439-bone`, dùng `Skeleton` trực tiếp (LQ-3) |
| #416 Tab panel | 35 | `dashboard/SegTabs.tsx` ✎ | 40 | Giữ API `SegTabs`/`SegTabPanel`; bỏ `u416p` và `--ux-ease`, thay bằng `--studio-ease-standard` |
| #440 Empty state | 145 | `dashboard/DashboardEmptyState.tsx` | 5 | Đổi sang `shared/ui/EmptyState` (plan 13 D4), xoá `DashboardEmptyState` |
| #090 Error state | 243 | `dashboard/DashboardErrorState.tsx` | 11 | `Alert tone="danger"` kèm nút **Thử lại** (FEEDBACK §1: lỗi tải dữ liệu thì dùng alert inline). Giữ tên component làm vỏ mỏng để 11 nơi dùng không phải sửa |
| #472 Storage/phase bar | 28 | `PhaseBar`, `StageStackBar`, `StorageMeter` | 10 + 11 + ? | Thanh `div` Tailwind + token trạng thái, chặn chia cho 0 (§3.3); dùng lại `ProgressBar` khi chỉ có một đoạn |
| #163 Bullet bar | 33 | `dashboard/BulletBar.tsx` | 6 | Như trên |
| #095 Stacked bar | 41 | `dashboard/StackedBarChart.tsx` (+ bản ở `roles/producer/components/`) | 8 | Như trên |
| #426 Odometer | 56 | `dashboard/Odometer.tsx` | 3 | Số tĩnh `font-mono tabular-nums` (LQ-1) |
| #286, #417 Sidebar | 37 + 59 | `AppShellSidebar.tsx`, `Sidebar.tsx` | 3 | Chuyển 6 class vào `sidebar-theme.css` (vốn đã giữ chuyển động sidebar) hoặc Tailwind. Gắn với RDS-09 / IDENTITY Q-G (bỏ 4 theme) nếu làm cùng lúc |
| #040c Chapter rail | 136 | `ChapterFrame.tsx`, `ChapterRail.tsx` | 3 + 3 | Tailwind trong component; cột trượt dùng `transition-[width]` + `prefers-reduced-motion` |
| #430 Chapter switcher | 342 | `production/ChapterSwitcher.tsx` | 1 | Viết lại trên `Popover` của `shared/ui` (RDS-S2; dùng `@floating-ui/react` đã có trong `package.json:48`, hoặc `popover` gốc của trình duyệt) + ô tìm `SearchInput` + `PhasePill` |
| #074 Notification bell | 331 | `collaboration/NotificationBell.tsx` ✎ | 2 | Nút `IconButton` + `Popover` như trên, danh sách dòng Tailwind, `CountChip` cho số chưa đọc |
| #093 Needs-you | 88 | `needs-you/NeedsYouPanel.tsx` | 6 | `Card`/`Panel emphasis='attention'` (§4.8.4) |
| #178, #433 Task card / assign bar | 42 + 86 | `task-board/TaskCard.tsx`, `AssignBar.tsx` | 4 + 1 | Tailwind trong component, `Card interactive` |
| #299 Usage chips | 53 | `studio-overview/StudioUsageChips.tsx` | 1 | `CountChip` / `Badge` + `ProgressBar` |
| #238 Health dot | 38 | `admin/.../SystemHealthView.tsx` | 1 | `Badge` có `dot` (1 class) |
| #285 Member rows | 509 (dùng 2/27 class) | `producer/modals/SeriesMembersModal.tsx`; thêm đoạn trong `workspaceShelf.css:619` + `WorkspaceShelfSections.tsx` | 2 | `Avatar`/`AvatarInitials` + `.ws-role-badge` có sẵn. Bỏ 25 class thừa |
| #424 FAQ | 147 | `reader/views/ReaderPricingView.tsx` | 1 | `<details>`/`<summary>` gốc + Tailwind |
| #031 Panel select | 187 | `writer/.../LucianPanelSelect.tsx` | 1 (`ScriptRightBiblePanel`) | `Select` của `shared/ui`; nếu cần dòng phụ và huy hiệu thì làm listbox trên `Popover`. Đổi tên thành `PanelSelect` |
| #176 Version strip (TSX) | — | `artist/.../ArtworkVersionStrip.tsx` | 3 | Viết lại bằng Tailwind (chip `v1 v2…`, DESIGN_RULES §3.4) |

### 1.2. Phần chết (xoá, giao diện không đổi)

- 7 file chỉ được khai báo trong `modules/lucian/index.css` (vốn không được nạp): `lucian-036`, `-088`, `-091`, `-104`, `-117`, `-122`, `-250`; cùng `index.css`.
- `lucian-444-ai-steps.css`: không ai import. DESIGN_RULES §3.4 vẫn nhắc #444 cho `AiChapterSteps`, nên kiểm tra component đó lấy style từ đâu trước khi xoá.
- `lucian-040.css` + `CollapsibleNavRail.tsx` + test + `app/AppShellRail.tsx`: chỉ re-export, không ai import.
- `lucian-011.css` + `ArtistAuxiliaryRadialMenu.tsx`: 0 nơi dùng.
- `InkStageWorkspaceBar.tsx`, `PencilStageWorkspaceBar.tsx` (#039): 0 nơi dùng.

## 2. Nguyên tắc

1. **Thay bằng primitive có sẵn** trong `src/shared/ui/` (DESIGN_RULES §4.9). Thiếu thì thêm biến thể vào primitive, không tạo thư mục UI mới. Không còn class `u###-*`, `pf-delete-*` hay biến `--ux-*`.
2. **Giữ API và `data-testid`.** Component nhiều nơi dùng (`Alert`, `ConfirmDialog`, `SegTabs`, `DashboardErrorState`, `PhaseBar`…) chỉ đổi phần bên trong, giữ props, để nơi gọi không phải sửa. Plan 33 RDS-05 sau này thay ruột primitive cũng không vướng.
3. **Theo bản sắc phẳng đã chốt** (IDENTITY_REVIEW Q-C, Q-D): không bóng, không kính mờ, viền 1px, token `studio-*`, chữ ≥ 12px, font Inter.
4. **Giấy phép MIT.** Dòng ghi nguồn `Lucian UX/UI Prompt #… · MIT License` chỉ được xoá khi code dẫn xuất đã được viết lại thật. Đổi tên class mà giữ nguyên cấu trúc và CSS thì vẫn là bản dẫn xuất, phải giữ dòng ghi nguồn. Vì vậy mỗi phần tử ở §1.1 phải được viết lại, không chỉ đổi tên.
5. **Chuyển động:** chỉ giữ chuyển động có mục đích (mở/đóng cột, popover), luôn có nhánh `prefers-reduced-motion`. Bỏ hiệu ứng trang trí (lăn số, shimmer, nảy lò xo).

## 3. Các đợt

Mỗi đợt là một commit (hoặc một nhóm commit nhỏ) trên `{work-branch}` của FE. Kiểm tra cuối mỗi đợt: `npm run typecheck`, `npm run ui:check`, `npm run i18n:check`; test của module bị đụng qua `run_module_tests.ps1` (không chạy cả suite); xem tận mắt các màn ở cột "Kiểm tra bằng mắt" trong trình duyệt, cả sáng lẫn tối.

| ID | Việc | File | Kiểm tra bằng mắt |
|---|---|---|---|
| **LUC-0** | Xoá phần chết §1.2 (sau khi kiểm tra #444 và `AiChapterSteps`) | ~16 file | Không cần (không có màn nào dùng) |
| **LUC-1** | Primitive dùng chung: `Alert` (+ xoá `LucianInlineAlert`), `ConfirmDialog` (+ xoá `TypeToConfirmModal`), `SkeletonBone`, `SegTabs`, `DashboardEmptyState` → `EmptyState`, `DashboardErrorState` → `Alert` + Thử lại, thanh tiến độ #472/#163/#095, `Odometer` | ~14 file primitive + 2 nơi gọi `LucianInlineAlert` + 1 nơi gọi `TypeToConfirmModal` + 5 nơi gọi `DashboardEmptyState` | Gallery dev (`app/dev/UiGalleryView`), Tổng quan Studio, Tổng quan Series, Admin dashboard, hộp xoá chương |
| **LUC-2** | Khung: sidebar #286/#417, cột chương #040c, `ChapterSwitcher` #430, `NotificationBell` #074. Cần có `Popover` trong `shared/ui` trước (RDS-S2) | ~8 file + `Popover` mới nếu chưa có | Sidebar mở/thu, bàn Producer/Editor sản xuất chương, chuông thông báo |
| **LUC-3** | Màn riêng: `NeedsYouPanel`, `TaskCard`/`AssignBar`, `StudioUsageChips`, `SystemHealthView`, `SeriesMembersModal` + đoạn #285 trong `workspaceShelf.css`, FAQ `ReaderPricingView`, `LucianPanelSelect` → `PanelSelect`, `ArtworkVersionStrip` | ~11 file | Từng màn tương ứng |
| **LUC-4** | Gỡ token và công cụ: xoá `lucian-tokens.css` và dòng import ở `tokens/index.css:1`; sửa `legacyTokens.test.ts` (phần `--ux-*`); xoá thư mục `styles/modules/lucian/`; xoá comment và tên test nhắc Lucian (96 file, phần lớn chỉ là comment); xoá 3 thư mục skill `lucian-uxui` (LQ-4) | FE ~40 file chỉ đổi comment/test; hub 2 thư mục skill | Toàn app một lượt (đổi token có thể lộ chỗ sót) |
| **LUC-5** | Chặn tái phát: thêm luật vào `ui:check`: cấm import `styles/modules/lucian`, cấm class `u\d{3}`, cấm `var(--ux-`. Sửa tài liệu: `AGENTS.md:6,22,53` bỏ "Lucian UX/UI" khỏi stack; `DESIGN_RULES.md` §1.7 (đoạn "Lucian ports") và §3.4 (nhắc #176, #444); plan 33 RDS-21 ghi đã làm phần Lucian; `RDS_TOKEN_MAP.md` bỏ các dòng `lucian-*`; IDENTITY_REVIEW Q-J đánh dấu xong | 1 script FE + ~5 tài liệu hub | — |

**Backlog:** TASK-96 (cha); LUC-0..5 = TASK-96.1..96.6.

**Chia chủ file khi chạy song song (2026-12-23):** LUC-0, LUC-1, LUC-2, LUC-3 chạy cùng lúc, mỗi đợt một worktree.
- LUC-1 sở hữu cả thư mục `shared/components/lucian/` (kể cả `CollapsibleNavRail` + test, `AppShellRail.tsx`) và `shared/ui/dashboard/index.ts`.
- LUC-2 sở hữu `shared/ui/index.ts` (thêm `Popover`). Nếu LUC-1 cần sửa file này thì để LUC-2 làm và ghi lại.
- LUC-0 chỉ xoá các file CSS chết, `modules/lucian/index.css`, `ArtistAuxiliaryRadialMenu`, `InkStageWorkspaceBar` và `PencilStageWorkspaceBar`.
- Không đợt nào merge vào `trungkien` khi thư mục làm việc chính còn thay đổi chưa commit (bỏ bóng, Inter); mỗi đợt commit trên nhánh riêng và báo tên nhánh.

**Thứ tự gốc:** LUC-0 → LUC-1 → (LUC-2 ∥ LUC-3) → LUC-4 → LUC-5. LUC-2 và LUC-3 không đụng file của nhau nên có thể làm song song trong hai worktree riêng. LUC-4 phải đi sau cùng, vì xoá `--ux-*` sớm sẽ làm hỏng các CSS còn sót.

**Ước lượng thay đổi:** xoá khoảng 4.770 dòng CSS (34 file + `index.css` + `lucian-tokens.css`), khoảng 600 dòng TSX của các component bị xoá; thêm lại khoảng 700–1.000 dòng Tailwind trong các component viết lại. Cỡ này là ước lượng, chưa đo.

## 4. Phối hợp và rủi ro

- **Phiên khác đang sửa:** `NotificationBell.tsx`, `SegTabs.tsx`, `Surface.tsx` và nhiều CSS đang có thay đổi chưa commit (bỏ bóng, font). Phải chờ Kiên commit các thay đổi đó trước LUC-1. File của luồng Writer (`ScriptEditorModals.tsx`, `ScriptRightBiblePanel.tsx`, `LucianPanelSelect.tsx`) để làm sau khi phiên Writer xong (LUC-1 phần `TypeToConfirmModal` và LUC-3 phần `PanelSelect`).
- **`Alert` có 157 nơi dùng.** Đổi ruột là đổi giao diện toàn app. Chụp ảnh trước/sau ở gallery dev và 3–4 màn có nhiều alert (StartProductionModal, PageReviewPanel, AiAssistPanel).
- **`Popover` chưa có trong `shared/ui`** (RDS-S2 đang chờ chọn thư viện). LUC-2 phụ thuộc quyết định này (LQ-2).
- **Trùng việc với plan 33.** RDS-05 sẽ viết lại primitive theo kiểu adapter. Plan này chỉ thay ruột Lucian, giữ API, nên RDS-05 vẫn làm tiếp trên nền đó; không viết primitive hai lần.

## 5. Quyết định (Kiên chốt 2026-12-23: theo khuyến nghị)

Chốt: LQ-1 bỏ lăn số · LQ-2 `popover` gốc + `@floating-ui/react` · LQ-3 `animate-pulse` · LQ-4 xoá 3 thư mục skill `lucian-uxui` · LQ-5 làm ngay · LQ-6 task Backlog riêng, liên kết TASK-90.

| ID | Câu hỏi | Lựa chọn | Khuyến nghị (đã chốt) |
|---|---|---|---|
| LQ-1 | Bỏ hiệu ứng lăn số (`Odometer`, #426) không? | Bỏ, hiện số tĩnh · Giữ, tự viết lại | **Bỏ.** Hiệu ứng trang trí, không giúp đọc số |
| LQ-2 | `Popover` cho `ChapterSwitcher` và `NotificationBell` dùng gì? | `@floating-ui/react` (đã có, chưa dùng) · `popover` gốc + CSS anchor · Radix/React Aria (RDS-Q6) | **`popover` gốc + `@floating-ui/react` để định vị.** Không thêm thư viện; khớp Modern Web Guidance và RDS-S2 |
| LQ-3 | Skeleton: giữ shimmer chạy ngang hay dùng `animate-pulse`? | `animate-pulse` của `shared/ui/Skeleton` · giữ shimmer | **`animate-pulse`.** Đúng DESIGN_RULES §4, bớt một lớp CSS |
| LQ-4 | Xoá skill `lucian-uxui` (3 thư mục) để agent không port thêm? | Xoá · Giữ nhưng cấm dùng trong DESIGN_RULES | **Xoá.** Còn skill là còn agent gọi nó |
| LQ-5 | Làm ngay hay gộp vào đợt V3 (RDS-21)? | Ngay, theo §3 · Chỉ LUC-0 bây giờ, phần còn lại theo RDS | **Ngay.** Bản sắc phẳng đã đổi phần lớn CSS Lucian thành sai luật (bóng, blur, bo riêng); chờ Figma thì nợ còn kéo dài |
| LQ-6 | Có tạo task Backlog không? | Một task cha `LUC` + 6 task con theo §3 · Ghi vào TASK-90 của plan 33 | **Task riêng**, gắn liên kết tới TASK-90 (RDS-21) |

## 6. Nhật ký

| Ngày | Nội dung |
|---|---|
| 2026-12-23 | Lập plan từ yêu cầu của Kiên; số đo ở §1 |
| 2026-12-23 | Kiên duyệt plan, chốt LQ-1..6 theo khuyến nghị |
| 2026-12-23 | LUC-3 xong code trên nhánh FE `feature/luc-3-fe` (8 commit, chưa merge). Bỏ hết hiệu ứng trang trí của 8 phần tử. Khác plan: `TaskCard` giữ Tailwind riêng vì là `<button>`, không dùng `Card interactive`; banner `SystemHealthView` dùng chấm tĩnh thay `Badge dot`; `PanelSelect` là `<select>` gốc, bỏ huy hiệu CH/P#. Test #093 dời khỏi `dashboardMotion.test.tsx` sang `NeedsYouPanel.test.tsx`. `SeriesMembersModal.test.tsx` fail 9 ca từ trước (mock thiếu `getSeriesCandidates`). Chưa xem bằng mắt vì không có API chạy |
| 2026-12-23 | LUC-0 xong trên FE `feature/luc-0-fe` @ `9c7de4d2` (chưa merge): xoá 15 file (`index.css`, 10 CSS Lucian chết gồm cả #444, `ArtistAuxiliaryRadialMenu`, `Ink/PencilStageWorkspaceBar` + test) và mục của chúng trong allowlist, debt baseline, fixture `css-colors-before.json`. #444: `AiChapterSteps` không tồn tại, không ai dùng `u444a-*`, nên xoá; LUC-5 sửa DESIGN_RULES §3.4. Typecheck sạch; ui:check còn 2 vi phạm có sẵn trên base (`EmailTemplatesCard.tsx:231`, `SubmittedScriptPane.tsx:345`) |
| 2026-12-23 | LUC-2 xong code trên FE `feature/luc-2-fe` (5 commit `4cd19902`..`002cd777`, chưa merge). Thêm `shared/ui/Popover` (`popover="auto"` gốc + `@floating-ui/react`, trigger dạng render-prop, nội dung nhận `close`). `ChapterSwitcher`, `NotificationBell` dựng lại trên `Popover`; `ChapterFrame`/`ChapterRail`, `AppShellSidebar` bỏ CSS #040c/#417/#286. Bỏ hiệu ứng trang trí (viên trượt, nền chọn trượt, so le, chuông rung); giữ cột chương co giãn, nhóm đã phát hành mở ra, menu sidebar mờ rồi hiện khi đổi cấp (`.pf-sb-step` trong `sidebar-theme.css`), đều có nhánh reduced-motion. `Sidebar.tsx` không có phần Lucian nên không đổi. `NotificationBell` giữ ý thay đổi chưa commit của Kiên; khi Kiên commit bản đó sẽ xung đột với nhánh này ở `.tsx` (lấy bản luc-2). Xem bằng mắt chuông, sidebar, cột chương (sáng/tối); `ChapterSwitcher` chỉ có test |
| 2026-12-23 | LUC-1 xong code trên FE `feature/luc-1-fe` @ `f85a1f41` (4 commit, chưa merge). `Alert` một khối phẳng (viền 1px tone 25%, nền tint 6%, `radius-md`); `className` chứa `rounded-none` vẫn ra dải ngang đầu workspace. `ConfirmDialog` bỏ `pf-delete-*`, ô nhập dùng `Input`. Xoá cả `shared/components/lucian/` và `AppShellRail.tsx`; `DashboardEmptyState` xoá, 4 nơi gọi sang `EmptyState`. `DashboardErrorState` = `Alert` danger + nút Thử lại, giữ đếm ngược tự thử và `data-testid`. Bỏ hết hiệu ứng: hiện dần sau skeleton (`u439-in` ở `KpiCard`, `Panel`), lăn số, mọc thanh (#472/#163/#095), trượt `SegTabPanel` (prop `order` thành tuỳ chọn, không dùng). `StackedBarChart` của producer giữ chuyển chiều cao khi đổi kỳ. Không sửa `shared/ui/index.ts`. Typecheck, i18n:check sạch; ui:check còn 2 vi phạm có sẵn (như LUC-0). Test `shared/ui` 76/76; producer/writer/admin/workspace 434 ca, 2 ca era của `ScriptEditorView` quá 5 s khi chạy chung, chạy riêng thì qua. Đã xem gallery dev sáng/tối; chưa xem các màn thật vì không có API. Lệch: `dashboardMotion.test.tsx` cũng bị LUC-3 sửa (dời #093), có thể đụng khi gộp |
| 2026-12-23 | LUC-4 xong code trên FE `feature/luc-4-fe` (2 commit `0c80a2c0`, `dde2fb49`, chưa merge) và hub `1bda1f1`. Xoá `lucian-tokens.css`, cả thư mục `styles/modules/lucian/` (24 file), skill `lucian-uxui` ở FE và hub (`.claude/skills/lucian-uxui` của hub chỉ là junction). Trước khi xoá không còn import CSS Lucian hay `var(--ux-` nào; chỗ còn sót là class `.ux` trên `<dialog>` của `Modal`/`Drawer`, đã bỏ và chuyển con trỏ nút, viền focus trong dialog vào `@layer base` của `index.css`. Test id `lucian-confirm-modal` đổi thành `confirm-modal`. Không còn dòng ghi nguồn MIT trong `src`. Typecheck sạch, ui:check/i18n:check không vi phạm mới; test themes, `shared/ui`, AppShell qua, `ArtistDeskView.test` hỏng 3 ca có sẵn trên base. Mới xem bằng mắt gallery dev và trang giá Reader (sáng/tối); các màn cần đăng nhập chưa xem |
| 2026-12-23 | Merge vào FE `trungkien`: commit thư mục làm việc trước khi gộp `27165794`, `f5cae0bb`, `f3bf0de4`, `0db60e2d`; LUC-0 `655ac9fd`, LUC-1 `bbf01988`, LUC-2 `dfe3cec4`, LUC-3 `cb040c69`, sửa allowlist `fc66d880`, LUC-4 `71e1b854`. `src` không còn file, token `--ux-*`, class `u###-*` hay comment Lucian ngoài 17 chỗ ở dưới |
| 2026-12-23 | LUC-5 (TASK-96.6): FE `f1282eb1` thêm luật cứng `lucian` vào `ui:check` (import `styles/modules/lucian`, class `\bu\d{3}[a-z]?-`, `var(--ux-`), quét cả `.ts/.tsx` và `.css`. 17 chỗ còn lại vào `ui-baseline.json`: hook tone `u070-type-*` ở `Toast.tsx` (test `ToastContext.test.tsx` dùng) và 16 selector `u074-*` chết ở `UserProfileView.css` (chuông cũ, LUC-2 đã bỏ). Hub: AGENTS.md (Base UI thay Lucian trong stack FE), DESIGN_RULES §1.7/§3.4/§4.9 (+ dòng cấm port lại), plan 33 RDS-21, RDS_TOKEN_MAP, IDENTITY_REVIEW Q-J, plan 13 |
