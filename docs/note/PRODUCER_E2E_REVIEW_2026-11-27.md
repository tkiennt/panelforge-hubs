# Rà soát E2E Producer Workspace — 2026-11-27

- **Phạm vi:** 6 màn Producer trên `THBMinh` `f2611512` (sau khi đã gộp redesign và `dev`).
- **Môi trường:** FE `localhost:3000` · BE `localhost:5044` · tài khoản seed `producer@panelforge.com`.
- **Dữ liệu thử:**
  - E2E Kiếm Sĩ Bóng Đêm: Ch.2 `InProduction`, Ch.1 `HandedOffAndPublished`.
  - Naruto Main: Ch.1 `PreProduction`.
  - Mặc Kiếm Lục: Ch.1 đã phát hành nhưng không có công việc nào.
- **Độ rộng đã thử:** 1440px và 1024px. Có thử chuyển VI → EN.

Mức ưu tiên: **P1** là hỏng chức năng hoặc sai số liệu · **P2** là lệch đặc tả hoặc gây khó dùng · **P3** là chỉnh chi tiết.

## Đã đạt
- Không có trang nào bị tràn ngang toàn trang, ở cả 1440px và 1024px.
- Lỗi cột hẹp ở hồ sơ Series Bible đã hết: hai khối "Xuất hiện trong kịch bản" và "Phiên bản & Nhật ký" mỗi khối rộng 533px.
- Kịch bản không còn lặp tên nhân vật (`KAITO: KAITO:`).
- Task Grid:
  - Có vùng cuộn riêng; ô không chứa ảnh.
  - Mở Drawer chi tiết thì chiều cao các hàng vẫn giữ nguyên (139/220/194px).
  - Drawer → "Xem lại" mở trình xem ảnh có zoom, toàn màn hình, chuyển ảnh. Bấm Esc đóng trình xem nhưng vẫn giữ Drawer.
- Điều kiện sản xuất hiện nổi bật khi chương ở Tiền sản xuất, và thu gọn khi chương đã vào sản xuất.

## P1 — Hỏng chức năng hoặc sai số liệu
1. **Series Bible — nút thao tác nằm ngoài màn hình.**
   - Ở 1024px: "Bàn làm việc", "Góp ý", "Thay thế bản khoá" nằm ngoài khung nhìn 76, 161 và 331px, không bấm được.
   - Ở 1440px: "Thay thế bản khoá" vẫn tràn 54px.
   - Vị trí: hàng header chi tiết trong `SeriesBibleView.tsx`, class `flex flex-col md:flex-row md:items-center justify-between gap-4 pb-5 …`. Cần cho xuống dòng (`flex-wrap`) hoặc gom các thao tác phụ vào menu.
2. **Tổng quan — "Việc cần xử lý" bỏ sót việc.**
   - Ch.2 có `Cần sửa: 1`, và khoảng 4 công việc chưa giao (2 đã duyệt + 2 đang làm + 1 cần sửa, trên tổng 9).
   - Vậy mà khối này hiện "Không có việc cần xử lý ngay". Cùng lúc, dải tóm tắt ở Bảng sản xuất lại báo "1 cần sửa".
   - Đặc tả §6E yêu cầu liệt kê việc chưa giao, chờ duyệt, quá hạn, cần sửa.
3. **Kiểm duyệt & Bàn giao — tự đổi sang chương khác.**
   - Đang ở Ch.2 (URL có `chapterId` của Ch.2) mà vào màn này thì bị chuyển sang Ch.1, không có thông báo.
   - Bộ chọn chương chỉ liệt kê những chương đã sẵn sàng.
   - Cần giữ đúng Ch.2 và hiện trạng thái "chưa đủ điều kiện" kèm lý do (đặc tả §9).
4. **Tổng quan — vẫn hiện `0/0 (0%)`.**
   - Gặp ở chương không có công việc (Mặc Kiếm Lục Ch.1): "Công việc / Trang / Khung tranh 0/0 (0%)", "0/0 bắt buộc".
   - Đặc tả §12 không cho hiện `0/0`; cần trạng thái riêng kiểu "Chưa có công việc" hay "Không có tài liệu bắt buộc".
5. **Tổng quan — cảnh báo sai ngữ cảnh.**
   - Chương đã "Đã bàn giao & phát hành" mà vẫn có cảnh báo "Kịch bản đang được mở khóa trong khi chương **đang sản xuất**".
   - Cùng chương đó, kịch bản còn là "Bản nháp / Chưa lưu", Cảnh = 0. Cần kiểm tra lại dữ liệu seed và điều kiện sinh cảnh báo này.
6. **Hai số liệu tổng công việc mâu thuẫn.**
   - Tab Ê-kíp ghi "Nhiệm vụ hoàn tất 7/14 (50%)", trong khi Tổng quan ghi "Công việc đã duyệt 2/9" cho cùng Ch.2.
   - Phải dùng chung một định nghĩa, hoặc ghi rõ phạm vi của từng số (đặc tả §12).

## P2 — Lệch đặc tả hoặc gây khó dùng
7. **Ô Task Grid chưa gọn.**
   - Hàng cao 139–220px (mục tiêu 72–96px). Mỗi ô có 3–4 nút xếp dọc ("Đổi người", "Bỏ gán", "Mở lại").
   - Nên gom các thao tác này vào menu ⋯ hoặc chuyển vào Drawer (đặc tả §8.2).
8. **Danh sách Lô mặc định đang mở.**
   - 9 lô hiện thành 9 dòng phía trên lưới. Ở 1024px, lưới bị đẩy xuống dưới màn hình đầu.
   - Nên mặc định thu gọn (`lotsExpanded` khởi tạo bằng `false`) và hiện tóm tắt một dòng.
9. **Hai nút cam cạnh nhau** ở header lưới: "Giao tự động" và "Sinh / Đồng bộ ô việc". Mỗi khung nhìn chỉ nên có một nút chính.
10. **Drawer chi tiết công việc còn thiếu:**
    - không có ảnh xem trước của bài nộp mới nhất;
    - không có nút duyệt / mở lại / giao lại (các nút này vẫn nằm trong ô).
    - Đặc tả §8.3.
11. **Chữ tiếng Việt còn sót khi chọn EN** (code có sẵn từ trước, không do redesign):
    - Stepper vòng đời "Bản thảo, Sẵn sàng SX…" và CTA "Mở Bảng sản xuất": `useChapterProductionHub.ts:120+`.
    - Tab "Bảng sản xuất / Ê-kíp & Tải việc": `WorkspaceView.tsx:427,446`.
    - "Biên kịch:" và chú thích màu "Đã chốt artwork / Chưa có artwork / Chưa định nghĩa": `SubmittedScriptPane.tsx:171+`.
    - "Duyệt: …" dùng `toLocaleDateString()` nên ra dạng Mỹ `11/25/2026` ngay cả khi chọn VI: `SeriesBibleView.tsx:2053`.
    - "Nhân vật: 3/3", "[Mặc định]".
12. **Thuật ngữ chưa thống nhất.**
    - Cùng một trạng thái có 4 cách gọi: "Đã khóa Canon", "Đã khoá Canon", "Đã khóa chuẩn", "Đã chốt thiết kế".
    - "Thực thể" (nên là "Tài liệu tham chiếu"); "PANEL 1" (nên là "Khung tranh"); "ô việc" (nên là "công việc").
    - "BẢNG PHÂN BỔ NHÂN SỰ **CHAPTER** 2" lẫn tiếng Anh.
    - "Chế độ chỉ đọc (Read-only Script Viewer)" còn ngoặc tiếng Anh.
    - "CANON HUB", "Tankōbon".
    - Header "Tiền kỳ (viết kịch bản)" trong khi sidebar ghi "Tiền sản xuất".
13. **Series Bible — thông tin nhân vật bị chia thành ô riêng.**
    - Màn thư viện tách "Độ tuổi, Chiều cao & Cân nặng, Thể trạng, Màu tóc, Mắt, Vết sẹo", đa số là "—".
    - Đặc tả §10.3 cấm việc này. Nên hiện ghi chú gốc như modal Bàn làm việc đang làm.
14. **Hiện mã kỹ thuật cho người dùng:**
    - Mã thực thể `E4CE28DD` trên thẻ và trong chi tiết Bible.
    - Hash `#6014d06` ở header kịch bản; `SHA-256 …` ở tab Kiểm tra.
    - "Luật bằng code, không dùng AI".
15. **Tab "Thay đổi" vẫn là diff kiểu Git** (`@@ −0,0 +1,18 @@`). Mặc định đang so với bản trống dù đã có v1–v6. Đặc tả §7.3.
16. **Panel phải ở Tiền sản xuất chưa đổi tab.** Vẫn là "Thực thể / Góp ý / Thay đổi / Kiểm tra", chưa theo đặc tả "Tài liệu tham chiếu / Góp ý / Phiên bản".
17. **Kiểm duyệt & Bàn giao còn thiếu:**
    - chưa có danh sách trang kèm ảnh thu nhỏ;
    - nhãn trạng thái lệch nhau ("Đã bàn giao & phát hành" ở header, "Đã phát hành" trong bảng);
    - còn chữ viết tắt "Bảng SX".
    - Thông báo nói "đã xuất PDF/JPG cho Ch.1", nhưng mục "Bản xuất của chương" lại hiện 0.
18. **Doanh thu chỉ có bộ lọc trạng thái**, chưa có khoảng thời gian / chương / ngôn ngữ. Cột lượt xem hiện `0 (0)`, không rõ số trong ngoặc là gì.
19. **Hoạt động gần đây trống** dù Ch.2 đã có 2 công việc được duyệt và nhiều lần nộp. API hiện chỉ trả hoạt động kiểm duyệt/bàn giao (đặc tả §6F).
20. **Sidebar chưa có ảnh bìa** của bộ truyện đang mở (đặc tả §5).

## P3 — Chỉnh chi tiết
21. Font monospace vẫn dùng cho chữ nghiệp vụ: "Chưa lưu", "Chưa chốt", `0/0 (0%)`, email ở tab Ê-kíp, "(0/1)" trong lô.
22. Ở Tổng quan, ô công đoạn "Review" bị rớt một mình xuống hàng thứ hai (lưới 4 cột, 5 công đoạn).
23. Ở 1024px, header chương bị cắt tên ("Chương…") và tách thành 3 dòng.
24. Tên công đoạn hiện tiếng Anh trong giao diện VI (Pencil, Ink, Color, Letter, Review). Đây là tên do người dùng cấu hình pipeline; cần quyết định có dịch khi hiển thị hay không.
25. Khối "Tóm tắt kịch bản" có 7 ô viền trắng nằm trong một thẻ trắng (thẻ lồng thẻ, DESIGN_RULES §3.1).
26. Nền mờ của trình xem ảnh chưa đủ tối, vẫn thấy chữ của Drawer phía sau.
