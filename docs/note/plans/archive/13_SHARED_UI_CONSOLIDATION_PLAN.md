# 13 · GOM COMPONENT DÙNG CHUNG FRONTEND (`SUI`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Chuẩn:** `.agents/AGENTS.md` §7–8, `docs/spec/DESIGN_RULES.md`, `docs/standards/SYSTEM_DEFINITIONS_AND_COMPONENT_IMMUTABILITY.md`.
> **Liên quan:** [08_UI_QUALITY_PLAN.md](08_UI_QUALITY_PLAN.md) (quét token/màu/chữ nhỏ toàn bộ), [09_MODERN_WEB_PLAN.md](../09_MODERN_WEB_PLAN.md) (`<dialog>`, focus, Popover). Plan này chỉ lo **gom primitive và thay markup tự dựng**; không lặp lại hạng mục của UIQ/MWG.
> **Lập ngày:** 2026-12-03 · **Đo trên:** `panelforge-fe` commit `ab1915d7`, không tính `*.test.tsx`. Chỉ đọc code, chưa sửa.
> **Trạng thái (2026-12-07, FE `trungkien` `54612347`):** SUI-01..09 xong, đã vào `trungkien` (cuối: merge `2378b290`). Backlog: TASK-26 (26.1–26.9). Số liệu §1–§2 là mốc đo ngày 03/12, không cập nhật lại.

Nguyên tắc chung cho mọi đợt:
- Mở rộng primitive theo OCP: chỉ thêm optional prop có default, không đổi nghĩa prop cũ, không đổi default.
- Thay markup theo từng file, mỗi commit một nhóm màn hình; không đổi hành vi, chỉ đổi cách dựng.
- Không chạm theme sidebar (`--sb-*`, `.pf-sb-*`, `SIDEBAR_THEMES`).
- Test hẹp: `src/shared/ui/ui.test.tsx`, `src/shared/ui/dashboard/dashboard.test.tsx` và test của file bị thay; `npm run typecheck`. Không chạy full suite.

---

## 1. Kiểm kê component dùng chung

### 1.1. Ba bộ primitive song song

| Bộ | Vị trí | Nội dung | Trạng thái |
|---|---|---|---|
| **A · chuẩn** | `src/shared/ui/` (barrel `shared/ui/index.ts`, 132 file import) | Surface (PageHeader, SectionHeader, Card, CardHeader, CardBody), Button/IconButton, Badge/StatusBadge, CountChip, Alert, Avatar, Modal, Drawer, ConfirmDialog, Field (Field, Input, Select, Textarea, SearchInput), Tabs, EmptyState, Skeleton, ProgressBar, Metric, StatKpiCard, Toast, Sidebar, `charts/`, `motion/` | Đang dùng, có focus-visible ở Button/Modal/Tabs/Field |
| **B · dashboard** | `src/shared/ui/dashboard/` (re-export qua barrel A) | Panel, KpiCard, KpiRow, StatusPill, PhasePill, PhaseBar, StageStackBar, StageLegend, BarChart, StackedBarChart, LineChart, HBarList, SegTabs, FilterChips, AvatarInitials, WaitChip, GanttTimeline, ProgressRing, BulletBar, MiniBars, Odometer, SkeletonBone, DashboardEmptyState, DashboardErrorState, `statusTokens`, `format` | Đang dùng; là bộ duy nhất có `dark:` |
| **C · cũ** | `src/shared/components/ui/` | Button (13 variant), Badge, Card (CardTitle/CardContent…), Input, Permission{Button,Field,Guard}, AtmosphericOrbBackground | **Không file nào import** (0 import theo đường dẫn hay barrel) |

Ngoài ra `src/shared/components/lucian/` (12 component Lucian) và `src/shared/components/*` (Toast, Banner, Cover, Lightbox…).

### 1.2. Số nơi dùng (JSX `<Name`, ngoài file định nghĩa)

| Nhóm | Component (số file dùng) |
|---|---|
| Dùng nhiều | Button 50 · Alert 47 · Skeleton 39 · EmptyState 36 · Badge 26 · Card 24 · Panel 21 · CardBody 18 · PhasePill 12 · PageHeader 11 · CountChip 10 |
| Dùng ít (1–8) | PhaseBar 8 · KpiRow 7 · ConfirmDialog 7 (+ hook `confirm()` qua `ConfirmContext`) · Tabs 7 · CardHeader 6 · AvatarInitials 5 · Modal 5 · StatusBadge 5 · StageLegend 5 · KpiCard 4 · StageStackBar 4 · ProgressBar 4 · Select 4 · GanttTimeline 3 · SegTabs 3 · StatusPill 3 · HBarList 3 · Field 3 · TrendCard 3 · Drawer 2 · FilterChips 2 · DashboardEmptyState 2 · DashboardErrorState 2 · SectionHeader 2 · SkeletonBone 2 · IconButton 1 · SearchInput 1 · Textarea 1 · LucianInlineAlert 1 · TypeToConfirmModal 1 |
| **Chết (0 nơi render)** | `shared/ui`: Avatar, Metric, StatKpiCard, ProgressRing, WaitChip, `motion/border-trail`, `motion/text-effect`, `motion/transition-panel` · `shared/components`: IdentityBanner, OfflineStatusBanner (import thừa ở `ScriptEditorView.tsx:95`), EmptyFolderState (import thừa ở `SeriesBibleView.tsx:60`) · `lucian/`: CanvasMinimap, CollapsibleNavRail, GutterSpacingRuler, LayerStackingOrder, LucianConfirmModal, NotificationBellDropdown, PasswordStrengthMeter, TeamInviteAcceptance, UnsavedChangesBar · toàn bộ bộ C |

Ghi chú: một số component chết vẫn có test riêng (`lucian/*.test.tsx`), xoá thì xoá kèm test.

### 1.3. Trùng lặp và API lệch nhau

| # | Cặp trùng | Lệch cụ thể |
|---|---|---|
| D1 | `shared/ui/Button` ↔ `shared/components/ui/Button` | `primary` = cam (A) vs nâu đen `#292524` (C); default `secondary` (A) vs `primary` (C); `loading` vs `isLoading`; size `sm|md` vs `sm|md|lg|icon`; C không có focus-visible, spinner SVG tự vẽ |
| D2 | `Badge` (A, `tone`) ↔ `Badge` (C, `variant`) ↔ `StatusPill` (B, `status` + `dot`) ↔ `PhasePill` (B, `phase`) ↔ `StatusBadge` (A, `kind`) ↔ `CountChip` | 3 hệ màu trạng thái: `SurfaceTone` (Surface), `shared/lib/statusTone.ts`, `dashboard/statusTokens.ts` (446 dòng) |
| D3 | `Card` (Surface) ↔ `Panel` (dashboard) ↔ `Card` (C) | Card: `tone/featured/interactive/as`; Panel: `title/note/actions/icon/count/emphasis/loading/skeletonRows` — Panel thực chất là Card + CardHeader + trạng thái tải |
| D4 | `EmptyState` (A) ↔ `DashboardEmptyState` (B) ↔ `EmptyFolderState` (lucian) | A nhận `action: ReactNode`; B nhận `actionLabel + onAction` |
| D5 | `Skeleton` (A, `width/height`) ↔ `SkeletonBone` (B, `className`) | Cùng việc, khác API |
| D6 | `Avatar` (A, 0 dùng) ↔ `AvatarInitials` (B, có `extractInitials`) ↔ `SpeakerAvatar` (lettering) | 18 chỗ tự tính chữ cái đầu |
| D7 | `Metric` ↔ `StatKpiCard` ↔ `KpiCard` ↔ `TrendCard` | Hai cái đầu chết; KpiCard là chuẩn |
| D8 | `charts/StatBarChart`, `StatLineChart` ↔ `dashboard/BarChart`, `LineChart` | Hai bộ chart SVG |
| D9 | `shared/ui/Toast` (`ToastStack`) ↔ `shared/components/ToastNotification` (`ToastStack`, `ToastItem`) | Hai `ToastStack` cùng tên; `App.tsx:27` lấy type từ bản components |
| D10 | `ConfirmDialog` ↔ `LucianConfirmModal` (0 dùng) ↔ `TypeToConfirmModal` | Bản Lucian bọc lại ConfirmDialog |

### 1.4. Đối chiếu DESIGN_RULES

| Tiêu chí | Kết quả |
|---|---|
| Màu xám lạnh `slate/gray/zinc` | 0 trong shared/ui, shared/components, roles (1 match ở `motion/border-trail.tsx` là chuỗi khác) |
| Chữ < 12px | 4 chỗ `text-[11px]` ở nhãn trục chart: `dashboard/LineChart.tsx:168`, `BarChart.tsx:105,172`, `StackedBarChart.tsx:165`; 2 chỗ ở `roles/reader/views/ReaderChapterView.tsx:723,824` |
| Icon ngoài Lucide | 0 |
| Focus-visible | Có ở Button, Modal, Tabs, Field, Sidebar, SegTabs, FilterChips, KpiCard. Thiếu ở bộ C và ở các thẻ tương tác tự dựng trong roles (1077 `<button>` thô) |
| Reduced-motion | Chỉ `SegTabs`, `DashboardErrorState`, `IdentityBanner` xử lý; `motion/*` (animated-group, in-view) chưa kiểm |
| Dark mode | Bộ B có `dark:`; bộ A (Button, Badge, Card, Alert, Modal) **không có** `dark:` → trộn A và B trên cùng màn hình sẽ lệch khi bật dark |
| Hex cứng | Button A (2), Surface (2), Toast (7), lucian (CanvasMinimap 9, LayerStackingOrder 9, EmptyFolderState 7); roles publisher/artist/guest dùng `#1C1917`, `#737373`, `#E7E7E7` thay token |

---

## 2. Markup tự dựng trong `roles/*` và `shared/features/*`

Số liệu bằng regex, đã loại test. Cột "Primitive" là đích gom.

| # | Mẫu | Số chỗ | Ví dụ (file:dòng) | Khác nhau | Primitive |
|---|---|---|---|---|---|
| P1 | `<button>` thô | 1077 (vs 287 `<Button>`) — artist 146/3, editor 123/40, producer 102/17, writer 73/10, publisher 69/0, admin 15/0, shared/features 402/104 | `BibleEntityDetailModal.tsx` 40, `editor/views/ChapterReviewView.tsx` 39, `pipeline-board/TaskGridBoard.tsx` 37, `collaboration/ArtworkPanel.tsx` 29, `artist/components/desk/ArtistCanvaSidebar.tsx` 28 | Phần lớn là nút icon/toolbar | `Button`, `IconButton` (cần size `xs` + variant `toolbar`) |
| P2 | Card tự code `rounded-* border bg-white` | ~345 khớp, ước ~220 là card thật (vs 91 Card/Panel) | `letterer/views/LettererStudioOverview.tsx:493`, `reader/views/StudioWelcomeView.tsx:69`, `letterer/views/LettererChapterSelectionView.tsx:238`, `letterer/components/LettererChangeRequestList.tsx:147`; tập trung ở `producer/modals/SeriesPresetsModal.tsx` (15), `TaskGridBoard.tsx` (13) | radius lg/xl/2xl; border stone-200, /80, 300, `#E7E7E7`; p-3..p-8 | `Card` + prop `padding`, `radius` |
| P3 | Badge/pill tự dựng | 67 (vs 68 `<Badge>`) + 5 component cục bộ | `editor/views/ScriptReviewView.tsx:904`, `editor/views/script-review/ChecksTab.tsx:219`, `artist/views/ArtistDeskView.tsx:3539`; cục bộ: `admin/.../SystemHealthView.tsx:57`, `admin/.../ResourceUi.tsx:98`, `letterer/components/LettererCellStatus.tsx:25`, `production/PipelineTab.tsx:25`, `task-board/TaskCard.tsx:24` | soft/solid, có/không viền, py-0.5/1 | `Badge` + prop `appearance: 'soft'|'solid'`, `size` |
| P4 | Spinner `Loader2 animate-spin` | 179 (sf 93) | `producer/views/chapter-production/ScriptTab.tsx:320`, `collaboration/ChapterReviewArtworkOverview.tsx:367`, `ArtistCanvaSidebar.tsx:1514` | h-3..h-6, màu cam/violet/không màu | **Mới:** `Spinner` (size, tone, label sr-only); trong nút dùng `Button loading` |
| P5 | Skeleton `animate-pulse` tự dựng | 42 | `editor/views/ReviewView.tsx:1250`, `producer/views/ProducerStudioOverview.tsx:941`, `producer/views/SeriesRevenueView.tsx:409` | | `Skeleton` (đã có, 39 nơi dùng) |
| P6 | Empty state tự dựng | ~60 | `publisher/views/PublisherSeriesInsightsView.tsx:264`, `PublisherRevenueView.tsx:265`, `letterer/views/LettererStudioOverview.tsx:330,441`, `writer/views/ScriptEditorView.tsx:2831`; cục bộ: `provenance/ChapterProvenanceModal.tsx:149`, `collaboration/WorkspaceOverview.tsx:262` | p-6..p-12, có/không icon | `EmptyState` (gộp D4) |
| P7 | Header trang `<h1>` thô | 28 + 3 header cục bộ | `publisher/views/PublisherDeskView.tsx:206`, `PublisherSeriesCatalogView.tsx:98`, `reader/views/ReaderLibraryView.tsx:151`; cục bộ `admin/views/components/AdminUi.tsx:105`, `production-workspace/ProducerSharedHeader.tsx:65` | text-sm..2xl | `PageHeader` (trang guest auth/legal giữ riêng) |
| P8 | Bảng `<table>` thô | 46 (admin 15 đã thống nhất qua `adminTable`) | `production/GridTab.tsx:588`, `producer/views/StudioMembersView.tsx:449`, `publisher/views/PublisherRevenueView.tsx:269`, `editor/views/series/EditorSeriesCrewView.tsx:220` | text-xs/sm, min-w 540–760 | **Mới:** `DataTable` mỏng (class token từ `adminTable`), không thêm sort/paging |
| P9 | Lightbox/overlay `fixed inset-0` | 3 modal thô + 4 lightbox | modal: `publisher/views/PublisherBankSettingsView.tsx:792,830`, `reader/views/ReaderChapterView.tsx:989`; lightbox: `ChapterReviewArtworkOverview.tsx:536` (z-100), `ArtworkPanel.tsx:319` (z-200), `BibleReferenceDrawer.tsx:434` (z-60), `SeriesBibleView.tsx:2472` (z-50) | z-index lệch | `Modal`; lightbox → `ImageViewerLightbox` (đã có, 1 nơi dùng) |
| P10 | Tablist tự dựng | 33 | `admin/views/modules/AIConfigurationView.tsx:2122`, `editor/views/ReviewView.tsx:1275`, `editor/views/ScriptReviewView.tsx:596`, `script-review/ScriptReviewSidePanel.tsx:97` | | `Tabs` / `SegTabs` (cần thống nhất 2 cái) |
| P11 | Ô tìm kiếm icon tuyệt đối | 15 | `writer/components/script/ScriptScenesDrawer.tsx:101`, `artist/views/ArtistChapterSelectionView.tsx:248`, `SeriesBibleView.tsx:1650`, `ArtistCanvaSidebar.tsx:831,1114,1260` | icon w-3.5/w-4, màu stone vs `--sb-muted` | `SearchInput` (đã có trong `Field.tsx`, 1 nơi dùng) |
| P12 | Chữ cái đầu tự tính | 18 + `SpeakerAvatar` | `admin/views/components/AdminUserTable.tsx:85`, `producer/modals/SeriesMembersModal.tsx:561,789`, `editor/views/ScriptReviewView.tsx:751`, `reader/components/StudioInvitationList.tsx:19`, `production-workspace/WorkspaceView.tsx:1228` | 1 vs 2 chữ, fallback `?`/`CH`/`PF` | `AvatarInitials` + `extractInitials` |
| P13 | Thanh tiến độ `style={{width:%}}` | ~12 | `letterer/views/LettererStudioOverview.tsx:139`, `letterer/views/production/LettererLocTab.tsx:255`, `production-workspace/WorkspaceView.tsx:741,925,1324`, `reader/views/SeriesDetailView.tsx:563` | | `ProgressBar` (4 nơi dùng) |
| P14 | `<select>` thô / `type="date"` | 93 / 19 | chọn người: `language-edition/EditionPageAssignment.tsx:277`, `ChapterLanguageEditions.tsx:383`, `AssignTranslationButton.tsx:141`; ngày: `production/GridTab.tsx:851,998`, `TaskGridBoard.tsx:2477,2695,3455`, `task-board/TaskAssignForm.tsx:226` | | `Select` (Field) + **mới** `MemberSelect`; `Input type='date'` |

---

## 3. Kế hoạch theo đợt

Ưu tiên = tác động × (1 / rủi ro). Mỗi đợt độc lập, merge riêng; đợt sau không cần đợt trước trừ khi ghi **Phụ thuộc**.

#### SUI-01 · Dọn component chết và bộ C — FE · ✅ · ưu tiên 1 (rủi ro thấp)
- [x] [FE] Xoá `src/shared/components/ui/` (Button, Badge, Card, Input, Permission*, AtmosphericOrbBackground, index.ts) sau khi `rg` xác nhận lại 0 import.
- [x] [FE] Xoá `shared/ui/Metric.tsx`, `StatKpiCard.tsx`, `Avatar.tsx` (sau SUI-06 nếu muốn giữ `Avatar` làm tên chuẩn), `dashboard/ProgressRing.tsx`, `WaitChip.tsx`, `motion/border-trail.tsx`, `text-effect.tsx`, `transition-panel.tsx`; bỏ export trong barrel.
- [x] [FE] Bỏ import thừa `OfflineStatusBanner` (`ScriptEditorView.tsx:95`), `EmptyFolderState` (`SeriesBibleView.tsx:60`); xoá `IdentityBanner` (0 dùng).
- [x] [FE] Xoá 9 component Lucian chết cùng test (QĐ-1): `CanvasMinimap`, `CollapsibleNavRail`, `GutterSpacingRuler`, `LayerStackingOrder`, `LucianConfirmModal`, `NotificationBellDropdown`, `PasswordStrengthMeter`, `TeamInviteAcceptance`, `UnsavedChangesBar`; bỏ export trong `lucian/index.ts`.
- [x] [FE] Xoá `dashboard/LineChart.tsx` (0 dùng; `<LineChart>` duy nhất trong code là của recharts) (QĐ-4). `SeriesOverviewView` đang dùng `dashboard/BarChart`: nếu không cần màu theo công đoạn thì chuyển sang `StatBarChart` và xoá `BarChart`.
- **Không breaking:** chỉ xoá thứ 0 consumer. **Test:** `npm run typecheck`; xoá test đi kèm. **Ước lượng:** 0,5 ngày.
- **Kết quả:** FE `bec95b2e` (TASK-26.1). Khác plan: giữ `CollapsibleNavRail` (đang dùng qua alias `AppShellRail`); giữ `dashboard/BarChart` cho `SeriesOverviewView` vì cần tone theo cột và vạch goal; `LucianConfirmModal` xoá ở SUI-05.

#### SUI-02 · Một hệ tone trạng thái — FE · ✅ · ưu tiên 2
- [x] [FE] Chọn `dashboard/statusTokens.ts` làm nguồn; `shared/lib/statusTone.ts` và `SurfaceTone` map sang nó (giữ export cũ làm alias).
- [x] [FE] `Badge` thêm optional `appearance?: 'soft' | 'solid'` (default `soft`), `size?: 'sm' | 'md'` (default theo hiện tại), `dot?: boolean`; `StatusPill`/`PhasePill`/`StatusBadge` thành lớp mỏng gọi `Badge`.
- [x] [FE] Màu Badge lấy từ token CSS (`--studio-*`), có giá trị tối trong `[data-theme='dark']` (QĐ-3, xem SUI-09).
- **Test:** `ui.test.tsx`, `dashboard.test.tsx`, typecheck. **Ước lượng:** 1 ngày.

#### SUI-03 · Card ↔ Panel, EmptyState, Skeleton — FE · ✅ · ưu tiên 3
- [x] [FE] `Card` thêm optional `padding?: 'none'|'sm'|'md'|'lg'`, `radius?: 'lg'|'xl'|'2xl'` (default = class hiện tại); `Panel` dựng lại bằng `Card` + `CardHeader`, giữ nguyên props.
- [x] [FE] `EmptyState` nhận thêm `actionLabel`/`onAction`; `DashboardEmptyState` thành alias gọi `EmptyState`.
- [x] [FE] `SkeletonBone` gọi `Skeleton`.
- [x] [FE] Card/CardHeader/Alert/Modal/Drawer/Field/Tabs/Button lấy nền, chữ, viền từ token `--studio-paper-*`, `--studio-ink-*` thay cho `bg-white`/hex cứng, để tự đổi khi `data-theme='dark'` (QĐ-3, xem SUI-09).
- **Test:** `ui.test.tsx`, `dashboard.test.tsx`, `dashboardMotion.test.tsx`. **Ước lượng:** 1–1,5 ngày.

#### SUI-04 · Primitive mới: Spinner, DataTable, MemberSelect — FE · ✅ · ưu tiên 4
- [x] [FE] `shared/ui/Spinner.tsx` (`size: 'xs'|'sm'|'md'`, `tone`, `label` sr-only, tắt quay khi `prefers-reduced-motion`).
- [x] [FE] `shared/ui/DataTable.tsx`: chỉ là `<table>` có class token (lấy từ `adminTable`), `density: 'compact'|'default'`; không sort/paging.
- [x] [FE] `shared/ui/MemberSelect.tsx` trên `Select` (avatar + tên + vai trò), dùng cho 3 chỗ chọn người ở `language-edition/`.
- [x] [FE] `IconButton` thêm size `xs` và variant `toolbar` (chuẩn bị cho SUI-07).
- **Test:** test mới trong `ui.test.tsx`. **Ước lượng:** 1 ngày.

#### SUI-05 · Hợp nhất Toast, Confirm, Lightbox — FE · ✅ · ưu tiên 5
- [x] [FE] Giữ một `ToastStack` (xác định bản nào `ToastContext` render), bản còn lại re-export; dời type `ToastItemData` sang `shared/ui/Toast`.
- [x] [FE] Xoá `LucianConfirmModal` (0 dùng); `TypeToConfirmModal` dùng `ConfirmDialog` bên trong.
- [x] [FE] 4 lightbox tự dựng (P9) → `ImageViewerLightbox`; thống nhất z-index qua token.
- [x] [FE] Modal thô `PublisherBankSettingsView.tsx:792,830`, `ReaderChapterView.tsx:989` → `Modal`.
- **Test:** `ToastNotification.test.tsx`, `TypeToConfirmModal.test.tsx`, test của view bị sửa. **Ước lượng:** 1 ngày.
- **Kết quả:** FE `9ab700c5` (TASK-26.5). Lead chốt 03/12: giữ lightbox của `ArtworkPanel` và `ChapterReviewArtworkOverview` (vẽ khung chú thích lên ảnh) và end card của `ReaderChapterView`, chỉ đổi z-index sang token.

#### SUI-06 · Thay markup lặp nhỏ — FE · ✅ · ưu tiên 6 · **Phụ thuộc:** SUI-02, SUI-03, SUI-04
Làm theo role, mỗi role một commit, mỗi commit ≤ 10 file.
- [x] [FE] Avatar: 18 chỗ (P12) → `AvatarInitials`; `extractInitials` là helper duy nhất.
- [x] [FE] Progress: ~12 chỗ (P13) → `ProgressBar`.
- [x] [FE] Search: 15 chỗ (P11) → `SearchInput` (thêm optional `tone='sidebar'` dùng `--sb-*` cho thanh Artist, không đè class lên `.pf-sidebar`).
- [x] [FE] Spinner: 179 chỗ → `Spinner` / `Button loading`.
- [x] [FE] Skeleton: 42 chỗ → `Skeleton`.
- [x] [FE] Empty: ~60 chỗ → `EmptyState`.
- [x] [FE] Badge: 67 chỗ + 5 component cục bộ → `Badge`.
- **Test:** test của từng view bị sửa; typecheck. **Ước lượng:** 3–4 ngày (chia được cho nhiều người theo role).
- **Kết quả:** theo role producer `14f8676c`, editor `a9e19a27`, writer `3922d56e`, artist `dfbc1695`, admin `23238f46`, reader `b356264f`, publisher `6b00e146` + `33637dc7` (merge `bd619897`); shared/features merge `dbf74c6f` (86 spinner → `Spinner`); badge/empty state merge `94fd879d` (TASK-26.6).

#### SUI-07 · Thay khung lớn: Card, PageHeader, Tabs, Table, Button — FE · ✅ · ưu tiên 7 · **Phụ thuộc:** SUI-03, SUI-04
Rủi ro layout cao hơn; làm sau khi đã tách file lớn của UIQ-03/ART-12/REV-06 nếu đụng cùng file.
- [x] [FE] PageHeader: 28 `<h1>` + `AdminPageHeader`, `ProducerSharedHeader` (guest auth/legal giữ riêng).
- [x] [FE] Tabs: 33 tablist tự dựng → `Tabs` nếu chia khu vực nội dung của trang, `SegTabs` nếu đổi chế độ xem/bộ lọc trên cùng dữ liệu (QĐ-2). Tách xử lý phím mũi tên đang chép ở cả hai file thành một hook dùng chung.
- [x] [FE] Table: 31 bảng ngoài admin → `DataTable`.
- [ ] [FE] Card: ~220 card tự code, bắt đầu từ `SeriesPresetsModal`, `TaskGridBoard`, `BibleEntityDetailModal`.
- [x] [FE] Button: 1077 `<button>` thô, ưu tiên publisher (69/0), admin (15/0), artist (146/3).
- **Test:** test view bị sửa; chụp màn hình trước/sau cho từng role. **Ước lượng:** 5–8 ngày.
- **Kết quả (TASK-26.7):** PageHeader, Tabs/SegTabs (hook phím mũi tên `useTabListKeyboard` dùng chung) và DataTable ở FE `fb90805`, `a3f4b563`, `1a6165bf`, `3102952ae`. Nút: publisher `417bd404`, admin `9d21a3ec` (`AdminButton` dựng trên `Button`, lọc vai bằng `SegTabs`), artist `9624b157`. Còn thô/primitive: publisher 11/44, admin 12/114, artist 129/16; phần còn lại là ngoại lệ có lý do ghi trong TASK-26.7 (công cụ canvas, thẻ/ô/chip bấm cả khối, combobox, link chữ). Ảnh trước/sau: `docs/note/screenshots/sui-07/{before,after}`. Card tự code chưa đo lại, để đợt sau.

#### SUI-08 · Chốt chặn — FE · ✅ · ưu tiên 8
- [x] [FE] ESLint `no-restricted-syntax`/`no-restricted-imports`: cấm import `shared/components/ui`, cảnh báo `<table>`, `Loader2` + `animate-spin` ngoài `Spinner`, `<h1>` ngoài PageHeader trong `roles/`.
- [x] [FE] Sửa 4 nhãn trục `text-[11px]` ở chart (dùng `text-xs`) và 2 chỗ ở `ReaderChapterView.tsx:723,824`.
- [x] [FE] Cập nhật `src/shared/ui/README.md` (bảng primitive, prop chuẩn, cách mở rộng OCP, luật chọn `Tabs`/`SegTabs`, luật chọn bộ chart, luật màu theo token cho dark mode).
- [x] [FE] Lint cảnh báo `bg-white` và class màu hex cứng (`bg-[#…]`, `text-[#…]`, `border-[#…]`) trong file mới/sửa ở `roles/`, `shared/` (chỉ cảnh báo, không chặn build).
- **Ước lượng:** 0,5 ngày.
- **Kết quả:** FE `fbcdf726` (ESLint gate trong `.eslintrc.cjs`, README `shared/ui`) và `652c76fb` (dọn hết `text-[11px]`) (TASK-26.8).

#### SUI-09 · Bật dark mode — FE · ✅ · ưu tiên 5 (QĐ-3)
Hiện tại dark mode **không bật được**: `index.html` cố định `data-theme="light"`, không code nào đổi sang `dark`, nên ~1075 class `dark:` đang không có tác dụng. Token tối đã có sẵn ở `styles/tokens/studio-tokens.css` (`:root[data-theme='dark']`) và `@custom-variant dark` ở `styles/index.css`. Mốc đo: `bg-white` 1062 chỗ / 224 file; class màu hex cứng 3318 chỗ; chỉ 81/428 file `.tsx` có `dark:`.
Hướng làm: **đi qua token**, không rải thêm `dark:` từng file. Primitive dùng token → màn hình dùng primitive tự có dark mode; phần còn lại đổi `bg-white`/hex sang token theo role.

- [x] **SUI-09a [FE] Hạ tầng (FE `158800b0`):** lựa chọn Sáng / Tối / Theo hệ thống, lưu `localStorage` (cùng cách `app/sidebarTheme.ts`), đặt `data-theme` lên `<html>`; script nhỏ trong `index.html` đặt theme trước khi React chạy để không nháy trắng; "Theo hệ thống" nghe `prefers-color-scheme`. Đặt nút chọn trong menu người dùng cạnh bộ chọn theme sidebar, giữ nguyên `SIDEBAR_THEMES`/`onChangeTheme`. Chuỗi vi/en. Ẩn nút sau cờ cho tới khi SUI-09c xong các màn chính.
- [x] **SUI-09b [FE] Token và primitive (FE `25f750b1`, `17018d65`, merge `bd619897`):** bổ sung token còn thiếu cho dark (viền, nền hover, nền tone trạng thái, màu chart); kiểm tương phản chữ ≥ 4.5:1 ở cả hai chế độ; primitive `shared/ui` + `dashboard/` + `charts/` (recharts nhận màu qua CSS var) dùng token. Làm cùng SUI-02/03.
- [x] **SUI-09c [FE] Màn hình theo role (merge theo nhóm, xem TASK-26.9; sót cuối ở FE `94819792`: admin portal theo token studio, dải "Đọc tiếp" của reader, header khung chương, avatar header, khung trang ở tab Đọc giữ nền trắng):** đổi `bg-white`, `bg-[#FAF9F5]`, `text-[#1C1917]`, `border-[#E7E5E4]`… sang token, mỗi role một commit; thứ tự: shell (app, sidebar, header) → producer → editor → writer → artist/letterer (chừa vùng canvas: trang truyện luôn nền trắng) → publisher → admin → reader/guest. Theme sidebar `paper/ink/ocean/plum` giữ biến `--sb-*` riêng, không đè.
- [x] **SUI-09d [FE] Nghiệm thu:** chụp màn hình sáng/tối từng role; bỏ cờ ẩn nút. Kiên chốt nút hiện sẵn (cờ opt-out, `vite.config.ts` mặc định `'true'` từ `94819792`), mặc định vẫn Sáng. Ảnh: `docs/note/screenshots/sui-09/` (9 role, sáng/tối) và `sui-09/sidebar/` (paper, ink, ocean, plum × sáng/tối).
- **Không breaking:** chế độ mặc định vẫn là Sáng; token giữ đúng giá trị sáng hiện tại.
- **Test:** test hạ tầng theme (đọc/ghi lựa chọn, đặt `data-theme`, theo hệ thống); test view bị sửa; typecheck. **Ước lượng:** 09a 0,5 ngày · 09b 1 ngày · 09c 5–8 ngày (chia theo role) · 09d 0,5 ngày.
- **Trạng thái 2026-12-07 (TASK-26.9):** 09c đã đổi phần lớn màn theo role (shell + producer `1529243a`, editor + writer `545d24d8`, artist `89b0263c`, publisher/reader/auth `ec339b56`, shared/views `2c34a20f`, shared/features `0e66c561`, shared components/app/admin `66c19444`, shared modals `c8bc8854`, letterer + shared/ui `7c7cd53a`). Còn màu cứng (đếm `bg-white` + hex trên `54612347`): shared/features 51 + 143, artist 0 + 133, shared/modals 4 + 80, guest 0 + 26, publisher 0 + 22, reader 20 + 14; letterer và shared/ui sạch; một phần là vùng canvas cố ý giữ nền trắng. **Đổi so với plan:** FE `652c76fb` đổi cờ thành opt-out (`colorMode.ts`: `VITE_ENABLE_DARK_MODE !== 'false'`), nút chọn Sáng/Tối/Hệ thống đã hiện cho mọi người trước 09d; Kiên chốt giữ như vậy (2026-12-07). Mặc định vẫn Sáng. Còn 09d: kiểm từng role ở chế độ tối, bốn theme sidebar, ảnh chụp sáng/tối.

### 3.1. Thứ tự và song song

```text
SUI-01 ─┐
SUI-02 ─┼─> SUI-06 (chia theo role)
SUI-03 ─┤
SUI-04 ─┴─> SUI-07 ─> SUI-08
SUI-05 (độc lập)
SUI-09a (độc lập) ; SUI-09b cùng SUI-02/03 ─> SUI-09c (làm chung file với SUI-06/07 theo role) ─> SUI-09d
```

SUI-09c nên gộp với SUI-06/07 cùng role để mỗi file chỉ bị sửa một lần.

SUI-01..05 làm song song được (file khác nhau, trừ SUI-02/03 cùng đụng `ui.test.tsx` — để một người làm hoặc nối tiếp).

## 4. Quyết định đã chốt (Lead, 2026-12-03)

| QĐ | Nội dung | Áp vào |
|---|---|---|
| QĐ-1 | Xoá 9 component Lucian không dùng; cần lại thì lấy từ lịch sử git và viết lại trên primitive chuẩn | SUI-01 |
| QĐ-2 | Giữ cả hai: `Tabs` (gạch chân) chia khu vực nội dung của trang; `SegTabs` (nút gộp) đổi chế độ xem/bộ lọc trên cùng dữ liệu | SUI-07, SUI-08 |
| QĐ-3 | **Cho phép dark mode**: người dùng chọn Sáng/Tối/Theo hệ thống, mặc định Sáng; làm qua token CSS | SUI-02, SUI-03, SUI-09 |
| QĐ-4 | Giữ cả hai bộ chart theo loại dữ liệu: `charts/` (recharts) cho doanh thu và số liệu theo thời gian; `dashboard/` (SVG) cho trạng thái sản xuất theo công đoạn. Xoá `dashboard/LineChart` | SUI-01, SUI-08 |

## 5. Changelog

| Ngày | Nội dung |
|---|---|
| 2026-12-03 | Lập plan từ kiểm định đọc code (`ab1915d7`). |
| 2026-12-03 | Chốt QĐ-1..4; thêm SUI-09 (bật dark mode qua token); SUI-01 thêm xoá Lucian chết và `dashboard/LineChart`. |
| 2026-12-03 | FE nhánh `feature/sui-fe` (sandbox `panelforge-agent-sui`, chưa merge `trungkien`): SUI-01 `bec95b2e`, SUI-02 `150a9f17`, SUI-03 `f9761128`, SUI-04 `a0531cde`, SUI-05 `9ab700c5` (Lead chốt giữ 2 lightbox có overlay chú thích và end card trình đọc như hiện tại), SUI-09a `158800b0` (chọn Sáng/Tối/Hệ thống sau cờ `VITE_ENABLE_DARK_MODE`). Thêm token `--studio-z-lightbox`. |
| 2026-12-03 | Merge SUI-01..05 và SUI-09a vào `trungkien` (`b3bb6989`). Sửa dark mode cho chip trạng thái, map class `.ts`, modal và form (`09f0001b`, `67b9d534`, `f76d6ec5`). |
| 2026-12-05 | SUI-09b token và primitive (`25f750b1`, `17018d65`) cùng SUI-06 theo role (merge `bd619897`); SUI-06 shared/features (`dbf74c6f`), badge và empty state (`94fd879d`); SUI-09c đổi màn theo role. |
| 2026-12-06 | SUI-07: PageHeader, Tabs/SegTabs, DataTable (`fb90805`, `a3f4b563`, `1a6165bf`, `3102952ae`). SUI-08: ESLint gate và README (`fbcdf726`), dọn `text-[11px]` (`652c76fb`). `652c76fb` cũng bật dark mode mặc định (cờ opt-out). |
| 2026-12-23 | Plan 35 (LUC, TASK-96) gỡ toàn bộ Lucian: xoá `LucianInlineAlert`, `TypeToConfirmModal`, `CollapsibleNavRail`, `DashboardEmptyState` (D4: các nơi gọi sang `EmptyState`; D10: `ConfirmDialog variant="type-to-confirm"`) cùng thư mục `shared/components/lucian/`. |
| 2026-12-07 | Cập nhật trạng thái từng đợt theo backlog TASK-26. Kiên chốt giữ nút dark mode hiện sẵn; còn lại SUI-07 (nút thô publisher/admin/artist, ảnh trước/sau) và SUI-09d (kiểm theo role, theme sidebar, ảnh chụp). |
| 2026-12-07 | SUI-07 xong: nút publisher `417bd404`, admin `9d21a3ec`, artist `9624b157`; ảnh trước/sau `screenshots/sui-07`. SUI-09 xong: `94819792` (admin dark theo token, reader, khung chương, khung trang tab Đọc giữ trắng, mặc định cờ `'true'` trong `vite.config.ts`), merge `2378b290`; ảnh sáng/tối `screenshots/sui-09`. Đóng TASK-26. |
