# SLA · Báo cáo Kiểm tra Giao diện & Chống AI-Slop (2026-12-08)

> **Phạm vi:** `panelforge-fe` (`trungkien`, `479923fa` + `ui:check` + `e2e/audit/ui-audit.spec.ts`)
> **Chuẩn đối chiếu:** `docs/spec/DESIGN_RULES.md` (§1–§10, bảng ghi đè Q1–Q8), `docs/note/plans/archive/22_UI_SLOP_AUDIT_PLAN.md`
> **Dữ liệu nguồn:**
> - Máy quét mã: `npm run ui:check` (`403` vi phạm luật cứng trong `ui-baseline.json`, `0` vi phạm mới) + `npm run copy:check` (`4` vi phạm mới ở `notifications`)
> - Đo màn thật Playwright: [audit-table.md](audit-table.md) (`47` màn ở `1440×900` và `390×844`) & [audit-results.json](audit-results.json)
> - Ảnh chụp màn hình: `docs/audit/ui-slop-2026-12/shots/` (`94` ảnh, 1440 + 390)

---

## 1. Tổng hợp theo mức độ lỗi (P0–P3)

| Mức | Ý nghĩa | Số lượng phát hiện | Nổi bật |
|---|---|---|---|
| **P0 · Trung thực** | Số liệu bịa, nút AI giả, báo thành công giả, mã nội bộ lộ | **0** màn trên UI thật (đã gỡ ở UIQ-01; `fakeMetric = 0` trên `ui:check`) | Tiếp tục giữ chặn cứng ở `ui:check` (`fakeMetric`) và `copy:check` (`internalCode`, `successWord`). |
| **P1 · Dùng được** | Tương phản `< AA`, vùng chạm `< 44×44` ở 390px, vỡ bố cục mobile, `div onClick`, filler copy | **46 / 47** màn có ít nhất 1 lỗi P1 | 1) **Navbar 390px (`AppShell`):** logo `PanelForge` đè lên nút `VI/EN`; nút `PageHeader` bị cắt mép phải.<br>2) **Vùng chạm `< 44px` ở 390px:** xuất hiện ở `47/47` màn (trung bình `34` nút/màn, cao nhất `81` ở `StudioOverviewView`).<br>3) **Tương phản `< AA`:** xuất hiện ở `45/47` màn (nhiều nhất ở nút `VI` active, link `"Xem tất cả thông báo"`, badge/avatar chữ trắng trên nền cam/xám nhạt, nút disabled ở `ReviewView`).<br>4) **A11y mã nguồn:** `68` thẻ `<div\|span onClick>` (`48` file), `189` chỗ `outline-none` thiếu `focus-visible:`, `6` overlay `fixed inset-0` tự dựng.<br>5) **Ảnh thiếu kích thước:** `WorkspaceListView` (`3/3`) và `ArtistDeskView` (`5/0`).<br>6) **Copy cứng (`copy:check`):** `4` chuỗi `filler` mới trong `notifications` (`center.trashError`, `center.restoreError` vi/en). |
| **P2 · Bản sắc** | Màu lệch bảng, hex cứng, `text-[<12px]`, emoji, Sparkles ngoài AI, kính mờ, `100vh` | Toàn FE (đo qua `ui:check`) | `offPaletteNeutral`: **185** (9 file); `offPaletteAccent`: **490** (66 file); `hardcodedHex`: **502** (78 file); `emoji`: **113** (27 file); `smallText`: **30** (15 file); `sparklesOutsideAi`: **98** (44 file); `backdropBlur`: **24** (21 file); `vh100`: **6** (6 file). |
| **P3 · Gọn & chữ** | File quá dài, chữ dài/slashJoin, tiêu đề lặp, badge thừa, nút trùng | Toàn FE | `longTsx > 600`: **87** file; `eyebrow`: **129** (63 file); `leftStripe`: **58** (35 file); `consoleCall`: **88** (38 file); `copy:check` cảnh báo: `slashJoin` **405**, `longTitle` **187**, `labelAlias` **65**, `longButton` **24**; thẻ `+ Tạo Không Gian Studio Mới` nét đứt trùng nút `+ Tạo Studio mới` ở `WorkspaceListView`; nhãn `+ + Chương mới` lặp dấu `+` ở `ChapterProductionView`. |

---

## 2. Tổng hợp theo vai trò

| Vai trò | Số màn đo | Màn có P1 | Mức lỗi chính | Đợt / Task phụ trách |
|---|---|---|---|---|
| **Guest / Public** | 6 | 6 | Tương phản chữ trên nền hero/pill (`10–14` chỗ), vùng chạm 390px (`4–48`), `LandingPageView` dài (`longTsx`) | `UXC-09` (TASK-58.9), `UIQ-03` |
| **Reader** | 4 | 4 | Tương phản link header (`6–7` chỗ), vùng chạm `<44px` ở 390px (`13–24`) | `UXC-09` (TASK-58.9), task mới `SLA-F1` (mobile 44px & navbar) |
| **Producer & Shared** | 17 | 16 | Navbar 390px đè chữ (`AppShell`), nút `PageHeader` tràn mép 390px, `imgMissingDim` (3 ảnh bìa), vùng chạm `<44px` (`11–81`), `4` chuỗi `filler` ở `NotificationCenter`, `+ + Chương mới` & pill stepper cắt chữ | `VHC-05/06`, `UXC-04/05`, `UIQ-06`, `BDG` (TASK-60), `SLA-F1` |
| **Writer** | 4 | 4 | Vùng chạm 390px (`21–39`), tương phản `<AA` (`4–5`), `ScriptEditorView` `console.*` & `longTsx` | `UXC-07` (TASK-58.7), `VHC-06`, `SLA-F1` |
| **Artist** | 3 | 3 | `ArtistDeskView` `imgMissingDim` (`5` khung), badge `5≠1` đè số trang ở thumbnail, vùng chạm 390px (`19–42`), `offPaletteNeutral` (`ArtistCanvaSidebar`) | `ART-12`, `UXC-07` (TASK-58.7), `BDG` (TASK-60), `SLA-F1` |
| **Letterer** | 2 | 2 | `LettererSeriesOverview` `78` vùng chạm `<44px` và `10` chỗ tương phản `<AA`, `LettererDeskView` vùng chạm 390px (`30`) | `UXC-07` (TASK-58.7), `VHC-04` / `SLA-F1` |
| **Editor** | 6 | 6 | `ReviewView` `55` vùng chạm `<44px`, nút disabled tương phản thấp, `"Tất cả"` rớt 2 dòng, `6` chỗ tương phản `<AA` ở `ScriptReviewView` / `ReviewView` | `VHC-07` (TASK-57.7), `UXC-06` (TASK-58.6), `SLA-F1` |
| **Publisher** | 4 | 4 | Tương phản avatar/badge chữ trắng (`4–5`), vùng chạm 390px (`11–23`) | `VHC-05` (TASK-57.5), `UXC-04` (TASK-58.4), `SLA-F1` |
| **Admin** | 1 | 1 | Vùng chạm 390px (`11`), tương phản link/VI (`3`), khối `Cần xử lý` trùng lối vào với `Tác vụ quản trị` | `UIQ-06`, `UXC-08` (TASK-58.8), `SLA-F1` |

---

## 3. Top 10 màn tệ nhất & thứ tự xử lý đề xuất

| Hạng | Màn hình | Lý do (số đo thực tế) | Thứ tự xử lý |
|---|---|---|---|
| 1 | `18-producer-studio-overview` (`StudioOverviewView`) | **81** vùng chạm `<44px` ở 390px, **10** chỗ tương phản `<AA`, file > 600 dòng (`UIQ-03`) | 1 (làm cùng `SLA-F1` + `UIQ-03`) |
| 2 | `37-letterer-series-overview` (`ContributorSeriesOverview`) | **78** vùng chạm `<44px`, **10** chỗ tương phản `<AA` | 2 (`UXC-03` + `SLA-F1`) |
| 3 | `13-shared-workspaces` (`WorkspaceListView` + `AppShell`) | Navbar 390px đè `PanelForge`/`VI`, nút `PageHeader` tràn mép 390px, **3** ảnh thiếu dim, **39** vùng chạm `<44px`, **9** tương phản `<AA`, thẻ dashed trùng CTA | 1 (`SLA-F1` sửa shell/header 390px) |
| 4 | `21-producer-studio-members` (`StudioMembersView`) | **56** vùng chạm `<44px`, **11** chỗ tương phản `<AA` | 3 (`VHC-05` / `UXC-04`) |
| 5 | `44-editor-review` (`ReviewView`) | **55** vùng chạm `<44px`, **6** chỗ tương phản `<AA`, nút disabled cam nhạt chữ trắng, nút `"Tất cả"` gãy dòng | 2 (`VHC-07` / `UXC-06`) |
| 6 | `25-producer-series-production` (`ChapterProductionView`) | **50** vùng chạm `<44px`, nhãn `+ + Chương mới`, dải stepper 9 pill bị cắt chữ | 2 (`VHC-06` / `UXC-05` / `BDG`) |
| 7 | `03-guest-register` & `02-guest-login` (`AuthLayout`) | **48 / 42** vùng chạm `<44px`, **10** chỗ tương phản `<AA` | 4 (`UXC-09` / `SLA-F1`) |
| 8 | `19-producer-studio-board` (`TaskBoard`) | **48** vùng chạm `<44px`, **2** tương phản `<AA` | 3 (`VHC-06` / `UXC-05`) |
| 9 | `36-artist-desk` (`ArtistDeskView`) | **5** ảnh khung thiếu kích thước, badge `5≠1` đè số trang, `ArtistCanvaSidebar` nhiều `offPaletteNeutral`, file > 4000 dòng | 3 (`ART-12` / `UXC-07`) |
| 10 | `15-shared-notifications` (`NotificationCenterView`) | **4** chuỗi `filler` mới chặn `copy:check`, **36** vùng chạm `<44px`, **2** tương phản `<AA` | 1 (`UXC-02` / `UIQ-06`) |

---

## 4. Bảng chấm chi tiết từng màn (47 màn)

> **Quy ước:** Các mục kiểm tra SLA-04 gồm: (1) Một tiêu điểm; (2) Không khối trùng/thẻ lồng; (3) Màu cam/violet đúng chỗ; (4) Không kính/glow/emoji/Sparkles sai; (5) Trung thực dữ liệu; (6) Đủ trạng thái; (7) Form/bảng chuẩn; (8) Bàn phím/a11y; (9) 390px & chạm 44px; (10) Chữ (`copy:check`).
> Cột **Đạt / Lỗi chính** ghi nhận kết quả đo thật ở `1440×900` & `390×844` + kiểm tra trực quan ảnh chụp và `copy:check`.

| ID | Vai trò | Màn hình | P0 | P1 (đo thật) | P2 / P3 chính | Nơi sửa (Task / Đợt) |
|---|---|---|---|---|---|---|
| `01-guest-landing` | Guest | Landing Page | — | 35 target `<44px` (390); 9 tương phản `<AA` | File dài >600 dòng (`UIQ-03`) | `UXC-09` (TASK-58.9), `UIQ-03`, `SLA-F1` |
| `02-guest-login` | Guest | Login | — | 42 target `<44px` (390); 10 tương phản `<AA` | — | `UXC-09` (TASK-58.9), `SLA-F1` |
| `03-guest-register` | Guest | Register | — | 48 target `<44px` (390); 10 tương phản `<AA` | — | `UXC-09` (TASK-58.9), `SLA-F1` |
| `04-guest-terms` | Guest | Terms | — | 4 target `<44px` (390); 3 tương phản `<AA` (`VI`, số mục) | — | `UXC-09` (TASK-58.9), `SLA-F1` |
| `05-guest-catalog` | Guest | Public Catalog | — | 25 target `<44px` (390); 14 tương phản `<AA` (link nav) | — | `UXC-09` (TASK-58.9), `SLA-F1` |
| `06-guest-pricing` | Guest | Pricing | — | 4 target `<44px` (390); 3 tương phản `<AA` | — | `UXC-09` (TASK-58.9), `SLA-F1` |
| `09-reader-library` | Reader | Reader Library | — | 13 target `<44px` (390); 7 tương phản `<AA` | — | `UXC-09` (TASK-58.9), `SLA-F1` |
| `10-reader-wallet` | Reader | Reader Wallet | — | 18 target `<44px` (390); 6 tương phản `<AA` | — | `UXC-08` (TASK-58.8), `SLA-F1` |
| `11-reader-notifications` | Reader | Reader Notifications | — | 13 target `<44px` (390); 6 tương phản `<AA` | — | `UXC-08` (TASK-58.8), `SLA-F1` |
| `12-reader-profile` | Reader | Reader Profile | — | 24 target `<44px` (390); 7 tương phản `<AA` | — | `UXC-08` (TASK-58.8), `SLA-F1` |
| `13-shared-workspaces` | Producer/Shared | Workspace List | — | 39 target `<44px`; 9 tương phản `<AA`; 3 ảnh thiếu dim; navbar 390 đè `VI`; nút `+ Tạo Studio mới` tràn mép 390 | Thẻ `border-dashed` trùng nút tạo | `SLA-F1`, `VHC-05`, `UIQ-10e` |
| `14-shared-my-work` | Producer/Shared | My Work Hub | — | 34 target `<44px` (390); 2 tương phản `<AA` | `workspace` copy cảnh báo | `UXC-03` (TASK-58.3), `SLA-F1` |
| `15-shared-notifications` | Producer/Shared | Notification Center | — | 36 target `<44px` (390); 2 tương phản `<AA`; 4 `filler` chặn `copy:check` | `notifications` `longButton` | `UXC-02` / `UIQ-06`, `SLA-F1` |
| `16-shared-profile` | Producer/Shared | User Profile | — | 43 target `<44px` (390); 2 tương phản `<AA` | `smallText` cũ (`UIQ-02`) | `UXC-08` (TASK-58.8), `UIQ-06`, `SLA-F1` |
| `17-producer-resources` | Producer/Shared | Studio Resources | — | 11 target `<44px` (390); tương phản 0/0 (đạt) | — | `SLA-F1` |
| `18-producer-studio-overview` | Producer/Shared | Studio Overview | — | 81 target `<44px` (390); 10 tương phản `<AA` | File >600 dòng (`UIQ-03`) | `UIQ-03`, `VHC-05`, `UXC-04`, `SLA-F1` |
| `19-producer-studio-board` | Producer/Shared | Studio Task Board | — | 48 target `<44px` (390); 2 tương phản `<AA` | `production` `slashJoin` / `longTitle` | `VHC-06` (TASK-57.6), `UXC-05` (TASK-58.5), `SLA-F1` |
| `20-producer-studio-schedule` | Producer/Shared | Studio Schedule | — | 33 target `<44px` (390); 3 tương phản `<AA` | — | `VHC-05`, `UXC-04`, `SLA-F1` |
| `21-producer-studio-members` | Producer/Shared | Studio Members | — | 56 target `<44px` (390); 11 tương phản `<AA` | — | `VHC-05`, `UXC-04`, `SLA-F1` |
| `22-producer-studio-settings` | Producer/Shared | Studio Settings | — | 39 target `<44px` (390); 3 tương phản `<AA` | `Sparkles` ngoài AI | `VHC-05`, `UXC-04`, `SLA-F1` |
| `23-producer-studio-revenue` | Producer/Shared | Studio Revenue | — | 47 target `<44px` (390); 2 tương phản `<AA` | — | `VHC-05`, `UXC-08`, `SLA-F1` |
| `24-producer-series-overview` | Producer/Shared | Producer Series Overview | — | 37 target `<44px` (390); 3/2 tương phản `<AA` | `production` `slashJoin` | `VHC-05`, `UXC-04`, `SLA-F1` |
| `25-producer-series-production` | Producer/Shared | Producer Chapter Production | — | 50 target `<44px` (390); 3/2 tương phản `<AA` | `+ + Chương mới` lặp dấu; 9 pill stepper bị cắt | `VHC-06`, `UXC-05`, `BDG` (TASK-60), `SLA-F1` |
| `26-producer-series-bible` | Producer/Shared | Producer Series Bible | — | 41 target `<44px` (390); 4/3 tương phản `<AA` | `bible` `slashJoin` (63), `longTitle` (28) | `VHC-06`, `UXC-05`, `SLA-F1` |
| `27-producer-series-crew` | Producer/Shared | Producer Series Crew | — | 34 target `<44px` (390); 5/4 tương phản `<AA` | — | `VHC-05`, `UXC-04`, `SLA-F1` |
| `28-producer-series-ai-images` | Producer/Shared | Producer AI Images | — | 38 target `<44px` (390); 4/3 tương phản `<AA` | — | `VHC-05`, `UXC-04`, `SLA-F1` |
| `29-producer-series-settings` | Producer/Shared | Producer Series Settings | — | 43 target `<44px` (390); 3/2 tương phản `<AA` | `Sparkles` ngoài AI | `VHC-05`, `UXC-04`, `SLA-F1` |
| `30-writer-series-overview` | Writer | Writer Series Overview | — | 36 target `<44px` (390); 5/4 tương phản `<AA` | `writer` `slashJoin` (42) | `UXC-03` (TASK-58.3), `SLA-F1` |
| `31-writer-chapters` | Writer | Writer Chapter Selection | — | 35 target `<44px` (390); 4/3 tương phản `<AA` | `UIQ-10d` gộp chọn chương | `UIQ-10d`, `UXC-03`, `SLA-F1` |
| `32-writer-bible` | Writer | Writer Series Bible | — | 39 target `<44px` (390); 5/4 tương phản `<AA` | `bible` `slashJoin` | `VHC-06`, `UXC-05`, `SLA-F1` |
| `33-writer-script-editor` | Writer | Writer Script Editor | — | 21 target `<44px` (390); 5/4 tương phản `<AA` | `console.*` (11), `longTsx` | `UXC-07` (TASK-58.7), `SLA-F1` |
| `34-artist-series-overview` | Artist | Artist Series Overview | — | 32 target `<44px` (390); 3/3 tương phản `<AA` | — | `UXC-03` (TASK-58.3), `SLA-F1` |
| `35-artist-chapters` | Artist | Artist Chapter Selection | — | 42 target `<44px` (390); 3/3 tương phản `<AA` | `UIQ-10d` | `UIQ-10d`, `UXC-03`, `SLA-F1` |
| `36-artist-desk` | Artist | Artist Desk | — | 19 target `<44px` (390); 5 ảnh thiếu dim (1440); 6/2 tương phản `<AA` | Badge `5≠1` đè số trang; `ArtistCanvaSidebar` `offPaletteNeutral`; file 4330 dòng | `ART-12`, `UXC-07`, `BDG`, `SLA-F1` |
| `37-letterer-series-overview` | Letterer | Letterer Series Overview | — | 78 target `<44px` (390); 10/10 tương phản `<AA` | — | `UXC-03` (TASK-58.3), `SLA-F1` |
| `38-letterer-desk` | Letterer | Letterer Desk | — | 30 target `<44px` (390); 2/2 tương phản `<AA` | `offPaletteNeutral` / `smallText` cũ | `UXC-07` (TASK-58.7), `SLA-F1` |
| `39-editor-studio-overview` | Editor | Editor Studio Overview | — | 44 target `<44px` (390); 5/4 tương phản `<AA` | — | `VHC-05`, `UXC-04`, `SLA-F1` |
| `40-editor-review-queue` | Editor | Editor Review Queue | — | 33 target `<44px` (390); 5/4 tương phản `<AA` | `review` `labelAlias` | `VHC-07`, `UXC-06`, `SLA-F1` |
| `41-editor-series-overview` | Editor | Editor Series Overview | — | 35 target `<44px` (390); 4/3 tương phản `<AA` | — | `VHC-05`, `UXC-04`, `SLA-F1` |
| `42-editor-ai-studio` | Editor | Editor AI Studio | — | 36 target `<44px` (390); 3/2 tương phản `<AA` | — | `VHC-07`, `UXC-06`, `SLA-F1` |
| `43-editor-script-review` | Editor | Editor Script Review | — | 42 target `<44px` (390); 6/5 tương phản `<AA` | — | `VHC-07` (TASK-57.7), `UXC-06` (TASK-58.6), `SLA-F1` |
| `44-editor-review` | Editor | Editor Chapter Review | — | 55 target `<44px` (390); 6/5 tương phản `<AA`; nút disabled tương phản kém | Nút `"Tất cả"` gãy 2 dòng; nhiều pill trên header | `VHC-07` (TASK-57.7), `UXC-06` (TASK-58.6), `BDG`, `SLA-F1` |
| `45-publisher-catalog` | Publisher | Publisher Studio Catalog | — | 23 target `<44px` (390); 5/5 tương phản `<AA` | — | `VHC-05`, `UXC-04`, `SLA-F1` |
| `46-publisher-desk` | Publisher | Publisher Desk | — | 19 target `<44px` (390); 4/3 tương phản `<AA` | — | `VHC-05`, `UXC-04`, `SLA-F1` |
| `47-publisher-revenue` | Publisher | Publisher Revenue | — | 21 target `<44px` (390); 4/3 tương phản `<AA` | — | `UXC-08` (TASK-58.8), `SLA-F1` |
| `48-publisher-series-detail` | Publisher | Publisher Series Detail | — | 11 target `<44px` (390); 4/3 tương phản `<AA` | — | `VHC-05`, `UXC-04`, `SLA-F1` |
| `49-admin-dashboard` | Admin | Admin Dashboard | — | 11 target `<44px` (390); 3/3 tương phản `<AA` | Khối `Cần xử lý` trùng lối vào `Tác vụ quản trị` | `UIQ-06`, `UXC-08`, `SLA-F1` |

---

## 5. Phân công xử lý mọi lỗi P0/P1

| Nhóm lỗi P1 | Phạm vi | Nơi giao sửa |
|---|---|---|
| **Navbar 390px đè chữ (`AppShell`), `PageHeader` tràn mép 390px, nút `< 44×44px` trên mobile, nút `VI/EN` & avatar tương phản `< AA`, `<div\|span onClick>` (`68` chỗ), `outline-none` thiếu `focus-visible:`, `img` thiếu kích thước (`WorkspaceList`, `ArtistDesk`)** | Dùng chung toàn app (`AppShell`, `Surface`, `Button`, `IconButton`, `LanguageToggle`) | **Task mới đề xuất: `SLA-F1` (`TASK-62`)** *(Sửa nền tảng 390px, vùng chạm 44px, tương phản `VI/EN` & focus-visible sau audit SLA)* |
| **4 chuỗi `filler` mới chặn `copy:check`** (`notifications:center.trashError`, `restoreError`) | `src/locales/*/notifications.json` | **`UXC-02` / `UIQ-06`** |
| **Tương phản nút disabled & bố cục màn duyệt Editor** | `ReviewView`, `ScriptReviewView`, `EditorReviewQueueView` | **`VHC-07` (`TASK-57.7`) & `UXC-06` (`TASK-58.6`)** |
| **Chữ, khối trùng, nhãn nút ở Producer / Writer / Artist / Letterer / Publisher** | Theo từng role | **`UXC-03` (`TASK-58.3`), `UXC-04` (`TASK-58.4`), `UXC-05` (`TASK-58.5`), `UXC-07` (`TASK-58.7`), `UXC-08` (`TASK-58.8`), `UXC-09` (`TASK-58.9`)** |
| **Badge thừa, badge `5≠1` đè số trang, stepper 9 pill bị cắt** | `ChapterProductionView`, `ArtistDeskView`, `ReviewView` | **`BDG` (`TASK-60`)** |
| **Tách file dài > 600 dòng & `offPaletteNeutral` ở Artist** | `StudioOverviewView`, `LandingPageView`, `ArtistDeskView`, `ArtistCanvaSidebar` | **`UIQ-03` & `ART-12`** |
