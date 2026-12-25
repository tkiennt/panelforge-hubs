# 08 · CHẤT LƯỢNG GIAO DIỆN: CHỐNG AI-SLOP, TOKEN, I18N, MOBILE (`UIQ`)

> **Đã lưu trữ 2026-12-25.** Thay bởi `DESIGN_RULES.md` và plan 33, 36. Phần "nền giấy ấm" hết hiệu lực. Bảng thuật ngữ §6 còn dùng để tra cứu.

> **Chuẩn:** `.agents/AGENTS.md` §7, `panelforge-hub/docs/spec/DESIGN_RULES.md`, `panelforge-mobile/lib/theme/app_theme.dart`, skill `antislop`, `antislop-ui`, `antislop-code`, `antislop-copywriting`, `antislop-layoutmobile`.
> **Thay cho:** `note/ANTI_SLOP_REFACTOR_PLAN.md` (GĐ5–GĐ12); phần còn mở của `UI_REFACTOR_CHECKLIST.md`, `LUCIAN_UXUI_ENHANCEMENT_INTEGRATION_PLAN.md`; bảng thuật ngữ của `UI_UX_COPY_STANDARDIZATION_AND_I18N_PLAN.md`. Các plan thiết kế/màu/font/i18n cũ đã hoàn thành, quy chuẩn nằm trong `DESIGN_RULES.md`.
> **Tách file theo màn hình** nằm ở plan module tương ứng: Writer → [SCR-20](../01_SCRIPT_PLAN.md), Bible → [BIB-04..07](../02_BIBLE_PLAN.md), Artist/Letterer → [ART-11/12](../04_ARTWORK_PLAN.md), Editor → [REV-06](../05_REVIEW_PLAN.md). File này giữ phần **quét toàn bộ** và **chốt chặn**.

Thứ tự ưu tiên: trung thực → tách file lớn → quét token → i18n & mobile → chốt chặn.

---

## 1. Đợt 1 đã xong (trên `trungkien`)

| Giai đoạn | Commit (fe / mobile) | Kết quả |
|---|---|---|
| Producer Dashboard | `7f1de5c` | `DashboardView` 2037 → 264 dòng; bỏ timer AI giả, tem "Serial" giả, toast báo thành công giả |
| Artist Desk | `5b97617` | 2857 → 1622 dòng; bỏ chữ "AI đang quét" cho thuật toán dò rãnh |
| Studio/Workspace | `4167a7b` | `SeriesShelf`, empty state có hành động |
| Văn phong + Mobile | `470395e` · `dd10847` | Landing bỏ cụm sáo rỗng, 127 chỗ chữ nhỏ; mobile vùng chạm 44dp, chữ 12sp |

Nợ còn lại: `StudioOverviewView` 1023 dòng, `LandingPageView` 3619 dòng (UIQ-03); `ArtistDeskView` (ART-12).

## 2. Mốc đo (`trungkien`, không tính `*.test.tsx`)

| Chỉ số | 2026-11-11 | 2026-12-08 (`ui:check` baseline) | Mục tiêu |
|---|---|---|---|
| FE `.tsx` > 600 dòng | 29 file > 840 dòng, lớn nhất 4760 | **87** file > 600 dòng (`longTsx`) | View <= 600, component <= 400 |
| Chữ < 12px (`text-[8..11.5px]`) | 1209 chỗ / 122 file | **30** chỗ / 15 file (`smallText`) | 0 |
| Màu lệch bảng (`slate/gray/zinc/neutral` · `indigo/pink/purple/sky/cyan/fuchsia/red`) | nặng nhất `SeriesBibleView` 134, `ArtworkPanel` 97, `ChapterReviewView` 97, `LetteringWorkspace` 93 | **185** / 9 file (`offPaletteNeutral`) · **490** / 66 file (`offPaletteAccent`) | 0 (violet chỉ cho AI) |
| File dùng `backdrop-blur` | 81 | **24** chỗ / 21 file (`backdropBlur`) | Chỉ header dính, nền sau modal |
| File dùng `useTranslation` | 15 / 227 | — (xem `i18n:check`) | Toàn bộ view, modal |
| Emoji / `<div|span onClick>` / `fixed inset-0` | — | **113** emoji (27 file) · **68** `div|span onClick` (48 file) · **6** overlay (5 file) | 0 |
| Mobile `.dart` > 400 dòng | 11, lớn nhất `login_page.dart` 1443 | — | Màn hình < 500, widget < 350 |
| Mobile `fontSize` < 12 | 73 | — | 0 |
| Mobile `Color(0x..)` ngoài theme | 8 file | — | 0 |

## 3. Task

#### UIQ-01 · Trung thực dữ liệu & nhãn AI (Hard Gate) — FE · ❌ · cũ GĐ5
- [ ] Xoá số viết cứng: `shared/features/pipeline-board/WorkflowBoardView.tsx:236, 780` ("99.4% AI Continuity/Verified"), `:422, 433` ("3.2 hrs / page", "1.4 hrs avg"). Có DTO thật (`SeriesProgressDto`…) thì nối, không thì bỏ thẻ.
- [ ] Rà 15 file dùng `Sparkles`/`Wand2`: có gọi `aiAgents/aiWorkflows/aiStream.service` → giữ, violet; không → đổi icon nghiệp vụ (`ListChecks`, `Layers`, `Gauge`), bỏ tím (vd `WorkflowBoardView.tsx:420`, `CreateAssignmentModal.tsx`).
- [ ] Nút nhãn "AI" ("AI Rút Gọn Thoại", "Sinh Gợi Ý Xuất Bản") phải gọi endpoint AI thật; nút chỉ `setTimeout` → nối API hoặc gỡ.
- [ ] Quét 55 chỗ `setTimeout` tìm mẫu "chờ rồi báo thành công".

#### UIQ-02 · Quét token thiết kế toàn FE — FE · ❌ · cũ GĐ9.1–9.3
- [ ] Lô 10–15 file/commit, ưu tiên màn hay dùng. Lô đầu chữ nhỏ: `ArtistCanvaSidebar` (101), `WorkflowBoardView` (40), `SeriesChaptersModal` (30), `ChapterProvenanceModal` (28), `UserProfileView` (27). Kiểm bố cục 375px sau khi nâng chữ.
- [ ] Bảng ánh xạ màu cố định:

  | Cũ | Mới |
  |---|---|
  | `zinc-*`, `slate-*`, `gray-*` | `stone-*` cùng mức |
  | `indigo-*`, `sky-*`, `cyan-*` cho "đang làm" | `blue-*` |
  | `purple-*`, `fuchsia-*` cho AI/Bible | `violet-*` |
  | `purple-*`, `pink-*` cho trạng thái khác | `amber-*` |
  | `red-*` | `rose-*` |

- [ ] `backdrop-blur`: chỉ giữ ở sticky toolbar và modal.

#### UIQ-03 · Trả nợ tách file chung — FE · ❌ · cũ GĐ9.5
- [ ] `StudioOverviewView` (gom state modal series thành `useSeriesModals`), `LandingPageView` (tách theo section).

#### UIQ-04 · i18n theo role — FE · ❌ · cũ GĐ10
- [ ] Mỗi role một namespace: `producer`, `artist`, `letterer`, `writer`, `editor`, `publisher`, `reader`.
- [ ] Khi chuyển chuỗi, viết lại theo thuật ngữ §6; cập nhật test tìm theo chữ trong cùng commit.
- [ ] `npm run i18n:check` trước mỗi commit.

#### UIQ-05 · Mobile — MO · ❌ · cũ GĐ11
- [ ] Nâng 73 chỗ `fontSize` < 12 lên 12sp (ưu tiên `explore_page`, `review_invite_page`, `series_detail_page`, `annotation_sheet`).
- [ ] Vùng chạm 44dp cho mọi `GestureDetector`/`InkWell` (ưu tiên `explore_page`, `login_page`, `annotation_sheet`, `wallet_topup_dialog`).
- [ ] Tách `login_page.dart` (1443), `explore_page.dart` (1059), `comic_reader_page.dart` (1100), `auth_modal_sheet.dart` (947).
- [ ] Thay 8 file `Color(0x..)` bằng `AppColors`.
- [ ] Cài Flutter SDK để chạy `flutter analyze`.
- (Giá VNĐ theo ấn bản & số dư Ví: xem [RDR-07](../07_READER_PLAN.md), [RDR-10](../07_READER_PLAN.md).)

#### UIQ-06 · Màn chung còn lại — FE · ❌ · UI checklist C3, C5
- [ ] Admin: đổi tên `AdminDashboard.tsx` → `AdminPortalShell.tsx` (tách khỏi `AdminDashboardView.tsx`); chuẩn bảng người dùng, quota AI, audit log có lọc ngày.
- [ ] `NotificationCenterView`: tab lọc (Giao việc, Duyệt, Hệ thống), "Đánh dấu đã đọc tất cả", chấm chưa đọc.
- [ ] `UserProfileView`: thông tin, studio tham gia, bật 2FA, đổi mật khẩu.

#### UIQ-07 · Chốt chặn chống tái phát — FE + tooling · ✅ Chuyển sang SLA-02 (`npm run ui:check`) · cũ GĐ12
- [x] Đã thay `slop_scan.ps1` bằng `npm run ui:check` (`scripts/check-ui.mjs` + `ui-baseline.json` + `ui-allowlist.json`), chặn vi phạm mới của `smallText`, `offPaletteNeutral`, `nonLucideIcon`, `gradientText`, `glowShadow`, `clickableDivSpan`, `customOverlay`, `emoji`, `fakeMetric`; gắn vào `npm run quality` và CI (plan 22 SLA-02).
- [ ] Gộp thêm luật `bg-orange-6xx` / `border-dashed` ngoài `src/shared/ui/` (UIQ-10e) và ESLint `max-lines` 600 nếu cần.

#### UIQ-08 · Kiểm định cuối — FE · ❌ · UI checklist Phase 4
- [ ] `typecheck`, `eslint --max-warnings 0`, `npm run build` sạch (test khi user yêu cầu).
- [ ] Đi tay luồng: Login → Workspaces → Series → Chương/Việc → Bàn làm việc theo vai trò.

#### UIQ-09 · Điểm nhấn header & header thẻ — FE · 🟡 09a–09c xong (FE `fe499e03`), 09d chờ · DESIGN_RULES §4.8
Vấn đề: màn nhiều thẻ trắng, header trang/thẻ không có điểm nhấn, mỗi màn một kiểu header thẻ (`bg-stone-50`, `bg-[#FCFBF8]`, không có). Quy ước "Mực Cam & Giấy Kraft" ở `DESIGN_RULES.md` §4.8.
- [x] **UIQ-09a [FE] Token:** thêm `--studio-head-wash`, `--studio-head-line`, `--studio-kraft`, `--studio-kraft-ink`, `--studio-sienna` (light + dark) vào `studio-tokens.css`; alias `@theme` (`head-wash`, `head-line`, `kraft`, `kraft-ink`, `sienna`, `accent`, `accent-soft`, `accent-dark`) cuối khối `@theme` của `index.css`.
- [x] **UIQ-09b [FE] Primitive:** `src/shared/ui/Surface.tsx` gồm `PageHeader` (`variant: page | toolbar`), `SectionHeader`, `Card` (`featured`, `tone`), `CardHeader`, `CardBody`; export ở `index.ts`; test ở `ui.test.tsx`; ghi vào `src/shared/README.md`. `Modal`/`Drawer` đổi dải header sang `head-wash`.
- [x] **UIQ-09c [FE] Lô thí điểm:** `ProducerChapterManagementView`, `production-workspace/WorkspaceView`, `WorkspaceListView`, `writer/.../ChapterSelectionView`, `ArtistChapterSelectionView`, `LettererChapterSelectionView`, `SeriesBibleView`, `editor/ChapterReviewView`. Giữ nguyên `data-testid`, hành vi, dữ liệu; chỉ đổi phần header.
- [ ] **UIQ-09d [FE] Lô còn lại:** các màn trong bảng xếp hạng mật độ thẻ trắng (sau khi lô thí điểm được duyệt bằng mắt).
- Không đụng sidebar (`AppShell*`, `Sidebar.tsx`, `sidebar-theme*`) — đang có thay đổi chưa commit của nhánh khác.

#### UIQ-10 · Gom UI dùng chung về `src/shared/ui` — FE · 📋 sẵn sàng giao (UIQ-09 đã gộp FE `fe499e03`) · DESIGN_RULES §4.9
Mục tiêu: sửa một primitive là mọi màn đổi theo. Số liệu và danh mục primitive ở §4.9.
- [ ] **UIQ-10a [FE] Primitive còn thiếu:** `Button`/`IconButton`, `Badge`/`StatusBadge` + `src/shared/lib/statusTone.ts`, `Field`/`Input`/`Textarea`/`Select`/`SearchInput`, `Tabs`, `EmptyState`, `Skeleton`, `ProgressBar`, `Metric`, `Avatar`, `CountChip`. Test + README. Xoá `src/shared/components/ui/` (0 import). Thay 3 chỗ import Lucian trùng (`TypeToConfirmModal` → `ConfirmDialog type-to-confirm`, `LucianInlineAlert` → `Alert`, `EmptyFolderState` → `EmptyState`) rồi xoá các file Lucian đó. Brief: [briefs/UIQ-10a.md](briefs/UIQ-10a.md).
- [ ] **UIQ-10b [FE] Gộp bảng màu trạng thái:** thay 11 chỗ (`renderStatusBadge`, `getStatusBadge`, `STATUS_STYLE`, `statusTone`, `getAuditStatusBadgeClass`, `statusBadgeColor`…) bằng `StatusBadge`. Chạy sau commit badge/status tone của 10a (song song được với phần còn lại của 10a). Brief: [briefs/UIQ-10b.md](briefs/UIQ-10b.md).
- [ ] **UIQ-10c [FE] Chuyển màn theo lô vai trò:** producer → writer → artist/letterer → editor/publisher → shared/admin. Mỗi lô một commit; thay nút, badge, input, tab, empty, skeleton, progress tự dựng.
- [ ] **UIQ-10d [FE] Gộp màn chọn chương:** `shared/features/chapter-selection/` + cấu hình theo vai trò; ba view trong `roles/*` chỉ còn cấu hình. Giữ `data-testid` và route.
- [ ] **UIQ-10e [FE] Chốt chặn:** đưa vào UIQ-07 luật ESLint cấm `bg-orange-6xx`/`bg-[#EA580C]` và `border-dashed` ngoài `src/shared/ui/`.

#### UIQ-11 · Điều hướng Studio, phân vai Series & trải nghiệm đọc duyệt — BE + FE · ✅ Đã hoàn thành & gộp vào trungkien (FE `3b7b3f1`, BE `8219bfc`)
Mục tiêu: Thực hiện luồng điều hướng chuẩn Spec §5.3, tách bạch vai trò Studio vs Series theo Spec D10, bổ sung cổng việc làm xuyên studio và chế độ đọc duyệt tranh liên tục.
- [x] **UIQ-11 batch 1 [FE] Chuẩn hóa điều hướng Spec §5.3:** Sau đăng nhập luôn chuyển hướng vào danh sách Studio (`/workspaces`); click brandmark ở Studio Home quay về `/workspaces`; bỏ `truncate` gây cắt dropdown StudioSwitcher; màn chương rỗng (`chapters = 0`) hiển thị trực tiếp modal tạo chương; bàn vẽ Artist tự động chuyển cell sang `InProgress` khi mở (bỏ nút Bắt đầu làm thủ công); route mặc định của Producer vào Series là `chapters`.
- [x] **UIQ-11i [BE + FE] Phân vai chuyên môn theo Series (Spec D10):** Studio membership chỉ gồm `Producer` hoặc `Member` (thêm `WorkspaceRole.Member`). Vai trò chuyên gia (`Writer`, `Artist`, `Letterer`, `Editor`, `Producer`) chọn theo từng bộ truyện (`SeriesRole` trong `series_members`). Quyền thao tác và truy cập công cụ trong Series lấy từ `series.currentUserRole`. Cập nhật `GetSeriesMemberRoleAsync` trên toàn bộ endpoint kịch bản, khung tranh, Bible, AI.
- [x] **UIQ-11j [BE] Miễn gate ảnh cho Artist Lettering (BR-19, BR-31):** Khi Artist kiêm nhiệm công đoạn Lettering, submission nộp bài được miễn kiểm tra tải ảnh artwork mới, chuyển sang kiểm tra bóng thoại vector như Letterer.
- [x] **UIQ-11l [BE + FE] Chuẩn hóa Enum chiều đọc truyện:** Đồng bộ enum giữa BE và FE: `0 = RightToLeft (Manga, mặc định)`, `1 = LeftToRight (Webtoon/Western)`, `2 = Vertical`.
- [x] **UIQ-11o [FE] Comic Reader Review Mode:** Tích hợp chế độ đọc truyện trực quan trong bàn kiểm duyệt kịch bản của Editor (`ScriptReviewView.tsx`).
- [x] **UIQ-11q [BE + FE] Cross-Studio My Work Hub:** Endpoint `GET /api/me/work` gom toàn bộ việc được giao của người dùng trên mọi Studio; trang mới `/my-work` (`MyWorkHubView.tsx`) gom việc theo trạng thái (In Progress, Needs Fixes, To Review) và lọc theo Studio / Role; dải việc cần làm ở `/workspaces` gọi endpoint tập trung.
- [x] **UIQ-11r [BE + FE] Series Continuous Reader & Pinned Page Comments:** Route `/series/:seriesId/read` cho Producer và Editor đọc liên tục các trang của mọi chương trong bộ truyện; ghim bình luận theo tọa độ `{pinX, pinY}` trên trang tranh; Producer có thể chuyển trực tiếp bình luận thành yêu cầu làm lại (`ConvertCommentToRework`).
- [x] **UIQ-11s [FE] Sửa lỗi Producer Workspace P1:** Series Bible thêm `min-w-0` và popover menu chống tràn ở 1024-1440px; Action Center tổng hợp việc quá hạn/cần sửa/chưa giao từ `readiness.production`; Review & Handoff nhận `chapterId` từ URL và thông báo lý do chặn đóng gói.

##### UIQ-11 — chi tiết thực hiện trên nhánh `Danh` (phản hồi kiểm thử 2026-11-27)

Nguồn: danh sách lỗi người dùng gửi 2026-11-27 sau khi gộp `trungkien` vào `Danh`. Làm tuần tự theo đợt; đợt sau chỉ bắt đầu khi đợt trước đã typecheck và commit trên `{work-branch}`.

**Đợt 1 — Lỗi chặn thao tác**
- [x] 11a [FE] Studio Hub: không thoát ra được màn chọn studio. Spec §5.3 Bước 2: đăng nhập xong vào `/workspaces` (WorkspaceListView), không tự vào studio gần nhất; nút "Xem tất cả Studio" phải về được màn này. Đã sửa: login luôn về `/workspaces`, logo màn studio về `/workspaces`.
- [x] 11b [FE] Studio Hub: dropdown StudioSwitcher không hiện danh sách — `<nav>` trong `AppShell` có `truncate` (overflow hidden) cắt mất dropdown; đổi sang `min-w-0`. Còn kiểm tra trường hợp danh sách rỗng lần mở đầu.
- [x] 11c [FE] Producer: màn chương trống không mở được modal tạo chương (early return trước khi render modal); đổi nhãn "Tạo chương đầu tiên" → "Tạo chương".
- [x] 11d [FE] Producer: bấm tên bộ truyện trên header nhảy vào tab Sản xuất — về Dashboard của Series (§5.3 Bước 4). Đã sửa: `defaultRoute` Producer = `chapters`.
- [x] 11e [FE] Artist: bỏ nút "Bắt đầu làm" (đọc code BE xác nhận nộp bài không phụ thuộc bước start trước khi xoá). BE bắt buộc InProgress trước khi nộp → bàn vẽ tự gọi start khi mở ô đến lượt, bỏ nút. Còn nút "Bắt đầu làm" ở `TaskEditorView` (Production Workspace) chưa đụng.

**Đợt 2 — UI nhỏ Series Bible (Writer)**
- [x] 11f [FE] Tạo Series Bible từ action trong màn kịch bản bị UI che lấp. Đã sửa: `BibleRefFloatingMenu` render qua portal ra `body`, kẹp vị trí trong màn hình.
- [x] 11g [FE] Sửa modal tạo biến thể tạo hình (`stageName`, BR-15). Đã sửa: ẩn nút chuyển chế độ khi mở để tạo biến thể mới, bỏ phụ đề "Chưa đặt nhãn", tên mục chỉ đọc (Q16), thêm ô `Age` cho Nhân vật.
- [x] 11h [FE] Thay hiển thị "Era" bằng biến thể tạo hình + `Age` (BR-15 thay Era Versioning; `BibleDetails` chỉ còn `Age`, `ArtistNotes`). Đã sửa: thẻ hiện nhãn biến thể (mặc định "Mặc định") + tuổi; panel chi tiết đọc `BibleDetails.Age`.

**Đợt 3 — Logic nghiệp vụ**
- [x] 11i [FE] [BE] Thành viên thêm vào studio bị cố định vai trò khi thêm vào series. Đối chiếu §5.1 và SeriesMember. 🔍 Đã xác minh: `AddSeriesMemberCommand` cố ý bỏ qua `Role` và lấy vai trò Workspace (comment trong code), nhưng `UpdateSeriesMemberRole` lại cho đổi tự do; FE phân quyền theo vai trò Workspace. User chốt 2026-11-27 (spec D10): Studio chỉ có Producer / Thành viên (`WorkspaceRole.Member`), vai trò chuyên môn gán theo Series. Sub-task:
  - [x] [BE] helper vai trò Series (`SeriesRoles`) + `HasSeriesRoleAsync` đọc `series_members` — BE `aa35fdf`
  - [x] [BE] chọn người / giao việc tự động / thông báo / quyền chuyên môn đọc vai trò Series — BE `aa35fdf`
  - [x] [BE] mời Studio chỉ Producer|Member; thêm Series dùng vai trò được chọn; đổi vai trò Studio không ghi đè Series — BE `aa35fdf`
  - [x] [FE] mời Studio chỉ Thành viên|Producer; thêm Series chọn vai trò; vai trò hiệu lực trong Series lấy từ `GET api/series/{id}` → `currentUserRole` — FE `dee6b3be`, BE `9d1b88e`
  - Hợp đồng API: `SeriesDetailDto.currentUserRole` (WorkspaceRole?, null = chưa gán); `WorkspaceRole.Member` mới (lưu chuỗi, không cần migration); `POST /workspaces/{id}/members` và đổi vai trò Studio chỉ nhận Producer|Member (khác → 400); `POST /series/{id}/members` dùng `role` gửi lên (Member/Publisher → 400).
- [x] 11j [BE] Artist: stage Lettering đang bắt upload ảnh. Lettering = lớp chữ vector (Module 2 §2, BR-19, BR-31), không có bước upload artwork. Đã sửa BE `f433c00`: Artist giữ công đoạn Letter (role Letterer hoặc slug letter/lettering) nộp qua cổng bóng thoại thay vì `ArtworkBlockReasonAsync`, cả V2 và Task Grid V3; test `Submit_ArtistLetteringCell_DoesNotRequireArtwork_BR31`.
- [x] 11k [FE] Writer tạo Series Bible trước khi có chương: spec cho phép ("Luồng tạo Series Bible trước", Module 1). Kiểm tra màn Bible của Writer mở được khi series chưa có chương. Đã xác minh, không cần sửa: BE tạo mục với `associatedChapterId: null`, route `bible` mở cho Writer, sidebar Writer luôn có link Bible.
- [x] 11l [FE] Rà định nghĩa Format của Series (hướng đọc RTL / LTR / Vertical, Module 1 §1) giữa form tạo series, DTO và enum BE. Đã sửa FE `b2379f26`: form gửi 1 cho Manga và đọc 0 là LTR, trong khi enum BE là RightToLeft=0, LeftToRight=1, Vertical=2 → Manga bị lưu trái sang phải. Dữ liệu cũ tạo sai hướng cần Producer sửa lại.

**Đợt 4 — Đồng bộ hiển thị Series Bible giữa các role**
- [x] 11m [FE] Thực thể ở "Đang phối hợp với Artist" không hiện trong hồ sơ thiết kế. Đã sửa: `ArtistBibleOverview` không loại mục trong hàng đợi khỏi "Hồ sơ thiết kế".
- [x] 11n [FE] Kịch bản: nhân vật có biến thể phải ghi rõ biến thể đang dùng (bản gắn với chương, BR-15/Q23) — mọi role. Đã sửa: helper `shared/lib/castVariant.ts` (ưu tiên bản gắn theo Panel); bàn vẽ Artist/Letterer gắn nhãn biến thể cạnh người nói. Writer (ô chọn bản) và Editor/Producer (danh sách thực thể chương ở màn duyệt kịch bản) đã hiện biến thể từ trước.
- [x] 11o [FE] Màn Series Bible của Editor dùng chung component với Writer/Artist (làm sau 11m, 11n). Đã sửa: Editor dùng `ArtistBibleOverview` (role `editor`, copy `bible.view.editorOverview`), xác nhận & khoá Canon trong Workbench (`detail-confirm-btn`).

**Đợt 5 — Màn mới (đưa phương án cho user duyệt trước khi code)**
- [x] 11p [FE] Editor: xem chương như truyện thật khi duyệt (đọc liền mạch theo hướng đọc của series, ảnh Composite). Đã làm FE `b802ab70`: nút "Đọc liền mạch" ở `ChapterReaderView` → `ChapterReadingMode` (ghép ảnh mới nhất + chữ bằng `buildPageComposite`; Vertical cuộn dọc, RTL/LTR lật trang, phím mũi tên đảo theo hướng đọc; bấm trang → về duyệt trang đó).
- [x] 11q [FE] [BE] Màn quản lý công việc đa studio cho Artist/Writer/Editor (gộp Assignment của mọi studio người dùng tham gia). Đã làm BE `6def5bd`, FE `25ea65d7`: route `/my-work` (`MyWorkHubView`), nhóm Đang làm / Cần sửa / Chờ duyệt, lọc Studio & vai trò, mở đúng bàn làm việc; link ở màn chọn Studio và StudioSwitcher.
  - Hợp đồng API: `GET /api/me/work` → `MyWorkStudioDto[]` = `{ workspaceId, workspaceName, lots: MyTaskLotDto[] (lô chưa Closed/Completed), reviewQueue: TaskGridReviewItemDto[] (Series người gọi làm Editor) }`; Studio không có việc bị bỏ.
  - [x] "Việc của bạn" ở màn chọn Studio chuyển sang một lần gọi `/api/me/work` (lô Task Grid + hàng chờ duyệt của Editor), bỏ vòng `my-assignments` từng Studio.
  - Chạy thử E2E 2026-11-27 (series "Thử Nghiệm Phát Hành", GG): tạo → kịch bản → sản xuất → Gate 3 → bàn giao → đặt giá → phát hành → VietQR → mở khoá OK. Lỗi phát hiện:
    - [x] [BE] D10 sót: ~24 chỗ đọc vai trò chuyên môn bằng `GetMemberRoleAsync(workspace)` (kịch bản, cảnh, panel, comment, AI, cast) → Writer bị 403 khi gửi kịch bản. Sửa BE `2077516` (dùng `GetSeriesMemberRoleAsync`).
    - [x] [BE] Lỗ hổng trong `9453ea2`: fallback vai trò Series ở `HasWorkspaceRoleAsync` thiếu lọc `UserId` → mọi thành viên Studio qua được API cấp Studio chỉ dành cho Editor. Sửa BE `b796d43` + test.
    - [x] [BE] `POST api/editions/{editionId}/publish|schedule` truyền editionId vào `PublishChapterCommand` → luôn 404. Sửa: `PublishEditionByIdCommand` tra ấn bản; ấn bản gốc phát hành cùng chương (có hẹn giờ), ấn bản dịch qua `PublishEditionCommand` (hẹn giờ → 400).
    - [ ] [DB] `publisher@panelforge.com` trong DB local là `User` (seeder khai `Publisher`) → Publisher Portal 403; đã sửa tay DB local.
  - Sửa kèm (do D10) BE `9453ea2`: API cấp Studio cần Editor/Artist (review-queue, automation-settings/activity, frame-templates) chấp nhận vai trò giữ ở bất kỳ Series nào của Studio.

**Phụ thuộc:** 11o sau 11m, 11n; 11q cần Hợp đồng API nếu BE chưa có truy vấn assignment xuyên studio.

## 4. Rủi ro

| Rủi ro | Cách giảm |
|---|---|
| Đổi chữ làm vỡ test tìm theo text | Sửa test trong cùng commit |
| Xung đột với người đang sửa cùng role | Làm sau khi phần đó đã commit |
| Nâng cỡ chữ tràn bố cục | Kiểm 375px và 1280px mỗi lô |
| Tách file đổi hành vi ngầm | Tách thuần trước, đổi giao diện sau, mỗi việc một commit |
| Gỡ số liệu giả làm trống màn | Dùng DTO thật hoặc empty state có hành động |

## 5. Checklist kiểm định mỗi màn hình

- [ ] **Trung thực:** không số liệu, nhãn, lời chứng thực hay nhãn "AI" nào không có nguồn thật.
- [ ] **Purpose Test:** mỗi thẻ, nút, badge phục vụ một hành vi nghiệp vụ; không nút trùng chức năng.
- [ ] **AI Cliché:** không gradient tím-xanh, glow, neon, hiệu ứng trang trí (hạt mừng, khử nhiễu giả); Sparkles chỉ ở tính năng gọi AI thật.
- [ ] **Paper & Ink:** chỉ `stone-*`, nền giấy ấm, mực cam `#EA580C`; tím chỉ cho AI.
- [ ] **Code Hygiene:** view ≤ 600, component ≤ 400 dòng; không comment lặp tên hàm; không nuốt lỗi rồi báo thành công.
- [ ] **Chữ & chạm:** chữ ≥ 12px (web) / 12sp (mobile); nút ≥ 36px (web) / 44dp (mobile); nút chỉ icon có `aria-label`.

Kiểm tra trước khi gộp: `npm run typecheck`, `npm run i18n:check`, `npm run build`; `flutter analyze`.

## 6. Văn phong & thuật ngữ chuẩn

**Độ dài:** theo skill `ux-microcopy` (nguồn duy nhất từ 2026-12-08, plan 21 Q2): tiêu đề trang/section 2–4 từ (≤ 30 ký tự), tiêu đề modal/drawer ≤ 6 từ (≤ 40), nút 1–3 từ (≤ 18), nhãn form 1–3 từ. `npm run copy:check` cảnh báo khi vượt.

| Thuật ngữ | Dùng |
|---|---|
| Workspace | Studio |
| Series Bible | Series Bible (Hồ sơ tác phẩm) |
| Canon Locked | Đã khoá chuẩn (Canon) |
| Supersede | Thay bản khoá (không dùng "Mở khoá") |
| Pipeline Stage | Công đoạn |
| Assignment | Nhiệm vụ / Phân công |
| StageProgress | Tiến độ công đoạn |
| Submission | Bản nộp (Chờ duyệt / Đã duyệt / Đã trả về) |
| Change Request | Yêu cầu sửa (Mới / Đã sửa / Đã xác minh) |
| Review / Approve / Reject | Kiểm duyệt / Phê duyệt / Trả về |
| Frame Template | Mẫu khung tranh |
| Key Artwork Region | Vùng nét vẽ trọng tâm |
| Speech / Thought Balloon / Narration Box | Bóng thoại / Bóng suy nghĩ / Hộp dẫn chuyện |
| Text Overflow | Tràn chữ |
| Reading Order | Thứ tự đọc (Phải qua trái / Trái qua phải) |
| Consistency Finding | Lỗi bất nhất (Chặn / Cảnh báo / Thông tin) |
| Provenance Report | Báo cáo nguồn gốc nội dung |

Cấm: "Delve", "Seamless experience", "Elevate your workflow", "Unlock the power of…", "Trải nghiệm đỉnh cao", "Khai phá tiềm năng vô tận". Dùng từ của studio: "Lưu bản thảo", "Gửi duyệt phân cảnh", "Khoá kịch bản tập 3".

## 7. Changelog

| Ngày | Task | Trạng thái | Nhánh / Commit | Ghi chú |
|---|---|---|---|---|
| 2026-11-27 | UIQ-11 | ✅ Đợt 5 xong (11p, 11q) | FE `b802ab70`, `25ea65d7`; BE `9453ea2`, `6def5bd` | Màn đọc liền mạch, Việc của tôi đa Studio |
| 2026-11-27 | UIQ-11 | 🟡 Đợt 4 xong (11m–11o) | FE `8b8312d0` | |
| 2026-11-27 | UIQ-11 | 🟡 Đợt 3 xong (11i theo D10) | FE `dee6b3be`, BE `aa35fdf`, `9d1b88e` | Vai trò chuyên môn gán theo Series |
| 2026-11-27 | UIQ-11 | 🟡 Đợt 3: 11j–11l xong, 11i chờ quyết định | FE `b2379f26`, BE `f433c00` | |
| 2026-11-27 | UIQ-11 | 🟡 Đợt 2 xong (11f–11h) | FE `376bc959` | |
| 2026-11-27 | UIQ-11 | 🟡 Đợt 1 xong (11a–11e) | FE `bb70de0d` | 17 việc từ phản hồi kiểm thử, chia 5 đợt |
| 2026-11-27 | UIQ-09 | ✅ 09a–09c đã gộp | FE `fe499e03` | Quy ước header & header thẻ ở DESIGN_RULES §4.8 |
| 2026-11-27 | UIQ-10 | 📋 Sẵn sàng giao | — | Bản đồ UI dùng chung DESIGN_RULES §4.9; brief 10a, 10b ở `briefs/`. Lần chạy 10a đầu tiên đã dừng trước khi có commit |
| 2026-11-11 | Đợt 1 (GĐ1–GĐ4) | ✅ | xem mục 1 | |
| 2026-11-12 | — | Chuyển sang bộ plan module | — | Từ `ANTI_SLOP_REFACTOR_PLAN.md` + checklist/Lucian/glossary cũ |
