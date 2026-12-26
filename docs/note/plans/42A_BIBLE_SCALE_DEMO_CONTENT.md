# 42A — Nội dung demo "Bible lớn không chặn sản xuất" (D1a)

> Trạng thái: **D1a xong phần nội dung, chưa có ảnh, chưa code seeder.** Lập 2026-12-26.
> Nguồn quyết định: [42_BIBLE_SCALE_COLLAB_CHECK.md](42_BIBLE_SCALE_COLLAB_CHECK.md) §6.1 và §8 (BSC-1..6).
> Người dùng file này: D1b (seeder). Seeder chép các bảng dưới thành bản ghi giống `DemoWriterStorySeeder.cs` (`BibleDef`, `ChapterDef`, `Line`), nhưng phải chạy qua lệnh thật như §5.

---

## 1. Bộ truyện

| Trường | Giá trị |
|---|---|
| Tên | **Cổng Muối** |
| Thể loại | Phiêu lưu, bí ẩn |
| Tóm tắt | Hạ Vân đưa thư ở một thành cảng làm muối. Cô giữ một lá thư nhoè tên người nhận, và lần theo nó vào những nơi thành phố không muốn ai biết. |
| Không gian | Studio (không phải không gian cá nhân), vì Gate 1 chỉ chạy ở Studio |
| Hướng đọc | Trái sang phải |
| Chương | 3: Ch.01 `InProduction`, Ch.02 và Ch.03 `InReview` |

Tên và nội dung là bản gốc, viết cho demo này.

---

## 2. Mười bốn mục Bible

Mọi mục do Writer tạo bằng lệnh tạo mục thường (`IsStub = false`, đã có mô tả). Không mục nào gắn Quần chúng lúc seed. Mỗi mục có một thời kỳ "Mặc định".

| # | Tên (khớp đúng tên người nói) | Thể loại | Tuổi | Mô tả | Ghi chú | Chương dùng | Trạng thái lúc bắt đầu demo |
|---|---|---|---|---|---|---|---|
| 1 | Hạ Vân | Nhân vật | 17 | Cô đưa thư của thành. Tóc buộc thấp, áo khoác vải bạt màu cát, túi thư da đeo chéo. Đi nhanh, nói thẳng. | Nhân vật chính | Ch.01, Ch.02 | `CanonLocked` |
| 2 | Ông Tư Bến | Nhân vật | 68 | Ông lão giữ bến. Lưng còng, râu bạc, đội nón lá rách vành, luôn cầm sổ ghi thuyền ra vào. | Biết nhiều chuyện cũ của thành | Ch.01, Ch.03 | `CanonLocked` |
| 3 | Lục Trầm | Nhân vật | 34 | Đội trưởng tuần thành. Cao, áo giáp da sẫm, sẹo ngang cằm. Giữ luật nghiêm nhưng không tàn nhẫn. | | Ch.01, Ch.02 | `CanonLocked` |
| 4 | Bến Muối | Bối cảnh | | Cảng phía nam. Cầu tàu gỗ, đống muối trắng chất cao, đèn lồng treo trên cột buồm. Chạng vạng có sương mặn. | | Ch.01 | `CanonLocked` |
| 5 | Lính gác A | Nhân vật | | Lính canh cổng thành, áo giáp da, giáo dài, mũ che nửa mặt. Không có tên riêng. | Mục để demo gắn Quần chúng | Ch.02 | `Draft`, chưa giao vẽ |
| 6 | Kuro | Nhân vật | 15 | Cậu bé tóc đen rối, áo choàng kết lông quạ, chân trần. Hay ngồi trên mái nhà. Nói ít, nhìn lâu. | Mục để demo tải Model Sheet và khoá Canon | Ch.02 | `Draft`, **đã giao Artist** |
| 7 | Bà Lam Khói | Nhân vật | 60 | Bà buôn tin ở chợ ngầm. Khăn quấn đầu màu chàm, tẩu thuốc dài, móng tay nhuộm đen. | Mục X của §6.1 | Ch.03 | `Draft`, chưa giao vẽ |
| 8 | Chợ Ngầm | Bối cảnh | | Chợ đêm dưới chân cây cầu đá cũ. Sạp hàng sát nhau, đèn dầu treo thấp, nước nhỏ giọt từ vòm cầu. | Mục Y của §6.1 | Ch.03 | `Draft`, chưa giao vẽ |
| 9 | Mạc Tề | Nhân vật | 50 | Quan thu muối. Áo gấm xám, ngón tay đeo nhẫn ấn, giọng nhỏ và chậm. | Chưa xuất hiện | — | `Draft` |
| 10 | Tháp Đèn Cũ | Bối cảnh | | Ngọn tháp đèn bỏ hoang ở mũi đá phía đông. Cửa sắt gỉ, cầu thang xoắn sập một nửa. | Chưa xuất hiện | — | `Draft` |
| 11 | Chiếc Chìa Đồng | Đạo cụ | | Chìa khoá đồng dài một gang tay, đầu chìa đúc hình con sóng. | Chưa xuất hiện | — | `Draft` |
| 12 | Ấn muối | Thuật ngữ | | Dấu đóng trên bao muối đã nộp thuế. Bao không có ấn bị coi là muối lậu. | | — | Mục chữ, không cần khoá |
| 13 | Luật giới nghiêm | Quy tắc | | Sau tiếng chuông thứ ba, không ai được ra bến hay qua cổng thành nếu không có lệnh của đội tuần. | | — | Mục chữ, không cần khoá |
| 14 | Đêm sóng mặn | Sự kiện | | Mười năm trước, một đợt sóng mặn tràn qua bến phía nam. Sổ hộ tịch của cả khu bị cuốn mất. | Gốc của chuyện "người không tên" | — | Mục chữ, không cần khoá |

Đếm: 4 mục Ch.01, 2 mục mới ở Ch.02 (#5, #6), 2 mục mới ở Ch.03 (#7, #8), 6 mục không chương nào dùng (#9–#14: 3 mục có hình, 3 mục chữ). Tổng 14.

**Các mục chữ được nhắc trong lời thoại nhưng không gắn liên kết** (ví dụ "giới nghiêm" ở Ch.02). Như vậy chúng không thành binding, và Ch.02 giữ đúng 4 mục. Seeder chỉ tạo liên kết dòng–mục đúng ở các dòng có cột "Liên kết" bên dưới.

---

## 3. Kịch bản

Ký hiệu loại dòng theo `ScriptLineKind`: **A** Action, **D** Dialogue, **T** Thought. Người nói phải trùng tên mục ở §2, vì `SpeakerResolver` khớp tên đã chuẩn hoá để sinh binding.

### 3.1. Ch.01 — Thư gửi lúc nước ròng (2 trang, 6 Panel)

| Trang | Panel | Loại | Người nói | Nội dung | Liên kết |
|---|---|---|---|---|---|
| 1 | 1 | A | | Bến Muối lúc chạng vạng. Thuyền muối cập bến, người khuân vác xếp hàng dọc cầu tàu. | "Bến Muối" → #4 |
| 1 | 2 | D | Ông Tư Bến | Con bé đưa thư lại tới trễ. | |
| 1 | 3 | D | Hạ Vân | Nước ròng sớm, cháu phải chạy vòng qua bãi đá. | |
| 2 | 1 | A | | Đội tuần đi dọc cầu tàu, đèn lồng lắc theo bước chân. | |
| 2 | 1 | D | Lục Trầm | Sau tiếng chuông thứ ba, không ai được ra bến. | |
| 2 | 2 | D | Hạ Vân | Còn một lá thư chưa có người nhận. | |
| 2 | 3 | T | Hạ Vân | Tên người nhận bị nước muối làm nhoè mất rồi. | |

Binding sinh ra: Hạ Vân, Ông Tư Bến, Lục Trầm (người nói), Bến Muối (liên kết). Đủ 4.

### 3.2. Ch.02 — Người nhận không tên (2 trang, 6 Panel)

| Trang | Panel | Loại | Người nói | Nội dung | Liên kết |
|---|---|---|---|---|---|
| 1 | 1 | A | | Cổng thành về đêm. Hai lính gác bắt chéo giáo chặn lối. | |
| 1 | 1 | D | Lính gác A | Giới nghiêm rồi. Quay về. | |
| 1 | 2 | D | Hạ Vân | Tôi có thư cho một người ở trong thành. | |
| 1 | 3 | D | Lục Trầm | Để con bé qua. Có chuyện gì tôi chịu. | |
| 2 | 1 | A | | Trên mái nhà gần cổng, một cậu bé khoác áo lông quạ ngồi nhìn xuống. | |
| 2 | 2 | D | Kuro | Lá thư đó là của tôi. | |
| 2 | 3 | D | Hạ Vân | Trên phong bì không có tên cậu. | |
| 2 | 3 | D | Kuro | Vì ở thành này, tôi chưa từng có tên. | |

Binding sinh ra: Hạ Vân và Lục Trầm (kế thừa bản khoá của Ch.01), Lính gác A, Kuro. Đủ 4. Ch.02 không nhắc Bến Muối hay Ông Tư Bến.

### 3.3. Ch.03 — Chợ dưới chân cầu (1 trang, 3 Panel)

| Trang | Panel | Loại | Người nói | Nội dung | Liên kết |
|---|---|---|---|---|---|
| 1 | 1 | A | | Chợ Ngầm dưới chân cây cầu đá cũ. Đèn dầu treo thấp, nước nhỏ giọt từ vòm cầu. | "Chợ Ngầm" → #8 |
| 1 | 2 | D | Ông Tư Bến | Hỏi Bà Lam Khói. Bà ấy nhớ mọi cái tên đã mất. | |
| 1 | 3 | D | Bà Lam Khói | Tên thì có giá. Cô trả bằng gì? | |

Binding sinh ra: Ông Tư Bến (kế thừa Ch.01), Bà Lam Khói, Chợ Ngầm. Ch.03 nằm tầng Chờ Bible vì #7 và #8 chưa khoá.

---

## 4. Tài khoản

Dùng 4 tài khoản riêng cho demo, không dùng lại `producer@`, `artist@`… của dev seed. Làm vậy để hàng đợi Artist và Kho của Producer không lẫn dữ liệu Series khác.

| Vai | Email đề xuất | Việc giữ ở Series (sau plan 41) |
|---|---|---|
| Producer | `bsc-producer@panelforge.com` | Vai Producer cấp Studio |
| Writer | `bsc-writer@panelforge.com` | Khe `Script` |
| Artist | `bsc-artist@panelforge.com` | Khe `Artwork`. Được giao vẽ Kuro |
| Editor | `bsc-editor@panelforge.com` | Khe `Review`. Khoá Canon |

Mật khẩu lấy theo cấu hình seed hiện có, không ghi vào tài liệu. Artist và Editor là hai người khác nhau (BR-06, SWS-D4).

---

## 5. Thứ tự seeder phải chạy (cho D1b)

Mỗi bước gọi lệnh thật của Application, không ghi thẳng bảng. Có vậy binding, chuỗi kế thừa và manifest gửi duyệt mới khớp nhau.

1. Tạo Studio và 4 tài khoản. Producer tạo Series *Cổng Muối*. Gán Writer, Artist, Editor vào Series (khe việc nếu M1 plan 41 đã có, không thì `series_members`, theo mốc cắt ở báo cáo 42 §8.1).
2. Writer tạo 14 mục ở §2.
3. Writer lưu kịch bản Ch.01 (trang, Panel, dòng, liên kết ở §3.1) rồi gửi duyệt.
4. Artist nộp concept cho #1–#4 (ảnh ở §6). Editor `ConfirmCanon` từng mục.
5. Producer chạy Gate 1 cho Ch.01. Ch.01 thành `InProduction`.
6. Writer lưu và gửi duyệt Ch.02 (§3.2), rồi Ch.03 (§3.3). Gửi duyệt sau khi Ch.01 đã khoá, để hai chương kế thừa bản đã khoá.
7. Editor giao vẽ Kuro (#6) cho Artist, hạn 3 ngày sau ngày seed.

---

## 6. `demo-assets/`

Đặt ở `_data/demo-assets/bible-scale/` (thư mục local, giống `_data/comics/`, không commit).

**Luật chung cho mọi ảnh:**
- Ảnh gốc, vẽ riêng cho demo. Không dùng hay phỏng theo nhân vật, bối cảnh có bản quyền. Không tải ảnh từ mạng.
- PNG hoặc JPEG, tối đa 25 MB và 100 megapixel (`AssetRules.cs:9, 42`). Đề nghị 2048 × 1448 px, nền trắng hoặc xám nhạt.
- Mỗi ảnh ghi tên mục ở góc trên trái, để khán giả đọc được khi chiếu.
- **Chưa có file nào.** Bảng dưới là yêu cầu cho người vẽ.

| File | Mục | Ai dùng, khi nào | Yêu cầu nội dung |
|---|---|---|---|
| `ha-van.png` | #1 Hạ Vân | Seeder bước 4 (nộp concept để khoá) | Model Sheet 3 góc: chính diện, nghiêng, sau lưng. Tóc buộc thấp, áo khoác vải bạt màu cát, túi thư da đeo chéo. Ô màu: cát, nâu da, chàm. Nếu chưa có người vẽ, seeder tự vẽ ảnh giả như `DemoComicSeeder.RenderPng` |
| `ong-tu-ben.png` | #2 Ông Tư Bến | Seeder bước 4 | 2 góc: chính diện, nghiêng. Lưng còng, râu bạc, nón lá rách vành, cầm sổ. Được dùng ảnh giả |
| `luc-tram.png` | #3 Lục Trầm | Seeder bước 4 | 2 góc: chính diện, nghiêng. Giáp da sẫm, sẹo ngang cằm. Được dùng ảnh giả |
| `ben-muoi.png` | #4 Bến Muối | Seeder bước 4 | Một tranh bối cảnh ngang: cầu tàu gỗ, đống muối trắng, đèn lồng trên cột buồm, sương lúc chạng vạng. Được dùng ảnh giả |
| `kuro.png` | #6 Kuro | **Artist tải lên lúc demo** (bước 3 của lời dẫn) | **Bắt buộc là ảnh vẽ thật, không dùng ảnh giả.** Model Sheet đủ: chính diện, nghiêng, sau lưng, 2 biểu cảm (im lặng, hơi cười). Tóc đen rối, áo choàng kết lông quạ, chân trần, dáng gầy 15 tuổi. Ô màu: đen, xám tro, da nâu nhạt. Ghi chú chiều cao so với Hạ Vân (thấp hơn nửa đầu) |

Bốn ảnh đầu chỉ cần để đủ điều kiện khoá. Ảnh Kuro là ảnh duy nhất khán giả nhìn rõ.

## 7. Trạng thái phải kiểm sau khi seed

| Chỗ xem | Phải thấy |
|---|---|
| Kho kịch bản (Producer) | Ch.02 và Ch.03 ở tầng **Chờ Bible**. Ch.01 không còn trong Kho (đã `Frozen`) |
| Gate 1 của Ch.02 | Nút *Bắt đầu sản xuất* tắt. Đúng 2 mục vướng: Lính gác A, Kuro |
| Hàng đợi Artist, trước khi gắn Quần chúng | Kuro, Lính gác A `Chặn Ch.02` → Bà Lam Khói, Chợ Ngầm `Chặn Ch.03` → Mạc Tề, Tháp Đèn Cũ, Chiếc Chìa Đồng không badge. Mục chữ #12–#14 không có trong hàng đợi |
| Bảng thời kỳ Ch.02 | Hạ Vân, Lục Trầm ghi "kế thừa từ chương 1" |
| Bảng thời kỳ Ch.03 | Ông Tư Bến ghi "kế thừa từ chương 1" |

Badge và thứ tự hàng đợi chỉ đúng sau khi xong D4 và D5.

---

## 8. Lời dẫn demo (khoảng 80 giây)

| # | Màn (tài khoản) | Thao tác | Lời dẫn |
|---|---|---|---|
| 1 | Kho kịch bản → Ch.02 (Producer) | Mở Ch.02 | "Bộ này có 14 mục Bible. Chương 2 chỉ dùng 4, và hệ thống chỉ chặn đúng 2 mục còn thiếu. Mười mục kia không liên quan tới chương này." |
| 2 | Series Bible (Writer) | Mở Lính gác A, bật *Quần chúng* | "Lính gác không cần thiết kế riêng. Chỉ tác giả được đánh dấu Quần chúng, để Studio không tự ý bỏ qua nhân vật của tác giả." |
| 3 | Hàng đợi vẽ (Artist) | Chỉ vào Kuro `Chặn Ch.02` đứng đầu, tải `kuro.png` | "Hàng đợi xếp theo chương đang bị chặn. Artist làm Kuro trước, các mục của chương 3 để sau." |
| 4 | Series Bible (Editor) | Duyệt, khoá Canon Kuro | "Editor khoá bản thiết kế. Người vẽ không tự khoá bản của mình." |
| 5 | Gate 1 Ch.02 (Producer) | Tải lại, đọc dòng tóm tắt, bấm *Bắt đầu sản xuất* | "Bốn mục: hai kế thừa từ chương 1, một quần chúng, một vừa khoá. Chương 2 vào sản xuất mà không cần vẽ hết cả Bible." |
