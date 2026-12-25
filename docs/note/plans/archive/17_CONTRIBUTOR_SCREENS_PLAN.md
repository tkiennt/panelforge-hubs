# KẾ HOẠCH MÀN 4 CẤP CHO WRITER, ARTIST, LETTERER (CONTRIBUTOR SCREENS)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Prefix:** `CTR` · **Lập ngày:** 2026-12-05 · **Trạng thái:** K1–K4 (§3.7) và Q1–Q8 (§8) đã chốt. · **Backlog:** TASK-42 (CTR-01..12 = TASK-42.1..42.12)
> **Yêu cầu (Kiên):** lên kế hoạch xây dựng màn hình cấp Đa studio → Đa series → Series → Chapter cho Writer, Artist, Letterer; có sơ đồ; không code.
> **Nguồn:** Master Spec V2.6 (D10 vai theo Series, Gate 1, lưới V3, BR-31/34), `DESIGN_RULES.md`, `SIDEBAR_CONVENTION.md`, Producer UI v2 (TASK-18, mô hình 2 cấp Studio → Series), TASK-21 (sửa màn 3 vai), TASK-21.10 (bảng việc vai sáng tác), TASK-11.x (Letterer), plan Bible của phiên `bible-audit-41-5` (chỉ tham chiếu).
> **Đo trên:** `panelforge-fe` trungkien `5c6d512f`, `PanelForge_FA26SE251` trungkien. Không sửa file nào trong hai repo code.

---

## 1. Hiện trạng (rút gọn)

### 1.1. Điều quyết định thiết kế: vai nằm ở Series, không ở Studio

Spec **D10**: ở Studio người dùng chỉ là `Member` (hoặc `Producer`); Writer / Artist / Letterer / Editor gán theo **từng Series** (`series_members`, khoá duy nhất `(SeriesId, UserId)` nên **một người chỉ có một vai trong một series**). Hệ quả:

- **Cấp Đa studio và Đa series không có "một vai"**: cùng một người có thể là Artist ở series A, Letterer ở series B, ngay trong một studio. Hai cấp này phải **gộp mọi vai của tôi**, gắn chip vai lên từng dòng.
- **Cấp Series và Chapter có đúng một vai** (vai của tôi trong series đó) → ở đây mới rẽ nhánh Writer / Artist / Letterer.

Code hiện tại còn chỗ suy vai ở cấp studio từ `currentWorkspaceRole` / `localStorage.workspaceRole` (ví dụ `StudioHome`, `resolveNotificationTargetPath`) — đó là gốc của nhiều lỗi "vào sai màn" đã sửa vá ở TASK-21.1.

### 1.2. Màn đang có của 3 vai

| Cấp | Route | Writer | Artist | Letterer | Ghi chú |
|---|---|---|---|---|---|
| Đa studio | `/my-work` | `MyWorkHubView` | như W | như W | Ngoài AppShell, lọc studio/vai, 3 nhóm Đang làm / Cần sửa / Chờ duyệt + việc dịch ấn bản. Nguồn `GET /api/me/work` + `getMyEditionTasks` |
| Đa studio | `/workspaces` | `WorkspaceListView` | như W | như W | Danh bạ studio (chọn studio) |
| Đa series | `/workspaces/:ws` | `MemberSeriesPortal` | như W | → `overview` | Letterer bị chuyển sang `LettererStudioOverview` (`needsStudioHomeRedirect`) |
| Đa series | `/workspaces/:ws/overview` | – | – | `LettererStudioOverview` | Chỉ Letterer có màn "Việc của tôi" cấp studio kiểu Producer v2 |
| Đa series | `/workspaces/:ws/my-work` | `MyWorkHubView` lọc studio | như W | như W | `StudioMyWork` |
| Đa series | `/workspaces/:ws/schedule` | `StudioScheduleView readOnly` | như W | `LettererScheduleView` | Hai khuôn khác nhau |
| Đa series | `/workspaces/:ws/board` | `TaskBoard` creator mode | như W | như W | TASK-21.10, `who=me` mặc định cho A/L |
| Series | `series/:sid` (index) | → `my-work` | → `my-work` | → `my-work` | `ROLE_MANIFEST.defaultRoute` |
| Series | `series/:sid/overview` | – | – | – | Chỉ Producer / Editor |
| Series | `series/:sid/my-work` | `MyWorkView` (+`?view=feedback`) | `MyWorkView` | `MyWorkView` | 1 680 dòng |
| Series | `series/:sid/work` | `TaskBoard scope=series` | như W | như W | |
| Series | `series/:sid/bible`, `crew`, `read` | có | có | có | `read` chỉ Writer có ở sidebar |
| Chapter | `series/:sid/production?chapter=&tab=` | `AuthorChapterProductionView` | `AuthorChapterProductionView` | `LettererChapterProductionView` | Hai khuôn; `RoleChapterProductionView` chỉ còn test tham chiếu (nghi mã chết) |
| Chapter (cũ) | `series/:sid/script`, `artist`, `letterer`, `workspace` | chọn chương kịch bản | chọn chương vẽ, `WorkspaceView` | redirect | Màn chọn chương đời V2 còn sót |
| Bàn làm việc | `script/editor`, `artist/desk`, `letterer/desk`, `chapters/:cid/translate/:lang` | bàn viết | bàn vẽ | bàn chữ + bàn dịch | `FocusWorkspaceLayout`, không breadcrumb AppShell |

Sidebar dùng chung: `contributorWorkNav` (nhóm "CỦA TÔI": Việc của tôi · Bảng việc · Lịch hạn) và `contributorSeriesNav` (Tài nguyên series + Sản xuất). API đã có: `GET /api/me/work` (lô lưới V3 chưa đóng + chương kịch bản của Writer + hàng chờ duyệt Editor, gom theo studio), `GET /api/workspaces/:ws/my-task-lots`, `GET /api/series/:sid/task-grid/active[?includeApproved]`, series progress, edition readiness, `getMyEditionTasks`.

### 1.3. Khoảng trống

1. Cấp studio mỗi vai một màn (Letterer có tổng quan, Writer/Artist chỉ có danh sách series thẻ to).
2. Không có **Tổng quan series** cho 3 vai: vào series là rơi thẳng vào danh sách việc, không thấy chương nào đang ở đâu, ai đang giữ.
3. Cấp chương có hai khuôn (Author vs Letterer), cộng các màn chọn chương V2 còn sót.
4. Thông báo mở từ ngữ cảnh studio khác có thể ghép nhầm studio/vai (`resolveNotificationTargetPath` ưu tiên `ctx.workspaceId` và đọc vai từ `localStorage`) — cần xác minh khi làm.
5. Việc dịch (ấn bản) không có hạn ở API → không lên được lịch/nhóm hạn.

---

## 2. Nguyên tắc

1. **Hai cấp trên gộp vai, hai cấp dưới theo vai.** Cấp 1–2 là "của tôi" (mọi vai), cấp 3–4 rẽ theo vai series.
2. **Một khung, ba cấu hình.** Mỗi cấp là **một** component dùng chung; khác biệt giữa vai nằm trong một bảng cấu hình (`ROLE_BLOCKS`: khối đặc thù, tab, bàn làm việc, nhãn) — không chép ba màn.
3. **Một mô hình "việc của tôi".** Mọi danh sách việc (cấp 1, 2, 3, 4) đọc chung một bộ chuẩn hoá (`myTodos`: mức ưu tiên, nhóm hạn, dải trang, đích mở) dựng từ `GET /api/me/work` + việc ấn bản; khác nhau chỉ ở bộ lọc (studio / series / chương). Số việc ở mọi cấp phải khớp nhau (bài học TASK-21.2).
4. **Việc người khác chỉ xem.** Lưới/bảng việc ở series và chương hiện phần người khác ở chế độ đọc; hành động chỉ có trên ô của mình.
5. **Không đổi nghiệp vụ.** Không vai mới, không đổi máy trạng thái, không phân công cho Bible: ô "Bible" chỉ suy ra từ trạng thái mục Bible (plan của `bible-audit-41-5`).
6. **Chuẩn Producer v2.** Việc cần làm lên đầu, KPI có hình, ẩn khối khi không có số liệu thật, nền giấy/thẻ trắng, chữ ≥ `text-xs`, i18n vi + en (DESIGN_RULES, AGENTS §7).

---

## 3. Mô hình 4 cấp

### 3.1. Sơ đồ phân cấp màn / route

```mermaid
flowchart TD
    subgraph C1["Cấp 1 · Đa studio (gộp mọi vai)"]
        H["/my-work<br/>Bàn việc của tôi"]
        WL["/workspaces<br/>Danh bạ studio"]
        NT["/notifications"]
    end
    subgraph C2["Cấp 2 · Đa series trong một studio (gộp mọi vai)"]
        SO["/workspaces/:ws<br/>Tổng quan studio của tôi"]
        SMW["/workspaces/:ws/my-work<br/>Toàn bộ việc ở studio"]
        SSC["/workspaces/:ws/schedule<br/>Lịch hạn của tôi"]
        SB["/workspaces/:ws/board<br/>Bảng việc studio"]
    end
    subgraph C3["Cấp 3 · Series (một vai)"]
        RO["series/:sid/overview<br/>Tổng quan series theo vai (MỚI)"]
        RMW["series/:sid/my-work"]
        RB["series/:sid/work<br/>Bảng việc series"]
        BI["series/:sid/bible"]
        CR["series/:sid/crew"]
        RD["series/:sid/read"]
    end
    subgraph C4["Cấp 4 · Chapter (một vai)"]
        CP["series/:sid/production?chapter=&tab=<br/>Khung chương dùng chung"]
        DW["script/editor<br/>Bàn viết"]
        DA["artist/desk<br/>Bàn vẽ"]
        DL["letterer/desk<br/>Bàn chữ"]
        DT["chapters/:cid/translate/:lang<br/>Bàn dịch"]
    end
    H --> SO
    WL --> SO
    SO --> RO
    SMW --> RO
    RO --> CP
    RMW --> CP
    CP -- "Writer" --> DW
    CP -- "Artist" --> DA
    CP -- "Letterer" --> DL
    CP -- "Letterer · ấn bản" --> DT
```

### 3.2. Cấp 1 · Đa studio — "Bàn việc của tôi" (`/my-work`)

| Mục | Nội dung |
|---|---|
| Mục đích | Một người làm cho nhiều studio thấy mọi việc của mình ở một chỗ và nhảy thẳng vào đúng việc |
| Câu hỏi người dùng | Hôm nay tôi phải làm gì trước? Có gì quá hạn / bị trả lại? Studio nào đang chờ tôi? Có thông báo gì mới? |
| Khối | ① Dòng chào + "n việc cần bạn" · ② KPI 4 ô: Cần sửa · Đang làm · Có thể bắt đầu · Quá hạn (mỗi ô bấm = lọc danh sách) · ③ **Việc cần làm** nhóm theo hạn (Quá hạn / Hôm nay / 7 ngày / Sau / Chưa có hạn), mỗi dòng: chip studio, series, chip vai, "Ch.N · Tr.a–b", hạn, nút hành động · ④ **Hạn 14 ngày tới** (dải thời gian gọn, chấm theo màu trạng thái) · ⑤ **Thông báo chưa đọc** (5 dòng, "Xem tất cả" → `/notifications`) · ⑥ **Studio của tôi**: mỗi studio 1 dòng — tên, vai của tôi (gộp: "Artist ×2 · Letterer ×1"), số việc mở, hạn gần nhất, nút "Vào studio" |
| Hành động chính | Mở việc (đi thẳng bàn làm việc đúng chương/trang), vào studio, lọc studio/vai |
| Route / URL | `/my-work?studio=&role=&bucket=` (giữ route hiện có) |
| Vào | Đăng nhập (xem Q1), mục "Việc của tôi" ở menu người dùng, logo khi không ở studio nào |
| Ra | Dòng việc → Cấp 4 (bàn làm việc); dòng studio → Cấp 2; thông báo → deep link (§4.3) |
| Đã có → | `MyWorkHubView` **sửa**: thêm ②④⑤⑥, đổi 3 nhóm trạng thái thành nhóm theo hạn + chip trạng thái |

### 3.3. Cấp 2 · Đa series trong một studio — "Tổng quan studio của tôi" (`/workspaces/:ws`)

| Mục | Nội dung |
|---|---|
| Mục đích | Trong một studio: tôi tham gia series nào, với vai gì, phần của tôi đã tới đâu |
| Câu hỏi | Series nào đang cần tôi? Phần của tôi ở mỗi series xong bao nhiêu? Hạn gần nhất ở đâu? |
| Khối | ① Header: tên studio + chip vai gộp · ② KPI 4 ô như cấp 1 nhưng lọc studio · ③ **Việc cần làm** (tối đa 8, "Xem tất cả" → `my-work`) · ④ **Series của tôi**: bảng gọn 1 dòng/series — ảnh bìa nhỏ, tên, chip vai, chương đang làm, **thanh phần của tôi** (`StageStackBar` 5 trạng thái: xong / chờ duyệt / đang làm / cần sửa / chưa làm, chỉ ô của tôi), hạn gần nhất, nút "Vào series" · ⑤ **Hạn sắp tới** (rút từ Lịch hạn của tôi, 5 dòng) |
| Hành động | Vào series (→ Cấp 3 Tổng quan series), mở việc (→ Cấp 4), mở Lịch / Bảng việc |
| Route | `/workspaces/:ws` (index); `/workspaces/:ws/overview` của Letterer → chuyển hướng 1 bước về index |
| Sidebar cấp studio | CỦA TÔI: Tổng quan · Việc của tôi · Bảng việc · Lịch hạn — SERIES CỦA TÔI: danh sách series (chip vai) |
| Breadcrumb | `[Studio ▾]` (đổi studio giữ cấp; "Mọi studio" → `/my-work`) |
| Đã có → | `MemberSeriesPortal` + `LettererStudioOverview` **gộp thành** `ContributorStudioOverview`; `LettererScheduleView` **tổng quát hoá** thành `RoleScheduleView` gộp vai (Writer: hạn kịch bản theo chương; Artist/Letterer: hạn ô lưới); `TaskBoard` giữ |

### 3.4. Cấp 3 · Series — "Tổng quan series theo vai" (`series/:sid/overview`, MỚI cho 3 vai)

| Mục | Nội dung |
|---|---|
| Mục đích | Trong một series với vai đã biết: việc của tôi, các chương đang ở đâu, tài nguyên cần dùng |
| Câu hỏi | Tôi đang nợ gì ở series này? Chương nào sắp tới lượt tôi (đang chờ công đoạn trước)? Bible có gì mới/cần tôi? |
| Khối chung | ① Header: tên series, chip vai của tôi, chip trạng thái Bible · ② **Việc của tôi trong series** (cùng component, lọc series) · ③ **Các chương**: bảng gọn — chương, pill giai đoạn (Tiền SX / Sản xuất / Hậu kỳ / Phát hành), thanh phần của tôi, "đang chờ ai" (công đoạn trước + người giữ, chỉ xem), hạn · ④ **Tiến độ series** chỉ xem (`StageStackBar` theo công đoạn, từ series progress) · ⑤ **Hạn sắp tới trong series** |
| Khối đặc thù | **Writer** — "Kịch bản cần viết / nộp": chương Tiền SX chưa khoá kịch bản (`MyScriptChapterDto`) + góp ý Editor đang mở + mục Bible mình soạn bị trả lại · **Artist** — "Tạo hình cần vẽ": mục Bible ở Nháp / Vẽ lại (suy từ trạng thái, không phải việc được giao) + chương sắp tới công đoạn vẽ · **Letterer** — "Trang cần chữ / dịch": ô Letter của tôi + trang ấn bản dịch được mở khoá (`readiness`: chờ Pencil / chờ Letter gốc) |
| Hành động | Mở chương (→ Cấp 4), mở bàn làm việc trực tiếp từ dòng việc, mở Bible đúng mục |
| Route | `series/:sid/overview`; `series/:sid` (index) → `overview` cho 3 vai (Q2) |
| Sidebar cấp series | CỦA TÔI (trong series): Tổng quan series · Việc của tôi · Bảng việc · Lịch hạn — SẢN XUẤT: Sản xuất chương · Kịch bản (Writer sửa / A,L chỉ xem) — TÀI NGUYÊN: Bible (badge "cần vẽ" / "đang cập nhật") · Thành viên · Đọc bộ truyện |
| Breadcrumb | `[Studio ▾] › [Series ▾]` (đổi series giữ trang con nếu vai mới có trang đó, không thì về `overview`) |
| Đã có → | **Mới** `ContributorSeriesOverview`; `MyWorkView` **sửa/thu gọn** thành danh sách đầy đủ của series (giữ `?view=feedback` của Writer); `bible`, `crew`, `read`, `work` giữ |

### 3.5. Cấp 4 · Chapter — "Khung chương" (`series/:sid/production?chapter=&tab=`)

| Mục | Nội dung |
|---|---|
| Mục đích | Một chương: phần việc của tôi, toàn cảnh chương (chỉ xem phần người khác), và cửa vào bàn làm việc |
| Câu hỏi | Trong chương này tôi phải làm trang nào, công đoạn nào, hạn bao giờ? Trang tôi cần đang bị chặn bởi ai? Editor nói gì? |
| Khối | Thanh chọn chương gọn (chương đang làm = pill, đã phát hành gom vào select) · đầu chương (tên, pill giai đoạn, "N trang · Hạn", Lịch sử) · `ChapterStageStepper` · **Tab** |
| Tab | `mine` **Việc của tôi** (nhãn theo vai: Viết kịch bản / Vẽ / Đặt chữ; Letterer thêm `loc` **Bản dịch**) · `grid` **Lưới chương** (công đoạn × trang, ô của tôi nổi, ô người khác chỉ xem) · `script` **Kịch bản** (A/L chỉ xem; Writer xem tóm tắt + nút mở bàn viết) · `pipe` **Tiến độ chương** · `read` **Đọc chương** |
| Bàn làm việc | Writer → `script/editor?chapterId=` · Artist → `artist/desk?chapterId=&page=&stage=` · Letterer → `letterer/desk?chapter=&page=`, `chapters/:cid/translate/:lang?page=` |
| Hành động | Bắt đầu / làm tiếp / nộp ô (đã có `stageTaskSubmit`), mở bàn làm việc đúng trang, xem lịch sử |
| Ra / quay lại | Bàn làm việc có nút "‹ Ch.N" quay về đúng `production?chapter=&tab=` (tham số `returnTo` hoặc dựng lại từ `chapterId`) |
| Đã có → | `AuthorChapterProductionView` + `LettererChapterProductionView` **hợp nhất** thành một khung (`ContributorChapterFrame`) nhận cấu hình vai; `GridTab`, `PipelineTab`, `ReadTab`, `ChapterStageStepper`, `ChapterHistoryDrawer` giữ; `RoleChapterProductionView` xác minh rồi **bỏ** nếu đúng là mã chết |

### 3.6. Dùng chung và khác nhau

| Thành phần | Writer | Artist | Letterer | Ghi chú |
|---|:-:|:-:|:-:|---|
| Cấp 1 `/my-work`, Cấp 2 tổng quan studio, Lịch hạn, Bảng việc | ● | ● | ● | Gộp vai, một component |
| Danh sách việc (`myTodos` + `MyTodoList`) | ● | ● | ● | Cùng mức ưu tiên, nhóm hạn, nút |
| Cấp 3 khung Tổng quan series + bảng chương + tiến độ | ● | ● | ● | Một component |
| Khối "Kịch bản cần viết / nộp" | ● | – | – | Đặc thù |
| Khối "Tạo hình cần vẽ" | – | ● | – | Suy từ trạng thái Bible |
| Khối "Trang cần chữ / dịch" | – | – | ● | Lưới + ấn bản |
| Cấp 4 khung chương, tab grid / pipe / read | ● | ● | ● | Một component |
| Tab "Việc của tôi" | Viết kịch bản | Vẽ | Đặt chữ | Nội dung theo cấu hình vai |
| Tab "Bản dịch" | – | – | ● | BR-34 |
| Tab "Kịch bản" | sửa (bàn viết) | chỉ xem | chỉ xem | |
| Bàn làm việc | bàn viết | bàn vẽ | bàn chữ + bàn dịch | Giữ nguyên, chỉ thêm đường về |
| "Đọc bộ truyện" ở sidebar | ● | ○ | ○ | ○ = đề xuất mở cho cả 3 (Q6) |

### 3.7. Mở rộng ra mọi vai trong studio (Kiên chốt 2026-12-05)

Phạm vi plan mở rộng từ 3 vai sáng tác ra **Producer, Editor, Writer, Artist, Letterer, Publisher**: mọi vai có chung trải nghiệm, cùng vị trí thì cùng loại mục, chỉ khác "hàng việc của tôi", nhóm quản trị và bàn làm việc riêng.

| Vị trí sidebar | Producer | Editor | Writer / Artist / Letterer | Publisher |
|---|---|---|---|---|
| **Cấp 1 · Tài khoản** (`/my-work`, `/workspaces`, `/notifications`, `/profile`) | CỦA TÔI: Việc của tôi · Thông báo — STUDIO: các studio (số việc mở) — TÀI KHOẢN: Hồ sơ | = | = | = (studio đã cấp quyền phát hành) |
| **Cấp 2 · Studio** ① | Tổng quan | Tổng quan | Tổng quan | Tổng quan |
| ② Hàng việc của tôi (nhãn sidebar luôn **"Việc của tôi"**) | Bảng việc | màn **Cần duyệt** | Việc của tôi | Chờ phát hành |
| ③ ④ | Lịch | Lịch | Bảng việc · Lịch | Lịch phát hành |
| Quản trị | Nhân sự · Doanh thu · Cài đặt | – | – | Doanh thu |
| SERIES | mọi series | series của tôi | series của tôi | series của studio |
| **Cấp 3 · Series** | Tổng quan series · Sản xuất chương · Bible · Nhân sự · Doanh thu · Lưu trữ & AI | Tổng quan series · Việc của tôi (Cần duyệt) · Sản xuất chương · Bible · Nhân sự | Tổng quan series · Việc của tôi · Sản xuất chương · Bible · Nhân sự · Đọc bộ truyện | Tổng quan series · Ấn bản & giá · Doanh thu |
| **Cấp 4 · Chương** | Khung chương chung, tab Phân công · Tiến độ · Xuất bản | Khung chung, tab Duyệt · Phân công (chỉ xem) · **Sinh ảnh AI** (`tab=ai-studio`, chỉ hiện khi Series bật AI `Series.AiImageLevel != Off` theo Q45, [Plan 19](19_EDITOR_AI_IMAGE_STUDIO_PLAN.md); ở Cấp 3 mục `Bible` Editor cũng có sinh Model Sheet AI) | Khung chung, tab theo §3.5 | Khung chung, tab Ấn bản & phát hành |

Quy tắc chung: tên nhóm và nhãn dùng một bộ khoá i18n ("Nhân sự" thay "Thành viên"/"Đội ngũ"); nút quay lại đầu sidebar luôn lên **một** cấp ("‹ Tổng quan studio" trong series, "‹ Tất cả studio" trong studio); `/profile`, `/notifications` luôn dùng sidebar cấp 1; mục sidebar dựng bằng **một** hàm thuần `buildNav({ level, role, workspaceId, seriesId, chapterId, pathname, counts })` dùng chung cho `AppShell` và `FocusWorkspaceLayout`.

Quyết định của Kiên (2026-12-05):

| # | Quyết định |
|---|---|
| K1 | Editor: mục ② trên sidebar ghi **"Việc của tôi"** như mọi vai; màn và task gọi là **"Cần duyệt"**. Không thêm lại Bảng việc riêng cho Editor (giữ TASK-43). |
| K2 | **Gộp Lịch**: một `StudioScheduleView` cho mọi vai (chế độ sửa cho Producer; chế độ "series/chương của tôi" + khối "Cần chú ý" cho Editor và vai sáng tác); bỏ `EditorScheduleView`. |
| K3 | **Khung chương chung làm hai bước**: (1) 3 vai sáng tác (CTR-05); (2) Producer và Editor dùng phần vỏ khung, giữ nội dung tab của họ (CTR-11). |
| K4 | **Publisher là vai cấp studio**, không còn là vai cấp hệ thống như trước; Publisher đi vào mô hình cấp như các vai khác (CTR-12). Spec V2.6 §5 Module 5 và BR-32/33 còn ghi "vai trò hệ thống do Admin tạo" → CTR-12 cập nhật spec và Nhật ký quyết định trước khi code. |

Q1–Q8 ở §8 vẫn chờ chốt (CTR-03, CTR-04 cần Q1, Q2, Q3, Q6, Q7).

---

## 4. Điều hướng

### 4.1. Sidebar, breadcrumb, quay lại

```mermaid
flowchart LR
    Login(["Đăng nhập"]) --> Pick{"Có việc ở ≥2 studio?<br/>(Q1)"}
    Pick -- "có" --> H["Cấp 1 · /my-work"]
    Pick -- "không" --> S["Cấp 2 · /workspaces/:ws"]
    H -- "dòng studio" --> S
    H -- "dòng việc" --> D["Bàn làm việc"]
    S -- "Series của tôi / sidebar" --> R["Cấp 3 · series/:sid/overview"]
    S -- "dòng việc" --> D
    R -- "bảng chương" --> C["Cấp 4 · production?chapter="]
    R -- "dòng việc" --> D
    C -- "tab Việc của tôi / ô lưới" --> D
    D -- "‹ Ch.N" --> C
    C -- "breadcrumb Series" --> R
    R -- "breadcrumb Studio" --> S
    S -- "Studio ▾ › Mọi studio" --> H
```

- **Breadcrumb** (AppShell): Cấp 2 `[Studio ▾]` · Cấp 3 `[Studio ▾] › [Series ▾]` · Cấp 4 `[Studio ▾] › [Series ▾] › Sản xuất chương › Ch.N ▾ · ‹Tab›`. Cấp 1 không breadcrumb (ngoài AppShell, có header danh bạ).
- **Bàn làm việc** (`FocusWorkspaceLayout`): không breadcrumb; nút quay lại luôn về Cấp 4 đúng chương/tab, không về trang trước của trình duyệt (vào thẳng từ thông báo vẫn có đường về).
- **Sidebar**: `contributorWorkNav` (nhóm CỦA TÔI) thêm mục "Tổng quan" ở cả studio và series; `contributorSeriesNav` giữ cấu trúc, thêm "Tổng quan series" đứng đầu.

### 4.2. Ma trận màn × vai

| Màn | Route | Writer | Artist | Letterer | Trạng thái |
|---|---|:-:|:-:|:-:|---|
| Bàn việc của tôi | `/my-work` | ● | ● | ● | Sửa |
| Danh bạ studio | `/workspaces` | ● | ● | ● | Giữ |
| Thông báo | `/notifications` | ● | ● | ● | Giữ, sửa deep link |
| Tổng quan studio của tôi | `/workspaces/:ws` | ● | ● | ● | Sửa (gộp 2 màn) |
| Tổng quan Letterer cũ | `/workspaces/:ws/overview` | – | – | → index | Bỏ (chuyển hướng) |
| Việc ở studio | `/workspaces/:ws/my-work` | ● | ● | ● | Giữ |
| Lịch hạn | `/workspaces/:ws/schedule` | ● | ● | ● | Sửa (`RoleScheduleView`) |
| Bảng việc studio | `/workspaces/:ws/board` | ● | ● | ● | Giữ |
| Tổng quan series | `series/:sid/overview` | ● | ● | ● | Mới |
| Việc ở series | `series/:sid/my-work` | ● (+feedback) | ● | ● | Sửa (thu gọn) |
| Bảng việc series | `series/:sid/work` | ● | ● | ● | Giữ |
| Bible | `series/:sid/bible` | soạn | xem + vẽ tạo hình | xem | Giữ (plan Bible riêng) |
| Thành viên | `series/:sid/crew` | xem | xem | xem | Giữ |
| Đọc bộ truyện | `series/:sid/read` | ● | ○ | ○ | Giữ, Q6 |
| Khung chương | `series/:sid/production` | ● | ● | ● | Sửa (hợp nhất) |
| Chọn chương V2 | `series/:sid/script`, `artist`, `letterer`, `workspace` | → production | → production | → production | Bỏ cho 3 vai (Editor giữ tới khi plan Editor gỡ) |
| Bàn viết | `script/editor` | sửa | xem | xem | Giữ, thêm đường về |
| Bàn vẽ | `artist/desk` | – | ● | → letterer/desk | Giữ, thêm đường về |
| Bàn chữ | `letterer/desk` | – | (BR-31) | ● | Giữ, thêm đường về |
| Bàn dịch | `chapters/:cid/translate/:lang` | – | – | ● | Giữ, thêm đường về |

### 4.3. Deep link từ thông báo

```mermaid
flowchart TD
    N["Bấm thông báo"] --> HasA{"AssignmentId?"}
    HasA -- "có" --> D["Bàn làm việc của vai<br/>đúng chương / trang / công đoạn"]
    HasA -- "không" --> HasB{"BibleEntryId?"}
    HasB -- "có" --> B["series/:sid/bible?entry="]
    HasB -- "không" --> HasC{"ChapterId?"}
    HasC -- "có" --> C["production?chapter=&tab=mine"]
    HasC -- "không" --> HasS{"SeriesId?"}
    HasS -- "có" --> R["series/:sid/overview"]
    HasS -- "không" --> H["/my-work"]
    D & B & C & R -.-> RS["Studio lấy từ series của đối tượng (không từ studio đang đứng);<br/>vai lấy từ vai series của tôi (không từ localStorage)"]
```

`Notification` không có `WorkspaceId`; FE tra qua series như hiện nay nhưng phải **ưu tiên studio của series** khi khác studio đang đứng, và đọc vai series đã xác minh (`verifiedSeriesRole`).

---

## 5. Wireframe khối (1440 px)

### 5.1. Cấp 1 · `/my-work`

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ PanelForge   [Mọi studio ▾] [Mọi vai ▾]                       🔔  (avatar)   │
├──────────────────────────────────────────────────────────────────────────────┤
│ Chào Minh · hôm nay có 7 việc cần bạn                                        │
│ ┌ Cần sửa 2 ┐ ┌ Đang làm 3 ┐ ┌ Có thể bắt đầu 2 ┐ ┌ Quá hạn 1 ┐               │
├───────────────────────────────────────────────┬──────────────────────────────┤
│ VIỆC CẦN LÀM                                  │ HẠN 14 NGÀY TỚI              │
│ ● Quá hạn                                     │ ─•──•────•──•───── (dải)     │
│   [Toei] Dragonball · Artist · Ch.3 Tr.4–6    ├──────────────────────────────┤
│   Sửa Ink theo yêu cầu Editor    [Mở bàn vẽ]  │ THÔNG BÁO CHƯA ĐỌC (3)       │
│ ● Hôm nay                                     │ · Editor trả Ink Ch.3 …      │
│   [Kyoto] One Piece · Letterer · Ch.1 Tr.1–8  │ · Mở ấn bản EN Ch.2 …        │
│   Đặt chữ                        [Làm tiếp]   │            Xem tất cả →      │
│ ● 7 ngày tới  …                               ├──────────────────────────────┤
│ ● Chưa có hạn …                               │ STUDIO CỦA TÔI               │
│                                               │ Toei   Artist×2  4 việc  12/12│
│                                               │ Kyoto  Letterer  3 việc  10/12│
└───────────────────────────────────────────────┴──────────────────────────────┘
```

### 5.2. Cấp 2 · `/workspaces/:ws`

```text
┌ sidebar ─────────┬───────────────────────────────────────────────────────────┐
│ CỦA TÔI          │ [Toei Animation ▾]                                        │
│ › Tổng quan      │ Toei Animation · Artist ×2 · Letterer ×1                  │
│   Việc của tôi   │ ┌Cần sửa 1┐ ┌Đang làm 2┐ ┌Có thể bắt đầu 1┐ ┌Quá hạn 0┐      │
│   Bảng việc      ├────────────────────────────────────┬──────────────────────┤
│   Lịch hạn       │ VIỆC CẦN LÀM (≤8)    Xem tất cả →  │ HẠN SẮP TỚI          │
│ SERIES CỦA TÔI   │ …                                  │ 08/12 Dragonball Ch3 │
│   Dragonball  A  ├────────────────────────────────────┴──────────────────────┤
│   Naruto      A  │ SERIES CỦA TÔI                                            │
│   One Piece   L  │ [bìa] Dragonball  Artist  Ch.3 SX  ▇▇▆░░ 60%  12/12 [Vào] │
│                  │ [bìa] One Piece   Letterer Ch.1 SX ▇░░░░ 10%  19/12 [Vào] │
└──────────────────┴───────────────────────────────────────────────────────────┘
```

### 5.3. Cấp 3 · `series/:sid/overview`

```text
┌ sidebar ─────────┬───────────────────────────────────────────────────────────┐
│ CỦA TÔI          │ [Toei ▾] › [Dragonball ▾]                                 │
│ › Tổng quan      │ Dragonball · bạn là Artist · Bible: 2 mục cần vẽ          │
│   Việc của tôi   ├────────────────────────────────────┬──────────────────────┤
│   Bảng việc      │ VIỆC CỦA TÔI TRONG SERIES          │ KHỐI ĐẶC THÙ VAI     │
│   Lịch hạn       │ …                                  │ Artist: Tạo hình cần │
│ SẢN XUẤT         │                                    │ vẽ (Goku era 2 …)    │
│   Sản xuất chương│                                    │ Writer: Kịch bản cần │
│   Kịch bản (xem) │                                    │ viết / góp ý mở      │
│ TÀI NGUYÊN       │                                    │ Letterer: Trang cần  │
│   Bible  [cần vẽ]├────────────────────────────────────┴──────────────────────┤
│   Thành viên     │ CÁC CHƯƠNG                                                │
│   Đọc bộ truyện  │ Ch.4  Tiền SX   ░░░░░  chờ Writer nộp kịch bản      –     │
│                  │ Ch.3  Sản xuất  ▇▇▆░░  chờ Editor duyệt Pencil   12/12 [›]│
│                  │ Ch.2  Hậu kỳ    ▇▇▇▇▇  –                         05/12 [›]│
│                  ├───────────────────────────────────────────────────────────┤
│                  │ TIẾN ĐỘ SERIES (chỉ xem) Layout ▇▇▇ Pencil ▇▇░ Ink ▇░░ …  │
└──────────────────┴───────────────────────────────────────────────────────────┘
```

### 5.4. Cấp 4 · `series/:sid/production?chapter=`

```text
┌ sidebar ─────────┬───────────────────────────────────────────────────────────┐
│ …                │ [Toei ▾] › [Dragonball ▾] › Sản xuất chương › Ch.3 ▾ · Vẽ │
│                  │ (Ch.4) (Ch.3●) (Ch.2)  [Đã phát hành ▾]                   │
│                  │ Ch.3 · Sản xuất · 18 trang · Hạn 12/12        [Lịch sử]   │
│                  │ Kịch bản ─ Bắt đầu SX ─ Pencil ● ─ Duyệt ─ Ink ─ Chữ ─ …  │
│                  │ [Vẽ] [Lưới chương] [Kịch bản] [Tiến độ] [Đọc]             │
│                  ├───────────────────────────────────────────────────────────┤
│                  │ Tab Vẽ (Artist):                                          │
│                  │  Ink · Tr.4–6 · Cần sửa (Editor khoanh 2 vùng) [Mở bàn vẽ]│
│                  │  Ink · Tr.7–9 · Có thể bắt đầu              [Bắt đầu]     │
│                  │  Ink · Tr.10–12 · Chờ Pencil duyệt (người khác) – khoá    │
│                  │ Tab Lưới: công đoạn × trang, ô của tôi viền cam, còn lại  │
│                  │ chỉ xem (tên người giữ + trạng thái)                      │
└──────────────────┴───────────────────────────────────────────────────────────┘
        │ [Mở bàn vẽ]                                    ▲ [‹ Ch.3]
        ▼                                                │
┌ Bàn vẽ (FocusWorkspaceLayout, toàn màn) ───────────────┴─────────────────────┐
```

---

## 6. API

| Mã | API | Có chưa | Dùng ở | Ghi chú |
|---|---|---|---|---|
| — | `GET /api/me/work` | có | Cấp 1–4 (việc lưới + kịch bản Writer) | Nguồn chính của `myTodos` |
| — | `getMyEditionTasks` | có | Cấp 1–4 (việc dịch) | Không có hạn (Q5) |
| — | `GET /api/series/:sid/task-grid/active?includeApproved` | có | Cấp 3 (thanh phần của tôi theo chương), Cấp 4 lưới | Lọc "của tôi" ở FE |
| — | Series progress, edition readiness, Bible design queue | có | Cấp 3 tiến độ, khối Letterer, khối Artist | |
| **CTR-01** | `GET /api/me/series[?workspaceId=]` | **mới** | Cấp 1 "Studio của tôi", Cấp 2 "Series của tôi" | Mỗi series tôi là thành viên (W/A/L/E): `workspaceId`, `workspaceName`, `seriesId`, `title`, `coverUrl`, `myRole`, số chương đang SX, đếm ô của tôi theo 5 trạng thái, hạn gần nhất. Thay cho việc FE gọi `GET /workspaces/:ws/series` từng studio rồi ghép với `me/work` |
| (tuỳ Q5) | Hạn cho việc ấn bản | thiếu | Lịch / nhóm hạn của Letterer | Cần migration (`chapter_editions` chưa có cột hạn — TASK-25 AC#1 đã chặn vì cùng lý do) |

Không cần API mới cho thông báo: sửa ở FE (§4.3).

### 6.1. Hợp đồng API CTR-01 (đã có, BE `trungkien` c0cc6ab1)

`GET /api/me/series?workspaceId={guid?}` — `[Authorize]`, tài khoản lấy từ token. Handler `GetMySeriesQuery` (`Features/Account/Queries/GetMySeries`), dùng chung phạm vi `AccountScope` với `/api/account/projects/recent`.

- **Phạm vi:** Studio người gọi là chủ hoặc thành viên `Active`. Producer (chủ Studio hoặc vai Studio Producer) thấy mọi Series của Studio đó; vai khác chỉ thấy Series còn `SeriesMember` (đã rời Series thì mất). Admin nhận `[]` (BR-07).
- **`workspaceId`:** bỏ trống = mọi Studio; Studio ngoài phạm vi → **403**.
- **`myRole`:** vai trong Series (D10); Producer không được gán riêng vào Series → `"Producer"`. Enum trả dạng chuỗi như các API khác.
- **`myCells`:** ô (trang × công đoạn) trong lô của tôi, bỏ lô `Closed`, ô `Cancelled`, chương `Archived`. `done` = Approved · `pendingReview` = Submitted + UnderReview · `inProgress` = InProgress · `rework` = ReworkRequired · `notStarted` = Assigned · `total` = tổng 5 số. Writer chưa có ô lưới (việc kịch bản vẫn lấy từ `GET /api/me/work`).
- **`nextDueDate`:** hạn sớm nhất (UTC) trong các lô của tôi còn ô chưa duyệt, kể cả đã quá hạn; `null` khi không còn.
- **`chaptersInProduction`:** số chương `InProduction` của Series (toàn Series, không chỉ phần của tôi).
- Sắp xếp: `workspaceName`, rồi `title`.

```json
[
  {
    "workspaceId": "6f1c…", "workspaceName": "Alpha Studio",
    "seriesId": "a3d2…", "title": "Kiếm Sĩ Mực", "coverUrl": "/api/series/a3d2…/cover?v=9f8e…",
    "myRole": "Artist", "isCompleted": false, "chaptersInProduction": 1,
    "myCells": { "done": 1, "pendingReview": 2, "inProgress": 1, "rework": 1, "notStarted": 2, "total": 7 },
    "nextDueDate": "2026-12-10T00:00:00Z"
  },
  {
    "workspaceId": "6f1c…", "workspaceName": "Alpha Studio",
    "seriesId": "b7e0…", "title": "Trăng Giấy", "coverUrl": null,
    "myRole": "Letterer", "isCompleted": false, "chaptersInProduction": 1,
    "myCells": { "done": 1, "pendingReview": 0, "inProgress": 0, "rework": 0, "notStarted": 0, "total": 1 },
    "nextDueDate": null
  }
]
```

TypeScript gợi ý cho FE:

```ts
export interface MyCellCounts { done: number; pendingReview: number; inProgress: number; rework: number; notStarted: number; total: number }
export interface MySeries {
  workspaceId: string; workspaceName: string; seriesId: string; title: string; coverUrl: string | null;
  myRole: WorkspaceRole; isCompleted: boolean; chaptersInProduction: number; myCells: MyCellCounts; nextDueDate: string | null;
}
```

---

## 7. Kế hoạch triển khai

### 7.1. Đợt và phụ thuộc

```mermaid
flowchart LR
    D0["Đợt 0<br/>Kiên chốt Q1–Q8"] --> F2
    B1["CTR-01 [BE]<br/>GET /api/me/series"] --> F3
    F2["CTR-02 [FE]<br/>myTodos + MyTodoList dùng chung"] --> F3["CTR-03 [FE]<br/>Cấp 1 + Cấp 2 + Lịch hạn gộp vai"]
    F2 --> F4["CTR-04 [FE]<br/>Cấp 3 Tổng quan series"]
    F2 --> F5["CTR-05 [FE]<br/>Cấp 4 khung chương hợp nhất"]
    F4 --> F6["CTR-06 [FE]<br/>Điều hướng: sidebar, breadcrumb,<br/>deep link, gỡ route V2"]
    F5 --> F6
    F3 --> F6
    F6 --> Q["CTR-07 [QA]<br/>Đi 3 vai seed 1440×900"]
```

| Mã | Repo | Phạm vi | Phụ thuộc | Có thể song song với |
|---|---|---|---|---|
| CTR-01 | BE | Endpoint `me/series` + test handler | – | CTR-02 |
| CTR-02 | FE | Đưa `useLettererTodos` / `flattenMyWork` / `computeDueInfo` về một mô hình `myTodos` + component danh sách; Letterer chuyển sang dùng, số khớp `MyWorkHubView` | – | CTR-01 |
| CTR-03 | FE | Sửa `/my-work`; `ContributorStudioOverview` thay `MemberSeriesPortal` + `LettererStudioOverview`; `RoleScheduleView` gộp vai | CTR-01, CTR-02 | CTR-04, CTR-05 (khác file) |
| CTR-04 | FE | `ContributorSeriesOverview` + 3 khối đặc thù; index series → overview; `MyWorkView` thu gọn | CTR-02 | CTR-03, CTR-05 |
| CTR-05 | FE | `ContributorChapterFrame` hợp nhất Author + Letterer; tab mine/loc/grid/script/pipe/read; đường về từ 4 bàn làm việc; bỏ `RoleChapterProductionView` nếu chết | CTR-02 | CTR-03, CTR-04 |
| CTR-06 | FE | `contributorWorkNav`/`contributorSeriesNav`, breadcrumb switcher, `resolveNotificationTargetPath`, chuyển hướng route V2 của 3 vai | CTR-03..05 | – (đụng `routes.tsx`, `AppShell*`) |
| CTR-07 | QA | Đi writer@ / artist@ / letterer@ seed qua 4 cấp, đối chiếu số việc ở mọi cấp, deep link chéo studio | CTR-06 | – |

`routes.tsx`, `AppShell*.tsx`, `contributorWorkNav.ts` là file nóng (nhiều phiên cùng sửa): gom mọi chỉnh route vào CTR-06 để ba đợt FE giữa không giẫm nhau; CTR-03..05 chỉ thêm component mới và nối tạm qua `ByRole` ở một chỗ.

### 7.2. Rủi ro

| Rủi ro | Giảm thiểu |
|---|---|
| Đụng phiên khác trên cùng checkout (`creator-shared-screens` đang rà route/giao diện dùng chung 3 vai) | Đọc kết quả phiên đó trước CTR-03; commit bằng `git commit -- <paths>`; worktree riêng khi ≥2 agent |
| `MyWorkView` 1 680 dòng, `LettererChapterProductionView` 638 dòng: hợp nhất dễ vỡ hành vi | Test hiện có của Letterer (L04) làm lưới an toàn; chuyển Letterer sang khung mới trong cùng lượt, so ảnh trước/sau |
| Số việc lệch giữa các cấp (lỗi TASK-21.2 tái phát) | Một nguồn `myTodos`; một test so số ở cấp 1/2/3 |
| Người vừa Editor vừa Artist trong cùng studio | Q3; mặc định: tổng quan studio gộp, khối Editor (hàng chờ duyệt) hiện như một khối riêng |
| `me/series` chậm khi nhiều studio/series | Đếm ô bằng một truy vấn gom nhóm; không tải ô chi tiết |
| Thông báo nhảy sai studio/vai | Sửa thứ tự ưu tiên trong CTR-06 + test 2 studio |
| Khối "Tạo hình cần vẽ" giẫm plan Bible | Chỉ đọc trạng thái Bible theo định nghĩa của plan `bible-audit-41-5`; không thêm phân công |
| Việc dịch không có hạn | Hiện "Chưa có hạn" tới khi Q5 chốt; không bịa hạn |

---

## 8. Câu hỏi đã chốt (Kiên, 05/12)

| # | Câu hỏi | Kiên chốt |
|---|---|---|
| Q1 | Sau đăng nhập, người không phải Producer vào đâu? | Có việc ở ≥2 studio → `/my-work`; chỉ 1 studio → tổng quan studio đó |
| Q2 | Vào series mở Tổng quan series hay Việc của tôi? | Tổng quan series, việc của tôi nằm trên cùng. Gộp "Việc của tôi" cấp series vào Tổng quan series; `series/:sid/my-work` chỉ còn chuyển hướng |
| Q3 | Vừa là Editor ở series X vừa là Artist ở series Y cùng studio: tổng quan studio hiện gì? | Một màn gộp; Editor có thêm khối "Chờ bạn duyệt" dẫn tới hàng "Cần duyệt" |
| Q4 | Cấp 3/4 hiện việc người khác tới mức nào? | Như bảng việc hiện tại và bảng của Producer: tên + trạng thái + hạn, chỉ xem với vai không giao việc. Tái dùng đúng component bảng việc, không dựng bản riêng |
| Q5 | Việc dịch ấn bản cần hạn? | Đồng ý; hạn đã có từ TASK-25 AC#1 (BE 8e863034), chỉ ghi nhận |
| Q6 | Mở "Đọc bộ truyện" cho Artist và Letterer? | Có, chỉ chương đã duyệt |
| Q7 | Gỡ `/workspaces/:ws/overview` riêng và các màn chọn chương V2 (`script`, `artist`, `letterer`, `workspace`)? | Có, chỉ để chuyển hướng, đồng bộ với mọi vai khác (`/overview` đã gỡ ở L01) |
| Q8 | `/my-work` có khối thông báo riêng? | Có: khối 5 thông báo chưa đọc, không thay trang `/notifications` |

---

## 9. Changelog

| Ngày | Nội dung |
|---|---|
| 2026-12-05 | Lập plan (đề xuất, chưa code). Backlog: TASK-42 (cha), TASK-42.1..42.7 = CTR-01..07, đều To Do |
| 2026-12-05 | Kiên chốt K1–K4: mở rộng ra mọi vai (§3.7), Editor ghi "Việc của tôi", gộp Lịch, khung chương hai bước, Publisher là vai cấp studio. Thêm CTR-08..12 (TASK-42.8..42.12). |
| 2026-12-05 | Kiên chốt Q1–Q8 (§8); Q2 gộp my-work series vào Tổng quan series, Q4 tái dùng bảng việc. Nhánh FE: bỏ `trungkien-ui-fix-0512`, merge thẳng `trungkien`. CTR-09 xong. |
| 2026-12-05 | CTR-03 xong (FE `trungkien` a365910c, feat 7eeefc65): `/my-work` có KPI lọc, nhóm theo hạn, Hạn 14 ngày, Thông báo chưa đọc, Studio của tôi; `ContributorStudioOverview` thay `MemberSeriesPortal` cho mọi vai trừ Producer (Editor có khối Chờ bạn duyệt, Q3); Q1 đổ bộ sau đăng nhập theo số studio (`app/memberLanding.ts`). Editor có vai studio EDITOR vẫn vào `EditorStudioOverview` (để CTR-06 quyết gộp). |
