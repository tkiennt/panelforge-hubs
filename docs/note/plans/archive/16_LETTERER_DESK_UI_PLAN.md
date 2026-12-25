# 16 · GIAO DIỆN MÀN LETTERER (`LTD`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Phạm vi:** mọi màn của Letterer: bàn **Đặt chữ**, chế độ **Dịch**, **Việc của tôi**, **Bảng việc**, **Lịch**. **Repo:** chủ yếu `panelforge-fe`; BE chỉ khi ghi rõ. Không đổi state machine hay quyền.
> **Cập nhật 2026-12-05:** thêm §7–§9 sau khi đi lại các màn bằng tài khoản Letterer seed (1366×768) và dịch thử trọn trang 1 Ch.10 sang EN.
> **Lập ngày:** 2026-12-04 · đọc code nhánh `trungkien` + ảnh chụp Ch.10 Dragonball (Trang 1, 8/14 bóng).
> **Nối tiếp:** `08_UI_QUALITY_PLAN.md`, `14_SFX_TOOL_PLAN.md` (Q-T16: font/cỡ SFX là việc của Letterer), `13_SHARED_UI_CONSOLIDATION_PLAN.md`.

## 0. Tóm tắt

Màn đang có đủ chức năng nhưng **lặp thông tin và tách công cụ sai chỗ**: tiến độ 8/14 hiện 3 lần, nút cam "Còn 6 lời chưa đặt" trông như nút bấm, công cụ canvas (thứ tự đọc, vùng cấm) nằm ở cột phải, 4 nút "Thêm bóng ngoài kịch bản" bị cắt. Có **2 lỗi chặn việc**: danh sách thoại không cuộn được, và **dòng SFX của Writer không hiện** ở danh sách.

## 1. Lỗi phải sửa trước (P0)

| ID | Lỗi | Nguyên nhân (đã đọc code) | Sửa |
|---|---|---|---|
| **LTD-01** | Dòng SFX trong kịch bản không hiện ở "Thoại & SFX", không có nút "Đặt N SFX từ kịch bản" | `pageLetteringProgress` → `suggestBalloonType` → `classifyScriptLine` (`shared/lib/lettering/textStyle.ts`) chỉ nhận SFX khi `dialogueText` bắt đầu bằng `SFX:`. Writer lưu dòng SFX với `kind = Sfx` và chữ **không** nằm trong `dialogueText` (`scriptFlowAdapter.ts` ~653: `dialogueText: isSpeech ? text : null`) → bị xếp "Chỉ dẫn", `isLetterable = false`, bị lọc mất | `classifyScriptLine` nhận thêm `kind`; `kind === Sfx` (số hoặc chuỗi) → SFX, chữ lấy từ trường thật của dòng; giữ nhận dạng tiền tố `SFX:` cho dữ liệu cũ. `kind === Narration` → hộp dẫn truyện. Test: dòng Kind.Sfx không có `dialogueText` vẫn ra `SOUND_EFFECT`, letterable |
| **LTD-02** | Danh sách thoại ở cột phải không cuộn được | Cột phải nằm trong lưới `LettererDeskShell` (`min-[1101px]:overflow-hidden`), `aside` cuộn ở ngoài, còn `LettererLetterPanels` dùng `h-full` + `flex-1 overflow-y-auto`; danh sách dòng còn có khung bo riêng. Chiều cao không xác định nên vùng cuộn bên trong không có giới hạn | Một vùng cuộn duy nhất: `aside` = `flex flex-col min-h-0 overflow-hidden`, tab header + khối "Thêm bóng" `shrink-0`, danh sách `flex-1 min-h-0 overflow-y-auto`. Kiểm bằng trình duyệt ở 1366×768 và 1920×1080, chương ≥ 14 dòng |

## 2. Gọn giao diện (P1)

| ID | Hiện tại | Đề xuất |
|---|---|---|
| **LTD-03** | Tiến độ 8/14 hiện ở header ("8/14 đã đặt"), thẻ trang ("8/14 bóng") và tab ("Thoại & SFX 8/14") | Giữ ở **thẻ trang** (cho mọi trang) và **tab**. Header chỉ còn trạng thái ô + nút nộp |
| **LTD-04** | Nút cam đặc "Còn 6 lời chưa đặt" ở header (thực chất là lý do chặn nộp) — trông như nút hành động chính | Nút **"Nộp trang"** luôn ở cùng chỗ; khi bị chặn thì disabled kèm dòng phụ/tooltip "Còn 6 lời chưa đặt" và bấm vào đó nhảy tới dòng chưa đặt đầu tiên. Sửa trong `LettererCellStatus` |
| **LTD-05** | Cột trang 190px cho chương 1 trang; thêm footer "Trang trước 1/1 Trang sau" — 2 lối điều hướng trang | Cột trang thành **dải thumbnail hẹp** (~96px: số trang, ảnh nhỏ, vòng tiến độ, chip trạng thái), thu gọn được. Bỏ footer khi ≤ 1 trang; giữ phím PageUp/PageDown |
| **LTD-06** | "Thứ tự đọc", "Vùng cấm (0)", "Vẽ vùng cấm", "Gợi ý vị trí thoáng" nằm đầu cột phải, tràn 2 hàng | Chuyển lên **thanh công cụ canvas** (chúng tác động lên canvas), dạng nút icon + nhãn ngắn, gom vùng cấm vào một nút tách (bật hiển thị ▸ menu: Vẽ / Gợi ý vị trí) |
| **LTD-07** | Dòng gợi ý "Kéo bóng để dời · kéo chấm cam đổi đuôi" chiếm chỗ trên toolbar; thanh "Nền" không ghi % | Chuyển gợi ý + phím tắt vào nút **"?"** (popover). Thanh nền có giá trị % và nút "Ẩn nền" nhanh |
| **LTD-08** | Thiếu "vừa trang"/"vừa chiều rộng"; trang bị cắt đáy ở 100% | Thêm **Vừa trang / Vừa rộng** cạnh zoom, mặc định Vừa trang khi mở trang |
| **LTD-09** | Danh sách dòng: chữ cỡ lớn, nút "Gỡ" hiện ở mọi dòng, khó phân biệt dòng đã đặt / chưa đặt | Cỡ chữ `text-sm`; mỗi dòng có **dấu trạng thái** (✓ đã đặt / chấm cam chưa đặt / ! lệch trang); dòng chưa đặt có nút **"Đặt"**, dòng đã đặt có "Gỡ" chỉ khi hover/chọn. Bộ lọc nhỏ: Tất cả · Chưa đặt · SFX. Bấm dòng đã đặt → chọn bóng trên canvas và cuộn tới |
| **LTD-10** | "Thêm bóng ngoài kịch bản": 4 nút to, nút SFX bị cắt mép phải | Một hàng **nút icon nhỏ** (Thoại · Suy nghĩ · Dẫn truyện · SFX) có tooltip, hoặc một nút "+ Bóng ngoài kịch bản" mở menu. Không tràn ở 380px |
| **LTD-11** | Màu cứng `border-orange-500`, `bg-studio-accent-soft/60`, `text-orange-700` trong `LettererDeskShell` | Đổi sang token `studio-*` có dark mode; kiểm ở chế độ tối |

## 3. Không làm đợt này

- Đổi cách đặt bóng trên canvas (kéo/đuôi) — chỉ dời công cụ, không đổi thao tác.
- Đổi BE, quy tắc nộp (BR-05/BR-20), vùng cấm, kiểm bóng.
- Chế độ Dịch: chỉ hưởng thay đổi khung chung (LTD-05, LTD-07, LTD-08, LTD-11); bảng ô dịch để plan 11.

## 4. Thứ tự làm & kiểm

1. **LTD-01, LTD-02** (lỗi) — một commit mỗi lỗi, có test Vitest (`letteringScript`/`textStyle`, `LettererLetterPanels`).
2. **LTD-03, LTD-04, LTD-09, LTD-10** — cột phải + header.
3. **LTD-05..LTD-08, LTD-11** — khung `LettererDeskShell` + toolbar.

Mỗi bước: `npm run typecheck`, `npm run i18n:check`, vitest các file letterer/lettering đã sửa (không chạy cả bộ, không `App.test.tsx`); kiểm trình duyệt bằng tài khoản Letterer seed (`DevUserSeeder.cs`) trên Ch.10 Dragonball, sáng + tối, 1366 và 1920px. Làm trong sandbox `worktree_manager.ps1`, gộp `trungkien` khi user duyệt, không push.

## 5. Cần user chốt

1. **LTD-04:** nút nộp khi còn dòng chưa đặt — disabled kèm lý do (đề xuất), hay cho nộp kèm xác nhận?
2. **LTD-05:** cột trang dạng thumbnail hẹp (đề xuất) hay bỏ hẳn cột, chỉ dùng dải trang dưới canvas?
3. **LTD-10:** hàng nút icon (đề xuất) hay một nút "+" mở menu?

## 6. Nhật ký

| Ngày | Việc | Commit |
|---|---|---|
| 2026-12-04 | LTD-01 xong: phân loại dòng theo `kind` (SFX, dẫn truyện) | FE `88164cc0` |
| 2026-12-04 | LTD-02 xong: một vùng cuộn ở cột phải, khung danh sách không bị ép cắt (cả Artist sidebar) | FE `f7656081` |
| 2026-12-04 | **User chốt:** SFX có trong kịch bản phải đặt hết mới được nộp trang. BE cổng nộp Lettering đếm thêm dòng `Kind = Sfx` | BE `1b1fa47a` |
| 2026-12-04 | **User chốt:** màn Đặt chữ chỉ hiện Thoại (kể cả suy nghĩ) và SFX; Hành động / Lời dẫn không đặt, không tính | FE `04560446` |
| 2026-12-04 | **User chốt:** Writer gộp Hành động + Dẫn truyện thành một loại **Lời dẫn** (lưu `Narration`, đọc được cả `Action` cũ); thanh loại dòng còn 7 (Ctrl+1..7). Dữ liệu cũ tạo lại được, không migration | FE `51deda84`, BE `30091611` |
| 2026-12-05 | LTD-18 xong: gợi ý dịch chưa dùng giữ qua tải lại (`sessionStorage`, 25 phút < vé 30 phút, bỏ khi chữ gốc đổi). LTD-19 xong: nút "Sửa lố cả trang" (thoại vừa cỡ chữ; SFX thu chữ rồi nới khung từng 10% tới +40%, theo đề xuất ở lựa chọn 4), liệt kê ô còn lố; "Dùng tất cả" nhận cả gợi ý lố rồi sửa. Đã thử trên Ch.6 EN (rút trang): gợi ý còn sau tải lại; "Sửa lố" thu K4 từ 26px về 14px, báo ô còn lố. Sửa thêm: vé gợi ý chỉ đi với một lần lưu (trước đó "Dùng tất cả" rồi thu chữ bị 409) | FE `f173b343`, `e822ab1e` |
| 2026-12-05 | LTD-20 xong: toast 409 ghi số ô (K8) kèm nút "Xem ô"; lý do khoá nộp liệt kê ô xung đột, bấm nhảy tới ô đầu; hàng xung đột viền hổ phách. LTD-21: nguyên nhân dịch sai là AI chỉ nhận chữ từng bóng, cờ "Dùng ngữ cảnh Bible" lưu mà không dùng. Nay lô dịch gửi kèm các câu khác của trang (tối đa 40 câu / 3000 ký tự) và, khi bật cờ, cách viết tên Bible có trong trang; prompt LLM yêu cầu dịch theo nghĩa, gọn vừa bóng. Gợi ý trùng chữ trong ô thì tự ẩn. Đã thử Ch.10 EN: xung đột K1 hiện đúng; K13 dịch lại ra "THIS IS THE GRAVITY CHAMBER! GET IN QUICK!" (đúng chủ đề, vế sau vẫn sai; còn tuỳ model và cờ Bible) | BE `b6681b4a`, FE `b35610aa` |
| 2026-12-05 | LTD-12 xong. Nguyên nhân: "Việc của tôi" chỉ tải lô việc (`my-task-lots`); việc Dịch là ấn bản ngôn ngữ (`/me/edition-tasks`). Nay tải thêm ấn bản của series, thẻ "Dịch · EN" (Đang dịch/Chờ duyệt, trang, hạn, cảnh báo bản gốc đổi) đứng ngay sau thẻ Đặt chữ cùng chương, đếm vào tab, nút "Mở bàn dịch" mở `desk?…&page=<trang đầu>&lang=en`. Thử trên trình duyệt: 6 thẻ dịch, tab Của tôi 4→10, Ch.3 mở đúng chế độ dịch | FE `5ec57ddf` |
| 2026-12-05 | LTD-22 xong: dòng SFX ở "Thoại & SFX" và ghi chú liên kết ở Thuộc tính hiện chip "SFX", không còn "Nhân vật: (SFX)" | FE `618cf51e` |

BE vẫn giữ enum `Action` (mặc định của entity, AI gợi ý dòng) và coi như Lời dẫn.

## 7. Màn danh sách việc (P1)

| ID | Hiện tại (đã xem 2026-12-05) | Đề xuất |
|---|---|---|
| **LTD-12** | "Việc của tôi" chỉ có 4 việc Đặt chữ; Bảng việc (lọc "Của tôi") có thêm **11 việc Translate · EN** không hiện ở đây. Letterer không có lối vào việc dịch từ trang chính | Tìm nguyên nhân (lọc theo stage hay theo loại việc) rồi hiện cả việc Dịch, nhóm theo chương: "Đặt chữ" / "Dịch · EN", nút mở thẳng `desk?…&lang=en` |
| **LTD-13** | "Việc của tôi": phụ đề "Bắt đầu, **tải artwork**…" (của Artist); nhãn "Sản xuất trang 1-1"; nút "Mở bàn đặt chữ" màu hồng (ngoài bảng màu ngữ nghĩa); ô chọn "Toàn bộ Studio" trùng tab "Toàn Studio"; mỗi thẻ chương rộng hết màn nhưng chỉ chứa 1 ô trang 340px | Phụ đề theo vai trò; nhãn "Trang 1"; nút chính dùng `.btn-cta-primary`; bỏ ô chọn trùng; ô trang xếp lưới nhiều cột trong thẻ chương |
| **LTD-14** | Bảng việc lọc "Của tôi" vẫn hiện 7 làn công đoạn, 5 làn trống (Pencil, Ink, Color, Duyệt…); khối lọc chiếm ~160px; tiêu đề "Duyệt cả chương" xuống dòng | Khi lọc "Của tôi": chỉ hiện làn của công đoạn mình (Letter, Translate); khối lọc thu gọn còn một hàng, mở rộng khi cần |
| **LTD-15** | Lịch: mọi chương ghi "Chưa có hạn" dù việc Letterer có hạn (16/12, 27/12); không thấy hạn của chính mình. Vào Lịch thì sidebar đổi sang ngữ cảnh Studio ("Về Sảnh Studio"), nhãn vai trò thành "Thành viên" | Thêm hàng/mốc **hạn việc của tôi** (lô việc), chương không có hạn chương thì lấy hạn lô sớm nhất; giữ sidebar series và nhãn vai trò như các màn khác |

## 8. Bàn làm việc, cả hai chế độ (P1)

| ID | Hiện tại | Đề xuất |
|---|---|---|
| **LTD-16** | Ở 1366px: menu app 256px + cột trang 190px + cột phải ~370px, canvas còn ~540px | Vào bàn làm việc thì tự thu menu app thành dải icon (nút thu gọn đã có, nhớ lựa chọn); kết hợp LTD-05 |
| **LTD-17** | Trang đã duyệt (chỉ xem) vẫn hiện nút "Gỡ" ở từng dòng và cụm Thứ tự đọc / Vùng cấm | Chỉ xem → ẩn nút sửa, giữ chọn/cuộn tới bóng; banner "Đã duyệt" đã có |

## 9. Chế độ Dịch (P0–P1)

Rút ra khi dịch thử trang 1 Ch.10 (23 câu, OpenAI): phải dịch lại 2 lần, gỡ 1 xung đột, sửa tay 14 bóng lố trước khi nộp được.

| ID | Hiện tại | Đề xuất |
|---|---|---|
| **LTD-18** (P0) | Gợi ý dịch chỉ giữ trong bộ nhớ (`useTranslationDesk` `useState`), tải lại trang là mất, phải gọi AI lại (tốn quota) | Giữ gợi ý chưa dùng theo `chương/ngôn ngữ/trang` qua `sessionStorage` cho tới khi dùng/bỏ hoặc acceptance token hết hạn (kiểm hạn `TranslationSuggestionTokens` trước khi làm) |
| **LTD-19** (P0) | "Dùng tất cả" bỏ qua gợi ý lố chữ (chỉ báo số đã bỏ qua); bóng lố phải sửa từng cái: thoại bấm "Vừa bóng", SFX **không có** "Vừa bóng" chỉ có "To hơn" 10%/lần | Nút **"Sửa lố cả trang"**: thoại → vừa cỡ chữ; SFX → giảm cỡ chữ trước, chưa đủ thì nới khung (giới hạn +40%); cuối cùng liệt kê ô vẫn lố, bấm để nhảy tới. "Dùng tất cả" dùng luôn gợi ý lố rồi chạy bước này |
| **LTD-20** | Xung đột (ô vừa sửa nơi khác) chỉ hiện toast "Bóng này…", không ghi K mấy; nút nộp khoá với "Còn ô xung đột chưa chọn bản" | Toast và lý do khoá ghi số ô (K8), bấm để nhảy tới ô; ô xung đột có viền cảnh báo trong danh sách |
| **LTD-21** | Gợi ý AI sai nghĩa rõ (K13 "chế độ trọng lực ngược" → "toxic black power juice"); nhãn "Gợi ý AI · Lố chữ" vẫn hiện sau khi đã dùng | Kiểm tra cấu hình "Dùng ngữ cảnh Bible" và ngữ cảnh khung gửi cho provider (BE, plan 11); ẩn khối gợi ý sau khi đã dùng |
| **LTD-22** | Đặt chữ: dòng SFX hiện "Nhân vật: (SFX) BEEP!" (đã ghi ở LTD-09) | Gộp vào LTD-09: nhãn "SFX", không có người nói |
| **LTD-23** (xong 2026-12-06, TASK-49) | Chế độ Dịch dày điều khiển: thanh công cụ 2–3 hàng, thẻ bóng đang chọn 4 hàng (Cách xử lý, Cỡ chữ, Áp cỡ cùng loại, Bóng nhỏ/to), thanh trên lặp Trang/tiến độ/trạng thái | Thanh công cụ một hàng với menu "Hiển thị"; thẻ bóng hai hàng + menu ⋯; một chip tiến độ chương; lý do khoá nộp bấm để nhảy tới ô |

## 10. Thứ tự làm đề xuất (cập nhật)

1. **P0 Dịch:** LTD-18, LTD-19 (đỡ tốn quota và thao tác nhiều nhất).
2. **Việc của tôi / Bảng việc:** LTD-12 (lối vào việc dịch), LTD-13, LTD-14.
3. **Khung bàn làm việc:** LTD-16, LTD-05, LTD-08, LTD-17, rồi LTD-03/04/09/10 (cột phải).
4. LTD-15 (Lịch, có thể cần BE trả hạn lô), LTD-20, LTD-21, LTD-06/07/11.

Kiểm như §4: typecheck, i18n, vitest đúng file đã sửa; trình duyệt bằng Letterer seed, Ch.10 Dragonball, 1366 và 1920px.

### Cần user chốt thêm

4. **LTD-19:** cho phép tự nới khung SFX tới +40% không, hay chỉ giảm cỡ chữ (khung giữ như bản gốc)?
5. **LTD-16:** tự thu menu app khi vào bàn làm việc, hay chỉ nhớ lựa chọn của người dùng?
