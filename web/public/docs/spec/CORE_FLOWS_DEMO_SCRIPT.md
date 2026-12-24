

























































































































































































































































































































































































































































































# Kịch bản demo 5 Core Flow trước hội đồng

| Mục              | Nội dung                                                                                                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dùng cho         | Người vận hành trên sân khấu, buổi bảo vệ SEP490 FA26SE251                                                                                                                         |
| Môi trường     | Bản test `:8443` (Kiên chốt 2026-12-12). Gói mua trên sân khấu: "Cơ bản" 50.000đ                                                                                                 |
| Đối chiếu code | BE `main` `8b3b2d87`, FE `main` `3688c58e`, ngày 2026-12-12. Đã gồm sửa L-01 (nút *Duyệt* khoá sẵn khi còn cờ Balloon Fit) và L-09 (link xem thử tối đa 72 giờ)    |
| Đi cùng         | [Kế hoạch demo](CORE_FLOWS_DEMO_PLAN_HOI_DONG.md): chuẩn bị dữ liệu §2, phương án dự phòng §4, danh sách lỗi §5. Bản trực quan: [CORE_FLOWS_DEMO.html](CORE_FLOWS_DEMO.html) |
| Thời lượng     | 25 phút bản đầy đủ, 15 phút bản rút. Bước có nhãn **(rút)** thì bỏ khi chạy bản rút                                                                                 |

Tài liệu này chỉ ghi những gì code đang làm được. Mỗi bước có bốn phần:

- **Bấm**: vai nào, ở màn nào, bấm gì.
- **Nói**: câu gợi ý cho người trình bày. Nói theo ý, không cần thuộc lòng.
- **Thấy**: kết quả hội đồng nhìn thấy trên màn hình.
- **Nếu lỗi**: cách đi tiếp ngay, không sửa trên sân khấu.

Mật khẩu không ghi ở đây. Email `demo.*@<hộp thư nhóm>` là tài khoản nhóm tự đăng ký trước buổi.

---

## 0. Trước khi lên sân khấu

### 0.1. Hai người vận hành

- **Người A (trình bày):** cầm chuột, đi luồng chính, nói với hội đồng.
- **Người B (vai phụ):** ngồi máy thứ hai hoặc cửa sổ bên cạnh. B làm các thao tác lặp lại cho trang 2 trong lúc A nói. B cũng mở sẵn cửa sổ của người nhận, để thông báo realtime hiện ra trước mặt hội đồng.

### 0.2. Cửa sổ trình duyệt

Mỗi vai một hồ sơ Chrome, đặt tên theo mã vai và đã đăng nhập sẵn. Chuyển vai bằng cách chuyển cửa sổ; không đăng xuất giữa buổi.

| Mã | Vai                       | Tài khoản                              | Ghi chú                                                                     |
| --- | ------------------------- | ---------------------------------------- | ---------------------------------------------------------------------------- |
| PN  | Producer mới             | `demo.producer.moi@<hộp thư nhóm>`  | Chưa có gói, chưa có Studio, Ví 100.000đ                              |
| PN2 | Producer mới, dự phòng | `demo.producer.moi2@<hộp thư nhóm>` | Như PN                                                                      |
| PS  | Producer có Studio       | `producer@panelforge.com`              | Chủ KomaForge Studio                                                        |
| W   | Writer                    | `writer@panelforge.com`                |                                                                              |
| A   | Artist                    | `artist@panelforge.com`                |                                                                              |
| L   | Letterer                  | `letterer@panelforge.com`              | Chữ gốc tiếng Việt                                                       |
| LD  | Letterer dịch            | `demo.letterer.dich@<hộp thư nhóm>` | Chưa thuộc KomaForge khi bắt đầu                                        |
| E   | Editor                    | `editor@panelforge.com`                |                                                                              |
| PB  | Publisher                 | `publisher@panelforge.com`             |                                                                              |
| R   | Độc giả                | `demo.reader@<hộp thư nhóm>`        | Ví 50.000đ. Không dùng `reader@` vì đã mở khoá sẵn vài chương |
| AD  | Admin                     | `admin@panelforge.com`                 | Chỉ dùng ở bước 4.3 (rút)                                              |

### 0.3. Trạng thái dữ liệu phải đúng trước giờ

Chi tiết cách dựng ở [kế hoạch §2](CORE_FLOWS_DEMO_PLAN_HOI_DONG.md). Kiểm tra lại đúng những điểm sau:

- [ ] `:8443` đã chạy bản code mới nhất. Bản test lấy nhánh `deploy`. Ngày 2026-12-12 nhánh này còn chậm hơn `main` (BE 8 commit, FE 25 commit), nên **phải deploy `:8443` trước buổi tập**.
- [ ] Series **"Demo Hội Đồng"** trong KomaForge Studio. Ngày 2026-12-12 Series này chưa có trên `:8443`; cần dựng theo kế hoạch §2.3.
  - Crew: W, A, L, E.
  - Bible: Lan `CanonLocked`; Hải đăng `CanonLocked`; Ông Ba `ConceptSubmitted` với đúng một revision.
- [ ] **Ch.1 (chương sống):**
  - `PreProduction`, kịch bản đã lưu nhưng chưa gửi duyệt, 2 trang × 1 panel.
  - Trang 1: dòng Mô tả có "hải đăng" đã bôi đen và 1 dòng thoại của Lan.
  - Trang 2: 1 dòng thoại của Ông Ba và 1 dòng SFX.
- [ ] **Ch.2 (dự phòng CF2/CF3, và là ca Gate 3 bị chặn ở bước 5.1):** `InProduction`, Pencil 2 trang đã duyệt, Ink và Letter còn mở.
  - `:8443` không có truyện "Hải Đăng Cuối Bãi" mà bản kế hoạch đầu dùng cho ca này, nên Ch.2 thay vào.
- [ ] **Ch.3 (dự phòng CF5):** mọi ô đã duyệt và đã *Xác nhận duyệt chương*.
- [ ] **Ch.4 (dự phòng độc giả):** đã phát hành, bản `vi` trả phí 5.000đ với 1 trang xem trước, bản `en` miễn phí.
- [ ] Ví: PN 100.000đ, R 50.000đ. LD chưa thuộc KomaForge.
- [ ] Hai file `trang-1.png` (ảnh A) và `trang-2.png` (ảnh B) nằm trên màn hình máy demo.
- [ ] Gửi thử một thông báo: E góp ý một dòng trên Ch.2, chuông của W phải nhảy.
- [ ] Có video quay buổi tập cuối, mở sẵn để phát nếu mạng sập.

---

## 1. Mở đầu (0:00 – 0:40)

**Bấm:** A mở trang chủ `:8443`, rồi mở trang [CORE_FLOWS_DEMO.html](CORE_FLOWS_DEMO.html) ở tab bên cạnh, chỉ để chỉ sơ đồ.

**Nói:**

> "PanelForge là nơi một studio truyện tranh làm một chương từ kịch bản tới tay độc giả. Hôm nay nhóm chạy một chương thật, 2 trang, đi qua đủ 5 luồng chính. Luồng 1 dựng studio và kịch bản. Luồng 2 sản xuất tranh và chữ. Luồng 3 duyệt và trả sửa. Luồng 4 là phiên bản và truy vết, chạy ngầm suốt các luồng kia. Luồng 5 chốt chương, phát hành và độc giả trả tiền đọc.
>
> Có ba cổng. Cổng 1 chặn sản xuất khi kịch bản và Bible chưa sẵn sàng. Cổng 2 là Editor duyệt từng trang. Cổng 3 là Producer chốt chương trước khi phát hành. Mỗi cổng nhóm sẽ cho hội đồng thấy một lần bị chặn và một lần qua."

---

## 2. CF1 — Studio, thành viên, kịch bản, Bible, Gate 1 (0:40 – 7:10)

### 1.1. PN mua gói "Cơ bản" (0,5 phút)

- **Bấm:** cửa sổ PN → `/catalog/pricing` → gói **"Cơ bản 50.000đ"** → *Mua bằng Ví*.
- **Nói:** "Đây là một tài khoản vừa đăng ký, chưa có studio nào. Muốn mở studio thì phải có gói. Bạn này mua gói Cơ bản bằng tiền trong Ví."
- **Thấy:** Ví giảm từ 100.000đ còn 50.000đ. Tài khoản được quyền mở studio (gói Cơ bản cho tối đa 3 studio).
- **Nếu lỗi:** nhận gói "Miễn phí" 0đ. Vẫn lỗi thì chuyển sang cửa sổ PN2.

### 1.2. PN tạo Studio (0,5 phút)

- **Bấm:** `/workspaces` → *+ Tạo Studio mới* → tên "Studio Demo HĐ" → *Tạo Studio*.
- **Nói:** "Người tạo studio tự thành Producer của studio đó. Nếu đã dùng hết số studio của gói, hệ thống trả lỗi `409 STUDIO_LIMIT_REACHED`."
- **Thấy:** vào studio mới với vai Producer.
- **Nếu lỗi:** chuyển PN2. Vẫn lỗi thì nói lý do và đi tiếp bước 1.3.

### 1.3. PS mời thành viên (0,5 phút)

- **Bấm:** chuyển cửa sổ PS → KomaForge Studio → *Thành viên* → *Mời thành viên* → email của LD, vai **Member** → gửi.
- **Nói:** "Giờ chuyển sang một studio đã chạy thật, gần đủ người. Producer mời một Letterer dịch mới. Ở cấp studio chỉ có hai vai: Member và Publisher. Vai cụ thể như Writer hay Artist được giao theo từng Series."
- **Thấy:** lời mời ở trạng thái chờ. Ô chọn vai chỉ có Member và Publisher.

### 1.4. LD nhận lời mời (0,3 phút)

- **Bấm:** cửa sổ LD → chuông thông báo hoặc `/workspaces` → *Chấp nhận*.
- **Thấy:** KomaForge Studio hiện trong danh sách studio của LD.
- **Nếu lỗi:** F5. Vẫn không thấy lời mời thì nói "LD đã được thêm sẵn", rồi ở bước 5.5 dùng `letterer@`.

### 1.5. PS giao vai Series cho LD (0,4 phút)

- **Bấm:** PS → Series "Demo Hội Đồng" → *Crew* → thêm LD vai **Letterer**.
- **Nói:** "Quyền làm việc đi theo Series. LD giờ là Letterer của Series này, và sẽ quay lại ở luồng 5 để dịch bản tiếng Anh. Publisher là vai cấp studio, nên thêm Publisher vào crew của Series sẽ bị từ chối."
- **Thấy:** crew có thêm LD.

### 1.6. W sửa kịch bản (1 phút)

- **Bấm:** cửa sổ W → `/workspaces/:ws/series/:sid/script/editor?chapterId=:ch` → thêm một dòng thoại ở trang 2, người nói gõ "Lính gác" → *Lưu*.
- **Nói:** "Writer viết kịch bản theo trang và khung. Mỗi lần lưu tạo một phiên bản kịch bản mới, bản cũ giữ nguyên. Tên người nói chưa có trong Bible, nên hệ thống tự tạo một mục Bible nháp tên 'Lính gác'. Chữ 'hải đăng' trong dòng mô tả được gạch chân vì đã liên kết tới mục Bible địa điểm."
- **Thấy:** số phiên bản kịch bản tăng. "Lính gác" xuất hiện ở ngăn *Danh sách thực thể chương* với trạng thái nháp. "hải đăng" được gạch chân.

### 1.7. W đánh dấu Quần chúng và gửi duyệt (0,7 phút)

- **Bấm:** W → tab Bible → "Lính gác" → *Cờ Quần chúng (Crowd Entity)* → quay lại Script → *Gửi duyệt*.
- **Nói:** "Lính gác chỉ là nhân vật nền, không cần thiết kế riêng. Writer đánh dấu Quần chúng để nhân vật này không chặn sản xuất. Khi gửi duyệt, hệ thống chụp lại danh sách mục Bible mà chương đang dùng tại thời điểm đó."
- **Thấy:** kịch bản sang trạng thái đang duyệt. Chuông của E nhảy.

### 1.8. (rút) E góp ý kịch bản (0,4 phút)

- **Bấm:** cửa sổ E → màn duyệt kịch bản Ch.1 → góp ý một dòng.
- **Nói:** "Editor góp ý trên từng dòng. Không có nút trả kịch bản về, vì Writer là chủ kịch bản; góp ý để Writer tự quyết."
- **Thấy:** chuông của W nhảy.

### 1.9. PS bấm *Bắt đầu sản xuất*: bị chặn (0,5 phút)

- **Bấm:** cửa sổ PS → màn sản xuất Ch.1, tab *Tiền sản xuất* (`tab=pre`) → *Bắt đầu sản xuất*.
- **Nói:** "Đây là Cổng 1. Producer muốn chuyển chương sang sản xuất, nhưng hệ thống chặn: nhân vật Ông Ba có trong kịch bản mà thiết kế chưa được khoá. Lính gác không chặn vì đã là Quần chúng."
- **Thấy:** lỗi `409` kèm danh sách lý do, trong đó có "Ông Ba chưa khoá Canon".
- **Nếu lỗi** (không bị chặn, hoặc không qua được ở bước 1.11): mở Ch.2 và đi tiếp CF2 từ bước 2.5.

### 1.10. E khoá Canon Ông Ba (0,5 phút)

- **Bấm:** cửa sổ E → Bible → Ông Ba → concept đang nộp → *Khoá Canon*.
- **Nói:** "Artist đã nộp thiết kế Ông Ba. Editor duyệt và khoá. Từ giờ mọi trang vẽ Ông Ba phải theo bản khoá này. Editor không được tự khoá thiết kế do chính mình nộp; luật bốn mắt áp dụng ở mọi bước duyệt."
- **Thấy:** Ông Ba có nhãn *Đã khoá Canon* 🔒.

### 1.11. PS bấm *Bắt đầu sản xuất* lần 2: qua (0,5 phút)

- **Bấm:** PS → `tab=pre` → *Bắt đầu sản xuất* → xác nhận.
- **Nói:** "Lần này qua cổng. Kịch bản bị đóng băng vĩnh viễn: từ giờ không ai sửa được nữa, kể cả Writer. Hệ thống tự sinh lưới việc: mỗi trang một hàng, gồm Pencil, Ink và Letter, cộng một ô duyệt cấp chương cho Editor."
- **Thấy:** chương sang `InProduction`. Tab *Phân công* có 2 hàng × 3 ô, cộng 1 ô Review.

**Nói thêm, không bấm:** "Nếu Writer sửa kịch bản sau khi gửi duyệt mà không gửi lại, cổng trả `409 SCRIPT_VERSION_OUTDATED`. Nếu Bible đổi sau lúc gửi, cổng trả `409 SCRIPT_MANIFEST_OUTDATED`. Hai ca này có test tự động."

---

## 3. CF2 — Sản xuất 2 trang (7:10 – 11:40)

### 2.1. PS giao lô (0,5 phút)

- **Bấm:** PS → `tab=grid` → giao Pencil + Ink trang 1–2 cho A, Letter trang 1–2 cho L.
- **Nói:** "Producer giao việc theo lô. Giao một ô cho người không đúng vai thì bị từ chối."
- **Thấy:** các ô sang trạng thái đã giao.

### 2.2. A mở việc (0,3 phút)

- **Bấm:** cửa sổ A → `/my-work` → thẻ Pencil trang 1.
- **Nói:** "Mỗi người vào thẳng việc của mình từ trang Việc của tôi. Ink và Letter còn khoá, vì Pencil chưa được duyệt."
- **Thấy:** ô Pencil chuyển sang đang làm. Ink và Letter có biểu tượng khoá.

### 2.3. A nộp Pencil trang 1 (0,7 phút)

- **Bấm:** bàn vẽ trang 1 → áp khung mẫu "Splash 1 Khung" → tải `trang-1.png` → *Nộp*.
- **Nói:** "Mỗi file tranh có một mã SHA-256. Trình duyệt tính mã trước khi tải lên, máy chủ tính lại và đối chiếu; lệch là từ chối. Mã này là danh tính của tấm tranh trong toàn hệ thống."
- **Thấy:** ô Pencil trang 1 `Submitted`. Chuông của E nhảy.
- **Nếu lỗi** (tải ảnh lỗi hoặc khung vỡ): mở Ch.2, nơi Pencil đã duyệt sẵn, rồi làm tiếp Ink và Letter ở đó.

### 2.4. A nộp Pencil trang 2, cố ý nhầm ảnh (0,3 phút)

- **Bấm:** bàn vẽ trang 2 → "Splash 1 Khung" → tải **lại `trang-1.png`** → *Nộp*.
- **Nói:** "Artist lỡ tải nhầm đúng tấm của trang 1. Cùng mã SHA-256 nên máy chủ dùng lại file cũ, không lưu lần hai. Lát nữa Editor sẽ bắt lỗi này."
- **Thấy:** nộp được ngay, không có lần tải lên thứ hai.

> **Chuyển cảnh:** A làm CF3 bước 3.1–3.3 (Editor duyệt Pencil) rồi quay lại bước 2.5.

### 2.5. L đặt chữ trang 1 (1 phút)

- **Bấm:** cửa sổ L → bàn chữ (`…/letterer/desk?chapter=:ch`) trang 1 → kéo dòng thoại của Lan vào bóng thoại → gõ thử một câu thật dài → thấy cảnh báo tràn chữ → rút gọn → *Nộp*.
- **Nói:** "Letterer chỉ làm chữ: không có công cụ vẽ, không tải được tranh, và API cũng chặn những việc đó. Mỗi bóng thoại gắn đúng một dòng kịch bản, nên chữ không lệch khỏi kịch bản. Chữ tràn khỏi bóng thì không nộp được."
- **Thấy:** cảnh báo tràn chữ chặn nộp; rút gọn xong thì nộp được.

### 2.6. E mở ô Letter trang 1: chưa duyệt được (0,3 phút)

- **Bấm:** cửa sổ E → hàng chờ duyệt → ô Letter trang 1.
- **Nói:** "Editor duyệt chữ trên trang ghép tranh và chữ, nên phải chờ có tranh mực."
- **Thấy:** nút *Duyệt* khoá sẵn, lý do "chờ Ink".

### 2.7. A nộp Ink trang 1 (0,5 phút)

- **Bấm:** cửa sổ A → bàn vẽ trang 1, bước Ink → tải `trang-1.png` → *Nộp*.
- **Nói:** "Ink không có cổng duyệt riêng nên tự được duyệt. Pencil phải được duyệt thì Ink và Letter mới mở, và hai việc này chạy song song. Nhóm chọn như vậy để Artist không phải vẽ lại khi bố cục còn sai."
- **Thấy:** Ink trang 1 `Approved`. Ô Letter trang 1 mở được duyệt.

### 2.8. Người B làm trang 2 (song song, 0 phút sân khấu)

Trong lúc A nói CF3, B đặt chữ trang 2 bằng cửa sổ L và nộp Ink trang 2 bằng cửa sổ A. Ink trang 2 chỉ mở sau khi bước 3.3 duyệt Pencil trang 2.

---

## 4. CF3 — Duyệt, trả sửa theo khung, cảnh báo liên đới (11:40 – 16:40)

### 3.1. E duyệt Pencil trang 1 (0,3 phút)

- **Bấm:** cửa sổ E → hàng chờ duyệt → Pencil trang 1 → *Duyệt*.
- **Nói:** "Đây là Cổng 2 ở mức trang. Duyệt xong, Ink và Letter của trang 1 mở cho Artist và Letterer."
- **Thấy:** ô `Approved`. Ở cửa sổ A và L, ô của trang 1 mở khoá.

### 3.2. E trả sửa Pencil trang 2 (0,7 phút)

- **Bấm:** Pencil trang 2 → chọn panel → lớp **Tranh** → nhận xét "Sai tranh, đây là tranh trang 1" → khoanh vùng → *Yêu cầu sửa*.
- **Nói:** "Editor không trả cả trang một cách chung chung. Yêu cầu sửa phải chỉ rõ khung nào, lớp nào (tranh hay chữ) và lý do; thiếu một trong ba thì bị từ chối."
- **Thấy:** ô `ReworkRequired`, phiếu sửa ở trạng thái mở. Chuông của A nhảy.

### 3.3. A sửa, E duyệt lại (0,7 phút)

- **Bấm:** cửa sổ A → bàn vẽ trang 2 → thấy vùng khoanh đè lên khung → tải `trang-2.png` → *Nộp*. Cửa sổ E → *Duyệt*.
- **Nói:** "Artist thấy đúng chỗ bị khoanh. Nộp lại xong, phiếu đi từ mở sang đã sửa rồi đã xác nhận. Lịch sử vòng trả sửa được giữ lại."
- **Thấy:** phiếu sửa đóng, Pencil trang 2 `Approved`.

> **Quay lại:** A làm CF2 bước 2.5–2.7. Trong lúc đó B lo trang 2 (bước 2.8).

### 3.4. (rút) E trả sửa tranh dưới bóng thoại (0,7 phút)

- **Bấm:** E → ô Letter trang 1 (trang ghép) → chọn panel đang có bóng thoại → lớp **Tranh** → *Yêu cầu sửa*.
- **Nói:** "Editor sửa tranh ngay trên trang ghép. Phiếu chỉ quay về ô Ink, lớp chữ giữ nguyên. Nhưng tranh dưới bóng thoại sắp đổi, nên hệ thống bật cờ kiểm tra lại vị trí bóng thoại. Còn cờ này thì trang chưa duyệt được."
- **Thấy:** khung có cờ cảnh báo bóng thoại. Nút *Duyệt* của ô Letter khoá sẵn, lý do "Còn 1 khung chờ kiểm tra lại bóng thoại".
- **Nếu lỗi:** bỏ qua bước 3.4–3.5 và nói theo test `Approve_PageWithPendingBalloonCheck_IsConflict`.

### 3.5. (rút) A khôi phục phiên bản, L xác nhận bóng (0,7 phút)

- **Bấm:**
  1. Cửa sổ A → bàn vẽ trang 1, bước Ink → thanh phiên bản → *Khôi phục* bản trước → *Nộp*.
  2. Cửa sổ L → bàn chữ trang 1 → biểu ngữ cảnh báo bóng thoại → *Đã kiểm tra*.
- **Nói:** "Khôi phục không ghi đè bản cũ mà tạo thêm một phiên bản mới, nên lịch sử luôn đầy đủ. Letterer xem lại vị trí bóng rồi xác nhận; lúc đó cờ mới tắt."
- **Thấy:** thanh phiên bản có thêm một bản. Ở cửa sổ E, nút *Duyệt* mở lại.

### 3.6. E duyệt Letter 2 trang (0,4 phút)

- **Bấm:** E → ô Letter trang 1 → *Duyệt* → ô Letter trang 2 → *Duyệt*.
- **Thấy:** cả 2 trang qua Cổng 2.

### 3.7. E xác nhận duyệt chương (0,3 phút)

- **Bấm:** E → `tab=read` (*Đọc chương*) → đọc lướt 2 trang → *Xác nhận duyệt chương*.
- **Nói:** "Ngoài duyệt từng trang, Editor đọc lại cả chương một lượt rồi mới xác nhận. Đây là bước cuối của Cổng 2."
- **Thấy:** ô Review cấp chương `Approved`.

### 3.8. Luật bốn mắt (nói, 0,3 phút)

- **Nói:** "Người nộp hoặc người giữ lô không được tự duyệt bài của mình. Nút *Duyệt* khoá sẵn với lý do 'Bạn là người nộp trang này', và nếu gọi API thẳng thì máy chủ trả `403`."

### 3.9. (rút, tuỳ chọn) Letterer phản đối phiếu sửa (0,5 phút)

- **Bấm:** E trả sửa lớp **Chữ** trên trang 2 → cửa sổ L → *Phản đối* kèm lý do → cửa sổ E → *Chấp nhận phản đối*.
- **Nói:** "Người làm có quyền phản đối một yêu cầu sửa. Editor chấp nhận phản đối thì phiếu đóng và không chặn duyệt nữa."
- **Không nói** Artist có nút này: hiện chỉ Letterer có (kế hoạch §5, L-07).

---

## 5. CF4 — Phiên bản và truy vết (16:40 – 18:40)

**Nói mở:** "Luồng 4 không có màn riêng. Nó là dấu vết của mọi thứ hội đồng vừa xem."

### 4.1. W thử sửa kịch bản đã đóng băng (0,4 phút)

- **Bấm:** cửa sổ W → Script editor Ch.1 → thử sửa một dòng.
- **Nói:** "Chương đã vào sản xuất nên kịch bản chỉ đọc. Gọi API thẳng thì máy chủ trả `409`. Không có lệnh mở lại kịch bản."
- **Thấy:** màn chỉ đọc.

### 4.2. PS mở lịch sử và nguồn gốc chương (1 phút)

- **Bấm:** PS → màn sản xuất Ch.1 → *Lịch sử chương*, rồi *Nguồn gốc*.
- **Nói:** "Đây là toàn bộ đường đi của chương: các phiên bản kịch bản, từng bản tranh kèm mã SHA-256, ai làm và lúc nào. Hội đồng đã thấy hai điểm ở trên: tấm tranh trùng không bị lưu lại, và khôi phục tạo thêm phiên bản chứ không ghi đè. Các bảng lịch sử bị chặn sửa và xoá ngay ở tầng lưu trữ, có test riêng."
- **Thấy:** danh sách phiên bản và mã băm.

### 4.3. (rút) AD mở Audit log (0,6 phút)

- **Bấm:** cửa sổ AD → Admin → *Audit log* → lọc theo chương.
- **Thấy:** các dòng audit của Cổng 1, các lần duyệt, lần khoá Canon.

---

## 6. CF5 — Gate 3, xem thử, bàn giao, ấn bản, phát hành, độc giả, doanh thu (18:40 – 25:40)

### 5.1. Gate 3 bị chặn trên Ch.2 (0,3 phút)

- **Bấm:** PS → Ch.2 → `tab=postproduction`.
- **Nói:** "Đây là Cổng 3, trên một chương còn đang làm. Bảng kiểm đỏ: còn ô chưa duyệt. Nút *Chốt chương* khoá sẵn."
- **Thấy:** bảng kiểm có mục đỏ, *Chốt chương* không bấm được.

### 5.2. Chốt Ch.1 (0,5 phút)

- **Bấm:** PS → Ch.1 → `tab=postproduction` → *Chốt chương*.
- **Nói:** "Ch.1 đã đủ điều kiện. Chốt chương sẽ khoá toàn bộ tranh và tạo một bản chụp của chương. Bản chụp này có mã băm của danh sách tranh, nên về sau bản phát hành luôn đối chiếu được với bản đã duyệt. Bản tiếng Việt gốc tự được duyệt theo."
- **Thấy:** chương `ChapterApproved`, ấn bản `vi` `Approved`.
- **Nếu lỗi:** mở Ch.3, nơi bảng kiểm đã xanh.

### 5.3. (rút) Link xem thử có watermark (0,7 phút)

- **Bấm:** cùng tab → *Link xem thử* → email của PB, thời hạn 72 giờ → tạo → copy link → mở trong cửa sổ ẩn danh.
- **Nói:** "Trước khi phát hành, Producer gửi bản xem thử cho đối tác. Link có hạn tối đa 72 giờ, và trang xem thử phủ watermark mang email người nhận."
- **Thấy:** trang `/review/invite/:token` với watermark chéo.
- **Không nói:** "watermark in vào ảnh" hay "chỉ người nhận mới mở được link". Watermark là lớp phủ trên trình duyệt, và hiện có token là mở được.

### 5.4. Bàn giao cho Publisher (0,3 phút)

- **Bấm:** cùng tab → *Bàn giao cho Publisher* → xác nhận. Bấm lại lần nữa.
- **Nói:** "Producer làm xong phần sản xuất thì bàn giao. Bấm lần hai bị từ chối vì chương đã bàn giao rồi."
- **Thấy:** lần 1 thông báo thành công, chuông của PB nhảy. Lần 2 báo lỗi `409`.

### 5.5. (rút) Ấn bản tiếng Anh (2 phút)

- **Bấm:**
  1. PS → `tab=translations` → mở ấn bản `en` → giao 2 trang cho LD.
  2. Cửa sổ LD → bàn chữ `?lang=en` → gõ bản dịch vào 2 bóng thoại → nộp 2 trang.
  3. Cửa sổ E → tab *Bản dịch* → *Duyệt bản dịch* 2 trang.
  4. Cửa sổ PS → duyệt ấn bản `en`.
- **Nói:** "Bản dịch dùng chung tranh và khung với bản gốc; chỉ chữ thay đổi. LD là người được mời vào studio ở đầu buổi. Editor duyệt từng trang dịch, xong cả chương thì Producer mới được duyệt ấn bản. Mỗi ngôn ngữ có bản chụp riêng."
- **Thấy:** ấn bản `en` `Approved`.
- **Nếu lỗi:** bỏ ấn bản `en`, chỉ phát hành `vi`.

### 5.6. PB đặt giá và phát hành (1 phút)

- **Bấm:** cửa sổ PB → `/workspaces/:ws/series/:sid/chapters/:ch/publishing`.
  1. Bấm *Phát hành ngay* khi chưa đặt giá → bị chặn.
  2. Đặt `vi`: Trả phí 5.000đ, 1 trang xem trước. Đặt `en`: Miễn phí.
  3. *Phát hành ngay*.
- **Nói:** "Publisher quyết định giá. Chưa đặt giá thì không phát hành được; hệ thống không coi 'chưa đặt' là miễn phí. Giá phải từ 1.000đ tới 1.000.000đ, số trang xem trước phải ít hơn tổng số trang. Producer mở màn này chỉ xem được, không sửa được."
- **Thấy:** lỗi `409` ở lần đầu. Sau đó 2 ấn bản đã phát hành.
- **Nếu lỗi:** dùng Ch.4 đã phát hành sẵn.

### 5.7. Độc giả đọc và mở khoá (1,2 phút)

- **Bấm:** cửa sổ R → `/catalog` → "Demo Hội Đồng" → Ch.1.
  1. Bản `vi`: trang 1 đọc được, trang 2 khoá.
  2. Đổi sang `en`: đọc hết.
  3. Về `vi` → *Mở khoá chương* 5.000đ.
- **Nói:** "Trang khoá do máy chủ chặn, không phải chỉ che trên giao diện. Bản tiếng Anh miễn phí nên đọc hết được. Độc giả trả 5.000đ để mở bản tiếng Việt. Mở khoá bản này không mở bản kia, và mở lại không bị trừ tiền lần hai."
- **Thấy:** Ví R từ 50.000đ còn 45.000đ, trang 2 bản `vi` mở.
- **Nói thêm nếu được hỏi:** thiếu tiền thì máy chủ trả `400` kèm số tiền còn thiếu. Ấn bản `ja` chưa phát hành nên độc giả không thấy.

### 5.8. PB xem doanh thu (0,5 phút)

- **Bấm:** cửa sổ PB → `/workspaces/:ws/revenue`.
- **Nói:** "Publisher thấy doanh thu theo Series và theo ngôn ngữ, gồm lượt mở khoá vừa rồi."
- **Thấy:** Series "Demo Hội Đồng", bản `vi`: thêm 1 lượt mở khoá, thêm 5.000đ.

---

## 7. Kết (25:40 – 26:10)

**Nói:**

> "Một chương vừa đi từ kịch bản tới tay độc giả trả tiền. Hội đồng đã thấy ba cổng, mỗi cổng một lần chặn và một lần qua. Mọi bước đều để lại phiên bản và dấu vết không sửa được. Các luật vừa thấy đều được kiểm ở máy chủ, có test tự động; giao diện chỉ khoá sẵn để người dùng biết trước. Nhóm xin nhận câu hỏi."

---

## 8. Bản rút 15 phút

Bỏ các bước 1.8, 3.4, 3.5, 3.9, 4.3, 5.3 và 5.5. Phần còn lại chạy theo thứ tự cũ, mất khoảng 15 phút.

Khi bỏ 5.5 thì chỉ phát hành bản `vi` ở bước 5.6. Bước 5.7 bỏ thao tác đổi sang `en`.

---

## 9. Câu hỏi hội đồng hay hỏi

| Câu hỏi                                                  | Trả lời ngắn                                                                                                                                     |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ai cũng gọi API thẳng được thì sao?                 | Mọi luật (vai, cổng, bốn mắt, đóng băng) đều kiểm ở máy chủ. Giao diện chỉ khoá sẵn cho tiện                                     |
| Sơ đồ ghi `ApproveGate1Command`, sao code không có? | Tên trong sơ đồ là tên khái niệm. Code gộp bước sang sản xuất vào lệnh *Bắt đầu sản xuất* (`StartChapterProductionCommand`) |
| Sao không tính chồng lấn ≥ 15% để khoanh lỗi?      | Spec đã bỏ (Q35). Editor chọn khung trực tiếp, chính xác hơn tính hình học                                                              |
| Lịch sử có thật sự không sửa được?               | Các bảng lịch sử bị chặn sửa và xoá ở tầng lưu trữ, có test `AppendOnlyHistoryGuardTests`                                           |
| Có dùng Event Store cho cả hệ thống không?           | Chỉ phần tử canvas của trang dùng Marten. Phần còn lại dùng EF, chặn sửa và xoá khi lưu                                               |
| Watermark có in vào ảnh không?                         | Chưa. Hiện là lớp phủ trên trình duyệt; đây là hạn chế đã biết                                                                      |
| Ví có phải sổ cái chỉ thêm?                         | Số dư được cập nhật trực tiếp. Lịch sử nằm ở bảng giao dịch, và bảng này không sửa được                                      |
| Artist có phản đối yêu cầu sửa được không?      | Chưa có nút; hiện chỉ Letterer có. Đã ghi vào danh sách việc sau buổi demo                                                              |
| Chọn ngôn ngữ phát hành ở đâu?                     | Hiện mọi Series phát hành vi, en và ja. Màn chọn ngôn ngữ là việc sau buổi demo                                                         |

---

## 10. Không nói

- "Watermark in vào ảnh" và "link xem thử chỉ người nhận mở được".
- "Marten Event Store cho toàn hệ thống" và "chuỗi mã băm cho mọi sự kiện". Mã băm sự kiện chỉ có ở revision Bible; bản chụp chương có `ManifestHash`.
- "Bàn giao tự đóng gói PDF hoặc CBZ". Xuất file là chức năng riêng.
- "Duyệt ấn bản dịch tự dựng ảnh trang tiếng Anh".
- "Ví là sổ cái chỉ thêm".
- "AI tự vẽ tranh". Tạo ảnh bằng AI đã bị loại khỏi phạm vi và giao diện đã ẩn.

---

## 11. Phân công

Nhóm tự điền trước buổi tập.

| Luồng         | Người A (trình bày) | Người B (vai phụ) |
| -------------- | ----------------------- | -------------------- |
| Mở đầu, CF1 |                         |                      |
| CF2            |                         |                      |
| CF3            |                         |                      |
| CF4            |                         |                      |
| CF5, kết      |                         |                      |
