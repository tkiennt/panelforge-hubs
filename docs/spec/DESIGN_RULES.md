# 🎨 PANELFORGE UI/UX DESIGN SYSTEM & REFACTOR RULES (`DESIGN_RULES.md`)

> **Purpose:** This document serves as the mandatory, single source of truth ("UI Constitution") for all AI Agents and Developers when building or refactoring interfaces in `panelforge-fe`. Every screen across `src/app/`, `src/shared/`, and `src/roles/*` must strictly follow these rules to guarantee visual consistency, clean hierarchy, accessibility, and seamless navigation.

---

## 1. CORE PRINCIPLES & COLOR TOKENS ("WARM EDITORIAL STUDIO")

PanelForge uses a tactile **Manga Paper & Ink / Warm Stone** foundation paired with **Tangerine Orange** accents and deterministic semantic colors to evoke a professional editorial and manga studio workspace. Avoid mixing cold blue-grays (`gray-*` / `slate-*`) with warm `stone-*` tokens on the same screen.

### 1.1. Core Principles
1. **Paper & Ink Foundation**: The background is rooted in tactile manga paper (`#FAF9F5`, `#FAF8F5`) and rich ink borders (`#171717`, `#E7E7E7`, `stone-200`). Warm and studio-grade editorial aesthetics over cold flat designs.
2. **Deterministic Color Semantics**: 
   - One color marker = exactly one meaning across the entire system.
   - Orange always = primary CTA / active highlight.
   - Violet always = AI assistance / provenance.
   - Never invert or mix semantic meanings.
3. **Canvas is a Workspace, Not Marketing**: Prioritize information clarity, clean surfaces, and structured boundaries over wasteful empty space.
4. **AI-Generated Elements Must Be Clear**: Every AI-generated or AI-suggested asset must feature visual provenance (border accent, purple badge, or sparkles icon).

### 1.2. Surfaces & Backgrounds
- **App Background (L0 Canvas):** `bg-studio-canvas` (`--studio-canvas`: `#FFFFFF` light / `#0F0D0B` dark, chốt 2026-12-23: nền trang trắng, thẻ tách bằng viền `line-card`). Never use `bg-studio-paper-warm` as page background.
- **Muted / Sub-zone Surface (L0.5 Zone):** `bg-studio-zone` (`--studio-zone`: `#E8E2D6` light / `#171411` dark) for read-only reference blocks (`Panel emphasis='quiet'`), filter bars, side wells, and kanban track lanes.
- **Card / Panel Surface (L1 Raised):** `bg-studio-raised` (`--studio-raised`: `#FFFFFF` light / `#221E1A` dark) with `shadow-studio-1` (`Card`, `Panel`, `DataTable`, kanban columns).
- **Overlay Surface (L2 Overlay):** `bg-studio-overlay` (`--studio-overlay`: `#FFFFFF` light / `#2A2520` dark) with `shadow-3` for modals, drawers, popovers, dropdowns.
- **"Your Turn" Highlight Surface:** `bg-studio-turn` (`--studio-turn`: `#FDEBD9` light / accent 16% `#45311F` dark) + `--studio-turn-line` (`#FDBA74` / accent 55%) for `Panel emphasis='attention'` headers and `DataTable` `<tr data-emphasis='turn'>` rows.
- **Comic Page / Artwork Canvas (`.pf-paper-light`):** Always stays light (`#FFFFFF` / `#FAF8F5`), even when the app is in dark mode.
- **Canvas Dark Surface (Artist / Letterer / Review viewport):** `bg-stone-900` or `bg-neutral-900` (`.pf-band-dark`).
- **Active Selection Highlight:** `bg-studio-turn/35 border-2 border-studio-accent-dark` (or `bg-orange-50 text-orange-700 border-l-4 border-orange-500`).

### 1.3. Standard Borders
- **Card / Table Outer Border:** `border-studio-line-card` (`--studio-line-card`: `#D3CABA` light / ink 18% dark; ≥ 1.3:1 vs canvas).
- **Subtle Inner Divider:** `border-studio-line-soft` (`--studio-line-soft`: `#E8E4DA` light / ink 10% dark) for row dividers inside cards.
- **Control / Input / Secondary Button Border:** `border-studio-line-control` (`--studio-line-control`: `#8F877C` light / ink 45% dark; ≥ 3:1 WCAG 1.4.11 vs `raised`).
- **Interactive Hover / Focus Border:** `hover:border-studio-accent-border` or `focus:border-orange-500`.

### 1.4. Typography Colors
- **Primary Text (Headings, core content):** `text-studio-ink` (`#1C1917` light)
- **Secondary Text (Subtitles, descriptions, field labels):** `text-studio-ink-muted`
- **Subtle / Helper Text (Captions, timestamps, hints):** `text-studio-ink-subtle` (`#66605A` light; ≥ 4.81:1 on `zone`, ≥ 5.17:1 on `canvas`, ≥ 6.20:1 on `raised`).
- **Accent Link / Eyebrow Text:** `text-studio-accent-text` (`#B23A0A` light; ≥ 4.65:1 on `canvas`/`zone`/`raised`/`turn`).
- **Icons, Dividers & Placeholders Only:** `text-studio-ink-faint` (`#7F7871` light; ≥ 3.37:1). **FORBIDDEN** for readable text (enforced by ESLint `VHC-08`).

### 1.5. Semantic & Domain Status Colors ("Artisan Ink Pigments")
All statuses for `AssignmentStatus`, `StageProgress`, `ChapterStatus`, `ChangeRequest`, and `ConsistencyFinding` must use these exact semantic mappings:
- **Brand / Creator Primary CTA (Mực Cam Studio):**
  - Utility Class: `.btn-cta-primary`
  - Inline Tokens: `bg-[#EA580C] hover:bg-[#C2410C] text-white shadow-soft-sm rounded-full`
  - Soft Tint / Active Tab: `bg-orange-50 text-orange-800 border border-orange-200 hover:bg-orange-100`
- **AI Action / Consistency / Series Bible Lore (Mực Tím Trí Tuệ):**
  - Utility Class: `.btn-cta-ai`
  - Inline Tokens: `bg-violet-600 hover:bg-violet-700 text-white shadow-soft-sm rounded-full`
  - Soft Badge / AI Pill: `bg-violet-50 text-violet-800 border border-violet-200`
  - AI Suggestion Border: `border-l-2 border-violet-500`
- **Approved / Verified / Resolved / Completed / Published (Mực Ngọc Hoàn Tất):**
  - Utility Class: `.btn-cta-success`
  - Inline Tokens: `bg-emerald-600 hover:bg-emerald-700 text-white shadow-soft-sm rounded-full`
  - Badge: `bg-emerald-50 text-emerald-800 border border-emerald-200`
  - Artwork Annotation Bounding Box (`Resolved/Verified`): Green `#10B981` (`border-emerald-500 bg-emerald-500/15`)
- **InReview / Warning / Submitted / Approaching Deadline (≤ 2 days) (Mực Hổ Phách):**
  - Utility Class: `.btn-cta-warning`
  - Inline Tokens: `bg-amber-50 text-amber-900 border border-amber-300 hover:bg-amber-100 rounded-full`
  - Badge: `bg-amber-50 text-amber-800 border border-amber-200`
- **Blocking Error / Rejected / ReworkRequired / Danger / Delete (Mực Đỏ Chặn / Sửa Lại):**
  - Utility Class: `.btn-cta-danger`
  - Inline Tokens: `border border-rose-300 text-rose-700 hover:bg-rose-50 rounded-full` (hoặc `bg-rose-600 hover:bg-rose-700 text-white` khi xác nhận xóa vĩnh viễn)
  - Badge: `bg-rose-50 text-rose-800 border border-rose-200`
  - Artwork Annotation Bounding Box (`Open`): Red `#EF4444` (`border-red-500 bg-red-500/15`)
- **InProgress / Info / Active Stage (Mực Lam Tiến Độ):**
  - Inline Tokens: `bg-blue-50 text-blue-800 border border-blue-200 hover:bg-blue-100 rounded-full`
  - Badge: `bg-blue-50 text-blue-800 border border-blue-200`
- **Neutral / Secondary Action (Mực Tro Yên Tĩnh):**
  - Utility Class: `.btn-cta-secondary`
  - Inline Tokens: `bg-white hover:bg-[#F5F5F4] text-[#292524] border border-[#E7E5E4] rounded-full shadow-soft-sm`
  - Badge/Track: `bg-stone-100 text-stone-600 border border-stone-200`

---

### 1.6. Admin Portal Tokens (`/admin` only)

The admin area uses its own `--color-admin-*` tokens so production-role screens are unaffected: page `admin-bg` #F3F0E9, cards `admin-card` #FCFBF8, fields/modals `admin-field` #FFFFFF, border `admin-line` #D8D2C5, accent `admin-accent` #F97316 / hover #EA580C, text `admin-ink` #44403C, headings and text on orange `admin-ink-strong` #292524, secondary text `admin-muted` #716B65 (#78716C is only 4.2:1 on the page background). No black surfaces or buttons. Primitives live in `src/roles/admin/views/components/AdminUi.tsx`.

### 1.7. Token Layers

`--studio-*` is the single source of truth for shared UI. Tailwind `@theme` entries may only alias a `--studio-*` token; they must not introduce independent colors, radii, shadows, stacking values, or durations. Role-scoped tokens such as `--color-admin-*` remain limited to their documented role boundary.

| Category | Shared component tokens |
| :--- | :--- |
| Surfaces | `--studio-surface-0: var(--studio-canvas)`, `--studio-surface-1: var(--studio-zone)`, `--studio-surface-2: var(--studio-raised)`, `--studio-surface-3: var(--studio-overlay)` |
| Ink | `--studio-ink`, `--studio-ink-muted`, `--studio-ink-subtle`, `--studio-ink-faint` |
| Structure | `--studio-line`, `--studio-line-soft`, `--studio-line-strong` |
| Accent | `--studio-accent`, `--studio-accent-hover`, `--studio-accent-soft`, `--studio-accent-border`, `--studio-accent-ink: #fff` |
| Header accents | `--studio-head-wash`, `--studio-head-line`, `--studio-kraft`, `--studio-kraft-ink`, `--studio-sienna` (quy ước dùng ở §4.8) |
| Status | `--studio-status-success`, `--studio-status-success-soft`, `--studio-status-success-line`; the same three-part set for `warning`, `danger`, and `info`; neutral uses the surface, ink, and line tokens above |
| Focus | `--studio-focus-ring`, with a `2px` outline and `2px` offset |
| Radius | `--studio-radius-sm` (`6px`), `--studio-radius-md` (`12px`), `--studio-radius-lg` (`16px`) |
| Shadow | `--studio-shadow-1: 0 4px 20px -2px rgb(28 27 27 / 4%)`, `--studio-shadow-2: 0 12px 32px -4px rgb(28 27 27 / 6%)`, `--studio-shadow-3: 0 24px 54px -12px rgb(28 27 27 / 8%)` |
| Stack | `--studio-z-sticky: 30`, `--studio-z-dropdown: 40`, `--studio-z-drawer: 50`, `--studio-z-modal: 60`, `--studio-z-toast: 70`, `--studio-z-tooltip: 80` |
| Motion | `--studio-motion-fast: 100ms`, `--studio-motion-base: 150ms`, `--studio-motion-overlay: 200ms`, `--studio-ease-standard: cubic-bezier(0.2, 0.8, 0.2, 1)` |

**Không port lại Lucian UX/UI** (gỡ toàn bộ 2026-12-23, plan 35 / TASK-96): không thêm CSS `lucian-*`, class `u###-*` hay token `--ux-*`; `npm run ui:check` chặn cả ba (luật `lucian`). Thiếu mẫu nào thì thêm biến thể vào primitive `src/shared/ui/`.

## 2. TYPOGRAPHY & ICONOGRAPHY HIERARCHY

**⛔ STRICT PROHIBITION:** Never use micro font sizes such as `text-[9px]`, `text-[10px]`, or `text-[11px]` for readable UI text. The minimum allowed font size across the entire application is `text-xs` (`12px`).

### 2.1. Font Families (Standardized Studio Stack)
- **Body / Interface:** `font-sans` (`Plus Jakarta Sans`, system-ui, sans-serif) — High clarity, modern geometric grotesque, perfect at 12px–14px.
- **Headings / Studio Brand:** `font-serif` (`Playfair Display`, Georgia, serif) with `lining-nums`
- **Manga Studio Headings / Shonen Titles:** `font-studio` (`Be Vietnam Pro`, sans-serif, weights 700/900) — Bold, impactful, 100% Vietnamese diacritic support.
- **Manga Lettering & Speech Balloons:** `font-comic` (`Patrick Hand SC`, `Patrick Hand`, cursive) — Authentic manga pencil/ink lettering, 100% Vietnamese diacritic support.
- **Manuscript Notes & Handwritten Annotations:** `font-handwriting` (`Patrick Hand`, cursive) — Tactile manuscript memo notes.
- **Data / Codes / Panel IDs / Metrics / Timestamps:** `font-mono` (`JetBrains Mono`, monospace)

### 2.2. Typography Hierarchy Table (Primitive-bound)
| Level | Primitive / Target | Standard Classes | Spacing |
| :--- | :--- | :--- | :--- |
| **Page Title (H1)** | `PageHeader` | Eyebrow sienna `12/700` caps + H1 `text-2xl font-serif font-bold text-studio-ink` + meta `13px` + ink rule | Bottom `24px` |
| **Section Title (H2)** | `SectionHeader` | H2 `text-lg font-bold text-studio-ink` + `CountChip` + optional `note` `12px text-studio-ink-subtle` + right actions | Top `32px` (`--studio-gap-zone`), bottom `12px` |
| **Card / Panel Title (H3)** | `CardHeader` / `Panel` | `head-wash` band + 28px icon tile + title `15-16px font-bold` | Padding `12×20` |
| **Row / Item Title** | Table / List rows | Name `text-sm font-bold text-studio-ink`, subline `text-xs text-studio-ink-subtle` | Padding `12×16` |
| **Meta / KPI Metric** | Footnotes, timestamps, counts | `text-xs text-studio-ink-subtle`; numeric metrics `font-mono tabular-nums` | Gap between cards `16px` (`--studio-gap-card`) |
| **Badge / Pill** | `Badge`, `StatusBadge` | `text-xs font-medium px-2.5 py-0.5 rounded-full whitespace-nowrap` | — |

### 2.3. Iconography Guidelines
- **Icon Family:** **Lucide Icons** exclusively. Do not mix with FontAwesome or other icon libraries.
- **Sizes:**
  - `w-3.5 h-3.5` inside inline text, badges, and small status pills.
  - `w-4 h-4` inside navigation bars, standard buttons, and input attachments.
  - `w-8 h-8` or larger only for empty state illustrations.
- **Semantic Icons:** `Sparkles` = AI, `ShieldCheck` = provenance/audit, `Lock` = locked dependency, `Clock` = deadline, `CheckCircle2` = completed/verified, `AlertTriangle` = warning/error.

---

## 3. LAYOUT, SPACING & CONTAINER RULES

### 3.1. No Double Container Boxing & `OverviewLayout`
- **Incorrect:** Wrapping a grid of cards inside a heavy white outer container (`bg-white border rounded-2xl p-6`) and then rendering bordered white cards inside it. This wastes horizontal space and creates visual clutter.
- **Correct:** Place `SectionHeader` directly on `bg-studio-canvas` and render the card grid directly underneath.
- **Overview Workspace Grid (`OverviewLayout` in `src/shared/ui/Layout.tsx`):** Standardizes studio & series overviews as `PageHeader → [turn] (full width) → [main 2/3 | aside 1/3 at @5xl] → [reference] (full width quiet zone)` with `gap-6` (`24px`) and container queries.

### 3.2. Equal Height Grid Cards & Balanced Whitespace
- Every card grid (such as the 4 Quota/Usage cards or the 3-column Series grid) must enforce equal card heights:
  - Grid Container: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5 items-stretch` (or `lg:grid-cols-3 gap-6` for Series cards).
  - Individual Card: `flex flex-col justify-between h-full bg-white rounded-xl border border-stone-200/80 p-5 shadow-xs hover:shadow-md transition-all`.
- Keep top headers, middle metrics/progress bars, and bottom helper text aligned across all cards in a row. Avoid cramming long paragraphs into a single KPI card.

### 3.3. Progress Bar Guard Rule
- Every progress bar (Storage Quota, AI Token Quota, Stage Progress) must safely guard against zero division:
  ```ts
  const safePercent = total > 0 ? Math.min(100, Math.max(0, (used / total) * 100)) : 0;
  ```
  When `safePercent === 0` (e.g., `0.0 / 0.0 GB`), the inner fill bar MUST have `style={{ width: '0%' }}` so only the gray track (`bg-stone-100`) is visible. Never render a 100% full orange/red bar when usage is 0%.

### 3.4. Standard 3-Pane Studio Workbench Layout
Applies to `ScriptEditorView`, `ArtistDeskView`, `LetteringWorkspace`, and `ReviewView`:
- **Viewport Container:** `h-[calc(100dvh-4rem)] flex overflow-hidden bg-stone-50` (`dvh`, không `vh`: thanh địa chỉ mobile không che đáy màn).
- **Left Pane (Structure Tree / Scene List / Tool Palette):** `w-64` or `w-72` `shrink-0 border-r border-stone-200 bg-white flex flex-col overflow-y-auto`.
- **Center Pane (Main Canvas / Script Editor / Diff Viewport):** `flex-1 relative overflow-auto flex flex-col`. Floating canvas toolbars (Zoom, Pan, Mode Switcher) must use `bg-white border border-stone-200 shadow-sm rounded-lg px-3 py-1.5` (nền đặc, không kính mờ: §10 Q3).
- **Right Pane (Inspector / Properties / Bible Reference / Consistency Findings / Change Requests):** `w-80` or `w-96` `shrink-0 border-l border-stone-200 bg-white flex flex-col overflow-y-auto`.
- **Artist desk (chốt 2026-12-04, cập nhật Q45 2026-12-06):** tối đa ba vùng: thanh công cụ trái (ngăn Trang/Kịch bản… đóng mặc định), trang ở giữa, một cột phải `w-72` "Khung". Cột phải là inspector của khung đang chọn: lưới ô khung (4 cột) → chi tiết khung chọn (xem/tải/gỡ) → Phiên bản ảnh (dạng filmstrip v1·v2·v3, một nút "Dùng lại bản này" cho bản đang chọn) → Kiểm tra thiết kế (Vision). **Đã gỡ hoàn toàn khối `AI cho panel` / sinh ảnh AI khỏi Artist (Q45).** Không thêm cột hay thanh xếp chồng dưới trang cho công cụ theo khung; Vision không có ô trống "chưa có cảnh báo". Dải trang dưới ẩn khi ngăn Trang bên trái đang mở (không lặp điều hướng trang).
- **Editor AI Studio & Bible AI Image (chốt Q45 2026-12-06, Plan 19):** Tab `ai-studio` bên trong `EditorChapterProductionView` (bật `canvasAutoCollapse` thu gọn `ChapterRail` ở độ rộng `1024–1599px`), chỉ hiện khi **Series được Producer bật AI (`series.aiImageLevel !== 'Off'`)**. AI chỉ xuất **ảnh thuần** (không chữ, không bong bóng thoại/SFX). Bố cục 3 cột chuẩn §3.4:
  - Cột trái (`w-72`): danh sách Trang/Panel kèm trạng thái sinh ảnh, Kịch bản panel (chỉ đọc từ `ScriptLines`), và mẫu nhân vật Series Bible hiệu lực (`PanelModelSheetBlock`).
  - Vùng giữa (`flex-1`): ảnh thuần AI đã chọn (`AuthenticatedImage`), thanh chuyển chế độ đối chiếu (Xem đơn / So với mẫu Bible / So sánh phiên bản qua `AiVersionGraphModal`), filmstrip lịch sử draft, kiểm tra Vision Consistency.
  - Cột phải (`w-80`/`w-96`, dùng `Card tone="ai"`): ngữ cảnh Script + tham chiếu Bible truyền vào AI, ô chỉnh Prompt + ràng buộc khóa (giữ quy tắc ảnh thuần), nút `Sinh ảnh` (`Button variant="ai"` + `Sparkles`), ô yêu cầu sửa nhanh / `Regenerate`, provenance (`provider`, `model`, `seed`, `promptHash`), nút Chọn ảnh chính / Gửi Producer duyệt (`Button variant="primary"`).
  - **Luồng chương ảnh AI (Plan 19 §6.6, 2026-12-06):** màn `/series/:id/ai-images` của Editor và Producer mở đầu bằng dải 4 bước (Chốt ảnh → Lớp chữ → Nộp chương → Producer duyệt) với nút của bước hiện tại bên phải và một dòng gợi ý; không dùng khung `Alert` dài để giải thích luồng. Dải ảnh nháp dùng chip `v1, v2…` như bàn vẽ Artist. Mục đang chọn dùng `bg-studio-accent-soft`; tím chỉ cho nút/biểu tượng AI. Hạn mức & chi phí AI chỉ ở Cài đặt Series.
  - Trong **Series Bible** (`EditorSeriesBibleView` / `BibleEntryReviewPanel`): khi Series bật AI, Editor có thêm khối sinh ảnh Model Sheet bằng AI dựa trên mô tả tạo hình của Editor (`Button variant="ai"` + `Sparkles`). Dùng 100% primitives `src/shared/ui/` và token `studio-tokens.css`.

---

## 4. SHARED COMPONENT PATTERNS

- **Standard Card:** Header with title and badge, body section, footer with action buttons.
- **Empty States:** Border dashed `border-2 border-dashed border-stone-300 rounded-xl p-8 flex flex-col items-center justify-center text-center`, warm orange icon container (`bg-orange-50 text-orange-600 p-3 rounded-xl`), `font-serif` title, and clear action CTA.
- **Loading States:** Skeleton pulse with `bg-stone-200/70 rounded-md animate-pulse`, matching the target surface geometry. Avoid full-screen blocking spinners except for page transitions.
- **Tooltips:** `bg-stone-900 text-white text-xs rounded-md px-2 py-1 shadow-md`.

All shared primitives below live in `src/shared/ui/`, consume only the token contract in section 1.7, accept a `className` escape hatch for layout only, and forward native HTML attributes and refs where applicable.

> **Implementation status (2026-11-15):** the shared UI foundation merged in FE `f4d7773`. UI-2 shared and producer migration batches merged in `77f6bd2` and `552a35b`; writer, artist, remaining roles, Series Bible, and sidebars are pending.

### 4.1. Modal (Centered Dialog)

| Contract | Required behavior |
| :--- | :--- |
| Sizes | `sm: 400px`, `md: 560px` (default), `lg: 720px`, `xl: 960px`, `full: calc(100vw - 32px)`; every size is capped at `calc(100vw - 32px)` and the dialog at `calc(100dvh - 32px)` |
| Slots | `title`, optional `description`, scrollable `body`, `footer`; footer actions align right and the primary action is last in DOM and visual order |
| Chrome | Level 3 surface; close button in the top-right with an accessible label |
| Dismissal | `Escape` and backdrop click close by default; neither closes when `dismissible={false}`; closing must be idempotent |
| Focus | Trap focus while open, focus the first meaningful control (or dialog container), and restore focus to the opener on close |
| Semantics | `role="dialog"`, `aria-modal="true"`, `aria-labelledby` for title, and `aria-describedby` only when description exists |
| Page state | Lock body scroll while open without shifting page width; portal to the shared overlay root |
| Motion | Backdrop fade plus dialog fade/scale in and out in `200ms`; `prefers-reduced-motion: reduce` renders the final state without transform or delayed dismissal |

- Only one standard modal may be open. A `ConfirmDialog` may appear above it at `calc(var(--studio-z-modal) + 1)`; no third overlay may stack.
- The modal surface uses `--studio-z-modal`; dropdowns or tooltips inside it remain within the modal stacking context.

### 4.2. Drawer (Side Panel)

| Contract | Required behavior |
| :--- | :--- |
| Placement | `right` by default or `left` |
| Width | `sm: 360px`, `md: 420px` (default), `lg: 560px`; cap at `100vw` |
| Slots | `header` (title and close control), scrollable `body`, optional `footer` |
| Behavior | Uses the modal focus trap, focus restoration, body scroll lock, `Escape`, `dismissible`, ARIA, backdrop, portal, and reduced-motion rules |
| Motion | Backdrop fade and horizontal panel slide in/out in `200ms` |

- Use `--studio-z-drawer`. A drawer does not open on top of a modal.
- On mobile, navigation uses this primitive with `placement="left"`; it must not maintain a separate overlay implementation.

### 4.3. ConfirmDialog

| Variant | Contract |
| :--- | :--- |
| `default` | Neutral confirmation; cancel receives initial focus |
| `danger` | Destructive confirmation with danger icon/text treatment; cancel receives initial focus |
| `type-to-confirm` | Requires exact, case-sensitive equality with the supplied `confirmationText`; submit stays disabled until matched and the required text remains visible beside the field |

- `ConfirmContext` exposes `confirm(options): Promise<boolean>` through `useConfirm()`. It resolves `true` once on confirm and `false` once on cancel, `Escape`, or permitted backdrop dismissal.
- Options include `variant`, `title`, `description`, `confirmLabel`, `cancelLabel`, `confirmationText`, and `dismissible`. All visible labels and accessible names come from i18n keys or explicit caller-provided localized strings; primitives contain no production-language defaults.
- Confirm uses the Modal contract and is the only overlay allowed above an existing modal.

### 4.4. Alert (Inline)

| Contract | Required behavior |
| :--- | :--- |
| Tones | `info`, `success`, `warning`, `danger`, `neutral` |
| Slots | Required icon and body; optional `title`, action, and dismiss control |
| Semantics | Danger/warning use `role="alert"`; other tones use `role="status"` only for content announced after page load, otherwise no live role |

- Every tone combines icon, text, and semantic color; color is never the sole signal.
- The optional action is a real button or link with a specific label. Dismiss has an accessible localized label and does not remove externally controlled alerts without calling `onDismiss`.

### 4.5. Toast

| Contract | Required behavior |
| :--- | :--- |
| Placement | Bottom-right stack, maximum three visible, newest on top |
| Tones | Same five tones as Alert; each uses an icon, text, and semantic `border-left: 4px` |
| Lifetime | `5000ms` by default; pause on pointer hover and keyboard focus; danger is sticky until explicitly closed |
| Action | Optional real button; close control is always available |
| Announcement | `aria-live="polite"` for neutral/info/success/warning and `aria-live="assertive"` for danger; each toast is atomic |

- `ToastContext` exposes `toast.success(...)`, `toast.warning(...)`, `toast.danger(...)`, `toast.info(...)`, and `toast.neutral(...)`; generic `toast(...)` requires an explicit tone. Do not infer tone from message text.
- Adding a fourth toast removes the oldest visible toast. Reduced motion removes stack transforms and exit delays, not the timeout itself.

### 4.6. Sidebar

| Primitive | Contract |
| :--- | :--- |
| `SidebarSection` | Optional localized section label plus a list of items; the label is visually hidden in collapsed mode |
| `SidebarItem` | Icon, localized label, optional badge, and `default`, `hover`, `active`, `disabled`, and visible `focus` states; renders a link for navigation and a button only for actions |
| Dimensions | Expanded width `248px`; collapsed rail width `64px` |

- `AppShellSidebar` and the collapsible rail compose these primitives rather than maintaining separate item behavior.
- Active state is derived from the current route and exposed with `aria-current="page"`; callers do not maintain a competing visual-only active flag.
- Collapsed items expose their label in a keyboard- and pointer-triggered tooltip. Badges retain an accessible name when their visual label is hidden.
- Navigation is reachable in DOM order with `Tab`. Within a composite menu, `ArrowUp`/`ArrowDown`, `Home`, and `End` move focus; `Enter`/`Space` activates buttons and `Enter` activates links. Disabled items are not actionable.
- Below the desktop breakpoint, render the same sections/items inside the shared left Drawer; do not render a second navigation model.

### 4.7. Migration Rules

- Do not add ad-hoc `fixed inset-0` overlays. New dialogs, confirmations, and side panels use the shared primitives in `src/shared/ui/`.
- All new dialogs use `Modal`, `Drawer`, or `ConfirmDialog`; feature code owns content, not focus, scroll-lock, portal, or dismissal mechanics.
- Preserve every existing `data-testid` exactly during migration. Shared primitives accept test IDs needed by current tests.
- Migrate one product area at a time in later tasks. This contract does not authorize a broad component rewrite.

### 4.8. Header & Card Header Accents ("Mực Cam & Giấy Kraft")

> **Vấn đề (rà soát 2026-11-27):** các màn nhiều thẻ trắng nằm cạnh nhau, header trang và header thẻ không có điểm nhấn nên khó quét mắt. Mỗi màn tự chế một kiểu: header thẻ lúc `bg-stone-50`, lúc `bg-[#FCFBF8]`, lúc không có; tiêu đề lúc `text-stone-900`, lúc `#1C1917`, lúc `#44403C`; header bảng `bg-stone-50/70`. Quy ước này thay thế toàn bộ các biến thể đó.

**Ý tưởng màu:** giữ thân thẻ trắng; đưa điểm nhấn vào *đầu* mỗi khối bằng họ màu cùng nhiệt độ với cam `#F97316` — kem giấy, giấy kraft, nâu sienna — thay vì thêm màu mới. Cam đặc chỉ xuất hiện ở các nét mảnh (thanh mực) và CTA.

#### 4.8.0. Không dùng thẻ (chốt 2026-12-23, thay mọi quy tắc thẻ cũ)

Nội dung nằm thẳng trên nền trang. Các mục tách nhau bằng **tiêu đề, đường kẻ 1px và khoảng trắng**, không bằng khung.

- `Panel`, `Card`, `CardHeader`, `KpiCard`, `StatCard`, `SummaryBand`: không viền bao, không nền, không bo góc, không bóng, không đệm ngang. Mép trái của nội dung thẳng hàng với tiêu đề mục.
- Mục thường: tiêu đề `text-lg font-bold`, đường kẻ `border-studio-line` bên dưới.
- Mục việc chính (`emphasis='attention'`, tối đa 1 mỗi màn): tiêu đề `text-studio-accent-text`, đường kẻ 2px `studio-accent-dark`.
- Mục tham chiếu (`emphasis='quiet'`): tiêu đề `text-sm font-semibold text-studio-ink-muted`.
- Hàng chỉ số: các ô tách nhau bằng vạch dọc `border-l border-studio-line`; tông chỉ đổi màu ô icon.
- Danh sách việc (`NeedsYouPanel`): hàng có đường kẻ, chia hai cột từ `lg`. Không xếp lưới ô bo góc, không vạch màu dày ở mép trái.
- Vẫn có khung: hộp thoại, ngăn kéo, menu nổi, ô nhập, nút, bìa truyện, thẻ kanban kéo được, thông báo `Alert`.
- Còn các chỗ màn hình tự viết khung (`rounded-xl border bg-…`): chuyển dần sang primitive ở trên, không viết thêm chỗ mới.

#### 4.8.1. Bảng màu nhấn (token mới trong `studio-tokens.css`, alias Tailwind trong `@theme`)

| Token | Light | Dark | Tailwind | Dùng cho | Tương phản |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `--studio-head-wash` | `#FBF5EC` kem giấy | `#1F1A15` | `bg-head-wash` | Dải header thẻ, header bảng, header modal/drawer | nền |
| `--studio-head-line` | `#EFE3D1` | `rgba(251,146,60,0.18)` | `border-head-line` | Viền dưới dải header | trang trí |
| `--studio-kraft` | `#F6E7D3` giấy kraft | `rgba(251,146,60,0.14)` | `bg-kraft` | Chip đếm số, nhãn phân nhóm | nền |
| `--studio-kraft-ink` | `#5B4636` | `#E9D5BC` | `text-kraft-ink` | Chữ trên kraft, chữ header bảng | 7.3:1 |
| `--studio-sienna` | `#9A3412` | `#FDBA74` | `text-sienna` | Eyebrow (nhãn nhỏ trên tiêu đề), nhãn nhấn | 6.7:1 trên wash |
| `--studio-accent-soft` (có sẵn) | `#FFF2E6` | có sẵn | `bg-accent-soft` | Ô icon (icon tile) | nền |
| `--studio-accent-dark` (có sẵn) | `#C2410C` | có sẵn | `text-accent-dark` | Icon trong ô icon | 4.9:1 |
| `--studio-accent` (có sẵn) | `#F97316` | có sẵn | `bg-accent` | Thanh mực 3px, dải đầu thẻ nổi bật | trang trí |

- Không dùng `amber-*` để trang trí: hổ phách đã mang nghĩa Cảnh báo/Chờ duyệt (§1.5).
- Không gradient, không tô đặc cam cả dải header.

#### 4.8.2. Bốn cấp header

| Cấp | Primitive | Công thức |
| :--- | :--- | :--- |
| **Header trang** | `PageHeader` | Nằm trên nền giấy, không bọc thẻ. Trái: ô icon 40px (`bg-accent-soft text-accent-dark rounded-xl`), eyebrow `text-xs font-semibold uppercase tracking-wider text-sienna`, H1 `text-2xl font-serif font-bold text-stone-900`, mô tả `text-sm text-stone-600`. Phải: nút hành động. Đáy: `border-b border-head-line` kèm **thanh mực** cam 48×3px nằm đè lên viền ở mép trái — dấu nhận diện của mọi header trang. |
| **Header thanh công cụ dính** (bàn làm việc) | `PageHeader variant="toolbar"` | `bg-white/95 border-b border-stone-200` + vạch cam 2px ở mép trên (`shadow-[inset_0_2px_0_var(--studio-accent)]`). Không thanh mực ở đáy. |
| **Header mục** (trên nền giấy) | `SectionHeader` | Eyebrow sienna (tuỳ chọn) + H2 `text-lg font-bold text-stone-900` + chip đếm `bg-kraft text-kraft-ink text-xs font-semibold rounded-full px-2` + hành động bên phải. Không viền trái (viền trái cam là trạng thái *đang chọn*, §1.2). |
| **Header thẻ** | `CardHeader` trong `Card` | Dải `bg-head-wash border-b border-head-line px-4 py-3`. Trái: ô icon 28px (`bg-accent-soft text-accent-dark rounded-lg`, icon `w-4`), tiêu đề `text-sm font-bold text-stone-900` (`text-base font-serif` cho thẻ chính), phụ đề `text-xs text-stone-600`. Phải: badge trạng thái, nút phụ. Thân thẻ giữ `bg-white`. |

#### 4.8.3. Tông theo ngữ nghĩa (`tone`)

`Card`/`CardHeader` nhận `tone`: `brand` (mặc định) · `ai` · `success` · `warning` · `danger` · `info` · `neutral`. Tông **chỉ đổi màu ô icon** (theo bảng §1.5: violet/emerald/amber/rose/blue/stone); dải `head-wash` giữ nguyên cho mọi tông để cả màn hài hoà. Ngoại lệ: `tone="ai"` được dùng `bg-violet-50/60 border-violet-100` cho dải header để giữ quy tắc "AI phải nhận ra được" (§1.1).

#### 4.8.4. Thẻ nổi bật, vùng "Tới lượt bạn" & ngân sách cam

- `Panel emphasis='attention'` / `Card featured`: thêm dải đầu 3px `border-t-[3px] border-t-studio-accent-dark`, header nền `--studio-turn`, ô icon `accent-soft` và chip đếm nền `action`. Tối đa **1 vùng/thẻ nổi bật mỗi khung nhìn** (vd: khối "Tới lượt bạn" đầu trang).
- `Panel emphasis='quiet'`: nền `--studio-zone`, không bóng, không dải `head-wash`, tiêu đề `text-sm font-semibold text-studio-ink-muted` — dùng cho khối chỉ xem / tham chiếu (việc người khác, tiến độ).
- Hàng bảng của người xem (`DataTable` `<tr data-emphasis='turn'>`): nền `--studio-turn`, vạch trái 3px cam, `StatusBadge kind='chapterWaiting' status='mine' appearance='solid'`, và tối đa 1 nút `ButtonLink variant='primary'` ở hàng hạn gần nhất (các hàng của mình khác dùng `secondary`, hàng chờ người khác dùng `ghost`).
- Thẻ đại diện một trạng thái (bản nộp bị trả về, finding chặn `Blocking`/`Open`) dùng dải đầu 3px theo màu trạng thái (`border-t-rose-500` / `border-t-amber-500`) thay cho cam.
- Ngân sách cam đặc trên một khung nhìn: 1 vùng chính + 1 nút `primary` + thanh mực của header trang. Ô icon, eyebrow, chip kraft là "cam mềm", không tính vào ngân sách.

#### 4.8.5. Bảng, modal, drawer, khối lồng

- **Header bảng:** `bg-head-wash text-kraft-ink text-xs font-semibold uppercase tracking-wide border-b border-head-line` (thay `bg-stone-50`).
- **Header Modal/Drawer:** dùng cùng dải `head-wash` như header thẻ; primitive `Modal`/`Drawer` áp sẵn, màn hình không tự viết lại.
- **Khối lồng trong thẻ trắng:** không đặt thẻ trắng có viền trong thẻ trắng. Khối con dùng `bg-head-wash` hoặc `bg-[#FAF9F5]` + `border-stone-200/80` (§3.1).
- **Tiêu đề:** chỉ `text-stone-900`; bỏ các mã màu rời `#1C1917`, `#44403C` (ngoại lệ: khu `/admin` theo §1.6).

#### 4.8.6. Cấm

- ❌ `bg-stone-50`, `bg-[#FCFBF8]`, `bg-gray-*` cho dải header thẻ.
- ❌ Tô cam đặc cả header, gradient cam, chữ cam nhạt (`text-orange-400/500`) làm chữ đọc.
- ❌ Thêm thẻ nổi bật thứ hai trong cùng khung nhìn; dùng `amber` hay `violet` chỉ để trang trí.
- ❌ Màn hình tự dựng header thẻ bằng `div` khi `CardHeader` đáp ứng được.

### 4.9. Bản đồ UI dùng chung (một mẫu = một primitive)

> **Mục tiêu:** sửa giao diện một chỗ, mọi màn đổi theo. Màn hình chỉ *ghép* primitive; class màu, viền, bo góc, cỡ chữ của mẫu chỉ được viết trong primitive.
>
> **Hiện trạng (quét 2026-11-27, 228 file `.tsx`):** badge trạng thái tự viết ở 66 file, nút cam tự viết ở 92 file (chỉ 4 file dùng `.btn-cta-*`), khung trống `border-dashed` ở 57 file, ô tìm kiếm ở 29 file, tab ở 11 file, skeleton ở 17 file. Bảng màu trạng thái tự định nghĩa ở 11 chỗ (`renderStatusBadge`, `getStatusBadge`, `STATUS_STYLE`, `statusTone`…). Có ba nơi chứa UI chung: `src/shared/ui/` (đang dùng), `src/shared/components/ui/` (`Badge`, `Button`, `Card`, `Input`… **không file nào import**), `src/shared/components/lucian/` (một phần trùng `ConfirmDialog`, `Alert`). Ba màn chọn chương của Writer/Artist/Letterer (862 + 713 + 537 dòng) gần như chép nhau.

**Nơi duy nhất:** `src/shared/ui/` (primitive) và `src/shared/lib/statusTone.ts` (ánh xạ trạng thái nghiệp vụ → tông + khoá i18n). Không tạo thêm thư mục UI chung khác.

| Nhóm | Primitive (`src/shared/ui/`) | Thay cho | Ghi chú hợp đồng |
| :--- | :--- | :--- | :--- |
| Bề mặt & header | `PageHeader`, `SectionHeader`, `Card`, `CardHeader`, `CardBody` | header/thẻ tự dựng | §4.8 |
| Hành động | `Button` (`primary` · `secondary` · `ai` · `success` · `warning` · `danger` · `ghost`; `sm` · `md`; `loading`), `IconButton` (bắt buộc `aria-label`) | `bg-orange-600`/`bg-[#EA580C]` rời, `.btn-cta-*` | `.btn-cta-*` trở thành chi tiết bên trong `Button` |
| Trạng thái | `Badge` (`tone` như §1.5, icon tuỳ chọn), `StatusBadge` (`kind` + `status`, đọc `statusTone.ts`) | 11 hàm/bảng màu trạng thái riêng | Một trạng thái nghiệp vụ có đúng một màu và một nhãn trên toàn hệ thống |
| Nhập liệu | `Field` (nhãn, gợi ý, lỗi, `aria-describedby`), `Input`, `Textarea`, `Select`, `SearchInput` | input/select tự style | Lỗi hiển thị bằng chữ + màu rose |
| Điều hướng trong trang | `Tabs` (`role="tablist"`, phím mũi tên, `aria-selected`) | 11 bộ tab tự viết | |
| Trống & đang tải | `EmptyState` (§4), `Skeleton` | `border-dashed` rời, `animate-pulse` rời | |
| Dữ liệu | `ProgressBar` (chặn chia cho 0, §3.3), `Metric` (nhãn + số `font-mono`), `Avatar` (ảnh hoặc chữ cái đầu), `CountChip` (kraft, §4.8) | thanh tiến độ, thẻ KPI, avatar tự dựng | |
| Overlay | `Modal`, `Drawer`, `ConfirmDialog`, `Alert`, `Toast` (đã có) | `fixed inset-0` tự dựng | |

**Cụm tính năng dùng chung** (`src/shared/features/`): màn chọn chương của Writer/Artist/Letterer gộp thành `chapter-selection/` nhận cấu hình theo vai trò (nhãn CTA §5.1, cột trạng thái, đích điều hướng); ba file trong `src/roles/*` chỉ còn khai báo cấu hình.

**Quy tắc:**
1. Có primitive thì dùng primitive; thiếu biến thể thì thêm biến thể vào primitive, không vá class ở màn.
2. `className` truyền vào primitive chỉ dùng cho bố cục (margin, width, grid), không đổi màu/viền/cỡ chữ.
3. Trạng thái nghiệp vụ mới (enum BE mới) phải được thêm vào `statusTone.ts` cùng lượt với khoá i18n vi/en.
4. Mỗi primitive có test trong `src/shared/ui/ui.test.tsx` và một dòng trong `src/shared/README.md`.
5. Thư mục `src/shared/components/ui/` bị xoá; `src/shared/components/lucian/` đã xoá hết (TASK-96, 2026-12-23).

### 4.10. Lưới bìa & bìa screentone (màn chọn studio / series)

> Các màn chọn studio, chọn series của thành viên và thư viện series của Producer trông như trang chọn truyện của Reader: chọn bằng bìa, không bằng bảng.

- **Lưới bìa 3:4:** `grid grid-cols-2 gap-x-5 gap-y-8 sm:grid-cols-3 lg:grid-cols-4 2xl:grid-cols-5 items-start`. Nhãn nổi trên bìa (trạng thái góc trái trên, menu ⋮ góc phải trên, tiến độ/chương ở đáy) nằm trên `.ws-tile-scrim`; tên, thể loại, số liệu ở dưới bìa.
- **Mặc định lưới:** thư viện series của Producer (`SeriesCompactList variant='grid'`) mở dạng lưới; nút Danh sách/Lưới ở `SeriesFilterBar`, nhớ ở `localStorage['pf.studioSeriesView']` (chỉ lưu khi người dùng chọn). Dạng Danh sách co theo khung bằng container query (`@container` + `@3xl:`), không theo viewport, để cột tên không bị ép mất khi có sidebar.
- **Ảnh bìa** luôn qua `AuthenticatedImage` (ảnh `/api/...` cần đăng nhập). Thiếu ảnh hoặc ảnh lỗi → `ScreentoneCover` (`src/shared/views/studio-overview/ScreentoneCover.tsx`): nền screentone + tên như logo tựa truyện. Ô vuông nhỏ của studio (menu chuyển studio) dùng `StudioToneThumb` (chữ cái đầu). Không dùng emoji, chữ viết tắt trên nền phẳng hay biểu tượng ảnh hỏng.
- **Tông & hoa văn cố định:** 8 tông `.ws-tone-0..7` (cam, rêu, lam, tím, hồng, hổ phách, ngọc, đá), 4 hoa văn `.ws-pattern-0..3` (chấm halftone, speed lines, khung panel, focus burst) trong `src/shared/views/workspaceShelf.css`; hoa văn theo hash id (`h = h*31 + charCode`). Studio của một người chia tông theo thứ tự id (`studioToneMap` trong `studio-overview/studioTones.ts`) nên tối đa 8 studio không trùng màu; thẻ chọn studio và menu chuyển studio dùng cùng map nên cùng màu. Bìa series vẫn lấy tông theo hash id.
- **Thẻ studio (`/workspaces`):** bìa 5:2; chân thẻ luôn có avatar thành viên + "Vào studio →" (không ẩn chờ hover); dung lượng là vạch 3px sát đáy bìa + số liệu cùng hàng series; huy hiệu Chủ Studio là chip trắng chữ cam (`.ws-role-owner`); nút đổi bìa chỉ hiện khi hover/focus (luôn hiện khi `hover: none`). Header: tiêu đề + số studio một dòng, không lặp số trong câu tóm tắt; ô tìm kiếm/sắp xếp là hàng dính không bọc card.
- **Thẻ series (lưới Producer):** nhãn trạng thái trên bìa hiện đủ chữ, menu ⋮ chỉ hiện khi hover/focus (luôn hiện khi `hover: none`); dòng dưới tên theo trạng thái: hoàn thành → số chương, tiền kỳ → "Chưa có chương", đang sản xuất → số chương đang làm + hạn.
- **Header trang series:** bìa 3:4 rộng 56px qua prop `media` của `PageHeader` (thiếu ảnh → `ScreentoneCover`), thông tin series dạng chip; trang tự có lề `px-4 md:px-8 xl:px-10 py-6` như Tổng quan studio. Series không còn chương đang làm: ô số liệu ưu tiên nội dung đã phát hành (Chương đã phát hành, Tổng lượt đọc) thay cho các ô "0", danh sách chương đã phát hành mở sẵn.
- **Trang trống việc:** khi không có việc chờ và không series nào đang sản xuất, Tổng quan studio dùng một dòng tóm tắt (nền emerald nhạt) thay cho hai panel trống.
- **Tên dài trên bìa screentone:** chữ thu nhỏ theo độ dài (`data-len` long > 16 ký tự, xlong > 28) thay vì bị cắt.
- **Nhãn vai trò** dùng chung `.ws-role-badge .ws-role-{producer|editor|artist|writer|letterer|owner}` với nhãn dịch `workspace.shelf.role.*`.

### 4.11. Badge: khi nào dùng (plan 23 `BDG`, chốt 2026-12-08)

> Badge là tín hiệu. Khi mọi thứ đều có badge thì không badge nào còn nổi, và màn hình trông như AI dựng. Kiểm tra tự động: `npm run badge:check` (FE).

1. **Badge chỉ cho 3 việc:**
   - trạng thái người dùng phải xử lý hoặc cần biết để chọn việc (*Cần sửa*, *Quá hạn*, *Chờ duyệt*);
   - số đếm cần chú ý;
   - nhãn phân loại để quét hoặc lọc trong danh sách (thể loại ở catalog khi bấm được để lọc, vai trò ở danh sách thành viên).
2. **Không dùng badge cho:**
   - **Trạng thái bình thường.** *"Ổn"*, *"Bố cục cân đối"*, *"Đạt thiết kế"*, *"Đã khớp"*, *"Hiện tại"*, *"Đang dùng"*: không có cảnh báo đã là tín hiệu. Ngoại lệ: cột trạng thái của danh sách nhiều dòng, nơi các dòng khác trạng thái nhau.
   - **Mã, ID, phiên bản, ngày, đơn vị tiền tệ, ngôn ngữ.** Viết thành chữ phụ `text-xs text-stone-600`, nối bằng " · ". Mã và phiên bản dùng `font-mono`.
   - **Thông tin đã có ở tiêu đề, breadcrumb hoặc header trang:** vai trò khi cả trang đã theo vai, tên studio khi đang ở trong studio.
   - **"Chỉ xem".** Nói một lần ở header trang (icon `Eye` + chữ phụ); nút bị khoá có tooltip nêu lý do. Không gắn badge "Chỉ xem" lên từng khối.
3. **Chữ:**
   - 1–3 từ (tiếng Việt tối đa 4 từ).
   - Không câu, không động từ mệnh lệnh, không ký hiệu (✓ ⚑ ★, emoji), không chữ HOA, không chuỗi tiếng Anh viết cứng.
   - Nhãn trạng thái lấy từ Sổ nhãn (`ux-microcopy` §12). Phần giải thích đưa vào tooltip hoặc dòng phụ.
4. **Mật độ:** mỗi dòng hoặc header thẻ tối đa **1 badge trạng thái + 1 số đếm**. Thông tin thêm thành chữ phụ. Chú giải màu dùng chấm + chữ, không dùng badge.
5. **Số đếm bằng 0 thì ẩn,** trừ ô số liệu chính của trang.
6. **Hình thức:**
   - Mỗi badge dùng `dot` hoặc `icon`, không cả hai. Icon chỉ cho cảnh báo và lỗi.
   - Không `animate-pulse`.
   - `Sparkles` và tông tím chỉ cho nội dung do AI sinh (§1.1 mục 4).
7. **Luôn qua primitive:** `StatusBadge` cho trạng thái nghiệp vụ, `Badge` cho phân loại, `CountChip` cho số đếm. Không tự viết `<span className="rounded-full px-2 py-0.5 …">`.

---

## 5. ROLE-AWARE UI & NAVIGATION FLOW RULES

### 5.1. Dynamic Role Copywriting (Spec D10 Role Hierarchy)
Shared screens (such as the Studio Overview / Series Selection screen) must inspect the user's role hierarchy (cấp Studio là `WorkspaceRole` Producer/Member; cấp Series là `series.currentUserRole` thuộc `series_members` gồm Producer, Editor, Writer, Artist, Letterer) and render appropriate descriptions and primary CTA labels:
- **PRODUCER:** "Producer Desk: Manage series, production pipelines, assignments, and studio quotas." → Primary Series CTA: "Manage Series" (Quản Lý Bộ Truyện)
- **EDITOR:** "Editor Desk: Quality control, stage gate reviews, version comparison, consistency checks, and AI image generation studio on AI-enabled chapters." → Primary Series CTA: "Manage Chapters (Review)" (Quản Lý Chương (Duyệt))
- **WRITER:** "Writer Desk: Author structured scripts, story arcs, chapter outlines, and Series Bible links." → Primary Series CTA: "Open Script Workspace" (Soạn Thảo Kịch Bản)
- **ARTIST:** "Artist Desk: Design page layouts, frame templates, panel artwork, and canvas layers." → Primary Series CTA: "Open Artist Desk" (Vào Bàn Vẽ)
- **LETTERER:** "Letterer Desk: Place dialogue balloons, SFX, and synchronize script lines." → Primary Series CTA: "Open Lettering Workspace" (Vào Bàn Chèn Chữ)

### 5.2. Strict Hierarchical Navigation Flow & Cross-Studio Hub (Spec §5.3 & UIQ-11)
- **Step 0 (Cross-Studio):** `/my-work` (My Work Hub) hoặc dải My Work Bar ngay tại `/workspaces` gọi `GET /api/me/work` gom toàn bộ đầu việc của cá nhân xuyên suốt mọi Studio.
- **Step 1:** `/workspaces` (Select Studio Workspace). Brandmark Studio Home trong thanh điều hướng luôn liên kết về `/workspaces`.
- **Step 2:** `/workspaces/:wId` (Studio Overview & Series Selection). StudioSwitcher loại bỏ truncate chống cắt dropdown.
- **Step 3:** `/workspaces/:wId/series/:sId` (Series Workspace). Với Producer, mặc định mở tab `chapters`; modal tạo chương mới mở được ngay cả khi danh sách đang rỗng (`chapters = 0`).
- **Step 4:** Role-Specific Workbench / Reader:
  - Bàn làm việc chuyên môn (`ScriptEditorView`, `ArtistDeskView` — tự động kích hoạt `InProgress` khi mở, `ReviewView`).
  - Chế độ đọc duyệt liên tục (`/workspaces/:wId/series/:sId/read` — Series Continuous Reader) cho phép duyệt trang liền mạch và ghim nhận xét theo tọa độ `{pinX, pinY}` chuyển sang Rework.
- **Header Breadcrumbs** must accurately reflect the hierarchy (`Workspaces` / `<Studio Name>` / `<Series Name>` / `<Chapter Name>`) and clicking any segment must navigate directly to that level.
- **Sidebar Selectors** (Studio switcher & Series dropdown) must stay 100% synchronized with `activeWorkspaceId` and `activeSeriesId`.

---

## 6. ACCESSIBILITY & MOTION (WCAG AA)

- **Color is never the sole indicator:** All badges and status markers must include text labels or icons in addition to color.
- **Contrast Ratios (WCAG AA + VHC Token Guard in `src/styles/tokens/contrast.test.ts`):**
  - Normal text: ≥ 4.5:1 (`ink-subtle` ≥ 4.81:1 on `zone` / 5.17:1 on `canvas` / 6.20:1 on `raised`; `accent-text` ≥ 4.65:1).
  - Control borders & non-text icons (`line-control`, `ink-faint` icons): ≥ 3.0:1 (`line-control` 3.54:1 light / 4.00:1 dark).
  - Layer separation (internal threshold): `raised` ↔ `canvas` ≥ 1.15:1, `raised` ↔ `zone` ≥ 1.10:1, `line-card` ↔ `canvas` ≥ 1.30:1.
- **Transitions:** `transition-all duration-150` for micro-interactions (buttons, hovers); `duration-200` to `300` for drawers and modals.
- **Scale on Click:** `active:scale-[0.98]` on primary CTA buttons.
- **Landing scroll reveal:** one shared observer in `LandingPageView` handles `.animate-on-scroll` and `[data-reveal]` (adds `.is-visible` once, never replays). Hero → intro uses `data-reveal='ink'` (orange ink guide 600ms, paper edge lift −12px / −5px mobile, intro copy stagger); the three value cards use `data-reveal='frame'` (ink frame trace, 90ms stagger on desktop). Hidden states apply only under `.js-observer-ready` + `prefers-reduced-motion: no-preference`; no observer, reduced motion and print show the final state.

---

## 7. TECHNICAL CONSTRAINTS & QUALITY GATES
- **Preserve 100% of `data-testid` Attributes & API Contracts:** Never delete or rename existing `data-testid` attributes required by unit and integration tests.
- **Enforce ESLint Role Boundaries:** Files inside `src/roles/<role>/` may only import from their own role folder or `src/shared/`. Cross-role imports are strictly forbidden.
- **Verification After Every Change Batch:** `npm run typecheck`, `npm run i18n:check` and the tests of the touched module only (`run_module_tests.ps1`, AGENTS §3.6; never the full suite). `npm run build` before merging into `{work-branch}`.

---

## 8. ANTI-SLOP CONSTITUTION (ZERO GENERIC AI ARTIFACTS)

PanelForge must look and feel like an authentic, high-end editorial manga workstation—crafted by dedicated UI/UX designers, not an auto-generated AI template.

1. **Strictly Forbidden Visual Tropes (AI Slop Checklist):**
   - ❌ **No Purple/Violet Default Bias:** Never use violet/purple unless explicitly representing AI features (`PanelForge.AI`, Series Bible Lore, Consistency Checking).
   - ❌ **No Generic Glow Orbs / Neon Gradients:** Zero background blur blobs, zero animated glowing borders. Surfaces must rely on crisp borders (`border-stone-200/80`) and clean paper elevation.
   - ❌ **No Gratuitous Sparkle Icons:** Do not sprinkle `Sparkles` or `Wand` icons on standard buttons, headers, or empty states.
   - ❌ **No Fake Dashboard Analytics:** Never invent arbitrary "+12.4% vs last week" percentage pills or fake sparklines on screens that lack real telemetry metrics.
   - ❌ **No Vast Empty Center Cards:** Never drop a lonely card in the center of a wide desktop view. PanelForge interfaces must feel like high-productivity workbenches with balanced information density.
2. **Copywriting Integrity:**
   - ❌ Banned buzzwords: *"Delve"*, *"Tapestry"*, *"Revolutionize"*, *"Seamless"*, *"Elevate"*, *"Powerhouse"*, *"Unleash"*.
   - ✅ Use concrete manga publishing terminology: "Chapter Script", "Frame Template", "Lettering Canvas", "Stage Gate Review", "Character Bible".
3. **Skill Verification:**
   - Always run the Purpose Test (`@skill:antislop` & `@skill:antislop-ui`): If a visual technique cannot state its exact usability or hierarchy purpose, remove it.


---

## 9. CONCISE UX MICROCOPY & ZERO-FLUFF UI (`@skill:ux-microcopy`)

Apply the strict copywriting ceilings from `@skill:ux-microcopy`:
1. **Buttons / CTAs:** Max 1–3 words ($\le 18$ chars), `[Action Verb] + [Noun]` (e.g. *"Lưu kịch bản"*, *"Tải ảnh"*, *"Khoá Canon"* — never *"Xác nhận lưu thay đổi"*).
2. **Zero Filler Words:** Remove all polite fluff: *"Vui lòng"*, *"Xin hãy"*, *"Bạn có thể"*, *"Click here"*.
3. **Labels & Placeholders:** Labels max 1–3 words. Placeholders show format examples only (`vd: Chương 1`), never repeat the label.
4. **Empty States:** 1 short title (2–4 words) + 1 action button. Never multi-line tutorial text.
5. **No Internal Jargon:** Hide rule codes (`BR-11`, `SCR-12`) from user-facing UI.
6. **Progressive Disclosure:** Move explanatory hints into a `<Tooltip>` behind a `?` icon. The tooltip opens on hover, keyboard focus and tap, so touch users can read it.
7. **Titles & Headers:** Page and section titles are 2–4 word noun phrases ($\le 30$ chars) in sentence case; modal and drawer titles at most 6 words ($\le 40$). Never repeat context already on screen (*"trong series"*), never join two ideas with "/", never put notes in the title; counts go in a `Badge`. Table headers are 1–2 words; empty cells show "—".
8. **One action, one label:** The same action carries the same verb label on every screen (*"Viết kịch bản"*, not *"Viết"* here and *"Làm tiếp"* there). The primary action is a button, never an underlined text link. Labels come from the label book (`panelforge-fe/scripts/copy-labels.json`, skill §12).
9. **Machine check:** `npm run i18n:check` runs `copy:check` (`panelforge-fe/scripts/check-copy.mjs`). Hard rules (`{{x}}`, internal codes, filler, *"thành công"*, vague errors) block new strings; existing ones sit in `copy-baseline.json` until plan 21 fixes them. Length and style rules warn.
10. **Word budget per screen (chốt 2026-12-24):** đo phần nhìn thấy khi mở màn ở 1440×900, tiếng Việt, trong vùng `main`. Chỉ tính chữ giao diện (chuỗi trong `src/locales`), không tính dữ liệu người dùng nhập.
    - Màn thường: tối đa **100 chữ**. Bàn làm việc, trình soạn và màn duyệt chương: tối đa **140 chữ**.
    - Mỗi hàng danh sách hoặc bảng: tối đa **3 dòng chữ**.
    - Không lặp cùng một câu quá **3 lần** trong một màn. Nhiều hàng giống nhau thì gom thành một hàng có số đếm (*"8 chương chờ bắt đầu sản xuất"*); giá trị bình thường ở mọi hàng thì ghi *"—"* hoặc bỏ cột.
    - Mỗi mục: tối đa **1 dòng phụ**, và chỉ khi dòng đó mang dữ liệu thật.
    - Ngoại lệ: nút ở mỗi hàng, cột trạng thái có giá trị khác nhau giữa các hàng, Trung tâm thông báo.
    - Đo bằng `npm run copy:budget -- <vai>` ở `panelforge-fe` (cần web và API đang chạy).

---

## 10. SKILL CHUNG Ở PANELFORGE (THỨ TỰ ƯU TIÊN VÀ BẢNG GHI ĐÈ)

Các skill `antislop*`, `checklist-design`, `impeccable` là bản chung của bên thứ ba, viết cho mọi sản phẩm. Vài luật của chúng phạt đúng bản sắc đã chốt ở file này. Kiên chốt bảng dưới ngày 2026-12-08 (plan 22 Q1–Q8). Không sửa nội dung skill bên thứ ba; mọi ngoại lệ ghi ở đây.

**Thứ tự ưu tiên:** business rules, bảo mật, dữ liệu → file này và các plan đã chốt (20, 21, 22) → `ux-microcopy` → skill chung. File này chính là "brief" mà `antislop` R-37 và `impeccable` ("the brief wins") nói tới.

| Luật của skill chung | Ở PanelForge |
|---|---|
| `antislop` R-02: cấm "—" trong mọi chữ | **Q1.** Giữ "—" cho ô bảng trống và khoảng ngày (`1–5/12`). Cấm trong câu văn |
| `antislop` R-04, `antislop-ui`: icon kiểu Lucide là slop; `impeccable` `new-work.md`: Playfair, Plus Jakarta, nền kem + serif + cam đất là "cụm AI" | **Q2.** Không áp dụng. Lucide, bộ phông §2 và bảng màu §1 là bản sắc đã chốt |
| `antislop` R-10: kính mờ tối đa 1–2 phần tử | **Q3.** Kính mờ chỉ ở header dính (Level 2) và lớp nền sau modal/drawer. Thẻ, panel, toolbar nổi, chính panel modal: nền đặc |
| `impeccable` craft-floor, `antislop` R-06: cấm eyebrow, chữ hoa giãn | **Q4.** Giữ header cột bảng chữ hoa (§4.8.5) và eyebrow sienna của `PageHeader` (§4.8.2). Bỏ eyebrow trang trí lặp lại tiêu đề trong thẻ |
| craft-floor: cấm `border-left` màu > 1px | **Q5.** Sọc trái chỉ để báo trạng thái: tới lượt bạn, đang chọn, cảnh báo, lỗi, AI. Không dùng để trang trí |
| `impeccable` (`typeset`, `harden`, `adapt`): thân chữ ≥ 16px; `antislop` R-11: cấm nút viên thuốc; R-29: 2–3 màu + 1 nhấn; R-14: tránh thẻ đều | **Q6.** Không áp dụng. Thân 14px, chữ phụ ≥ 12px (§2); CTA, badge `rounded-full` (§1.5); 6 màu ngữ nghĩa; thẻ đều chiều cao ở lưới (§3.2) |
| `antislop-layoutmobile`: `dvh`, hover phải có bản chạm | **Q7.** Áp dụng. Dùng `dvh` (§3.4). Tooltip mở bằng hover, focus và chạm (§9.6) |
| `antislop`, `antislop-human`, `contrast-check.py`: "chữ lớn" là 18px+ | Dùng ngưỡng WCAG: chữ lớn là ≥ 24px, hoặc ≥ 18,66px đậm. Chữ nhỏ hơn cần 4,5:1 |
| `antislop` R-26: cho `// TODO` kèm nhãn "Coming soon" | Không áp dụng. AGENTS §7.1.2 cấm TODO trong module đã bàn giao |
| `antislop`: hỏi chế độ mỗi phiên, đọc `%APPDATA%`, ghi `anti-slop/audit-NNN.md`, cần `DESIGN.md` | Chạy chế độ audit chỉ đọc, không hỏi, không ghi thư mục `anti-slop/`. `DESIGN.md` = file này |
| `impeccable`: chạy launcher `scripts/impeccable` | Không chạy: thư mục skill không có binary, launcher sẽ tải từ GitHub. Chỉ đọc `reference/*.md`; ngữ cảnh lấy từ `panelforge-fe/PRODUCT.md` và file này |
| `checklist-design`: gọi công cụ Figma MCP | Không có Figma. Chấm trên ảnh chụp màn hình và mã |
| `antislop-copywriting` | Chỉ cho landing (`landing`, `landingReader`). Màn làm việc theo `ux-microcopy` |
| Thư viện kiểm tra a11y (axe-core) | **Q8.** Chưa thêm. Plan 22 SLA-03 tự viết các kiểm tra; xét lại sau khi có kết quả đầu |

