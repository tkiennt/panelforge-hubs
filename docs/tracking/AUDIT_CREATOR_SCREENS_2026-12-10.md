# Audit màn vai sáng tác (Writer · Artist · Letterer) — 2026-12-10

Cách làm: đăng nhập tài khoản seed `writer@`, `artist@`, `letterer@` trên `localhost:3000` (nhánh `trungkien` sau merge 9279b8a1), 1440 px, đi qua từng mục sidebar và mở bàn làm việc từ `/my-work`.
Mức: **P1** sai dữ liệu / chặn việc · **P2** gây hiểu nhầm, lặp · **P3** thẩm mỹ, nhất quán.

## A. Chung cho cả 3 vai

| # | Mức | Màn | Vấn đề | Đề xuất |
|---|---|---|---|---|
| A1 | P2 | `/workspaces` (Tất cả studio) | Lặp `/my-work`: khối "Việc của bạn" 6 dòng + "Studio đang có việc" + chip "12 việc chờ" xuất hiện 3 lần + nút "Việc của tôi". Nút ở dòng kịch bản ghi "Mở studio" thay vì mở kịch bản. | Bỏ khối việc và chip lặp; trang chỉ để chọn studio. Nút "Việc của tôi" ở tiêu đề là đủ. |
| A2 | P2 | Đăng nhập | Writer/Artist vào `/workspaces`, Letterer vào `/my-work` (do `redirect`). Cùng loại vai, điểm vào khác nhau. | Thống nhất: vai sáng tác vào `/my-work`. |
| A3 | P2 | `/my-work` | Tiêu đề "N việc cần bạn" không khớp tổng: Artist 13 so với 24, Letterer 10 so với 13; Artist 24 − 12 chờ = 12 chứ không phải 13. | Bỏ số ở tiêu đề hoặc lấy đúng `Cần sửa + Đang làm + Sẵn sàng` của dải. |
| A4 | P2 | Lịch (`/schedule`) | Khối "Hạn của tôi" lặp lại đúng các thẻ việc của `/my-work` và Tổng quan series (lần thứ 3). Mỗi thẻ còn chip vai "Biên kịch" thừa khi đã lọc 1 series. | Lịch chỉ giữ Gantt; việc của tôi tô đậm trên thanh Gantt. |
| A5 | P2 | Bảng việc (`/series/:id/work`) | Tên cột công đoạn bằng tiếng Anh (Pencil, Ink, Color, Letter, Translate) trong khi chỗ khác ghi "Phác thảo, Đi nét…". Làn "Đang làm 9" chứa thẻ trạng thái "Đã giao" (chưa bắt đầu). Tên người bị cắt "Chl…", ngày dạng "10-12" khác "15/12/2026" ở mọi nơi. Writer không có cột Kịch bản nên không thấy việc của mình trên bảng. | Dùng `workStageLabel`; làn theo trạng thái thật; định dạng ngày chung; thêm cột Kịch bản. |
| A6 | P3 | Bàn làm việc | 3 kiểu đầu trang khác nhau: Writer `‹ Ch.3 › [Chương 3: …▾]`, Artist `‹ Ch.7 › [Chương 7 ▾]` + rail icon không nhãn, Letterer `← Thoát bàn chữ · Dragonball › [Ch.9 ▾]` và giữ nguyên sidebar đầy đủ. | Một khung bàn làm việc chung: nút thoát + breadcrumb + 1 bộ chọn chương; cùng cách thu gọn sidebar. |
| A7 | P3 | Nhiều màn | Tên chương lặp: "Chương 3 · Chương 3: Hải Trình Grand Line" (Sản xuất chương), breadcrumb + select + tiêu đề cùng ghi chương. | Ghép số + tên một lần (`chapterLabel`), bỏ tiền tố khi tên đã có "Chương N". |

## B. Writer

| # | Mức | Màn | Vấn đề | Đề xuất |
|---|---|---|---|---|
| W1 | **P1** | Sản xuất chương · Ch.3 | Kịch bản ghi **"Đã khoá"** trong khi `/my-work` ghi "Đang làm · Làm tiếp" và trình soạn ghi "Đang viết". Ba trạng thái cho cùng một việc. | Kiểm tra nguồn trạng thái (lot script vs chapter script lock); một nguồn duy nhất. |
| W2 | **P1** | Tổng quan series · Các chương | Ch.3/Ch.4 có việc của bạn (đang trong "Tới lượt bạn") nhưng cột Đang chờ ghi "Chưa có việc đang chờ"; chỉ Ch.90 ghi "Tới lượt bạn". Ch.1 "Kịch bản cần viết" nhưng đang "Chờ Phác thảo · Chloe". | Sửa `buildChapterQueue` dùng cùng `todoState` với danh sách việc. |
| W3 | P2 | Tổng quan series | Bảng "Các chương" lặp lại các việc đã có ở "Tới lượt bạn" ngay trên. Tab "Cần chú ý 5 / Tất cả 5" bằng nhau nên vô nghĩa. Cột thao tác là chữ trơn với 3 động từ khác nhau (Viết kịch bản / Xem tiến độ / Mở chương). | Bảng chỉ còn tiến độ chương (không lặp việc); ẩn tab khi 2 số bằng nhau; một nút "Mở chương". |
| W4 | P2 | Tổng quan series · Tiến độ công đoạn | Thanh Bible tô cam nửa, Phác thảo tô xanh gần hết nhưng đều ghi **0%** (% = đã xong). Đọc như lỗi. | Ghi "0% xong" hoặc hiện số ô theo từng màu. |
| W5 | P2 | Sidebar "Kịch bản" | Bấm vào mở `production?tab=script` của **Ch.1** (không phải chương đang làm), và mục sáng là "Sản xuất chương" chứ không phải "Kịch bản". Có 2 lối vào kịch bản (tab "Viết kịch bản" và tab "Kịch bản") gây rối. | Mục "Kịch bản" nhớ chương gần nhất và tự sáng; gộp 2 tab thành 1 (đọc/sửa theo quyền). |
| W6 | P3 | Trình soạn kịch bản | Nút tròn "+" nổi góc phải không có nhãn nhìn thấy (chỉ `aria-label`). Dòng phím tắt chen giữa trang giấy. | Đưa thao tác vào thanh công cụ; phím tắt vào tooltip/menu "?". |
| W7 | P3 | `/my-work` Writer | 9/12 việc "Chưa có hạn" hiện "–" ở cột hạn. | Ghi "Chưa có hạn" như `/workspaces` (dữ liệu seed thiếu hạn: thuộc TASK-77.10). |

## C. Artist

| # | Mức | Màn | Vấn đề | Đề xuất |
|---|---|---|---|---|
| R1 | **P1** | Bàn vẽ · Dragonball Ch.7 tr.1 | Nút nộp bị khoá "Còn khung chưa có ảnh" trong khi bảng Khung ghi **"6/6 khung có ảnh"**. Trên trang khung 3 trống nhưng ô thumbnail 3 có ảnh; thumbnail 4 trống nhưng trang có ảnh khung 4. | Kiểm tra ánh xạ ảnh ↔ khung (thứ tự đọc vs số khung) và điều kiện khoá nộp. |
| R2 | P2 | Bàn vẽ | Huy hiệu "6≠2" dưới trang 1 không có chú thích. | Thêm tooltip/nhãn ("6 khung, kịch bản 2 khung") hoặc bỏ. |
| R3 | P2 | Bàn vẽ | Thanh công đoạn chỉ có Phác thảo → Đi nét → Lên màu, nhưng `/my-work` giao cho Artist cả **Đặt chữ** của chương này. | Đã ghi ở TASK-77.4: thêm Đặt chữ vào khung chương của Artist. |
| R4 | P3 | Bàn vẽ | Hai cột rail (icon không nhãn + rail có nhãn). Hạn 09/12 đã quá nhưng đầu trang không tô đỏ. | Một rail có nhãn; hạn quá tô `rose`. |
| R5 | P3 | `/my-work` Artist | Thêm hàng tab "Tất cả / Series Bible / Sản xuất chương" phía trên dải trạng thái: hai tầng lọc. | Gộp thành bộ lọc loại việc trong khối danh sách. |

## D. Letterer

| # | Mức | Màn | Vấn đề | Đề xuất |
|---|---|---|---|---|
| L1 | P2 | Bàn chữ | Quá nhiều nút cam đặc cùng lúc: "Khung truyện" (bật/tắt), "Tạo lớp chữ tự động", 3 nút "Đặt", nút nộp. Mắt không biết bấm gì trước. | Chỉ nút nộp là primary; "Đặt" dùng secondary; nút bật/tắt dùng SegTabs. |
| L2 | P2 | Bàn dịch | Số câu không thống nhất: "Chương 1/19 câu", trang 1 "1/16 câu", danh sách "Tất cả (16) · Chưa dịch (15)". Nhãn "K1…K10" trong danh sách nhưng trên trang là 1…16, thứ tự số trên trang nhảy (7, 8, 12, 13 ở hàng đầu). | Ghi rõ phạm vi (trang/chương); dùng cùng số thứ tự đọc ở trang và danh sách. |
| L3 | P3 | Bàn dịch | Nút "Thoát bàn chữ" vẫn ghi "bàn chữ" khi đang dịch; "Dịch cả chương" là chữ trơn, "Dịch cả trang" là nút. Thanh công cụ phải là 7 icon không nhãn. | Nhãn theo chế độ; 2 hành động dịch cùng kiểu; tooltip/nhãn cho icon. |
| L4 | P3 | Bàn chữ/dịch | Cột danh sách trang rộng ~190 px cho 1–3 trang; mỗi trang lặp chip "Của bạn". | Thu hẹp, bỏ chip khi mọi trang đều của bạn. |

## E. Đã đúng (không cần sửa)

- `/my-work`: dải 4 trạng thái cộng đúng tổng, thẻ chương nhiều công đoạn, nhãn "Làm trước", việc đang chờ chỉ có "Xem".
- Tổng quan studio vai sáng tác: không còn lặp `/my-work`.
- Không màn nào tràn ngang ở 1440 px.

## Ghi chú

- Khi kiểm bàn chữ của Letterer, bấm "Bắt đầu" ở Dragonball Ch.9 đã **chuyển việc đó sang Đang làm** trong DB local (Sẵn sàng 1 → 0). Không ảnh hưởng gì ngoài dữ liệu seed.
- Không kiểm ở 375 px trong đợt này; không kiểm Series Bible, Đọc bộ truyện, Nhân sự.
