# 16 · GIAO DIỆN BÀN ĐẶT CHỮ (`LTD`)

> **Phạm vi:** màn **Đặt chữ** của Letterer (`/…/letterer-desk`, chế độ "Đặt chữ"; chế độ "Dịch" dùng chung khung). **Repo:** `panelforge-fe`. Không đổi BE, state machine hay quyền.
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

Còn mở: dòng SFX hiện nhãn "Nhân vật: (SFX)" — sửa trong LTD-09. BE vẫn giữ enum `Action` (mặc định của entity, AI gợi ý dòng) và coi như Lời dẫn.
