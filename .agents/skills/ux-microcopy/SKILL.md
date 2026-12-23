---
name: ux-microcopy
description: "Concise UX microcopy for PanelForge web and mobile (vi/en): page and section titles, table headers, buttons, links, status labels, forms, toasts, errors, confirmations, empty states. Use when building, reviewing, or refactoring any UI text or locale string, or when a screen reads verbose, repetitive, or unclear."
allowed-tools: Read Write Edit Glob Grep
---

# UX microcopy ngắn gọn (`ux-microcopy`)

> **Mục tiêu:** chữ trên giao diện ngắn, rõ, nhất quán, và giúp người dùng làm xong việc. Không chữ đệm, không giải thích thừa, không lặp lại điều màn hình đã nói. Áp dụng cho `panelforge-fe/src/locales/{vi,en}/*.json`, chuỗi trong JSX/TSX và chuỗi mobile.

## Phạm vi
Dùng mỗi khi:
- Tạo hoặc sửa view, modal, drawer, card, bảng, form, toast, alert, empty state, nút.
- Thêm hoặc sửa key trong `src/locales/`.
- Rà một màn bị chê "dài dòng", "lặp", "khó hiểu", "tiêu đề rối".

## 1. Bốn tiêu chuẩn
Mọi chuỗi phải đạt cả bốn. Sửa theo đúng thứ tự này:
1. **Có mục đích:** chuỗi giúp người dùng làm việc gì? Không trả lời được thì xoá.
2. **Ngắn:** bỏ mọi từ không có việc. Đưa thông tin quan trọng lên đầu.
3. **Tự nhiên:** đọc to lên nghe như người trong studio nói với nhau, không như máy.
4. **Rõ:** một nghĩa duy nhất, động từ cụ thể, thuật ngữ đúng bảng chuẩn.

## 2. Tiêu đề trang và section
- **Dạng:** cụm danh từ, 2–4 từ, tối đa 30 ký tự. Tiêu đề modal, drawer được tối đa 6 từ, 40 ký tự. Tiếng Việt đếm theo âm tiết nên trần là 6 âm tiết (modal 9).
- **Chỉ viết hoa chữ đầu,** tiếng Anh cũng vậy (sentence case: *"Chapter list"*, không *"Chapter List"*). Danh từ riêng và thuật ngữ sản phẩm vẫn viết hoa: *Series Bible*, *Canon*, tên vai.
- **Không lặp ngữ cảnh đã có.** Màn đã nằm trong một series thì section không ghi lại "trong series". Breadcrumb đã có tên chương thì tiêu đề không ghi lại tên chương.
- **Bỏ tiền tố rỗng:** *"Danh sách …"*, *"Quản lý …"*, *"Thông tin …"*, *"Trang …"*, *"Mục …"*. Ví dụ: *"Danh sách chương"* → *"Các chương"*.
- **Không ghép hai ý bằng "/".** Chọn ý chính, ý còn lại thành dòng phụ hoặc trạng thái. Ví dụ: *"Kịch bản cần viết / nộp"* → *"Kịch bản cần viết"*.
- **Không nhét chú thích vào tiêu đề.** Chú thích như *"chỉ xem, hạn gần trước"* chuyển thành badge, icon sắp xếp hoặc tooltip.
- **Số đếm đặt trong `Badge`,** không viết vào chữ: *"Việc của bạn"* + badge `3`, không *"Việc của bạn (3)"*.
- **Mỗi màn chỉ một tiêu đề cho một khối việc.** Nếu cùng một việc hiện ở hai section, gộp section lại, không đổi tên để che chuyện trùng.
- **Không subtitle giải thích sáo rỗng** (*"Nơi bạn quản lý tất cả …"*). Chỉ thêm subtitle khi nó mang dữ liệu thật: hạn, người phụ trách, trạng thái.

## 3. Nhãn cột bảng
- 1–2 từ, cụm danh từ: *"Chương"*, *"Hạn"*, *"Người làm"*, *"Trạng thái"*.
- Cột chỉ chứa nút thì để header trống hoặc *"Thao tác"*. Không đặt câu như *"Thao tác tiếp theo"*.
- Giá trị trống trong ô ghi *"—"*, không viết câu *"Chưa có hạn"* ở mọi hàng. Nếu thiếu hạn là chuyện cần chú ý thì dùng badge amber *"Chưa hạn"*.

## 4. Nút và link
- **Dạng:** `[Động từ] + [Danh từ]`, 1–3 từ (tiếng Việt tối đa 5 âm tiết), tối đa 18 ký tự: *"Viết kịch bản"*, *"Lưu kịch bản"*, *"Gửi duyệt"*, *"Khoá Canon"*.
- **Nhãn phải nói đúng kết quả.** Nút mở trình soạn ghi *"Viết kịch bản"*. Không ghi chung chung *"Làm tiếp"*, *"Mở"*, *"OK"*, *"Xác nhận"*, *"Submit"*.
- **Cùng một hành động dùng cùng một nhãn trên mọi màn,** lấy từ Sổ nhãn (§12). Đừng để một chỗ ghi *"Viết"*, một chỗ *"Làm tiếp"*, một chỗ khác lại *"Mở trình soạn kịch bản"* cho cùng một việc.
- **Hành động chính là nút** (`Button`/link dạng nút), không phải chữ gạch chân. Link chữ chỉ dùng để điều hướng phụ.
- **Link nêu đích đến:** *"Mở bảng việc"*, *"Xem lịch sử"*. Cấm *"Bấm vào đây"*, *"Xem thêm"* đứng một mình.
- **Nút chỉ có icon** phải có `aria-label` nói hành động: *"Xoá trang 3"*, không chỉ *"Xoá"*.

## 5. Nhãn trạng thái
- Trạng thái là **badge 1–3 từ** với màu ngữ nghĩa theo DESIGN_RULES: *"Tới lượt bạn"*, *"Chờ duyệt"*, *"Cần sửa"*, *"Đã khoá"*. Không viết thành câu.
- Không dựa vào mỗi màu sắc. Badge luôn có chữ, có thể thêm icon Lucide.
- Chỉ gắn badge khi người dùng phải xử lý hoặc cần biết để chọn việc. Trạng thái bình thường (*"Ổn"*, *"Đã khớp"*, *"Hiện tại"*) không cần badge; mã, phiên bản, ngày viết thành chữ phụ. Mỗi dòng tối đa 1 badge trạng thái + 1 số đếm. Không ký hiệu (✓ ⚑), không chữ HOA. Đủ luật: DESIGN_RULES §4.11.
- Tên trạng thái lấy đúng bảng thuật ngữ `panelforge-hub/docs/standards/PanelForge_Ubiquitous_Language_and_State_Glossary.md`. Không tự đặt từ đồng nghĩa: đã gọi *"Tiền sản xuất"* thì không chỗ khác gọi *"Chuẩn bị"*.

## 6. Form
- **Nhãn:** 1–3 từ, cụm danh từ, luôn hiện. Không dùng placeholder thay nhãn.
- **Placeholder:** chỉ ghi ví dụ định dạng (`vd: Chương 1`, `email@domain.com`). Không lặp lại nhãn (*"Nhập tên chương của bạn…"*).
- **Lỗi nhập liệu ngay dưới ô:** `[Trường] + [yêu cầu cụ thể]`: *"Tên chương không được trống"*, *"Hạn phải sau hôm nay"*.

## 7. Toast, lỗi, xác nhận
- **Thành công:** 2–4 từ, thì quá khứ: *"Đã lưu kịch bản"*, *"Đã gửi duyệt"*. Không *"… thành công!"*, không *"Chúc mừng"*.
- **Lỗi hệ thống:** `[Việc gì hỏng]. [Lý do]. [Làm gì tiếp]`, tối đa 1–2 câu, khoảng 80–120 ký tự. Ví dụ: *"Chưa lưu được. Mất kết nối. Thử lại khi có mạng."*
  - Không đổ lỗi cho người dùng (*"Dữ liệu không hợp lệ"*).
  - Không câu rỗng (*"Đã có lỗi xảy ra"*).
  - Không mã kỹ thuật trần (*"Lỗi 409"*).
  - Không để ngõ cụt: luôn có bước tiếp theo.
- **Chặn vì quyền hoặc trạng thái:** nêu lý do và ai làm được. Ví dụ: *"Chương đã khoá. Producer mở lại được."*
- **Hộp xác nhận:**
  - Tiêu đề là câu hỏi cụ thể: *"Xoá 3 trang?"*, không *"Bạn có chắc không?"*.
  - Thân nói hậu quả: *"Không hoàn tác được."*
  - Hai nút ghi hành động: *"Xoá trang"* / *"Giữ lại"*, không *"OK"* / *"Huỷ"*.

## 8. Trạng thái rỗng
- Mặc định gồm **tiêu đề 2–5 từ + một nút hành động chính**, nếu người xem có thể tạo nội dung: **Chưa có nhân vật** + `[Thêm nhân vật]`.
- Chỉ thêm **một dòng phụ** khi lý do trống không hiển nhiên: *"Chờ Writer nộp kịch bản."*
- Danh sách chỉ xem, đã hết việc: một câu ngắn, không kèm nút. Ví dụ: *"Không còn việc nào."*
- Không đoạn văn hướng dẫn, không giới thiệu tính năng.

## 9. Chữ đệm và văn phong
- **Bỏ hẳn:**
  - Tiếng Việt: *"Vui lòng"*, *"Xin hãy"*, *"Bạn có thể"*, *"Hãy bấm vào đây để…"*, *"Hệ thống sẽ…"*, *"Tiến hành"*, *"Thực hiện"*, *"Thành công"* đứng sau động từ.
  - Tiếng Anh: *"Please"*, *"Kindly"*, *"You can"*, *"Click here to…"*, *"In order to…"*, *"Successfully"*.
- **Xưng hô** "bạn"/"you" khi cần chủ ngữ. Không "quý khách", "người dùng".
- **Giọng theo ngữ cảnh:**
  - Việc thường ngày: gọn, thẳng (*"Đã lưu"*).
  - Lỗi: bình tĩnh, chỉ cách sửa.
  - Thao tác mất dữ liệu: nghiêm túc, nói rõ hậu quả.
  - Hoàn thành mốc lớn: ghi nhận ngắn, không tung hô.
- **Câu:** tối đa khoảng 14 từ. Đến 8 từ thì gần như ai cũng hiểu ngay.

## 10. Thuật ngữ, mã nội bộ, song ngữ
- **Không đưa mã nội bộ lên UI:** `BR-11`, `SCR-12`, `Q49`, `TASK-56`, hash SHA-256, enum thô `STAGE_IN_PROGRESS`, cờ developer.
  - Dịch sang lời người dùng: *"Lỗi BR-12: Chapter is Approved"* → *"Chương đã duyệt, không sửa được."*
  - Mã chỉ được hiện ở Nhật ký kiểm toán cho Admin.
- **Thuật ngữ nghiệp vụ** theo bảng Ubiquitous Language. Một khái niệm một tên trên mọi màn và cả hai ngôn ngữ.
- **Viết dấu theo bảng thuật ngữ:** *khoá, xoá, huỷ, hoà, hoá* (không *khóa, xóa, hủy, hòa, hóa*).
- **vi và en khớp nghĩa,** không cần dịch từng chữ.
  - Bản en thường dài hơn khoảng 30%, nên kiểm tra nút và tiêu đề không tràn dòng ở cả hai.
  - Dùng `{param}` (một cặp ngoặc) để chèn biến, `_one`/`_other` cho số nhiều. Không ghép chuỗi bằng `+` trong JSX.

## 11. Tiết lộ dần
- Giải thích cho người mới đặt trong `Tooltip` sau icon `?` (Lucide `CircleHelp`). Tooltip mở bằng hover, focus và chạm. Không dùng dòng chữ thường trực.
- Không dùng banner chỉ để "giới thiệu". Banner chỉ cho trạng thái cần hành động: hết quota, bị chặn, xung đột.

## 12. Sổ nhãn

Nguồn duy nhất: `panelforge-fe/scripts/copy-labels.json`, key ở `common.actions.*` và `common.status.*`. Màn gọi lại key chuẩn, không tạo key riêng cùng nghĩa. Thêm hành động mới thì thêm vào file đó trước, ghi thuật ngữ theo Ubiquitous Language.

| Hành động | Key | vi | en | Dùng khi |
|---|---|---|---|---|
| Viết kịch bản | `writeScript` | Viết kịch bản | Write script | Writer mở kịch bản của mình |
| Xem kịch bản | `openScript` | Mở kịch bản | Open script | Vai khác Writer |
| Gửi kịch bản | `sendForReview` | Gửi duyệt | Send for review | Writer, Draft → InReview |
| Nộp bài | `submit` | Nộp | Submit | Ô việc, trang, concept; thêm danh từ khi cần (*Nộp trang*) |
| Duyệt | `approve` | Duyệt | Approve | |
| Yêu cầu sửa | `requestChanges` | Yêu cầu sửa | Request changes | Change Request |
| Yêu cầu vẽ lại | `requestRedraw` | Yêu cầu vẽ lại | Request redraw | Concept Series Bible |
| Khoá Canon | `lockCanon` | Khoá Canon | Lock Canon | Editor xác nhận concept |
| Mở lại | `reopen` | Mở lại | Reopen | |
| Qua Gate 1 | `startProduction` | Bắt đầu sản xuất | Start production | Producer |
| Bàn giao | `handOff` | Bàn giao | Hand off | |
| Phát hành | `publish` | Phát hành | Publish | Publisher |
| Giao việc | `assign` | Giao việc | Assign | |
| Chung | `save` `cancel` `delete` `close` `back` `create` `retry` `reply` | Lưu · Huỷ · Xoá · Đóng · Quay lại · Tạo · Thử lại · Trả lời | Save · Cancel · Delete · Close · Back · Create · Try again · Reply | |

Trạng thái chuẩn (badge) ở cùng file: *Bản nháp, Chưa bắt đầu, Đang làm, Đã nộp, Đang duyệt, Cần sửa, Đã duyệt, Đã khoá Canon, Kịch bản đã khoá, Đã giao, Chưa giao, Bị chặn, Tiền kỳ, Đang sản xuất, Đã phát hành, Đã huỷ*.

## 12b. Trần chữ của cả màn

Từng chuỗi đúng luật vẫn chưa đủ: cả màn cũng có trần (DESIGN_RULES §9.10). Tính phần nhìn thấy khi mở màn, chỉ chữ giao diện.

- Màn thường 100 chữ; bàn làm việc, trình soạn, màn duyệt 140 chữ.
- Mỗi hàng tối đa 3 dòng chữ. Mỗi mục tối đa 1 dòng phụ.
- Một câu không lặp quá 3 lần. Vượt trần thường do **lặp**, không do câu dài: gom hàng giống nhau thành một hàng có số đếm trước khi rút câu.
- Đo: `npm run copy:budget -- <vai>`.

## 13. Máy kiểm chữ `copy:check`

`npm run i18n:check` gọi luôn `copy:check` (`panelforge-fe/scripts/check-copy.mjs`), CI cũng chạy.
- **Luật cứng, chặn commit:** `{{x}}`, mã nội bộ, chữ đệm, *"thành công"*/*"successfully"*, lỗi chung chung, thuật ngữ kỹ thuật trên màn sáng tác.
  - Chuỗi vi phạm có từ trước nằm trong `scripts/copy-baseline.json` và được sửa dần theo plan 21. Không thêm dòng mới vào baseline.
  - Sửa xong một chuỗi trong baseline thì chạy `npm run copy:check -- --prune`.
  - Báo nhầm thì thêm vào `scripts/copy-allowlist.json`, bắt buộc ghi lý do.
- **Luật cảnh báo:** độ dài tiêu đề/nút/cột/trạng thái rỗng/câu, " / ", tiền tố rỗng, Title Case (en), dấu kiểu cũ, nhãn lệch sổ nhãn.
- Xem chi tiết: `-- --list <luật> [--ns <namespace>]`, `-- --labels`.

## Bảng đối chiếu nhanh

| Chỗ | ❌ Dài, lặp | ✅ Gọn |
|---|---|---|
| Tiêu đề section | *"Việc của tôi trong series"* | *"Việc của bạn"* + badge số |
| Tiêu đề section | *"Kịch bản cần viết / nộp"* | *"Kịch bản cần viết"* |
| Tiêu đề kèm chú thích | *"Việc của người khác · chỉ xem, hạn gần trước"* | *"Việc của người khác"* + icon sắp xếp |
| Nhãn cột | *"Thao tác tiếp theo"* | *"Thao tác"* (hoặc để trống) |
| Ô trống | *"Chưa có hạn"* ở mọi hàng | *"—"* |
| Hành động chính | link gạch chân *"Mở trình soạn kịch bản"* | nút *"Viết kịch bản"* |
| Cùng việc, khác nhãn | *"Viết"* / *"Làm tiếp"* / *"Mở trình soạn…"* | *"Viết kịch bản"* ở mọi chỗ |
| Nút chính | *"Bấm vào đây để xác nhận lưu thay đổi"* | *"Lưu kịch bản"* |
| Placeholder | *"Vui lòng nhập tên nhân vật của bạn vào đây…"* | `vd: Akira, Kaito` |
| Toast thành công | *"Kịch bản của bạn đã được cập nhật thành công!"* | *"Đã lưu kịch bản"* |
| Toast lỗi | *"Có lỗi xảy ra: 409 CONFLICT"* | *"Người khác vừa sửa nội dung này. Đang tải lại."* |
| Xác nhận xoá | *"Bạn có chắc không?"* · OK / Huỷ | *"Xoá 3 trang?"* · *"Xoá trang"* / *"Giữ lại"* |
| Trạng thái rỗng | đoạn 3 câu hướng dẫn | **Chưa có nhân vật** · `[Thêm nhân vật]` |
| Ghi chú luật | *"Chỉ sửa khi chưa duyệt theo BR-12"* | tooltip `?`: *"Chỉ sửa khi chưa duyệt"* |

## Checklist nghiệm thu
Trước khi xong một task UI:
- [ ] Tiêu đề trang/section là cụm danh từ 2–4 từ, không lặp ngữ cảnh, không "/", không chú thích trong ngoặc.
- [ ] Một việc chỉ xuất hiện ở một khối trên màn.
- [ ] Nhãn cột 1–2 từ. Ô trống ghi "—".
- [ ] Nút là `[Động từ + Danh từ]` tối đa 3 từ. Cùng hành động thì cùng nhãn. Hành động chính là nút, không phải link gạch chân.
- [ ] Trạng thái là badge có chữ, đúng thuật ngữ chuẩn.
- [ ] Không badge cho trạng thái bình thường, mã, phiên bản, ngày; mỗi dòng tối đa 1 badge trạng thái + 1 số đếm (`npm run badge:check`).
- [ ] Không còn chữ đệm ("vui lòng", "bạn có thể", "thành công", "please", "click here").
- [ ] Toast và lỗi theo công thức, có bước tiếp theo, không mã kỹ thuật.
- [ ] Hộp xác nhận hỏi cụ thể và nút ghi hành động.
- [ ] Trạng thái rỗng: tiêu đề + một nút; dòng phụ chỉ khi lý do không hiển nhiên.
- [ ] Không lộ mã nội bộ (BR-*, Q*, TASK-*).
- [ ] Nhãn hành động và trạng thái lấy từ Sổ nhãn (§12).
- [ ] Key có đủ ở cả `vi` và `en`. `npm run i18n:check` đạt (gồm `copy:check`, không có chuỗi mới vi phạm luật cứng). Bản en không tràn dòng.

## Nguồn
Rút gọn và chuyển sang tiếng Việt, có bổ sung luật riêng cho PanelForge, từ:
- [content-designer/ux-writing-skill](https://github.com/content-designer/ux-writing-skill), MIT, © 2026 Christopher Greer: bốn tiêu chuẩn, mẫu tiêu đề/nút/lỗi/xác nhận, ngưỡng độ dài câu.
- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) `design/skills/ux-copy`, Apache-2.0: nguyên tắc rõ/gọn/nhất quán/hữu ích, mẫu hộp xác nhận và trạng thái rỗng.
- Material 3, Microsoft Style Guide, `panelforge-hub/docs/spec/DESIGN_RULES.md`.
