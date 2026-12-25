# CTR-07 (TASK-42.7) · Ca nghiệm thu màn 4 cấp

> Chuẩn bị ngày 2026-12-05. CTR-06 (kể cả #4) đã merge FE `trungkien` `04c60f21`; test E2E CTR-07 merge ở `f0351c32`.
> Plan: `docs/note/plans/archive/17_CONTRIBUTOR_SCREENS_PLAN.md` §3, §4, §5, §8. Viewport 1440×900.

Theo ghi chú TASK-42.7 ngày 06/12, lần chạy Chromium với cơ sở dữ liệu `panelforge_ctr07` đạt 26/26 ca. Các ca C2 đối chiếu số việc ở bốn cấp của Writer, Artist và Letterer, gồm cả badge và việc dịch. Ghi chú lưu vị trí báo cáo và 12 ảnh trên máy chạy nghiệm thu.

Ngày 07/12, chạy lại 146 test frontend trên `studio` cho sidebar và bố cục dùng chung, tổng quan studio/series, khung chương và luồng chương Editor/Publisher. Cả 146 test đều đạt. Kết quả E2E trên vẫn là kết quả ngày 06/12.

## 0. Môi trường

| Thành phần | Giá trị |
|---|---|
| DB thử | `panelforge_ctr07` trên Postgres local :5432. Bản sao DB dev `panelforge` (pg_dump `-Fc` → pg_restore `--no-owner`, 2026-12-05), BE tự áp 2 migration mới khi khởi động (`PublisherStudioMemberRole`, `AddBibleArtistAssignment`). DB dev `panelforge` không bị đụng. |
| BE | BE `trungkien`, `ConnectionStrings__PostgreSQL` trỏ `Database=panelforge_ctr07`, `ASPNETCORE_URLS=http://localhost:5077` |
| FE | Vite với `VITE_API_URL=http://localhost:5077/api`, cổng 3000 (CORS BE cho 3000/5173/5174) |
| Mật khẩu | Mật khẩu seed chung trong `DevUserSeeder.DefaultPassword`; test e2e đọc từ biến môi trường `E2E_SEED_PASSWORD`, không ghi vào tài liệu |

Dữ liệu thêm vào DB thử (qua API thật, không sửa SQL tay):

| Đối tượng | Id | Tạo bằng |
|---|---|---|
| Series "CTR07 Hai Studio" ở **KomaForge Studio** (`b1000000-0000-0000-0000-000000000001`) | `1149835f-70ea-4a80-aa73-d15aecd779ef` | producer@ `POST /api/workspaces/{ws}/series` |
| artist@ là **Writer** của series trên | series member `33b9d2c4-…` | producer@ `POST /api/series/{sid}/members` |
| editor@ là Editor của series trên | series member `86c7ff04-…` | như trên |
| Ch.1 "Hai studio, hai vai" (PreProduction, kịch bản chưa khoá, hạn phát hành 2026-12-20) | `67a5346a-a135-4c5a-bf50-20c6536e8213` | producer@ `POST /api/series/{sid}/chapters` |
| Thông báo `ScriptCommentAdded` cho artist@ (chưa đọc, `chapter_id` = Ch.1 trên, `series_id` rỗng) | — | editor@ `POST /api/chapters/{cid}/script-comments` |

Id dùng trong ca:

| Tên | Id |
|---|---|
| Studio A · Toei Animation | `437d4b54-9415-4330-b9d2-379af895896f` |
| Studio B · KomaForge Studio | `b1000000-0000-0000-0000-000000000001` |
| Dragonball (Toei) | `ee7b76c5-5608-412e-92d6-2067f297bd61` |
| One Piece (Toei) | `c5f7f25d-048a-4512-9208-60e577e2b881` |
| Naruto (Toei) | `6d7bbf78-fce0-4870-9fa7-427eba501e81` |
| CTR07 Hai Studio (KomaForge) | `1149835f-70ea-4a80-aa73-d15aecd779ef` |
| Dragonball Ch.1 | `7b636bb0-a02e-4ea4-9807-2579a32b9f0b` |
| Dragonball Ch.7 | `02f3a61b-87e0-44fa-be59-ffc842b531ff` |
| Dragonball Ch.8 (PreProduction) | `56ae02fe-4062-4d32-990e-f21acb8c36f3` |
| One Piece Ch.1 | `a1b2c3d4-1111-2222-3333-444455556666` |
| CTR07 Ch.1 | `67a5346a-a135-4c5a-bf50-20c6536e8213` |

## 1. Cách đếm số việc

Mọi cấp dựng danh sách từ cùng một mô hình `src/shared/lib/myTodos.ts` (CTR-02), nên một việc = một dòng `MyTodo`:

- **Lô lưới** (`kind=lot`): lô `status=Active` của `GET /api/me/work` còn ít nhất một ô khác `Approved`/`Cancelled`. Một lô = 1 việc, dù nhiều trang.
- **Kịch bản** (`kind=script`): mỗi chương trong `scriptChapters` của `/api/me/work` = 1 việc (Writer).
- **Chờ duyệt** (`kind=review`): mỗi dòng `reviewQueue` (Editor). Ba vai seed không có.
- **Ấn bản dịch** (`kind=edition`): mỗi dòng `GET /api/me/edition-tasks` = 1 việc (Letterer).

Không so `GET /api/me/series` (`myCells`) với số việc: `myCells` đếm **ô**, `/my-work` đếm **lô**. Ví dụ artist@ ở One Piece có 27 ô "chưa làm" nhưng chỉ 3 lô mở.

Đọc số trên màn: tổng dòng trong khối "Việc cần làm" (mở "Xem tất cả"/bỏ bộ lọc), badge "Việc của tôi"/"Tổng quan" trên sidebar, tổng 4 ô KPI không dùng để so vì một việc có thể rơi vào nhiều ô.

Số đo trên DB thử lúc chuẩn bị (2026-12-05, qua API, cùng luật lọc với `myTodos`):

| Người | Cấp 1 `/my-work` | Cấp 2 theo studio | Cấp 3 theo series | Cấp 4 theo chương (mẫu) |
|---|---|---|---|---|
| writer@ | **6** (6 kịch bản) | Toei 6 | One Piece 4 · Naruto 1 · Dragonball 1 | One Piece Ch.1 = 1 · Dragonball Ch.8 = 1 |
| artist@ | **19** (18 lô + 1 kịch bản) | Toei 18 · KomaForge 1 | Dragonball 15 · One Piece 3 · CTR07 1 | Dragonball Ch.7 = 4 · One Piece Ch.1 = 3 · CTR07 Ch.1 = 1 |
| letterer@ | **12** (6 lô Letter + 6 ấn bản `en`) | Toei: 6 lô + 6 ấn bản | Dragonball 5 lô + 6 ấn bản · One Piece 1 | Dragonball Ch.1 = 2 · One Piece Ch.1 = 1 |

Chi tiết theo chương: artist@ Dragonball Ch.1 3 · Ch.2 3 · Ch.4 1 · Ch.6 2 · Ch.7 4 · Ch.9 2; letterer@ Dragonball Ch.1 2 · Ch.2 1 · Ch.3 2 · Ch.4 2 · Ch.5 1 · Ch.6 1 · Ch.9 1 · Ch.10 1 (gộp lô + ấn bản). Trước khi chạy, đo lại bằng lệnh ở §5 vì dữ liệu có thể đổi nếu ai đó thao tác trên DB thử.

**Điểm cần soi khi chạy (#2, #4):**

- Lô Letter vai Artist (Dragonball Ch.7) bị cấu hình Artist của khung chương loại ra, có thể làm Ch.7 lệch 1.
- Nút về (CTR-06 #4, FE `04c60f21`): `FocusWorkspaceLayout` ghi "‹ Ch.N", dùng `chapterPath` của bàn; bàn vẽ về `tab=work`, bàn chữ `tab=letter`; bàn dịch (`TranslationDeskView` `backUrl`) không mang `tab` nên về tab mặc định của Letterer (`letter` khi chương đang Sản xuất). Không bàn nào nhớ tab đã rời → C4-A2 (rời từ `grid`) và C4-T (rời từ `loc`) dự kiến hỏng theo AC #4 "đúng chương và tab"; nếu hỏng, ghi sub-task.
- `ContributorStudioOverview` (cấp 2) và badge sidebar (`AppShell`) chỉ dựng từ `todosFromMyWork`, không cộng `todosFromEditions`; `/my-work`, tổng quan series và khung chương có cộng ấn bản. Với letterer@ dự kiến cấp 2 hiện 6, cấp 1 hiện 12 → nếu đúng vậy là lỗi lệch số, ghi sub-task TASK-42 theo AC #5.

## 2. Ca #1 · Ba vai đi qua cấp 1 → 4 (1440×900, chụp mỗi cấp)

Ảnh lưu `docs/audit/ctr-07/screens/<vai>-c<cấp>.png`.

### C1-W · writer@

| Bước | Hành động | Kết quả mong đợi |
|---|---|---|
| 1 | Đăng nhập writer@ | writer@ là thành viên 2 studio (Toei, KomaForge) → Q1 (`app/memberLanding.ts` đếm studio đã tham gia, không đếm studio có việc): đổ bộ `/my-work` |
| 2 | Ở `/my-work` | Cấp 1: KPI 4 ô, "Việc cần làm" nhóm theo hạn, khối Hạn 14 ngày, Thông báo chưa đọc (≤5), Studio của tôi: Toei vai "Writer ×3", 6 việc (KomaForge nếu hiện thì 0 việc, không có vai series). 6 việc, mỗi dòng có chip studio, series, chip vai Writer. Chụp `writer-c1` |
| 3 | Bấm "Vào studio" ở dòng Toei | Cấp 2 `/workspaces/437d4b54…`: header Toei + chip vai, "Series của tôi" có Dragonball, Naruto, One Piece. Sidebar CỦA TÔI: Tổng quan đứng đầu. Chụp `writer-c2` |
| 4 | Bấm "Vào series" One Piece | Cấp 3 `…/series/c5f7f25d…/overview`: "bạn là Writer", khối đặc thù "Kịch bản cần viết / nộp", 4 việc. Breadcrumb `[Toei ▾] › [One Piece ▾]`. Chụp `writer-c3` |
| 5 | Bấm Ch.1 trong "Các chương" | Cấp 4 `…/production?chapter=a1b2c3d4…`, tab mặc định `work` ("Việc của tôi" nhãn Writer), có tab `grid`, `script`, `pipe`, `read`. Chụp `writer-c4` |

### C1-A · artist@

| Bước | Hành động | Kết quả mong đợi |
|---|---|---|
| 1 | Đăng nhập artist@ | Có việc ở 2 studio → đổ bộ `/my-work` |
| 2 | Cấp 1 | 19 việc; Studio của tôi 2 dòng: Toei (Artist ×3, 18 việc), KomaForge (Writer ×1, 1 việc). Chụp `artist-c1` |
| 3 | "Vào studio" Toei | Cấp 2 Toei: 18 việc, Series của tôi: Dragonball, Naruto, One Piece đều chip Artist. Chụp `artist-c2` |
| 4 | "Vào series" Dragonball | Cấp 3 Dragonball: "bạn là Artist", khối "Tạo hình cần vẽ", 15 việc. Chụp `artist-c3` |
| 5 | Ch.7 | Cấp 4 Dragonball Ch.7: tab `work` (nhãn Artist), 3 lô vẽ. Lô thứ 4 của artist@ ở Ch.7 là công đoạn **Letter** gán vai Artist (BR-31); cấu hình Artist của khung chương (`contributorChapterConfig.ts` `ownsLot`) bỏ lô công đoạn letter → xem nó có hiện ở chỗ nào trong khung không. Chụp `artist-c4` |

### C1-L · letterer@

| Bước | Hành động | Kết quả mong đợi |
|---|---|---|
| 1 | Đăng nhập letterer@ | Thành viên 2 studio → đổ bộ `/my-work` |
| 2 | Cấp 1 | 12 việc (6 lô Letter + 6 ấn bản `en`). Chụp `letterer-c1` |
| 3 | Vào Toei | Cấp 2: Series của tôi Dragonball, One Piece chip Letterer (vai studio của letterer@ ở Toei là Member, vai series là Letterer). So số việc với bước 2 (xem §1 điểm cần soi). Chụp `letterer-c2` |
| 4 | Dragonball | Cấp 3: "bạn là Letterer", khối "Trang cần chữ / dịch", 11 việc (5 lô + 6 ấn bản). Chụp `letterer-c3` |
| 5 | Ch.1 | Cấp 4 Dragonball Ch.1: tab `letter` ("Đặt chữ") và `loc` ("Bản dịch"), 2 việc. Chụp `letterer-c4` |

## 3. Ca #2 · Số việc khớp giữa các cấp

Mỗi người: đếm theo §1 ở cấp 1 (lọc studio/series bằng bộ lọc `?studio=` nếu cần), cấp 2, cấp 3, cấp 4 và badge sidebar. Mong đợi bằng nhau sau khi lọc cùng phạm vi.

| Ca | Tài khoản | So sánh | Mong đợi |
|---|---|---|---|
| C2-W | writer@ | `/my-work` lọc Toei = tổng quan Toei = tổng 3 series (4+1+1) | 6 = 6 = 6 |
| C2-W4 | writer@ | Tổng quan One Piece = tổng 4 khung chương Ch.1–4 | 4 = 1+1+1+1 |
| C2-A | artist@ | `/my-work` = Toei + KomaForge | 19 = 18 + 1 |
| C2-A3 | artist@ | Tổng quan Toei = Dragonball + One Piece (+ Naruto 0) | 18 = 15 + 3 |
| C2-A4 | artist@ | Tổng quan Dragonball = tổng các khung chương | 15 = 3+3+1+2+4+2 (Ch.7 có 1 lô Letter vai Artist, khung chương Artist có thể chỉ hiện 3 → nếu vậy là lệch, ghi sub-task) |
| C2-L | letterer@ | `/my-work` = tổng quan Toei = Dragonball + One Piece | 12 = 12 = 11 + 1 (dự kiến tổng quan Toei hiện 6: lỗi lệch ấn bản) |
| C2-L4 | letterer@ | Tổng quan Dragonball = tổng khung chương | 11 = 2+1+2+2+1+1+1+1 |
| C2-badge | cả 3 | Badge "Việc của tôi"/"Tổng quan" ở sidebar cấp 2 và cấp 3 | Bằng số của màn cùng cấp |

## 4. Ca #3 · Người nhiều vai, nhiều studio (artist@)

artist@: **Artist** ở Toei (Dragonball, Naruto, One Piece) và **Writer** ở KomaForge (CTR07 Hai Studio).

| Ca | Bước | Kết quả mong đợi |
|---|---|---|
| C3-1 | `/my-work`, xem dòng việc CTR07 Ch.1 | Chip studio KomaForge, chip vai Writer, nút mở bàn viết `…/b1000000…/series/1149835f…/script/editor?chapterId=67a5346a…` |
| C3-2 | Từ Toei, breadcrumb `[Toei ▾]` → chọn KomaForge | Đổi studio giữ cấp: sang tổng quan KomaForge; Series của tôi chỉ có CTR07 chip Writer (4 series đã phát hành của KomaForge không hiện vì artist@ không là thành viên series) |
| C3-3 | Vào series CTR07 | Cấp 3 "bạn là Writer", khối "Kịch bản cần viết / nộp" có Ch.1; sidebar series có mục Kịch bản (sửa) |
| C3-4 | Đổi series bằng `[Series ▾]` khi đang ở Dragonball/production | Danh sách series chỉ của studio đang đứng; sang series khác cùng studio giữ trang con nếu vai có trang đó |
| C3-5 | Vào Dragonball Ch.7 production rồi CTR07 Ch.1 production | Dragonball: tab "Vẽ", không có nút mở bàn viết; CTR07: tab "Viết kịch bản", có nút mở bàn viết. Vai không bị lấy từ `localStorage` của lần trước |
| C3-6 | **Deep link chéo studio**: đang đứng ở Toei (`/workspaces/437d4b54…/series/ee7b76c5…/overview`), mở chuông, bấm thông báo "Góp ý mới trên kịch bản Chương 1" | Mở `/workspaces/b1000000…/series/1149835f…/production?chapter=67a5346a…&tab=mine` (studio B, vai Writer), một bước, không qua trang trung gian; thông báo chuyển đã đọc |
| C3-7 | Như C3-6 nhưng từ `/notifications` | Cùng đích |
| C3-8 | Thông báo của studio A (vd `AssignmentAssigned` Dragonball) bấm khi đang ở KomaForge | Mở đúng Toei và màn vai Artist |

Ghi nhận phụ: tiêu đề thông báo do BE sinh là "Chương 1.00" (số chương decimal chưa định dạng). Nếu còn khi chạy, ghi sub-task BE.

## 5. Ca #4 · Đường về từ bàn làm việc

Nút "‹ Ch.N" ở `FocusWorkspaceLayout` phải về đúng `production?chapter=<cùng chương>&tab=<tab đã rời>`; vào thẳng bàn từ URL hoặc thông báo vẫn có đường về.

| Ca | Tài khoản | Vào bàn | Bấm quay về | Mong đợi |
|---|---|---|---|---|
| C4-W | writer@ | One Piece Ch.1 khung chương → "Mở bàn viết" (`script/editor?chapterId=a1b2c3d4…`) | "‹ Ch.1" | `…/c5f7f25d…/production?chapter=a1b2c3d4…`, tab `work` (không có `tab` hoặc `tab=mine`/`work` đều đạt) |
| C4-W2 | artist@ (vai Writer) | Mở thẳng `/workspaces/b1000000…/series/1149835f…/script/editor?chapterId=67a5346a…` | "‹ Ch.1" | `…/b1000000…/series/1149835f…/production?chapter=67a5346a…` (studio B, không về Toei) |
| C4-A | artist@ | Dragonball Ch.7 tab Vẽ → mở bàn vẽ (`artist/desk?chapterId=02f3a61b…&page=&stage=`) | "‹ Ch.7" | `…/ee7b76c5…/production?chapter=02f3a61b…`, tab `work` |
| C4-A2 | artist@ | Dragonball Ch.7 tab Lưới → bấm ô của mình → bàn vẽ | "‹ Ch.7" | Về `tab=grid` của Ch.7 |
| C4-L | letterer@ | Dragonball Ch.9 tab Đặt chữ → mở trang đã giao và sẵn sàng ở bàn chữ (`letterer/desk?chapter=79b35787…&page=1`) | "Thoát bàn chữ" | `…/production?chapter=79b35787…`, tab `letter` |
| C4-T | letterer@ | Dragonball Ch.1 tab Bản dịch → chế độ dịch của bàn chữ (`letterer/desk?chapter=7b636bb0…&lang=en`) | "Thoát bàn chữ" | `…/production?chapter=7b636bb0…&tab=loc` |
| C4-V2 | cả 3 | Mở route chọn chương V2 `series/:sid/script`, `artist`, `letterer`, `workspace` (kèm `?chapterId=`) | — | Một bước về `production?chapter=` (giữ chương/trang) theo CTR-06 #4: `script` → `tab=script`, `artist` → `tab=work`, `letterer` → `tab=letter`, `workspace` → `tab=grid`. Editor giữ màn chọn chương cũ (không thuộc ca này) |

## 6. Lệnh chạy (khi Kiên bảo)

```powershell
# 1. BE trungkien trỏ DB thử (cửa sổ riêng)
$cs = (Get-Content PanelForge_FA26SE251/src/PanelForge.API/appsettings.Development.json -Raw | ConvertFrom-Json).ConnectionStrings.PostgreSQL -replace 'Database=panelforge;','Database=panelforge_ctr07;'
$env:ConnectionStrings__PostgreSQL = $cs; $env:ASPNETCORE_ENVIRONMENT = 'Development'; $env:ASPNETCORE_URLS = 'http://localhost:5077'
dotnet run --no-launch-profile --project PanelForge_FA26SE251/src/PanelForge.API
```

```powershell
# 2. FE trỏ BE thử rồi chạy e2e CTR-07 (cửa sổ khác)
$env:VITE_API_URL = 'http://localhost:5077/api'; $env:CTR07_E2E = '1'; $env:E2E_SEED_PASSWORD = '<mật khẩu seed>'
cd panelforge-fe; npx playwright test e2e/specs/10-ctr07-four-levels.spec.ts   # webServer tự chạy `npm run dev` ở :3000 với VITE_API_URL trên
```

Lưu ý: `playwright.config.ts` có `reuseExistingServer: true`; nếu :3000 đang có Vite trỏ BE dev (:5044) thì test sẽ dùng nhầm server đó, nên tắt nó trước.

Test e2e: `panelforge-fe/e2e/specs/10-ctr07-four-levels.spec.ts` (26 ca, tên ca trùng mã ở đây) + `panelforge-fe/e2e/fixtures/ctr07.ts` (id, đăng nhập, `expectedTodos` đếm từ API theo luật `myTodos`). Số đếm sai lệch dùng `expect.soft` nên một lần chạy báo hết các chỗ lệch. Không có `CTR07_E2E=1` thì spec tự skip, để `npx playwright test` thường không chạm DB thử. Ảnh nghiệm thu do spec lưu ở `panelforge-fe/e2e/screenshots/ctr-07/`; chép sang `docs/audit/ctr-07/screens/` khi chốt.

Đo lại số việc mong đợi trước khi chạy: gọi `GET /api/me/work` và `GET /api/me/edition-tasks` bằng từng tài khoản, đếm theo §1.
