# Series Bible — so sánh màn hình theo role (2026-12-04)

Kiểm tra trên app đang chạy (FE :3000, API :5044, nhánh FE `trungkien`), studio **Toei Animation**, series **Dragonball**, đăng nhập bằng tài khoản seed (`DevUserSeeder.cs`) trong trình duyệt Playwright riêng. Chỉ xem, không sửa dữ liệu hay code.

## Kết luận

**Writer (Biên kịch) đang có màn Series Bible hoàn thiện nhất.** Writer là role duy nhất có đủ: danh sách có ô tìm kiếm + badge việc cần làm theo mục ("Cần định nghĩa"), nút "Tạo mục nháp", và khi mở mục thì vào hồ sơ đầy đủ (`BibleEntityDetailModal`) với quyền tạo bản nháp, tạo biến thể/era, gán quần chúng, gửi nhận xét. Producer có cùng hồ sơ chi tiết nhưng danh sách riêng (`ProducerBibleLayout`) nghèo hơn và chỉ xem.

Đề xuất lấy làm chuẩn: **danh sách `EditorSeriesBibleView` (khung chung Writer/Artist/Editor/Letterer) + hồ sơ `BibleEntityDetailModal`**, rồi đưa Producer về cùng khung đó thay vì giữ `ProducerBibleLayout`.

## Role → view (từ `panelforge-fe/src/app/routes.tsx` dòng 1082–1135)

| Role | Danh sách | Mở một mục |
|---|---|---|
| PRODUCER | `SeriesBibleView` → `ProducerBibleLayout` | `BibleEntityDetailModal` (chế độ chỉ xem) |
| WRITER | `SeriesBibleView` → `renderContributorOverview` = `EditorSeriesBibleView readOnly` + nút "Tạo mục nháp" | `BibleEntityDetailModal` (sửa được) |
| ARTIST | như Writer, badge "Cần vẽ", nút "Nộp concept" | `BibleEntityDetailModal` với `ArtistEntryPanels` (Tải bản vẽ, Việc cần làm tiếp, Lịch sử duyệt) |
| EDITOR | `EditorSeriesBibleView workspaceRole='EDITOR'` | không mở hồ sơ; chỉ có khung tóm tắt + `BibleEntryReviewPanel` khi mục đang chờ duyệt |
| LETTERER | `EditorSeriesBibleView readOnly` ("chỉ xem") | không mở hồ sơ; chỉ có khung tóm tắt |
| PUBLISHER | không có route Bible (guard chỉ cho 5 role trên) | — |

## Bảng tính năng × role

| Tính năng | Producer | Writer | Artist | Editor | Letterer |
|---|---|---|---|---|---|
| Tab loại mục (Nhân vật, Bối cảnh, Đạo cụ, Thuật ngữ, Quy tắc phong cách, Sự kiện cốt truyện) | ✅ (kiểu tab riêng, có icon) | ✅ | ✅ | ✅ | ✅ |
| Badge số mục cần xử lý trên tab | — | ✅ ("6 · 2") | ✅ ("6 · 2") | — | — |
| Ô tìm kiếm tên/mã | ❌ | ✅ | ✅ | ✅ | ✅ |
| Mã mục (8 ký tự) trong danh sách | ❌ (hiện "Nhân vật · 1 era") | ✅ | ✅ | ✅ | ✅ |
| Badge việc theo mục | "Có era chờ duyệt" (trong code) | "Cần định nghĩa" | "Cần vẽ" | ✓ đã khoá | ✓ đã khoá |
| Số mục nhân vật thấy được | **7** (có NÔNG DÂN) | 6 | 6 | 6 | 6 |
| Tóm tắt mục ở cột phải | ✅ ảnh + Áp dụng/Ngoại hình/Tính cách/Trạng thái | ✅ | ✅ | ✅ ảnh + Mô tả/Tuổi/Ghi chú/Phiên bản | ✅ như Editor |
| Chọn era/biến thể ở danh sách | ✅ thẻ "Mặc định · Toàn series" | ✅ chip | ✅ chip | ✅ chip | ✅ chip |
| Mở hồ sơ đầy đủ | ✅ "Chi tiết / Sửa" | ✅ ("Mở hồ sơ đầy đủ" hoặc bấm mục) | ✅ | ❌ | ❌ |
| Thanh tiến trình Bản nháp → Đã nộp bản vẽ → Đã khoá Canon | ✅ | ✅ | ✅ | ❌ | ❌ |
| Bản vẽ tạo hình (góc xoay / góc nhìn & biểu cảm) | ✅ | ✅ | ✅ + "Tải bản vẽ lên" | ❌ | ❌ |
| Xuất hiện trong kịch bản (chương, số dòng, Đạt chuẩn) | ✅ | ✅ | ✅ ("Xuất hiện ở chương") | ❌ | ❌ |
| Phiên bản & nhật ký | ✅ panel + modal "Lịch sử phiên bản" | ✅ | "Lịch sử duyệt" | ✅ mục gập "Lịch sử phiên bản (2)" | ✅ như Editor |
| Trạng thái Canon đã khoá | ✅ | ✅ | ✅ | ✅ | ✅ |
| Nhận xét | chỉ đọc | ✅ đọc + gửi + Giải quyết/Trả lời | ✅ đọc + gửi + Trả lời | ❌ | ❌ |
| Tạo mục nháp / bản nháp mới / biến thể mới | ❌ (IMP-0.1: chỉ Writer) | ✅ | ❌ | ❌ | ❌ |
| Duyệt / yêu cầu sửa mục | ❌ | ❌ | ❌ | ✅ qua `BibleEntryReviewPanel` (không có mục nào chờ duyệt trong dữ liệu này nên chưa thấy trên màn) | ❌ |
| Thuật ngữ dịch theo ngôn ngữ (glossary) | ❌ | ❌ | ❌ | ❌ | ❌ |
| AI / consistency | không thấy trên màn danh sách | AI draft cho mục stub (`BibleStubAiDraftSection`, chưa kiểm tra) | — | — | — |
| Dark mode | — | ✅ khá ổn (ép `data-theme=dark`, cờ `VITE_ENABLE_DARK_MODE` đang tắt) | — | — | — |

## Phát hiện cần sửa

1. **Tab "Thuật ngữ dịch" (glossary theo ngôn ngữ của Tâm) không vào được từ màn Bible ở bất kỳ role nào.** `BibleGlossaryPanel` chỉ nằm trong nhánh danh sách cũ của `SeriesBibleView` (dòng 1476 trở đi, tab ở dòng 1676, panel ở dòng 1761). Nhánh này chỉ chạy khi role không phải Producer và route không truyền `renderContributorOverview`, nhưng route luôn truyền nó cho Writer/Artist, còn Editor/Letterer dùng `EditorSeriesBibleView`. `?tab=glossary` cũng không hiện tab. Hiện chỉ thấy glossary ở `TranslationDeskView`. Nhánh danh sách cũ (Canon Hub, chuyển lưới/danh sách, tab glossary) là code chết trên route Bible.
2. **Producer thấy 7 nhân vật, các role khác thấy 6** (thiếu NÔNG DÂN). Có thể do mục nháp/stub chưa công bố (đúng nghiệp vụ), nhưng chưa xác minh; nếu là cố ý thì Producer nên có badge cho biết mục đó chưa công bố.
3. **Producer gắn nhãn sai trong tóm tắt:** dòng "Tính cách" đang hiện nội dung "Ghi chú nhân vật & yêu cầu thiết kế" (chiều cao, kiểu tóc…). Producer cũng không hiện "Tuổi", trong khi Editor/Letterer hiện "Tuổi 20". Cùng một mục nhưng mỗi role đọc ra trường khác nhau.
4. **Producer không có ô tìm kiếm và không hiện mã mục.** Tab loại mục rỗng (Bối cảnh 0…) bấm không phản hồi. Kiểu tab và thẻ khác hẳn bốn role còn lại.
5. **Lỗi bố cục trong hồ sơ (Writer, rõ ở dark mode):** đầu thẻ nhận xét bị chồng chữ, ngày "26/11" đè lên nút "Giải quyết" ([writer-entry-detail-dark.png](writer-entry-detail-dark.png)). Cột "Thông số nhân vật" quá hẹp nên mỗi dòng ghi chú bị ngắt 2–3 lần.
6. **Artist/Editor/Letterer: dải chọn era ("1 era · Mặc định") lơ lửng phía trên thẻ tóm tắt, tách khỏi thẻ.** Ở Artist, nút "Nộp concept / Mở hồ sơ đầy đủ" lại nằm giữa dải era và thẻ ([artist-list.png](artist-list.png)).
7. **Editor không mở được hồ sơ đầy đủ** (không thấy bản vẽ các góc, xuất hiện trong kịch bản, nhận xét). Khi duyệt một mục, Editor có ít ngữ cảnh hơn Writer.
8. Không thấy key i18n thô trên các màn (VI). Console chỉ có lỗi chung (SignalR negotiate, 401 `/Auth/me` trước khi đăng nhập), không có lỗi riêng của Bible.

## Không kiểm tra được

- Màn duyệt của Editor (`BibleEntryReviewPanel`): Dragonball không có mục nào chờ duyệt.
- Dark mode thật: `VITE_ENABLE_DARK_MODE` đang tắt, nên ảnh dark được chụp bằng cách ép `data-theme=dark` trên `<html>`.
- Trạng thái rỗng/lỗi: các tab rỗng của Producer bấm không đổi nội dung, nên chưa thấy màn rỗng.

## Ảnh

| File | Nội dung |
|---|---|
| `producer-list.png` | Producer — danh sách (`ProducerBibleLayout`) |
| `producer-entry-detail.png` | Producer — hồ sơ BULMA, chế độ chỉ xem |
| `producer-revision-history.png` | Producer — modal lịch sử phiên bản |
| `writer-list.png`, `writer-list-full.png` | Writer — danh sách + Tạo mục nháp |
| `writer-entry-detail.png`, `writer-entry-detail-full.png` | Writer — hồ sơ BULMA, sửa được |
| `writer-list-dark.png`, `writer-entry-detail-dark.png` | Writer — dark mode |
| `artist-list.png` | Artist — danh sách (KRILLIN cần vẽ) |
| `artist-entry-detail.png` | Artist — hồ sơ BULMA với panel Artist |
| `editor-list.png` | Editor — danh sách + tóm tắt (không có hồ sơ) |
| `letterer-list.png`, `letterer-revision-history.png` | Letterer — chỉ xem + lịch sử phiên bản |
