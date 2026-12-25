# 25 · LUỒNG KIỂM TRA CHỮ & GIAO DIỆN CHỐNG "AI-SLOP" THEO VAI (`UCA`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Chuẩn:** `docs/spec/DESIGN_RULES.md` §10 (bảng ghi đè skill) · skill `ux-microcopy` · `.agents/AGENTS.md` §7.2.
> **Song hành:** [21](21_UI_COPY_SKILL_REFACTOR_PLAN.md) (`UXC`, chữ), [22](22_UI_SLOP_AUDIT_PLAN.md) (`SLA`, đo), [23](23_UI_BADGE_DIET_PLAN.md) (`BDG`, badge), [20](20_VISUAL_HIERARCHY_CONTRAST_PLAN.md) (`VHC`, màu).
> Plan này không thay các plan trên. Nó gom thành **một luồng chạy lại được** cho mọi vai, thêm luật mới vào `copy:check` và ghi kết quả đợt quét 2026-12-08.
>
> **Lập ngày:** 2026-12-08 · **Đo trên:** `panelforge-fe` `trungkien` `ec92bf64`.
> **Trạng thái:** UCA-01..07 xong trên FE `trungkien` (merge `361278c5`, UCA-07 `f8ad66b6`, UCA-04..06 `b86f5b03` do agy làm, rà soát và sửa `1707e48e`), chưa push.

---

## 1. Luồng chạy lại (runbook)

Chạy mỗi khi một màn đổi chữ hoặc trước khi đóng một đợt UI. Phần tĩnh không cần chạy app.

### 1.1. Phần tĩnh (máy tự chặn)

| Lệnh (trong `panelforge-fe`) | Bắt gì | Chặn commit? |
|---|---|---|
| `npm run i18n:check` | Lệch key vi/en, rồi chạy `copy:check` | Có |
| `npm run copy:check` | Luật cứng: `aiVocab`, `techLeak`, `missingKey`, emoji, chữ hoa kiểu Title Case ở en… Luật mềm: `slashJoin`, `longTitle`, `labelAlias` (lệch Sổ nhãn `scripts/copy-labels.json`), `viTitleCase`, `longButton`, `exclaim` | Luật cứng: có |
| `node scripts/check-copy.mjs --list <luật>` | In từng chuỗi vi phạm một luật | Không |
| `node scripts/check-copy.mjs --jsx` | Chữ viết cứng trong JSX (không qua `t()`) để rà tay | Không |
| `npm run ui:check` | Cỡ chữ < 12px, màu xám lạnh, gradient… | Có |
| `npm run badge:check` | Badge thừa (plan 23) | Có |

Luật mới thêm trong plan này (`scripts/check-copy.mjs`):
- **`aiVocab`** (cứng): từ sáo của AI. vi: *liền mạch, khai phá, nâng tầm, đột phá, toàn diện, mạnh mẽ, vượt trội, tinh tế, một cách dễ dàng…* · en: *seamless, elevate, empower, delve, effortless, robust, cutting-edge, streamline, leverage…*
- **`techLeak`** (cứng): mã HTTP kèm tên (`409 Conflict`), tên enum trong ngoặc hoặc đứng trần (`(InProgress)`, `IN_REVIEW`), `payload`, `endpoint`, `Backend Engine`.
- **`missingKey`** (cứng): `t('key', 'chữ mặc định')` mà key không có trong locale. Lỗi này làm bản en hiện tiếng Việt.
- **`exclaim`** (mềm): câu kết bằng "!" ngoài chữ mẫu/thoại.

### 1.2. Phần chạy trực tiếp (người hoặc agent rà)

1. Bật API (`.claude/launch.json` cấu hình `api`, cổng 5044) và FE dev (cổng 3000).
2. Đăng nhập bằng tài khoản seed `<vai>@panelforge.com` (mật khẩu seed nằm trong `e2e/audit/ui-audit.spec.ts`). Sau khi đăng nhập phải **tải lại trang**: app giữ phiên trong bộ nhớ, đổi `localStorage` thôi chưa đủ.
3. Với mỗi vai, mở các màn ở §2, đọc chữ hiện ra (`innerText` của `main`) và chấm theo §3.
4. Chụp ảnh toàn bộ màn: `npx playwright test e2e/audit/ui-audit.spec.ts` (47 màn, ảnh vào `panelforge-hub/docs/audit/ui-slop-2026-12/`).
5. Đổi ngôn ngữ sang en, lặp lại ở màn đã sửa.

## 2. Màn cần rà theo vai

| Vai | Màn |
|---|---|
| Guest | Landing, đăng nhập, đăng ký, quên mật khẩu |
| Reader | Danh mục, chi tiết series, đọc chương, ví |
| Producer | Studio hub, tổng quan studio, series (tổng quan, đội, cài đặt), sản xuất chương, lưới giao việc, Bible |
| Writer | Việc của tôi, soạn kịch bản, Bible |
| Artist | Việc của tôi, bàn vẽ (phác thảo, đi nét, lên màu) |
| Letterer | Việc của tôi, bàn đặt chữ, bàn dịch |
| Editor | Tổng quan duyệt, hàng chờ, duyệt chương, Bible (khoá Canon) |
| Publisher | Hàng phát hành, lịch phát hành |
| Admin | Tổng quan hệ thống, người dùng, cấu hình AI, tài nguyên, nhật ký |
| Mọi vai | Thông báo, hồ sơ, trang 403 |

## 3. Tiêu chí chấm một màn

1. **Không lộ mã máy:** không mã HTTP, tên enum, mã nội bộ (`CF4`, `BR-18`), tên công đoạn tiếng Anh trong bản vi.
2. **Không từ sáo AI:** xem bảng §6.
3. **Không chữ thừa:** tiêu đề 2–4 từ (modal ≤ 6), nút 1–3 từ, mô tả một câu. Không lặp lại tiêu đề trong mô tả.
4. **Một tên cho một việc:** cùng trạng thái phải cùng chữ trên mọi màn (Sổ nhãn `ux-microcopy` §12).
5. **Không số liệu giả:** thẻ số, biểu đồ phải lấy từ API.
6. **Đúng kiểu chữ:** vi và en đều viết hoa đầu câu (sentence case), không Title Case.
7. **Song ngữ đủ:** bản en không còn chữ Việt, bản vi không còn chữ Anh ngoài thuật ngữ đã chốt (Bible, Canon, Studio, Storage Quota).

## 4. Kết quả quét 2026-12-08

### 4.1. Tĩnh

Sau đợt 1–2, `copy:check` không còn lỗi cứng nào ở 3 luật cứng mới (`aiVocab`, `techLeak`, `missingKey`) và không còn `exclaim`. Đã thêm 66 key bị thiếu. `--jsx` còn 53 chỗ chữ viết cứng để rà tay (UCA-05).

Đã xoá 2 modal chỉ hiện số liệu giả: `VectorStatusModal`, `ProvenanceModals`.

### 4.2. Trực tiếp

| Màn | Lỗi | Mức | Trạng thái |
|---|---|---|---|
| Editor · hàng chờ duyệt | Tên công đoạn tiếng Anh "Color đang chờ bạn duyệt" | Cao | Đã sửa (`workStageLabel`) |
| Editor · hàng chờ duyệt | "Thiết lập Nhân vật" viết hoa giữa câu | Thấp | Đã sửa → "Bible · Nhân vật" |
| Trang 403 | "403 - …" và vai dạng `ARTIST`/`USER` | Cao | Đã sửa → tên vai đã dịch |
| Producer · cài đặt series | Tên công đoạn và công cụ AI không theo ngôn ngữ | Trung bình | Đã sửa |
| Thông báo | "Trung Tâm Thông Báo" Title Case | Thấp | Đã sửa |
| Hồ sơ | "Địa chỉ Email" | Thấp | Đã sửa → "Email" |
| Studio hub | "Tạo Không Gian Studio Mới" | Thấp | Đã sửa → "Tạo studio mới" |
| Admin · tổng quan | "Storage đã dùng", "AI Token tháng này", "idle timeout" | Trung bình | Đã sửa |
| Mọi vai · việc của tôi | "Chương 1: Chuong 1: Neo Tokyo…" lặp tiền tố | Trung bình | Do dữ liệu seed có sẵn "Chuong 1:" trong tên. Sửa seed, không sửa UI |
| Contributor · thẻ series | "Chưa có việc" kèm cả "-" và "—" | Thấp | UCA-04 |
| Letterer · việc dịch | "Chờ thẩm định" ở danh sách dịch, "Chờ duyệt" ở thẻ việc cho cùng trạng thái | Trung bình | Đã sửa (UCA-07) |
| Studio hub | Nhãn "STUDIO HUB" tiếng Anh viết hoa trên bản vi | Thấp | UCA-04 |
| Editor · duyệt chương | Test còn đòi "Cũ – cần kiểm ảnh lại" trong khi locale đã là "Ảnh cũ" (commit `543028921`) | — | Lỗi test có từ trước, chuyển cho chủ TASK-58 |

## 5. Các đợt

| ID | Việc | Trạng thái |
|---|---|---|
| UCA-01 | Thêm `aiVocab`, `techLeak`, `missingKey`, `exclaim`, chế độ `--jsx` vào `check-copy.mjs` | Xong (`cbc147a8`) |
| UCA-02 | Đợt 1: dọn mã máy, từ sáo, key thiếu, chữ JSX rõ ràng (~80 chuỗi, 66 key mới) | Xong (`cbc147a8`) |
| UCA-03 | Đợt 2: lỗi thấy khi chạy trực tiếp (§4.2 dòng "Đã sửa") | Xong (`35b56b28`) |
| UCA-04 | Dấu gạch ô trống, nhãn "Studio Hub" | Xong `b86f5b03` |
| UCA-07 | Một chức năng một nhãn: bổ sung Sổ nhãn (`waitingReview`, `rejected`, `completed`, `active` và các biến thể cũ), chuyển 100 chỗ lệch về nhãn chuẩn, bỏ enum trong ngoặc (`(SUBMIT)`, `(Active)`…), hạ 158 nhãn vi viết hoa từng chữ về viết hoa đầu câu, thêm luật `viTitleCase` | Xong (`f8ad66b6`) |
| UCA-05 | Đưa 53 chuỗi JSX còn lại vào locale (thể loại series, font, tên app 2FA, gợi ý AI) | Xong `b86f5b03`: `--jsx` 53→30. 30 chỗ còn lại là tên riêng, email/kịch bản mẫu hoặc comment ("Tọa độ Arc"), là báo nhầm |
| UCA-06 | Giảm `slashJoin` (208) và `longTitle` (74) ở production, bible, workspace. Phần chữ của UXC-03..06 | Xong `b86f5b03`: slashJoin vi 207→173, longTitle vi 74→72. Phần còn lại nằm ở namespace khác (writer, landing, artist) |

## 6. Từ điển: chữ AI → chữ studio

| Đừng viết | Viết |
|---|---|
| liền mạch / seamless | nói việc cụ thể: "đọc cuộn dọc", "không có khe" / "no gap" |
| toàn diện, mạnh mẽ, vượt trội | bỏ, hoặc nói con số thật |
| khai phá, nâng tầm, đột phá / unlock, elevate | bỏ cả cụm |
| một cách dễ dàng / effortlessly | bỏ |
| tối ưu hoá trải nghiệm | nói việc: "tải nhanh hơn", "ít bước hơn" |
| (InProgress), IN_REVIEW | Đang làm, Đang duyệt |
| 409 Conflict | Dữ liệu đã đổi ở nơi khác. Tải lại rồi thử lại. |
| 403 - Forbidden | Không có quyền truy cập |
| payload, endpoint | dữ liệu gửi đi, địa chỉ API (chỉ màn Admin) |
| Thành công! | Đã lưu. / Đã gửi duyệt. |
| Color, Ink, Pencil (bản vi) | Lên màu, Đi nét, Phác thảo |

### 6.1. Nhãn cùng chức năng (thêm 2026-12-08, UCA-07)

| Đừng viết | Viết (vi / en) |
|---|---|
| Chờ thẩm định, Chờ xét duyệt, Đang chờ duyệt, Pending Review | Chờ duyệt / Awaiting review |
| Cần sửa lại, Cần chỉnh sửa, Cần sửa đổi, Needs revision | Cần sửa / Rework required |
| Gửi yêu cầu sửa, Trả sửa, Trả về sửa, Gửi trả sửa | Yêu cầu sửa / Request changes |
| Phê duyệt, Phê duyệt (APPROVE) | Duyệt / Approve |
| Nộp duyệt, Nộp bài (SUBMIT), Submit for Review (nút của Artist) | Nộp / Submit |
| Khoá chuẩn | Khoá Canon / Lock Canon |
| Huỷ bỏ | Huỷ / Cancel |
| Đã phân công, Chưa phân công | Đã giao, Chưa giao |
| Đã bác, Đã Reject | Đã trả về / Rejected |
| Mở trình soạn kịch bản, Viết | Viết kịch bản / Write script |
| Lưu Thay Đổi, Tổng Doanh Thu | Lưu thay đổi, Tổng doanh thu |

Ngoại lệ có lý do trong `copy-allowlist.json`: "Phân công" khi là tên tab/bộ lọc (danh từ), "Handoff" khi là tên menu/cột.

## 7. Ghi chú

- `ui:check` đang đỏ ở `TaskCard.tsx` (`text-[11px]`) từ trước đợt này. Thuộc TASK-26.
- `StudioOverviewView.test.tsx` có 8 test đỏ từ trước (đã kiểm ở `ec92bf64`).
- Luồng §1.2 dùng tài khoản seed, chỉ chạy trên máy dev.
