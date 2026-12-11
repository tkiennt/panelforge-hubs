# Kế hoạch demo 5 Core Flow trước hội đồng

| Mục | Nội dung |
|---|---|
| Dùng cho | Buổi bảo vệ SEP490 FA26SE251, phần demo sản phẩm |
| Nguyên tắc | **Ít, nhanh, đủ**: một chương chạy xuyên CF1 → CF5, chỉ 2 tấm ảnh. Mỗi cổng (Gate) cho hội đồng thấy một lần bị chặn và một lần qua. Mọi phần phải chờ đều dựng sẵn |
| Đối chiếu code | BE `PanelForge_FA26SE251` `trungkien` `4a48a9c2`, FE `panelforge-fe` `trungkien` `7c5bf999`, ngày 2026-12-12. Chỉ đọc code, chưa chạy thử trên môi trường thật |
| Spec gốc | [Master Spec V2.6](../V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md) Module 1–5, bảng BR §IV |
| Kịch bản sân khấu | [CORE_FLOWS_DEMO_SCRIPT.md](CORE_FLOWS_DEMO_SCRIPT.md) (viết lại 2026-12-12): lời nói, nút bấm, cách đi tiếp khi lỗi cho từng bước của §3 |
| Dữ liệu | Khớp với [plan 29 – seed dashboard](../note/plans/29_DEMO_DASHBOARD_SEED_PLAN.md) (`DSD`). Xem §2.4 |

Mật khẩu không ghi trong tài liệu này. Email `*@panelforge.com` là tài khoản do `DevUserSeeder` tạo. Email dạng `demo.*@<hộp thư nhóm>` là tài khoản nhóm tự đăng ký trước buổi; thay `<hộp thư nhóm>` bằng hộp thư nhận được mail xác minh.

---

## 0. Các quyết định chính của kế hoạch

1. **Một chương sống, 2 trang × 1 panel.** Chương 1 của Series "Demo Hội Đồng" đi từ kịch bản tới tay độc giả ngay trên sân khấu. Lý do chọn 2 trang, mỗi trang 1 panel:
   - Code sinh **một hàng lưới việc cho mỗi trang** (`GenerateStageTasksCommand`). 2 trang cho phép một trang đi đường suôn sẻ, trang kia đi đường trả sửa, và hội đồng thấy lưới có nhiều hàng.
   - Trang 1 panel dùng khung mẫu có sẵn "Splash 1 Khung" (`FrameTemplate.cs:223`), nên không phụ thuộc nhận diện panel hay cắt ảnh (đang có phiên sửa phần cắt ảnh).
   - Mọi luật cấp panel (yêu cầu sửa theo panel, cờ Balloon Fit, Letter chờ Ink) vẫn chạy với 1 panel.
   - Không chọn 1 trang × 2 panel: mất lưới nhiều hàng, lại phụ thuộc nhận diện panel.
2. **Chỉ 2 ảnh.** Ảnh A cho trang 1, ảnh B cho trang 2. Bước Ink dùng lại đúng file của Pencil. Trang 2 cố ý nộp nhầm ảnh A ở Pencil để Editor trả sửa, rồi Artist nộp lại ảnh B. Cách này vừa tạo ca trả sửa vừa cho thấy file trùng mã SHA-256 không bị lưu lần hai (BR-04).
3. **Mỗi vai một hồ sơ trình duyệt đã đăng nhập sẵn** (Chrome profile đặt tên theo vai). Phiên đăng nhập dùng cookie, nên một hồ sơ chỉ giữ một tài khoản. Chuyển vai bằng cách chuyển cửa sổ, không đăng xuất/đăng nhập.
4. **Hai người vận hành.** Người trình bày bấm luồng chính và nói. Người phụ làm song song các thao tác lặp, ví dụ đặt chữ trang 2 trong lúc trang 1 đang được duyệt, để hội đồng không phải chờ.
5. **Gate trong code:**
   - **Gate 1** = Producer bấm *Bắt đầu sản xuất* (`StartChapterProductionCommand`).
   - **Gate 2** = Editor duyệt ô Pencil và ô Letter của từng trang. Ô Letter là trang ghép tranh + chữ. Sau đó Editor xác nhận duyệt cấp chương ở tab *Đọc chương* (`ConfirmChapterReviewCommand`, Q42).
   - **Gate 3** = Producer *Chốt chương* (`ApproveChapterCommand` + `ChapterLockGate`) và *Duyệt ấn bản* từng ngôn ngữ (`ApproveEditionCommand`).

## 1. Bảng tổng thời gian

Mục tiêu **25 phút** cho bản đầy đủ, cộng 5 phút dự phòng sự cố. Nếu hội đồng chỉ cho 15 phút thì dùng **bản rút**: bỏ các bước ghi "(rút)" trong §3.

| Luồng | Nội dung chính | Bản đầy đủ | Bản rút |
|---|---|---|---|
| CF1 | Mua gói → tạo Studio · thêm thành viên · giao vai Series · kịch bản → Bible → Gate 1 bị chặn rồi qua | 6,5 phút | 4,5 phút |
| CF2 | Giao lô · Pencil · Ink ∥ Letter · cảnh báo chữ | 4,5 phút | 3 phút |
| CF3 | Duyệt / trả sửa theo panel · Balloon Fit · khôi phục bản n+1 · duyệt chương | 5 phút | 3 phút |
| CF4 | Kịch bản đóng băng · lịch sử, SHA-256 · audit (phần lớn lồng trong CF1–CF3) | 2 phút | 1 phút |
| CF5 | Gate 3 chặn rồi qua · xem thử có watermark · bàn giao · ấn bản EN · giá · độc giả mở khoá · doanh thu | 7 phút | 3,5 phút |
| **Tổng** | | **25 phút** | **15 phút** |

## 2. Chuẩn bị trước buổi demo

### 2.1. Môi trường

- Demo trên **bản test `:8443`** (Kiên chốt 2026-12-12, §6 Q1). Lý do:
  - bản test đã có sẵn tài khoản theo vai, KomaForge Studio và 6 truyện mẫu. Kiểm tra DB ngày 2026-12-12: 9 tài khoản `*@panelforge.com` (kể cả `admin@`), 1 Studio, 6 Series, 27 chương. File compose trên VM hiện đặt `Seed__Demo: "false"`, nên seeder demo không chạy lại; phần còn thiếu phải dựng theo §2.4;
  - bản main `:443` không seed demo, không có tài khoản theo vai;
  - DB của bản test (`postgres-dev`) tách khỏi DB production, nên thao tác demo không làm bẩn catalog thật. Plan 29 Q1 cũng đề xuất như vậy.
- Một máy dự phòng chạy **local** (BE Development + FE `npm run dev`) với cùng seeder, dùng khi VM hoặc mạng có sự cố.
- FE phải chạy qua HTTPS hoặc localhost, vì mã SHA-256 tính bằng `crypto.subtle` (`artwork.service.ts:18`). Bản test chạy sau Caddy (HTTPS) nên đạt điều kiện này.

### 2.2. Tài khoản

| Mã | Vai | Email mẫu | Nguồn | Trạng thái cần có trước buổi |
|---|---|---|---|---|
| PN | Producer mới | `demo.producer.moi@<hộp thư nhóm>` | Đăng ký tay | Đã xác minh email (`LoginCommand.cs:66` chặn tài khoản chưa xác minh). Chưa có gói, chưa có Studio. Ví 100.000đ, do Admin cộng bằng *Hoàn vào Ví* (§2.5) |
| PN2 | Producer mới, dự phòng | `demo.producer.moi2@<hộp thư nhóm>` | Đăng ký tay | Như PN. Dùng khi bước mua gói của PN hỏng giữa buổi |
| PS | Producer có Studio | `producer@panelforge.com` | Seed | Chủ KomaForge Studio, có sẵn Writer, Artist, Letterer, Editor, Publisher (`DemoComicSeeder`) |
| W | Writer | `writer@panelforge.com` | Seed | Writer của Series "Demo Hội Đồng" |
| A | Artist | `artist@panelforge.com` | Seed | Artist của Series |
| L | Letterer | `letterer@panelforge.com` | Seed | Letterer của Series (chữ gốc tiếng Việt) |
| LD | Letterer dịch, thành viên mới | `demo.letterer.dich@<hộp thư nhóm>` | Đăng ký tay | Đã xác minh email, **chưa** là thành viên KomaForge. Được thêm ngay trên sân khấu ở CF1 và dùng lại để dịch ấn bản EN ở CF5 |
| E | Editor | `editor@panelforge.com` | Seed | Editor của Series |
| PB | Publisher | `publisher@panelforge.com` | Seed | Thành viên KomaForge vai Publisher (Q44) |
| R | Reader | `demo.reader@<hộp thư nhóm>` | Đăng ký tay | Ví 50.000đ. Không dùng `reader@` vì tài khoản này đã mở khoá sẵn chương 2 Mặc Kiếm Lục (`PaymentDemoSeeder`) |
| AD | Admin | `admin@panelforge.com` | Seed, chỉ khi có `Seed:AdminPassword` | Dùng để cộng Ví trước buổi và mở Audit log. Phải kiểm tra trên `:8443` xem tài khoản này đã tồn tại chưa |

### 2.3. Series, Bible và chương

Tất cả dựng trong KomaForge Studio, Series **"Demo Hội Đồng"** (Manga, đọc phải sang trái). Crew của Series: W Writer, A Artist, L Letterer, E Editor. LD chưa vào crew.

**Bible**

| Mục | Loại | Trạng thái trước buổi | Vai trò trong demo |
|---|---|---|---|
| Lan | Nhân vật | `CanonLocked` | Người nói trang 1, qua Gate 1 bình thường |
| Ông Ba | Nhân vật | Đã định nghĩa; A đã nộp concept, đang `ConceptSubmitted`. **Chỉ có một revision** | **Chặn Gate 1** cho tới khi E khoá Canon trên sân khấu |

Vì sao Ông Ba chỉ được có một revision: manifest lúc gửi duyệt ghi mã revision mà chương đang gắn (`SubmittedScriptManifestBuilder`). Khoá Canon giữ nguyên mã revision, nên Gate 1 ở bước 1.11 qua được. Nếu Ông Ba có hai revision, việc khoá có thể đổi bản được gắn. Khi đó Gate 1 sẽ báo `409 SCRIPT_MANIFEST_OUTDATED` và W phải gửi duyệt lại.
| Hải đăng | Địa điểm | `CanonLocked` | Được bôi đen tham chiếu trong dòng Mô tả trang 1 |

**Chương**

| Chương | Trạng thái trước buổi | Dùng cho |
|---|---|---|
| Ch.1 (chương sống) | `PreProduction`. Kịch bản đã lưu, **chưa gửi duyệt**. 2 trang × 1 panel. Trang 1: dòng Mô tả có "hải đăng" đã bôi đen, 1 dòng thoại của Lan. Trang 2: 1 dòng thoại của Ông Ba, 1 dòng SFX. Mỗi dòng thoại ngắn, dưới 40 ký tự, để dịch nhanh | Toàn bộ CF1 → CF5 |
| Ch.2 (dự phòng CF2/CF3) | `InProduction`, Pencil trang 1–2 đã duyệt; Ink và Letter đang mở | Nhảy vào nếu Gate 1 hoặc bước tải ảnh của Ch.1 hỏng |
| Ch.3 (dự phòng CF5) | `InProduction`, mọi ô đã duyệt và đã xác nhận duyệt chương; lock-gate xanh | Nhảy vào nếu CF2/CF3 của Ch.1 kẹt |
| Ch.4 (dự phòng Reader) | Đã phát hành: bản `vi` trả phí 5.000đ, 1 trang xem trước; bản `en` miễn phí | Nhảy vào nếu bước phát hành hỏng |
| ~~"Hải Đăng Cuối Bãi" ch.1~~ | Không có trên `:8443` (kiểm tra DB 2026-12-12) | Ca **Gate 3 bị chặn** ở bước 5.1 dùng **Ch.2** thay vào: Ch.2 còn ô Ink/Letter chưa duyệt nên bảng kiểm đỏ |

### 2.4. Phần nào seed, phần nào làm tay

| Dữ liệu | Cách làm | Ghi chú |
|---|---|---|
| Tài khoản theo vai, KomaForge, "Hải Đăng Cuối Bãi", truyện mẫu trong catalog | Seed có sẵn (`Seed__Demo`) | Không cần làm gì |
| Gói Studio "Miễn phí / Cơ bản 50.000đ / Nâng cao 100.000đ" | Seed có sẵn (`StudioPlanCatalogSeeder`, luôn chạy) | Gói không giới hạn số thành viên; chỉ giới hạn số Studio |
| Dashboard Producer/Publisher có số liệu nhiều tháng | Plan 29 (DSD-02..08) | Không bắt buộc cho kịch bản này. Nếu có thì bước 5.7 đẹp hơn |
| Series "Demo Hội Đồng", Bible, Ch.1–Ch.4 | **Đề xuất thêm một bước `DSD-14` vào plan 29**, chạy sau DSD-04 và đi qua đúng lệnh MediatR. Nếu không kịp thì nhóm dựng tay qua UI trên `:8443`, khoảng 60–90 phút | Câu hỏi Q4. Nếu Kiên chọn làm lại DB test (plan 29 Q6) thì phải dựng lại phần này **sau** khi làm lại DB |
| PN, PN2, LD, R | Làm tay: đăng ký, xác minh email | Cần SMTP trên `:8443`. Đăng nhập Google đang lỗi 500 khi email đã tồn tại (phiên sửa lỗi riêng), nên không dựa vào Google |
| Ví PN, PN2 (100.000đ), R (50.000đ) | Làm tay: AD → chi tiết người dùng → *Hoàn vào Ví*, lý do ≥ 5 ký tự, ví dụ "Nạp demo hội đồng" | Không có màn duyệt tay đơn nạp VietQR (`ApprovePaymentCommand.cs:31-33` bỏ qua Topup). *Hoàn vào Ví* chưa chống bấm trùng (TASK-85), nên **chỉ bấm một lần** |
| 2 ảnh | Làm tay | Xem §2.6 |

### 2.5. Ví

- **PN:** 100.000đ, đủ mua gói "Cơ bản" 50.000đ trên sân khấu (Kiên chốt 2026-12-12, §6 Q2). Dự phòng: nhận gói "Miễn phí" 0đ (mỗi tài khoản nhận được một lần).
- **R:** 50.000đ, đủ mở khoá bản `vi` 5.000đ. Sau khi mở khoá còn 45.000đ.
- Ví của độc giả trả tiền phải bắt đầu từ 0đ rồi mới được cộng, để sổ Ví khớp theo plan 29 §4.4.

### 2.6. Hai tấm ảnh

- Ảnh **A** và ảnh **B**: PNG hoặc JPG, tỉ lệ 2:3 (ví dụ 1200 × 1800, đúng khổ trang ghép), dưới 5 MB, nét rõ.
- Ảnh B cần khác ảnh A rõ ràng để hội đồng thấy được bản sửa.
- Mỗi ảnh chừa một vùng trống cho bóng thoại, để bước đặt chữ không bị cảnh báo đè nét vẽ.
- Lưu 2 file trên màn hình của máy demo, đặt tên `trang-1.png`, `trang-2.png`.

### 2.7. Kiểm tra 30 phút trước giờ

- [ ] 9 hồ sơ trình duyệt đều đăng nhập được, mỗi hồ sơ đúng một vai.
- [ ] PN chưa có Studio, Ví 100.000đ. R có Ví 50.000đ. LD chưa thuộc KomaForge.
- [ ] Ch.1 ở `PreProduction`, kịch bản chưa gửi duyệt. Ông Ba vẫn `ConceptSubmitted`.
- [ ] Tải thử một ảnh trên Ch.2 rồi khôi phục bản cũ, để biết lưu trữ R2 đang chạy.
- [ ] Gửi thử một thông báo: E góp ý một dòng trên Ch.2, chuông của W nhảy (SignalR `/api/hubs/notifications`).
- [ ] Mở catalog bằng R, thấy truyện mẫu.
- [ ] Có video quay lại buổi tập dượt cuối, để phát khi cả VM lẫn máy local cùng hỏng.

## 3. Kịch bản từng Core Flow

Ký hiệu route:
- `:ws` = KomaForge, `:sid` = Series "Demo Hội Đồng", `:ch` = Ch.1.
- Màn sản xuất của Producer: `/workspaces/:ws/series/:sid/production?chapter=:ch&tab=…`. Các tab: `pre` Tiền sản xuất, `script`, `grid` Phân công, `read` Đọc chương, `translations` Bản dịch, `postproduction` Bàn giao.

### CF1 — Studio, Series, Bible, kịch bản, Gate 1 (6,5 phút)

| # | Vai | Màn (route) | Thao tác | Hội đồng thấy | BR / quy tắc | Phút |
|---|---|---|---|---|---|---|
| 1.1 | PN | `/catalog/pricing` | Chọn gói "Cơ bản 50.000đ" → *Mua bằng Ví* | Ví giảm 100.000 → 50.000đ. Tài khoản được quyền mở Studio. Giá đổi giữa chừng thì báo `409 PRICE_CHANGED` | BR-33(1), mua gói (`PurchaseStudioPlanCommand`) | 0,5 |
| 1.2 | PN | `/workspaces` → *Tạo Studio* | Đặt tên "Studio Demo HĐ" | Vào Studio mới với vai Producer (`CreateWorkspaceCommand.cs:90`). Hết hạn mức Studio thì `409 STUDIO_LIMIT_REACHED` | BR-07 | 0,5 |
| 1.3 | PS | `/workspaces/:ws/members` → *Mời thành viên* | Mời LD với vai **Member** | Lời mời ở trạng thái chờ. Màn chỉ cho chọn Member hoặc Publisher | BR-07, D10 | 0,5 |
| 1.4 | LD | `/workspaces` (hoặc chuông thông báo) | *Chấp nhận lời mời* | KomaForge hiện trong danh sách Studio của LD | — | 0,3 |
| 1.5 | PS | `/workspaces/:ws/series/:sid/crew` | Thêm LD vào Series vai **Letterer** | Crew đủ 5 vai. Có thể nói thêm: thêm Publisher vào crew bị từ chối (`400`), vì Publisher là vai cấp Studio (Q44) | BR-07/23 | 0,4 |
| 1.6 | W | `/workspaces/:ws/series/:sid/script/editor?chapterId=:ch` | Thêm dòng thoại trang 2, người nói "Lính gác" → *Lưu* | Phiên bản kịch bản tăng (`ScriptVersion` mới). "Lính gác" tự thành mục Bible `Draft` trong ngăn *Danh sách thực thể chương*. Chữ "hải đăng" trong dòng Mô tả đã gạch chân (tham chiếu bôi đen) | BR-35(2)(3), BR-11 | 1,0 |
| 1.7 | W | `/workspaces/:ws/series/:sid/bible` → quay lại Script | Gắn cờ **Quần chúng** cho "Lính gác" → *Gửi duyệt* | Kịch bản sang `InReview`, E nhận thông báo. Hệ thống đóng băng manifest Bible tại lúc gửi | BR-35(4), BR-37(1), D2 | 0,7 |
| 1.8 (rút) | E | Màn duyệt kịch bản | Góp ý một dòng | W nhận thông báo. Không có nút "trả sửa kịch bản"; Writer là chủ kịch bản | BR-37(3)(4) | 0,4 |
| 1.9 | PS | `production?…&tab=pre` | *Bắt đầu sản xuất* | **Bị chặn**: danh sách lý do "Ông Ba chưa khoá Canon" (`409`, `blockers[]` từ `ChapterCastGate`). "Lính gác" không chặn vì là Quần chúng | **Gate 1**, BR-21, BR-30, BR-35(5) | 0,5 |
| 1.10 | E | Bible → Ông Ba → concept đang nộp | *Xác nhận* (khoá Canon) | Ông Ba `CanonLocked` 🔒. Nói: Editor tự khoá concept do chính mình nộp bị `403` (`ConfirmBibleEntryRevisionCommand.cs:124-129`) | BR-01, BR-06, BR-38 | 0,5 |
| 1.11 | PS | `tab=pre` | *Bắt đầu sản xuất* lần 2 | Chương `InProduction`, kịch bản `Frozen`. Lưới sinh 2 trang × (Pencil, Ink, Letter) + 1 ô Review cấp chương. Hộp thoại xác nhận hiện số góp ý còn mở nhưng không chặn | **Gate 1 qua**, BR-37(5)(6), BR-35(6) | 0,5 |

Nhánh nói thêm, không bấm: W sửa kịch bản sau khi đã gửi mà chưa gửi lại thì Gate 1 trả `409 SCRIPT_VERSION_OUTDATED`; Bible đổi sau lúc gửi thì trả `409 SCRIPT_MANIFEST_OUTDATED`. Test: `StartChapterProductionTests` (13), `ChapterCastGateTests` (12).

### CF2 — Sản xuất 2 trang (4,5 phút)

| # | Vai | Màn | Thao tác | Hội đồng thấy | BR | Phút |
|---|---|---|---|---|---|---|
| 2.1 | PS | `tab=grid` | Giao lô Pencil + Ink trang 1–2 cho A; Letter trang 1–2 cho L | Lưới đổi trạng thái `Assigned`. Giao sai vai thì `409` | BR-07/23 | 0,5 |
| 2.2 | A | `/my-work` → thẻ Pencil | Mở bàn vẽ trang 1 | Ô tự chuyển `InProgress`. Ink và Letter vẫn khoá vì Pencil chưa được duyệt | BR-19 | 0,3 |
| 2.3 | A | Artist desk trang 1 | Áp "Splash 1 Khung" → tải ảnh A → *Nộp* | Mã SHA-256 tính ở trình duyệt, server tính lại và đối chiếu (lệch thì `400`). Ô `Submitted`, E nhận thông báo | BR-04/13 | 0,7 |
| 2.4 | A | Artist desk trang 2 | Áp "Splash 1 Khung" → tải **ảnh A** (cố ý nhầm) → *Nộp* | File trùng mã băm được dùng lại, không lưu lần hai | BR-04/13 | 0,3 |
| — | | | *Chuyển sang CF3 bước 3.1–3.3 (duyệt Pencil), rồi quay lại 2.5* | | | |
| 2.5 | L | Letterer desk `…/letterer/desk?chapter=:ch` trang 1 | Kéo dòng thoại kịch bản vào bóng thoại. Gõ thử chữ dài → cảnh báo tràn chữ chặn nộp → thu gọn → *Nộp* | Mỗi bóng gắn đúng một dòng kịch bản. L không có công cụ vẽ hay tải ảnh (`403` nếu gọi API) | BR-05, BR-20, BR-31 | 1,0 |
| 2.6 | E | Hàng chờ duyệt, ô Letter trang 1 | Mở ô | Nút *Duyệt* khoá sẵn, lý do "đang chờ Ink" | BR-19, BR-39(5) | 0,3 |
| 2.7 | A | Artist desk trang 1, bước Ink | Tải lại ảnh A → *Nộp* | Ink không có cổng duyệt nên tự `Approved`; ô Letter trang 1 mở được duyệt | BR-19 | 0,5 |
| 2.8 | Người phụ | (L, A) | Trang 2: đặt chữ, nộp Ink, làm song song lúc người trình bày nói CF3 | — | — | 0 |

Nói thêm: Pencil phải được **duyệt** (không chỉ nộp) thì Ink ∥ Letter mới mở; đây là quyết định 2026-11-29 để giảm rủi ro vẽ lại. Test: `TaskGridHandlerTests` (85), `Flow_PencilApproved_OpensInkAndLetteringInParallel_ColorWaitsForInk`, `ArtworkUploadTests` (48), `LetteringClosureTests` (5).

### CF3 — Duyệt, trả sửa theo panel, cảnh báo liên đới (5 phút)

| # | Vai | Màn | Thao tác | Hội đồng thấy | BR | Phút |
|---|---|---|---|---|---|---|
| 3.1 | E | `/workspaces/:ws/review-queue` → Pencil trang 1 | *Duyệt* | Ô `Approved`. A và L thấy ô Ink, Letter trang 1 mở | Gate 2, BR-19 | 0,3 |
| 3.2 | E | Pencil trang 2 | Chọn panel → lớp **Tranh** → nhận xét "Sai tranh trang 2" → khoanh vùng → *Yêu cầu sửa* | Thiếu panel, lớp hoặc nhận xét thì `400`. Ô `ReworkRequired`, CR `Open`. Chuông của A nhảy | BR-39(1)(2), BR-36(2)(3) | 0,7 |
| 3.3 | A → E | Artist desk trang 2 → hàng chờ | A thấy vùng khoanh đè lên panel, tải **ảnh B**, *Nộp lại*. E *Duyệt* | CR `Open → Resolved → Verified`. Lịch sử vòng trả sửa ghi lại | BR-39(4), BR-40 | 0,7 |
| 3.4 (rút) | E | Ô Letter trang 1 (trang ghép) | *Yêu cầu sửa* lớp **Tranh** trên panel đã có bóng thoại | CR chỉ về ô Ink trang 1; lớp chữ giữ nguyên. Bóng thoại của panel bật cờ **Check Balloon Fit**, nên ô Letter chưa duyệt được | BR-27(2), BR-39(1) | 0,7 |
| 3.5 (rút) | A → L | Artist desk trang 1 → Letterer desk | A *Khôi phục phiên bản* ảnh cũ, tạo bản n+1 mà không tải file mới, rồi *Nộp*. L xác nhận vị trí bóng thoại | Thanh phiên bản có thêm một bản; các bản cũ vẫn còn | BR-08, BR-27, Q27 | 0,7 |
| 3.6 | E | Ô Letter trang 1, 2 | *Duyệt* cả hai | Trang 1, 2 qua Gate 2 | Gate 2 | 0,4 |
| 3.7 | E | `tab=read` (Đọc chương) | Đọc lại chương → *Xác nhận duyệt chương* | Ô Review cấp chương `Approved` | Q42 | 0,3 |
| 3.8 | — | (nói, không bấm) | Luật 4 mắt | Người duyệt trùng người nộp hoặc người giữ lô → `403` (`ApproveStageTaskCommand.cs:46-48`); nút *Duyệt* khoá sẵn với lý do `SELF_REVIEW`. Test `Approve_GatedStage_SelfApprovalForbidden…` | BR-06 | 0,3 |
| 3.9 (rút, tuỳ chọn) | L → E | CR lớp Chữ | L *Phản đối* kèm lý do; E đóng phiếu `Rejected` | Phiếu `Rejected` không chặn duyệt. Chỉ Letterer có nút này; Artist chưa có (§5, L-07) | BR-39(3) | 0,5 |

Test: `TaskGridHandlerTests` (85), `ChangeRequestDisputeTests` (9), `StageTaskFlaggedPanelsTests` (8); FE `pageReviewRules.test.ts`, `PageReviewChangeRequests.test.tsx`.

### CF4 — Phiên bản và truy vết (2 phút, phần lớn đã lồng ở trên)

| # | Vai | Màn | Thao tác | Hội đồng thấy | BR | Phút |
|---|---|---|---|---|---|---|
| 4.1 | W | Script editor Ch.1 | Thử sửa một dòng | Màn chỉ đọc; gọi API thì `409` (`ScriptLineRules.cs:126-128`). Không có lệnh mở lại kịch bản | BR-37(6), Q32 | 0,4 |
| 4.2 | PS | `production` → *Lịch sử chương* (`ChapterHistoryDrawer`) và *Nguồn gốc* (`ChapterProvenanceModal`) | Mở | Các phiên bản kịch bản, bản ảnh kèm SHA-256, ai làm và lúc nào. Nhắc lại hai bước đã thấy: file trùng không lưu lại (2.4), khôi phục tạo bản n+1 (3.5) | BR-04, BR-08, BR-18 | 1,0 |
| 4.3 (rút) | AD | Admin → *Audit log* | Lọc theo chương | Dòng audit của Gate 1, duyệt, khoá Canon. Bảng lịch sử chặn sửa/xoá ở tầng lưu trữ (`EnforceAppendOnly`, `PanelForgeDbContext.cs:338`) | BR-18 | 0,6 |

Test: `AppendOnlyHistoryGuardTests` (10), `ArtworkUploadTests` (48). Không nói "Marten cho toàn hệ thống" (xem file cũ §6).

### CF5 — Gate 3, bàn giao, ấn bản, phát hành, độc giả, doanh thu (7 phút)

| # | Vai | Màn | Thao tác | Hội đồng thấy | BR | Phút |
|---|---|---|---|---|---|---|
| 5.1 | PS | Ch.2 → `tab=postproduction` | Mở | Bảng kiểm Gate 3 đỏ: còn ô chưa duyệt. Nút *Chốt chương* khoá sẵn | Gate 3, BR-12, BR-36(5) | 0,3 |
| 5.2 | PS | Ch.1 → `tab=postproduction` | *Chốt chương* | Chương `ChapterApproved`, tranh khoá. `ChapterSnapshot` có `ManifestHash` (SHA-256 của manifest). Ấn bản `vi` tự `Approved` | **Gate 3**, BR-12, D5 | 0,5 |
| 5.3 (rút) | PS | Cùng tab → *Link xem thử* | Tạo link cho email của PB, mở link trong cửa sổ ẩn danh | Trang `/review/invite/:token` phủ watermark chéo mang email người nhận | BR-09/16/17 | 0,7 |
| 5.4 | PS | Cùng tab → *Bàn giao Publisher* | Bấm, rồi bấm lại | Lần 1: PB nhận thông báo. Lần 2: `409` "đã được bàn giao" | D1 | 0,3 |
| 5.5 (rút) | PS → LD → E → PS | `tab=translations` → Letterer desk `?lang=en` → tab Bản dịch của Editor | PS mở ấn bản `en`, giao 2 trang cho LD. LD gõ bản dịch vào bóng thoại (khung, tranh giữ nguyên) và nộp 2 trang. E duyệt 2 trang, ấn bản tự sang `EditorApproved`. PS *Duyệt ấn bản* | `EditionSnapshot` riêng cho `en`. PS không duyệt ấn bản được nếu Editor chưa duyệt (`409`, `ApproveEditionCommand.cs:56-59`). E duyệt bản do chính mình dịch → `403` | BR-34(2)(3)(5), BR-06 | 2,0 |
| 5.6 | PB | `/workspaces/:ws/series/:sid/chapters/:ch/publishing` | Bấm *Phát hành* khi chưa đặt giá → bị chặn. Đặt `vi` Trả phí 5.000đ, 1 trang xem trước; `en` Miễn phí → *Phát hành ngay* | Chưa cấu hình giá thì `409` (không có chuyện "chưa cấu hình = miễn phí"). Giá phải 1.000–1.000.000đ, số trang xem trước < tổng số trang. PS mở màn này chỉ xem được (`403` khi ghi) | BR-32(1), BR-33(1)(2)(3), D4 | 1,0 |
| 5.7 | R | `/catalog` → Series → `/catalog/read/:ch` | Đọc bản `vi`: trang 1 mở, trang 2 khoá. Đổi sang `en`: đọc trọn. Về `vi` → *Mở khoá 5.000đ* | Trang khoá do server chặn (`403`), không chỉ che ở giao diện. Ví 50.000 → 45.000đ. Mở khoá `vi` không mở `en` và ngược lại. Mở lại không trừ tiền lần hai | BR-33(2)(4)(5), BR-34(7), D9b | 1,2 |
| 5.8 | PB | `/workspaces/:ws/revenue` | Mở | Doanh thu Series "Demo Hội Đồng", bản `vi`: +1 lượt mở khoá, +5.000đ | BR-32(2)(3) | 0,5 |

Nói thêm: thiếu tiền thì `400` kèm số còn thiếu, màn có nút nạp đúng số đó. Ấn bản `ja` vẫn ở `Draft` và không hiện cho độc giả (`404 EDITION_NOT_PUBLISHED`). Test: `ChapterPublishFlowTests` (38), `PageTranslationReviewTests` (40), `PreviewLinkTests` (16), `PreviewPageAccessTests` (16), `LanguageEditionsAndInsightsTests` (11), `PublisherRevenueByLanguageTests` (3).

Không nói:
- "Watermark in vào ảnh": watermark là lớp phủ trên trình duyệt.
- "Link xem thử chỉ mở được bằng email người nhận": hiện chỉ cần token, email chỉ in trong watermark (§5, L-09).

## 4. Phương án dự phòng giữa buổi

| Hỏng ở | Dấu hiệu | Làm ngay | Mất thêm |
|---|---|---|---|
| 1.1 Mua gói | Lỗi Ví hoặc giá | Nhận gói "Miễn phí" 0đ. Vẫn lỗi thì chuyển sang PN2 | 0,5 phút |
| 1.2 Tạo Studio | `401`/`409` | Chuyển PN2; nếu vẫn lỗi, nói lý do và đi tiếp 1.3 | 0,5 phút |
| 1.4 Lời mời không hiện | Không thấy lời mời | F5 (danh sách lời mời được tải lại định kỳ). Vẫn không có thì bỏ qua, nói "LD đã được thêm sẵn" và dùng `letterer@` ở 5.5 | 0,3 phút |
| 1.9–1.11 Gate 1 | Không chặn, hoặc không qua sau khi khoá Canon | Mở Ch.2 (đã `InProduction`), đi tiếp CF2 từ bước 2.5 | 1 phút |
| 2.3 Tải ảnh, khung | Lỗi tải ảnh, khung vỡ | Mở Ch.2 (Pencil đã duyệt), làm Ink/Letter trên đó | 1 phút |
| Thông báo realtime | Chuông không nhảy | F5 trang người nhận; thông báo đã nằm trong DB | 0,2 phút |
| 3.4–3.5 Balloon Fit, khôi phục | Nút Duyệt không khoá sẵn (L-01 đã sửa, cần `:8443` chạy bản mới), hoặc khôi phục lỗi | Bỏ qua, nói theo test `Approve_PageWithPendingBalloonCheck_IsConflict` | 0 |
| 5.2 Chốt chương | Lock-gate không xanh | Mở Ch.3 (lock-gate xanh) | 1 phút |
| 5.5 Ấn bản EN | Kẹt ở dịch hoặc duyệt | Bỏ ấn bản `en`, chỉ phát hành `vi` | 0 |
| 5.6–5.7 Phát hành, mở khoá | Lỗi | Dùng Ch.4 đã phát hành | 0,5 phút |
| VM `:8443` hoặc mạng sập | Không vào được trang | Chuyển sang máy local đã chuẩn bị; nếu không kịp thì phát video buổi tập | 2 phút |

## 5. Bước còn lỗi hoặc lệch spec cần xử lý trước buổi demo

Mức độ:
- **P0** = chạm trực tiếp kịch bản trên, phải xử lý hoặc kiểm tra trước buổi.
- **P1** = hội đồng dễ hỏi, nên sửa hoặc chuẩn bị câu trả lời.
- **P2** = để sau, chỉ cần biết.

| Mã | Mức | Bước demo | Vấn đề | File | Đề xuất |
|---|---|---|---|---|---|
| L-01 | P0 | 3.4 | FE không khoá sẵn nút *Duyệt* khi còn cờ Balloon Fit; BE trả `409` và FE chỉ hiện toast. Lệch BR-36(5), BR-39(5) | `panelforge-fe/src/roles/editor/views/production/pageReviewRules.ts:302-406` | **Đã sửa** (FE `feature/demo-fix-fe` `e25142bd`, chờ merge): nút *Duyệt* khoá sẵn, ghi "Còn N khung chờ kiểm tra lại bóng thoại" |
| L-02 | P0 | 2.3, 2.4 | Ảnh của từng panel được **cắt ở trình duyệt** (`cropNormalizedBoxes`); OpenCV chỉ trả toạ độ khung. Phiên đang ẩn nút cắt bằng trình duyệt có thể làm hỏng việc tải ảnh theo panel | `panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx:3099,3210,3322-3348`; BE `PagesController.cs:244`, `OpenCvPanelSplitter.cs` | Sau khi phiên đó merge, chạy lại 2.3 trên `:8443`. Gọi thử `split-artwork` trên VM một lần, vì Dockerfile không cài thêm thư viện hệ thống cho OpenCvSharp |
| L-03 | P0 | 1.1, 1.4, 5.7 | Tài khoản mới phải xác minh email mới đăng nhập được, nên `:8443` phải gửi được mail. Đăng nhập Google đang lỗi 500 khi email đã tồn tại | `LoginCommand.cs:66`; lỗi Google do phiên sửa riêng xử lý | Đăng ký thử một tài khoản trên `:8443` trước buổi |
| L-04 | P0 | 2.2, 4.3 | `admin@` chỉ được tạo khi môi trường có `Seed:AdminPassword`. Thiếu Admin thì không cộng được Ví và không mở được Audit log | `DevUserSeeder` | Kiểm tra trên `:8443` |
| L-05 | P0 | 2.4 | Không có màn duyệt tay đơn nạp Ví; chỉ có *Hoàn vào Ví* của Admin, mà lệnh này chưa chống bấm trùng (TASK-85) | `ApprovePaymentCommand.cs:31-33`, `AdminRefundWalletCommand` | Dùng *Hoàn vào Ví*, bấm một lần. Sửa TASK-85 sau |
| L-06 | P1 | 1.7 | *Gửi duyệt* kịch bản không còn trả `409` khi còn mục nháp chưa định nghĩa; chỉ cảnh báo, chặn cứng nằm ở Gate 1. Spec BR-35(5) và Module 1 mục 4 vẫn ghi `409` | `SubmitChapterScriptCommand.cs:58-63` (từ `e1cb8373`); spec dòng 289, 450 | Kiên chọn: sửa spec theo code ("cảnh báo khi gửi, chặn ở Gate 1") hay sửa code |
| L-07 | P1 | 3.9 | Artist không có nút *Phản đối* phiếu sửa; chỉ Letterer có. `ChangeRequestPanel.tsx` có nút nhưng không màn nào dùng | `panelforge-fe/src/shared/features/collaboration/ChangeRequestPanel.tsx`, `ArtistDeskView.tsx` | Gắn hành động *Phản đối* vào bàn vẽ Artist |
| L-08 | P1 | 1.5, 5.5 | Không có API hay màn đặt `release_languages`; mọi Series đều là vi + en + ja | `Series.cs:64`; `SetLanguages` chỉ test gọi | Demo nói "Series phát hành 3 ngôn ngữ". Thêm ô chọn ngôn ngữ ở modal Sửa Series |
| L-09 | P1 | 5.3 | Link xem thử: hạn tối đa 720 giờ (spec 72 giờ); không chọn ấn bản ngôn ngữ; không kiểm email người nhận khi mở; watermark là lớp CSS | `PreviewLinkRules.cs:12-13`, `PreviewLinksModal` (max 720), `CreatePreviewLinkCommand.cs:18`, `OpenPreviewCommand.cs:30` | **Đã sửa hạn 72 giờ** (BE `feature/demo-fix-be` `6aef8259`, FE `4d87d48c`, chờ merge). Phần còn lại ghi vào bảng giới hạn |
| L-10 | P1 | 1.7 | Cờ Quần chúng chỉ gắn được ở màn Bible, không gắn trong ngăn thực thể của Script editor | `SeriesBibleView.tsx:562-568` | Demo đi vòng qua tab Bible (đã tính trong 1.7) |
| L-11 | P2 | — | Spec BR-27(1) còn ghi Artist tự quay Ink → Pencil; code đã đổi thành rút bản Pencil còn `Submitted` (TASK-74.1). Service FE `rollbackToPencil` không còn nơi gọi | `RollbackToPencilCommand.cs:63`, `WithdrawStageTask` | Sửa spec |
| L-12 | P2 | — | Bàn vẽ không có thanh đếm độ phủ dòng kịch bản và không gán dòng ↔ panel (spec Module 2 mục 1). Dòng đã gắn panel từ kịch bản | `ArtistDeskView.tsx`; `assignPanelScriptLines` không ai gọi | Sửa spec hoặc để sau |
| L-13 | P2 | — | Phiếu sửa vắt nhiều panel không có `GroupId` (luôn null) | `RequestStageTaskChangesCommand.cs:188`, `ReopenStageTaskCommand.cs:97` | Không ảnh hưởng demo 1 panel/trang |
| L-14 | P2 | 5.2 | Hàng "Kịch bản" trong bảng kiểm Gate 3 luôn hiện "Đã khoá", vì `SCRIPT_NOT_FROZEN` chỉ là cảnh báo nên bị lọc mất. Lệnh *Chốt chương* trả `409` chỉ kèm lý do đầu tiên (danh sách đủ nằm ở `GET lock-gate`) | `panelforge-fe/src/roles/producer/lib/postProduction.ts:24-28`; `ApproveChapterCommand.cs:52-54` | Để sau |
| L-15 | P2 | — | BE vẫn cho Producer mời một Producer khác (FE đã chỉ cho Member/Publisher). Tạo Studio khi không có quyền trả `401` thay vì `403`. Sửa kịch bản đã đóng băng trả mã `CONFLICT`, trong khi Bible dùng `SCRIPT_FROZEN` | `AddWorkspaceMemberCommand.cs:57`, `CreateWorkspaceCommand.cs:44-45`, `ScriptLineRules.cs:126-128` | Để sau |
| L-16 | P2 | 5.5 | Trả sửa bản dịch dùng `EditionBalloonChangeRequest`, không phải `ChangeRequest` có `language_code` như spec | `ReviewEdition…:116` | Sửa spec |
| L-17 | P2 | 5.7 | Lỗi thiếu tiền `400` chỉ có số tiền thiếu trong câu thông báo, không có trường riêng | `UnlockChapterCommand.cs:146-150` | Để sau |
| L-18 | P2 | 2.4 | Spec BR-33(3) còn câu "Ấn bản chưa cấu hình là Free", trái với D4 và với code (code chặn phát hành khi chưa đặt giá) | Spec dòng 448 | Xoá câu trong spec |

## 6. Câu hỏi cho Kiên

Đã chốt ngày 2026-12-12: **Q1** demo trên `:8443`; **Q2** mua gói "Cơ bản" bằng Ví; **Q7** sửa L-01 và L-09 (L-07, L-08 để sau). Các câu còn lại chờ Kiên.

| # | Câu hỏi | Đề xuất |
|---|---|---|
| Q1 | Demo trên bản test `:8443` hay bản main `:443`? | **`:8443`**: có sẵn tài khoản theo vai và truyện mẫu, DB tách khỏi production. Main không có dữ liệu demo; muốn dùng main thì phải seed lên DB production |
| Q2 | Bước "mua gói": mua "Cơ bản 50.000đ" bằng Ví (Admin cộng tiền trước) hay nhận gói "Miễn phí"? | **Mua "Cơ bản"**, để hội đồng thấy tiền bị trừ. "Miễn phí" để dự phòng |
| Q3 | Thành viên được thêm ở CF1 là Letterer dịch mới (LD), dùng lại ở bước dịch CF5? | **Có**, để một tài khoản đi xuyên hai luồng |
| Q4 | Series "Demo Hội Đồng" và Ch.1–Ch.4: thêm bước `DSD-14` vào plan 29 để seed, hay nhóm dựng tay trên `:8443`? | **Thêm DSD-14** nếu kịp trước buổi tập: chạy lại được, khớp lệnh. Không kịp thì dựng tay theo §2.3. Cả hai cách đều phải làm **sau** quyết định làm lại DB test (plan 29 Q6) |
| Q5 | Hội đồng cho bao nhiêu phút demo? | Chuẩn bị cả bản 25 phút và bản rút 15 phút |
| Q6 | Lệch spec L-06 (gửi duyệt kịch bản chỉ cảnh báo): sửa spec hay sửa code? | **Sửa spec** theo code: chặn cứng ở Gate 1 vẫn đủ an toàn và đã có test |
| Q7 | Có sửa trước buổi các mục L-01 (Balloon Fit), L-07 (Artist phản đối), L-09 (link 72 giờ), L-08 (chọn ngôn ngữ phát hành) không? | **Có với L-01 và L-09**: nhỏ, chạm thẳng kịch bản. L-07 và L-08 làm nếu còn thời gian |
| Q8 | Có demo Reader trên mobile không? | **Không bắt buộc.** Web làm được trọn bước mở khoá. Mobile chỉ mở 30 giây nếu hội đồng hỏi |
| Q9 | Có quay video toàn luồng ở buổi tập cuối để dự phòng không? | **Có** |
| Q10 | Hai người vận hành là ai? Ai đóng vai người phụ làm song song (bước 2.8)? | Kiên phân công |
