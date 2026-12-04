# 14 · KHO SFX & CÔNG CỤ SFX (KỊCH BẢN, LETTERER, BẢN DỊCH) (`SFXT`)

> **Spec:** Module 2 (Nhánh B – Vector Layer), BR-05 (bóng 1-1 dòng kịch bản, gồm SFX), BR-11 (version element), BR-20 (`TEXT_OVERFLOW`), BR-02 & BR-10 (AI chỉ đề xuất), BR-34 (ấn bản ngôn ngữ). Hub chưa có `LETTERER_SPEC.md` (plan 12 nhắc tới file này nhưng nó không nằm trong `docs/`). Công thức warp lấy §3.2 của plan này làm chuẩn.
> **Nối tiếp:** `12_SFX_MULTILINGUAL_PLAN.md` (SFX-01..10, quyết định Q1–Q9 ngày 2026-12-01). Plan này **không lặp lại** khảo sát công cụ mã nguồn mở và font ở plan 12. Nó bổ sung phần plan 12 chưa có: thư viện SFX dùng lại, biến dạng (warp/nghiêng), chế độ hiển thị gốc/dịch/song song, quy trình duyệt và hiển thị SFX khi xuất bản.
> **Liên quan:** TASK-14 (SFX, task cha), TASK-10 (TRN, đã xong), TASK-11 (màn Letterer, đã xong), TASK-21.9 (bug bàn chữ).
> **Repo:** `PanelForge_FA26SE251` (BE), `panelforge-fe` (FE). Không có phần Mobile.
> **Lập ngày:** 2026-12-03 · **Trạng thái:** nghiên cứu + kế hoạch, chưa code. Đọc code trên nhánh `trungkien` của BE và FE.

---

## 0. Tóm tắt

1. **SFX vẫn là element `SOUND_EFFECT`, không tạo loại element mới.** Các thuộc tính riêng của SFX (biến dạng, nghiêng, viền kép) thêm vào `TextStyle` dưới dạng trường nullable, giống cách plan 12 thêm hình bóng. Bản dịch tiếp tục nằm trên lớp bản dịch theo ngôn ngữ, liên kết về SFX gốc qua `SourceElementId` (đã có).
2. **Giai đoạn A và B của plan 12 phần lớn đã xong** trong TASK-10/TASK-11: thanh trượt nghiêng −45°…45°, ba màu SFX, bật/tắt viền, "Vừa bóng", `TranslationDisposition` (Thay thế / Giữ gốc / Không áp dụng) và đặt hàng loạt SFX của trang. Còn thiếu: trường `Gloss` (Q1 đã chốt nhưng chưa làm), thư viện SFX, warp, chế độ xem song song, gợi ý AI riêng cho SFX.
3. **Một kho SFX nhỏ (khoảng 40–80 mục) dùng chung cả hệ thống, chỉ Admin soạn** (Kiên chốt ngày 2026-12-03). Kho là bảng dữ liệu riêng, không dùng Bible hay `TypographyPreset`. Mỗi mục là một âm hay dùng (vd "ẦM", "VÚT", "THÌNH THỊCH"), có **biến thể theo ngôn ngữ**: chữ, phiên âm, nghĩa, **font**, **bậc cỡ** S/M/L/XL, kiểu gợi ý (§3.0).
4. **Trọng tâm là ô nhập SFX `SfxInput`:** gõ chữ có gợi ý từ kho, chọn font (xem trước bằng chính font đó), chỉnh cỡ theo bậc (kịch bản) hoặc px (Letterer). Một component dùng ở bàn viết kịch bản, bàn chữ, bàn dịch và màn Admin. Dòng kịch bản `Sfx` lưu mục kho, font và bậc cỡ Writer chọn, làm điểm xuất phát cho Letterer. Bàn dịch đề xuất chữ tương đương từ kho, không phải AI, không tốn quota, vẫn cần người bấm "Dùng".
5. **Warp dùng tham số, không dùng lưới (mesh).** Có một bộ cong cố định (cung, vòm, sóng, phình, cờ, dâng) và một hệ số −1..1. Mỗi ký tự được đặt và xoay theo một công thức chung, nên overlay FE (SVG), ảnh xuất FE (Canvas 2D) và ảnh xuất BE (Skia) cho cùng kết quả. Có bộ ảnh mẫu (golden) đối chiếu giữa ba nơi vẽ. Mesh warp tự do như Clip Studio không đồng bộ được giữa ba nơi vẽ và không lưu gọn trong event.
6. **Font SFX lấy từ một danh mục font cố định trong mã** (chỉ font OFL đã kiểm hệ chữ), không cho tải font tuỳ ý lên.
7. **Không đổi state machine nào.** Duyệt SFX đi qua cổng có sẵn: Editor duyệt trang chữ (bản gốc) và duyệt trang bản dịch (TRN). Plan chỉ thêm điều kiện kiểm khi nộp và công cụ xem cho Editor.

---

## 1. Tham khảo bên ngoài (tóm tắt bằng lời của plan)

### 1.1. Comic Book FX (comicbookfx.com)
- Đây là **cơ sở dữ liệu tra cứu** SFX trong comic Mỹ (khoảng 3.271 hiệu ứng từ 322 đầu truyện, phần lớn từ thập niên 1960 trở đi). Mỗi mục gắn với truyện và số phát hành, có cột **thẻ (tag)** và mô tả. Trang cho tìm kiếm nâng cao, duyệt theo hiệu ứng, theo thẻ và theo truyện. Một hiệu ứng có thể có nhiều **biến thể** (bản in lại khác màu, khác nét chữ).
- Trang không hướng dẫn font, viền hay warp, cũng không bàn chuyện chuyển ngữ.
- Hình ảnh thuộc bản quyền của nhà xuất bản, trang chỉ dùng cho mục đích giáo dục phi lợi nhuận và không có giấy phép cho dữ liệu → **PanelForge không lấy dữ liệu hay hình**.
- **Điều học được:** tổ chức thư viện theo *thẻ + mô tả nghĩa*, và gom các biến thể vào một mục. Áp vào kho SFX của hệ thống: một mục = một âm (vd "ẦM"), có thẻ loại, nghĩa, và nhiều biến thể kiểu (preset).

### 1.2. Quy ước lettering (Blambot – trang thuật ngữ lettering comic)
- SFX dùng kiểu chữ thể hiện **cường độ và tính chất** của âm.
- SFX **rỗng ruột** (chỉ viền, giữa trong suốt để thấy tranh) là cách dùng khi chật chỗ hoặc cần tác động mạnh mà không che tranh.
- Tránh **tiếp tuyến**: SFX chạm sát mép một vật khác mà không đè lên hẳn nhìn như lỗi.
- Dấu chấm than trong SFX là lựa chọn phong cách, nhiều letterer hạn chế dùng.
- Lời thoại tiếng nước ngoài được đánh dấu bằng ngoặc nhọn, kèm chú thích biên tập ở lần xuất hiện đầu. Cách này gần với "giữ gốc + chú thích nhỏ".
- **Áp vào PanelForge:** thêm tuỳ chọn "rỗng ruột" (`FillOpacity = 0` + viền), và cảnh báo tiếp tuyến khi kiểm vùng cấm (khoảng cách tới mép khung < ngưỡng nhưng không đè).

### 1.3. Chuyển ngữ SFX manga (xuất bản chính thức, scanlation, từ điển)
- Nhà xuất bản dùng **cả hai cách**, tuỳ SFX có phải một phần của tranh hay không:
  - **Thay thế:** xoá chữ Nhật vẽ tay rồi vẽ lại SFX bằng ngôn ngữ đích. Cách này tốn công và cần file có lớp, mà file lớp thường không có.
  - **Giữ gốc + chú thích nhỏ** đặt cạnh SFX hoặc ở lề, có khi gom vào bảng chú giải cuối sách. Có nhà xuất bản chèn thêm phiên âm romaji giữa bản gốc và bản dịch, và nhiều độc giả chê cách này rối.
  - **Bỏ hẳn không dịch SFX:** vd dòng "100% Authentic" của Tokyopop năm 2002 làm theo yêu cầu của độc giả.
- Ý kiến cộng đồng scanlation chia hai phe. Một phe cho rằng nhóm dịch khó vẽ lại đúng tinh thần SFX gốc, nên để nguyên và đặt bản dịch cạnh bên. Phe kia muốn thay hẳn với SFX dạng chữ trơn.
- Scanlation để người dịch kiểu chữ (typesetter) chọn font, người làm sạch (cleaner) xoá chữ gốc và vẽ lại tranh bên dưới khi cần.
- **The JADED Network** có từ điển SFX Nhật → Anh khoảng 2.000 mục, tra theo âm đầu kana, kèm ví dụ trong ngữ cảnh truyện. Từ điển này chỉ giải nghĩa, không hướng dẫn cách vẽ chữ.
- **Áp vào PanelForge:** ba chế độ của plan 12 (Thay thế / Giữ gốc + chú thích / Không áp dụng) khớp với thực tế ngành. Mặc định **không** chèn phiên âm vào ảnh xuất bản (tránh lỗi rối của cách xuất bản kể trên). Phiên âm chỉ lưu trong kho SFX để người dịch tra cứu. Vì PanelForge tự sản xuất tranh với chữ nằm ở lớp vector riêng, việc "xoá chữ gốc" chỉ còn là chuyện của SFX Artist vẽ tay (đã chốt Q6: vẽ trên lớp riêng).

### 1.4. Công cụ vẽ (Clip Studio Paint)
- SFX thường được **uốn theo đường chuyển động**. Clip Studio làm việc này bằng hai cách: đổi chữ sang vector rồi dùng Biến dạng lưới (Mesh Transformation), hoặc raster hoá bản sao lớp chữ rồi dùng Puppet Warp để bẻ từng ký tự. Thêm hiệu ứng **viền (Border)** hoặc nhân đôi lớp chữ để chữ nổi trên tranh.
- **Áp vào PanelForge:** cả hai cách đều phá cấu trúc chữ (sau đó không sửa được nội dung, không dịch được). PanelForge cần chữ **sửa được và dịch được** trên mọi ngôn ngữ, nên chọn warp tham số áp lên chữ còn sống (§3.2). "Nhân đôi lớp chữ để có viền" tương ứng với viền kép (viền trong + viền ngoài).

---

## 2. Hiện trạng (đọc code nhánh `trungkien`, 2026-12-03)

Đường dẫn FE tính từ `panelforge-fe/src/`, BE tính từ `PanelForge_FA26SE251/src/`.

### 2.1. Đã có

| Hạng mục | Bằng chứng |
|---|---|
| `SOUND_EFFECT` là element chữ: gắn dòng kịch bản, có lớp dịch, kiểm tràn | BE `PanelForge.Domain/Entities/Content/Page.cs:24-27` |
| `TextStyle`: font (4 font Latin/Việt), cỡ 14–160, đậm/nghiêng, màu, viền chữ 0–12, giãn dòng, preset (nhãn), hình bóng `spiky`/`none`…, nền + độ đục, viền bóng, đuôi | BE `Entities/Content/TextStyle.cs` |
| Kiểu SFX mặc định Bangers 56px đỏ viền trắng 4px (FE và BE khớp) | FE `shared/lib/lettering/textStyle.ts` (`PRESET_DEFS` key `sfx`); BE `Infrastructure/Exports/SkiaPageLetteringCompositor.cs:144` |
| Khối "Hiệu ứng âm thanh" ở bảng Thuộc tính: 3 màu (`SFX_COLORS`), bật/tắt viền (`SFX_OUTLINE`), thanh nghiêng −45°…45° bước 5° (Q3), cỡ vừa bóng (`fitFontSize`) | FE `roles/letterer/components/LettererPropertyPanel.tsx:29-30,63-64,116-124,298-327` |
| Xoay lưu qua `moveElement.newRotation`; overlay vẽ `rotate()` | FE `shared/features/lettering/useLetteringBalloons.ts:1268-1287`; `LetteringBalloonOverlay.tsx:482` |
| Đặt hàng loạt SFX chưa đặt của trang | FE `roles/letterer/components/LettererLetterPanels.tsx:98-116` |
| `TranslationDisposition` Pending/Translated/KeepOriginal/NotApplicable. KeepOriginal và NotApplicable cần lý do 1–500 ký tự. KeepOriginal chép chữ gốc | BE `Domain/Enums/TranslationDisposition.cs`; `Page.cs:360-385` |
| UI chọn Giữ gốc / Không áp dụng trên ô dịch | FE `roles/letterer/components/TranslationCellList.tsx:325-425`; `roles/letterer/hooks/useTranslationDesk.ts:630-640` |
| Lớp dịch có vị trí, góc, kiểu riêng theo ngôn ngữ (Q8) | BE `Page.cs` `UpsertTranslationElement` |
| Duyệt bản dịch theo trang (Letterer nộp trang, Editor duyệt trang, Producer duyệt ấn bản) | BE `Application/Features/Chapters/Commands/Editions/*PageTranslation*`; FE `roles/editor/views/production/TranslationsTab.tsx` |
| Độc giả đọc theo ngôn ngữ. Ảnh trang ghép ở server theo `?lang=` | BE `Application/Features/Catalog/PublicReaderQueries.cs:50-72` |
| `TypographyPreset` cấp Series có `UsageType = SoundEffect`, CRUD đầy đủ. FE chỉ dùng ở modal preset của Producer | BE `Domain/Entities/Content/TypographyPreset.cs`, `Application/Features/TypographyPresets/*`; FE `roles/producer/modals/SeriesPresetsModal.tsx` |
| Mục loại `SOUND_EFFECT` trong master data ghi `canRotate: true`, `hasOutline: true` | BE `Infrastructure/Persistence/Seeders/MasterDataSeeder.cs:32` |

### 2.2. Thiếu

| # | Thiếu | Hệ quả |
|---|---|---|
| T1 | **Không có trường `Gloss`** (Q1 đã chốt, grep `Gloss` trong BE/FE không thấy) | "Giữ gốc + chú thích nhỏ" mới chỉ giữ được gốc, chưa có chú thích |
| T2 | **Không có warp, nghiêng (skew), viền kép, rỗng ruột** trong `TextStyle` | SFX chỉ thẳng hàng, khác xa SFX manga thật |
| T3 | **Letterer không dùng `TypographyPreset` của Series**. Preset FE là hằng số cứng, chỉ có một kiểu `sfx` | Mỗi chương tự chỉnh lại màu/cỡ, các chương không thống nhất. Preset Producer tạo ra không có tác dụng ở bàn chữ |
| T4 | `TypographyPreset` thiếu màu, viền, hình bóng. Các trường này nằm trong `TextStyle` nhưng không có trong preset | Preset Series chưa đủ để làm kiểu SFX |
| T5 | **Không có kho SFX** (chữ gốc, phiên âm, nghĩa, font, cỡ, chữ tương đương theo ngôn ngữ). Ô nhập SFX không chọn font hay cỡ ngay khi gõ | Người dịch tự nghĩ từ tượng thanh mỗi lần, các chương không thống nhất |
| T6 | **Bàn dịch không có chế độ xem song song** (bản gốc mờ dưới bản dịch). Editor cũng không có | Khó đặt SFX dịch đúng chỗ SFX gốc. Khó duyệt |
| T7 | **Không có gợi ý AI riêng cho SFX** (SFX-06 plan 12). Dịch nhanh của TRN dịch SFX như câu thường | Kết quả kém với từ tượng thanh |
| T8 | Không có kiểm SFX khi nộp: SFX "tiếp tuyến" mép khung, gloss đè vùng cấm | Lỗi hình thức lọt qua duyệt |

---

## 3. Thiết kế

### 3.0. Kho SFX dùng chung cả hệ thống (nhỏ) và ô nhập SFX

Kiên chốt ngày 2026-12-03: **một kho nhỏ dùng chung cho cả hệ thống**. Trọng tâm là **ô nhập SFX**: gõ chữ (hoặc chọn từ kho), **chọn font**, **chỉnh cỡ**, xem trước ngay. Kho theo Studio/Series và luồng đề xuất/duyệt mục kho **không làm đợt này** (để sau, xem Q-T12).

**Kho (BE, `PanelForge.Domain/Entities/Content/`)** — chỉ Admin soạn, mọi người dùng trong hệ thống đọc:

| Entity | Trường | Ghi chú |
|---|---|---|
| `SfxEntry` | `Id`, `Key` (slug duy nhất), `Category`, `Intensity` (1 nhẹ · 2 vừa · 3 mạnh), `UsageNote` (≤ 300 ký tự), `IsArchived`, `Version` | Khoảng **40–80 mục** phổ biến (không phải từ điển lớn) |
| `SfxVariant` | `SfxEntryId`, `Language` (mã `ContentLanguages`), `Text` (≤ 24 ký tự), `Reading?` (phiên âm Latin), `Meaning?` (≤ 120 ký tự), `IsPrimary`, `FontFamily`, `SizeLevel`, `Style?` (`TextStyle` gợi ý đầy đủ, nullable) | Mỗi ngôn ngữ có đúng một biến thể `IsPrimary`. `FontFamily` và `SizeLevel` là bắt buộc vì đây là thứ người dùng cần nhất |

- **`Category` (enum, cố định):** `Impact`, `Explosion`, `Motion`, `Mechanical`, `Nature`, `Body`, `Emotion`, `Silence`, `Voice`, `Comedic`.
- **Seed:** đội tự soạn, mỗi mục có biến thể `vi` và `en` (thêm `ja` khi có người soạn, chỉ để tra cứu, chưa mở ấn bản `ja` theo Q5). **Không chép** dữ liệu từ comicbookfx.com hay JADED. Seed idempotent theo `Key` trong `MasterDataSeeder`. Admin sửa qua màn quản lý đơn giản (§3.3 mục 2b).
- **Không xoá cứng:** mục đã được tham chiếu chỉ được lưu trữ (`IsArchived`).
- **API (CQRS, `Features/SfxLibrary/`):** `SearchSfxEntries` (q theo chữ/phiên âm/nghĩa, category, language), `GetSfxEntry`, và cho Admin `Create/Update/ArchiveSfxEntry`, `Upsert/RemoveSfxVariant`. Sửa dùng `Version` (409 khi lệch, BR-11). `GetFontCatalog` (§3.7).

**Cỡ SFX theo bậc (`SizeLevel`), quy ra px theo khổ trang.** Writer không biết khổ trang và cũng không cần chọn px, nên kho và kịch bản lưu bậc. Letterer đặt ra trang thì quy bậc ra px, rồi tinh chỉnh px như hiện tại.

| Bậc | Tên | px = chiều cao trang × | Trang 1800px |
|---|---|---|---|
| `S` | Nhỏ | 0.025 | 45 |
| `M` | Vừa | 0.04 | 72 |
| `L` | Lớn | 0.06 | 108 |
| `XL` | Rất lớn | 0.085 | 153 |

Kết quả luôn kẹp trong `MinFontSize..MaxFontSize` (14..160) của `TextStyle`. Hệ số đã chốt ở Q-T14, chỉnh lại sau khi thử trên trang thật.

**Ô nhập SFX (`SfxInput`, component dùng chung ở `src/shared/features/lettering/`):**
- Một ô chữ với **gợi ý từ kho khi gõ**: khớp chữ, phiên âm, nghĩa, hiện tối đa 8 mục, mỗi mục xem trước bằng đúng font của biến thể.
- **Chọn font**: danh sách font SFX trong danh mục (§3.7), lọc theo hệ chữ của ngôn ngữ đang nhập, mỗi dòng **hiển thị tên font bằng chính font đó và bằng chữ đang gõ**.
- **Chỉnh cỡ**: 4 nút bậc S/M/L/XL. Ở màn Letterer có thêm thanh px 14..160 và nút "Vừa bóng" (đã có).
- **Xem trước trực tiếp** chữ với font, cỡ, màu, viền hiện tại, trên nền giấy và trên ảnh khung (ở màn Letterer).
- Bàn phím: `↑/↓` chọn gợi ý, `Enter` áp, `Esc` đóng. `Ctrl+[` / `Ctrl+]` giảm/tăng một bậc cỡ.
- Dùng ở: dòng `sfx` của bàn viết kịch bản, bảng Thuộc tính của Letterer, ô dịch SFX, và màn quản lý kho của Admin.

**Liên kết với chỗ dùng:**
- `ScriptLine` (Kind `Sfx`) thêm `SfxEntryId?`, `SfxFontFamily?`, `SfxSizeLevel?`. Đây là **gợi ý của Writer** cho Letterer, không phải kiểu cuối cùng. Kịch bản bị khoá (`IsScriptFrozen`) thì không đổi được, theo luật đóng băng hiện có.
- Letterer đặt SFX từ dòng kịch bản → kiểu khởi đầu = `Style` của biến thể (nếu có), ghi đè bằng font và bậc cỡ của dòng kịch bản (nếu Writer đã chọn), quy bậc ra px theo khổ trang. Sau đó Letterer chỉnh tự do.
- Bàn dịch: SFX gốc có `SfxEntryId` và kho có biến thể ngôn ngữ đích → hiện khối "Từ kho SFX" (chữ + font + cỡ gợi ý). Người dịch bấm "Dùng" thì mới ghi bóng dịch (`Translated`). Nguồn ghi bằng giá trị mới `SfxLibrary` của enum `TranslationProvider`, hoặc để null nếu không thêm giá trị enum (Q-T9). Không qua `AiSuggestion` vì đây không phải AI.

### 3.1. Mô hình dữ liệu SFX trên trang

**Không thêm loại element, không đổi state machine.** Mọi trường mới đều nullable (event cũ đọc ra null = hành vi cũ).

| Trường | Nằm ở | Kiểu / miền giá trị | Ý nghĩa |
|---|---|---|---|
| `Warp` | `TextStyle` | `none` \| `arc` \| `arch` \| `wave` \| `bulge` \| `flag` \| `rise` | Dáng cong của dòng chữ |
| `WarpAmount` | `TextStyle` | −1..1 (bước 0.05) | Độ cong. Âm = cong ngược |
| `Skew` | `TextStyle` | −30..30 độ | Nghiêng chữ kiểu "lao tới" (khác `Rotation` xoay cả khối) |
| `OuterStrokeColor`, `OuterStrokeWidth` | `TextStyle` | #RRGGBB, 0..16 | Viền ngoài thứ hai (viền kép kiểu SFX manga). Viền trong vẫn là `StrokeColor/StrokeWidth` |
| `TextOpacity` | `TextStyle` | 0..1, null = 1 | Độ đục ruột chữ. 0 + viền = SFX rỗng ruột (Q-T4). `FillOpacity` hiện có là của nền bóng, không dùng lại |
| `LetterSpacing` | `TextStyle` | −0.1..0.5 em, null = 0 | Giãn chữ. Rẻ vì chữ SFX đã đặt theo từng grapheme (§3.2). Mở lại Q4 của plan 12 (Q-T10) |
| `Taper` | `TextStyle` | −1..1, null = 0 | Cỡ chữ to dần (dương) hoặc nhỏ dần (âm) từ ký tự đầu tới cuối, kiểu "ầm ẦM ẦM". Hệ số co giãn grapheme = 1 + Taper·(u − 0.5) |
| `Gloss` | Bóng dịch (`TranslationElement`) | ≤ 40 ký tự, chỉ khi `KeepOriginal` | Chú thích nhỏ cạnh SFX gốc (Q1) |
| `GlossX`, `GlossY` | Bóng dịch | px trang, null = tự đặt ngay dưới SFX | Cho Letterer kéo chú thích ra khỏi vùng cấm |

**Gốc và bản dịch liên kết như sau:** SFX gốc là element `SOUND_EFFECT` trên trang. Mỗi ngôn ngữ có một bóng dịch với `SourceElementId` trỏ về SFX gốc, có `Disposition`, chữ, kiểu, vị trí và góc riêng (Q8). Khi ghép ảnh ngôn ngữ L:
- `Translated` → vẽ bóng dịch, **ẩn** SFX gốc.
- `KeepOriginal` → vẽ SFX gốc, thêm `Gloss` nếu có (font thoại của ngôn ngữ L, cỡ tối thiểu 14, viền trắng mỏng).
- `NotApplicable` → vẽ SFX gốc, không chú thích.
- `Pending` → không cho nộp trang (luật TRN đang có).

**Thư viện SFX** = Kho SFX ở §3.0 (thay cho phương án `TypographyPreset` + Bible). Áp kiểu từ kho thì FE chép `Style` của biến thể vào element và ghi `Preset = khoá mục kho`. Sửa mục kho **không** tự cập nhật element đã đặt (không có hiệu ứng ngầm). Có nút "Áp lại kiểu kho cho SFX của chương" chạy tường minh, mỗi element một version (BR-11).

**Dòng kịch bản ↔ kho ↔ element:** xem §3.0 (`ScriptLine.SfxEntryId/SfxFontFamily/SfxSizeLevel`). Element `SOUND_EFFECT` đặt từ dòng đó kế thừa liên kết qua `ScriptLineId` (đã có, BR-05), nên không cần thêm trường trên element.

### 3.2. Warp tham số — một công thức cho ba nơi vẽ

- Đo chữ như hiện tại (`layoutBalloonText`). Mỗi grapheme có tâm `(x, y)` trong hộp chữ chuẩn hoá (u = 0..1 theo bề ngang).
- Tính độ dời dọc `dy = A·h·f(u)` và góc tiếp tuyến `θ = atan(A·h·f'(u)/w)`. Với `bulge` thì tính thêm hệ số co giãn `s(u)`. Bảng `f`:
  `arc`: 4u(1−u) · `arch`: −4u(1−u) · `wave`: sin(2πu)/2 · `flag`: sin(2πu)·(u) · `rise`: u − 0.5 · `bulge`: dy = 0, s(u) = 1 + A·4u(1−u)·0.5.
- Mỗi grapheme được vẽ bằng `translate(x, y+dy) rotate(θ) scale(s)`, sau đó áp `Skew` lên cả dòng.
- FE overlay: vẽ SVG `<text>` từng grapheme (chỉ khi `Warp ≠ none`, còn lại giữ đường vẽ DOM hiện tại). FE xuất ảnh: Canvas 2D `setTransform` từng grapheme. BE: Skia `SKCanvas.Concat` từng grapheme.
- **Hộp bao để kiểm tràn và vùng cấm** = hộp bao của các grapheme sau biến đổi, rồi xoay theo `Rotation`.
- **Đồng bộ:** công thức ở mục này là chuẩn. Kèm 6 bộ test vector trong một file JSON đặt ở repo BE, FE chép sang khi làm TASK-14.5 (chữ, kiểu → toạ độ, góc từng grapheme, sai số ≤ 0.5px). FE (Vitest) và BE (xUnit) cùng chạy một bộ vector. Thêm ảnh golden cho từng warp ở BE.
- **Giới hạn:** không làm mesh tự do, không làm chữ chạy theo đường Bézier vẽ tay (TypeBubbleX có, nhưng không lưu gọn và không đồng bộ được Skia).

### 3.3. UI

Theo `DESIGN_RULES.md`: dùng primitive `src/shared/ui/`, icon Lucide, cam studio cho hành động chính, violet chỉ cho AI, chữ ≥ `text-xs`, mọi chuỗi song ngữ vi/en.

**Ô nhập + bộ chỉnh SFX dùng chung.** `SfxInput` (§3.0: chữ, gợi ý kho, font, cỡ) là phần **ưu tiên làm trước**. `SfxStyleControls` là phần chỉnh nâng cao: tách khối "Hiệu ứng âm thanh" hiện ở `LettererPropertyPanel.tsx` thành component trong `src/shared/features/lettering/`, dùng ở bảng Thuộc tính của Letterer, màn quản lý kho của Admin và ô dịch SFX. Nhờ vậy kiểu soạn trong kho và kiểu chỉnh trên trang là cùng một bộ công cụ. `SfxStyleControls` gồm:
- **Chữ:** font và cỡ lấy từ `SfxInput` (danh mục §3.7, lọc theo hệ chữ của ngôn ngữ), đậm.
- **Màu:** 3 màu nhanh (đã có) + ô màu hex.
- **Viền:** viền trong (đã có), viền ngoài (màu + độ dày), rỗng ruột.
- **Dáng:** Dáng chữ (7 dáng, biểu tượng SVG tĩnh) + Độ cong −1..1, Nghiêng chữ −30°…30°, To dần/Nhỏ dần (`Taper`), Giãn chữ (`LetterSpacing`).
- **Khối:** Góc xoay (đã có, −45°…45°), Lên trên / Xuống dưới (`ZIndex`), Vừa bóng (đã có).
- **Xem trước trực tiếp** với chữ đang chọn. Chỉ lưu khi thả tay (quy tắc canvas). Nút "Về mặc định".
- Đặt SFX **dưới tranh** không làm được, vì lớp chữ luôn nằm trên ảnh trang (Q-T5).

0. **Bàn viết kịch bản (Writer, `ScreenplayFlowEditor` TipTap):**
   - Dòng `sfx` (đã có, kể cả mẫu chèn nhanh `insertQuickTemplate('sfx')`) dùng `SfxInput`. Gõ chữ thì hiện gợi ý từ kho. Bên cạnh có **ô chọn font** và **4 nút cỡ S/M/L/XL**. Chữ của dòng hiện ngay bằng font và cỡ tương đối đã chọn (cỡ trong kịch bản chỉ thu theo tỉ lệ, không theo px trang).
   - Chọn từ kho → chữ của biến thể chính trong ngôn ngữ gốc của Series, font và bậc cỡ của biến thể, lưu `SfxEntryId`. Dòng hiện chip nhỏ "Kho: <khoá>". Sửa chữ thì chip đổi thành "đã chỉnh". Gõ chữ tự do (không có trong kho) vẫn chọn được font và cỡ.
   - Gợi ý AI "SFX tiếp theo" (đã có) ưu tiên trả mục kho khớp trước khi sinh chữ mới (Q-T13).
1. **Letterer, bảng Thuộc tính:** `SfxInput` ở đầu khối SFX (đổi chữ, font, cỡ px, áp mục kho), bên dưới là `SfxStyleControls`. Đặt SFX từ dòng kịch bản → kiểu khởi đầu theo §3.0 (biến thể kho, rồi ghi đè bằng font và bậc cỡ của Writer).
2. **"Áp cho mọi SFX của trang/chương"** (font, hoặc toàn bộ kiểu): gọi tuần tự, mỗi element một version, gặp 409 thì dừng và báo số đã áp.
2b. **Màn quản lý kho (Admin, màn cấu hình nền tảng):** danh sách mục lọc theo Loại/Ngôn ngữ. Soạn mục gồm khoá, loại, cường độ, ghi chú dùng, và bảng biến thể theo ngôn ngữ (chữ, phiên âm, nghĩa, font, bậc cỡ, kiểu qua `SfxInput` + `SfxStyleControls`). Lưu trữ mục. Màn này gọn, không có luồng duyệt.
3. **Bàn dịch (L12):** thêm thanh chuyển chế độ xem cho SFX:
   - **Gốc**: chỉ lớp gốc.
   - **Dịch**: ảnh như độc giả sẽ thấy (theo Disposition).
   - **Song song**: SFX gốc mờ 35% nằm dưới bản dịch, để đặt bản dịch trùng hướng và cỡ.
   - Ô dịch SFX có thêm ô **Chú thích** (khi chọn Giữ gốc) và tay nắm kéo vị trí chú thích.
   - Nút **"Lấy dáng từ bản gốc"** chép `Warp/WarpAmount/Skew/Taper/Rotation` từ SFX gốc sang bóng dịch (ý tưởng "ước lượng kiểu từ bản gốc" của BallonsTranslator, plan 12 §1.1).
   - Ô dịch SFX dùng `SfxInput`, nên người dịch chọn được font hợp hệ chữ của ngôn ngữ đích và chỉnh cỡ.
   - Khối **"Từ kho SFX"** (khi SFX gốc có liên kết kho): hiện biến thể của ngôn ngữ đích kèm xem trước font và cỡ, bấm "Dùng" để ghi bóng dịch (§3.0).
4. **Editor** (màn duyệt trang chữ và tab Bản dịch E12): cùng thanh chế độ xem Gốc/Dịch/Song song (chỉ đọc). Bộ lọc "Chỉ SFX" làm nổi các SFX trên trang. Nhận xét dùng ghim nhận xét trang (`PageComments`) có sẵn.

### 3.4. Luồng duyệt với Editor (không thêm trạng thái)

- **Bản gốc:** SFX đi cùng trang chữ trong cổng duyệt hiện có. Khi nộp trang, BE kiểm thêm: hộp bao SFX sau warp không tràn khung trang, có cảnh báo tiếp tuyến với mép khung (khoảng cách 0 < d < 6px → **cảnh báo**, không chặn).
- **Bản dịch:** nộp trang dịch thì chặn khi còn SFX `Pending` (đã có) và khi `Gloss` vượt 40 ký tự hoặc đè vùng cấm (**chặn**, giống chữ tràn cứng theo QĐ 6 của TASK-10.1). Editor trả sửa bằng ghim nhận xét trên SFX đó.
- **Kho SFX:** chỉ Admin sửa, không có luồng đề xuất/duyệt trong đợt này (Q-T12).

### 3.5. AI hỗ trợ (hợp với PanelForge.AI hiện có)

- Dùng lại đường dịch TRN (provider Gemini/OpenAI/Azure, quota dịch, `AiSuggestion` theo Q7). **Không thêm provider.**
- Prompt riêng cho `SOUND_EFFECT`. Đầu vào: chữ SFX gốc, mô tả hành động của khung (dòng kịch bản), các mục kho SFX khớp, ngôn ngữ đích. Đầu ra: phiên âm, nghĩa ngắn, 2–3 chữ tương đương (≤ 12 ký tự) và một phương án "giữ gốc + chú thích".
- Kết quả là `AiSuggestion`. Chỉ khi Letterer bấm "Dùng" mới ghi vào bóng dịch (và ghi `AiSuggestionDecision`). Chỉ bật với provider LLM: LibreTranslate dịch theo từ nên kết quả với SFX rất kém.
- Gợi ý **dáng/warp** bằng AI: **không làm**. Không có tín hiệu hình ảnh đáng tin, và dễ thành trang trí vô nghĩa (AGENTS.md §7.2).

### 3.6. Xuất bản

- **Ảnh độc giả và CBZ/PDF theo ngôn ngữ**: ghép ở server (`SkiaPageLetteringCompositor`) theo luật Disposition ở §3.1, gồm cả warp/nghiêng/viền kép/gloss. Ảnh gốc (`lang = original`) không đổi.
- **Không** đưa phiên âm vào ảnh. **Không** sinh trang chú giải cuối chương trong đợt này (Q-T6).
- Reader: có thể thêm nút "Xem bản gốc" dùng ảnh `lang=original` có sẵn. Đây là việc của plan 07, chỉ ghi lại ở đây (Q-T7).
- Font: theo danh mục §3.7. Ảnh xuất BE chỉ vẽ được font có file TTF trong `Exports/Fonts`.

### 3.7. Danh mục font

- **Một danh mục cố định trong mã**, thay cho `TextStyle.AllowedFonts` 4 font hiện nay. Mỗi font có: tên family, file TTF ở BE, các hệ chữ hỗ trợ (`latin`, `vietnamese`, `japanese`…), vai trò (`dialogue` | `sfx` | cả hai), giấy phép (chỉ OFL), file `OFL-*.txt`. BE phát danh mục qua API (`GetFontCatalog`), để FE lọc font theo ngôn ngữ của ấn bản/biến thể và tự nạp font từ Google Fonts.
- **Không cho studio tải font lên:** rủi ro giấy phép (nhiều font comic thương mại cấm nhúng vào app/web), và server phải giữ file để Skia vẽ. Muốn thêm font thì đội thêm vào danh mục kèm bằng chứng giấy phép (Q-T11).
- **Ứng viên font SFX** (phải kiểm `ofl/<font>/METADATA.pb` của `google/fonts` có subset `vietnamese` trước khi thêm, và kiểm bằng mắt dấu tiếng Việt trên chữ hoa):
  - Đã kiểm ở plan 12: **Bangers** (đang dùng, có `vietnamese`), **Dela Gothic One** (`japanese` + `vietnamese`).
  - Chưa kiểm: Bungee, Luckiest Guy, Rubik Mono One, Black Ops One, Chakra Petch, Sigmar One.
  - Mục tiêu đợt đầu: 6–8 font SFX phủ các sắc thái mạnh/khối, tròn/vui, sắc/máy móc, viết tay. Font CJK khác chỉ thêm khi mở ấn bản CJK (Q5).
- **Hệ chữ ↔ ngôn ngữ:** chọn font không có hệ chữ của ngôn ngữ thì FE cảnh báo, BE `Validated()` từ chối khi lưu bóng dịch.

---

## 4. Các đợt triển khai

BE và FE làm độc lập được nhờ **hợp đồng chốt trước trong plan này** (§3.0, §3.1, §3.2). FE dựng `SfxInput` trên dữ liệu giả trong lúc BE làm kho.

| ID | Repo | Nội dung | Phụ thuộc | Ghi chú |
|---|---|---|---|---|
| **SFXT-K1** (TASK-14.4) | BE, DB, QA | Kho SFX hệ thống: `SfxEntry`, `SfxVariant`, migration, seed 40–80 mục (`vi`, `en`), API tìm kiếm + Admin CRUD. Danh mục font (`GetFontCatalog`, thay `AllowedFonts`) + file TTF/OFL của font SFX mới. `ScriptLine` thêm `SfxEntryId`, `SfxFontFamily`, `SfxSizeLevel` | — | **Ưu tiên 1** |
| **SFXT-I1** (TASK-14.11) | FE, QA | Component `SfxInput` (gợi ý kho, chọn font xem trước bằng chính font, cỡ S/M/L/XL và px, phím tắt) + gắn vào dòng `sfx` của bàn viết kịch bản | Hợp đồng §3.0; merge sau SFXT-K1 | **Ưu tiên 1**, làm song song K1 bằng dữ liệu giả |
| **SFXT-I2** (TASK-14.8) | FE, QA | `SfxInput` ở bảng Thuộc tính Letterer (quy bậc ra px, áp kiểu khởi đầu từ dòng kịch bản), "Áp cho mọi SFX", ô dịch SFX + khối "Từ kho SFX", màn quản lý kho của Admin | SFXT-I1, SFXT-K1 | **Ưu tiên 2** |
| **SFXT-F1** (TASK-14.1) | FE, QA | Thanh chế độ xem Gốc/Dịch/Song song ở bàn dịch và E12. Nút Lên trên/Xuống dưới | — | Làm ngay được |
| **SFXT-B2** (TASK-14.3) | BE, DB, QA | `Gloss`, `GlossX`, `GlossY` trên bóng dịch, luật và vẽ ở compositor | Q1 (đã chốt) | |
| **SFXT-F3** (TASK-14.6) | FE, QA | Ô Chú thích + tay nắm kéo trong bàn dịch | SFXT-B2 | |
| **SFXT-B1** (TASK-14.2) | BE, QA | `TextStyle` thêm `Warp`, `WarpAmount`, `Skew`, `OuterStroke*`, `TextOpacity`, `LetterSpacing`, `Taper`. Compositor vẽ theo §3.2. Test vector + ảnh golden | — (Q-T3, Q-T4, Q-T10 đã chốt) | Không migration bảng (style nằm trong event/JSON) |
| **SFXT-F2** (TASK-14.5) | FE, QA | `SfxStyleControls` (dáng, độ cong, nghiêng, to dần, giãn chữ, viền ngoài, rỗng ruột). Vẽ warp trong overlay và `compositePageRenderer`. "Lấy dáng từ bản gốc" | SFXT-B1 | |
| **SFXT-R1** (TASK-14.7) | BE, FE, QA | Kiểm khi nộp (tiếp tuyến cảnh báo, gloss đè vùng cấm chặn). Bộ lọc "Chỉ SFX" cho Editor | SFXT-B1, SFXT-B2 | |
| **SFXT-A1** (TASK-14.9) | BE, FE, QA | Gợi ý AI cho SFX qua `AiSuggestion`, dùng kho làm ngữ cảnh | SFXT-K1 | Chỉ provider LLM |
| **SFXT-S1** (TASK-14.10) | hub | Q-T đã chốt 2026-12-03. Còn: ghi kho SFX và các quyết định vào spec V2.6 (Module 2, Writer, Nhật ký quyết định) khi file spec không có ai đang sửa | — | Docs |

**Thứ tự đề xuất:** (SFXT-K1 ‖ SFXT-I1) → SFXT-I2, SFXT-S1 chốt các câu còn mở song song. Song song nhánh bản dịch: SFXT-F1 ‖ SFXT-B2 → SFXT-F3. Sau đó SFXT-B1 → SFXT-F2 → SFXT-R1. SFXT-A1 làm cuối.

---

## 5. Rủi ro

| Rủi ro | Giảm thiểu |
|---|---|
| Ba nơi vẽ (SVG, Canvas 2D, Skia) lệch nhau khi warp, nên ảnh xuất khác bàn chữ (không WYSIWYG) | Một công thức, chung bộ test vector, ảnh golden ở BE. Chấp nhận sai số ±1px như Q9 |
| Đo chữ khác nhau giữa trình duyệt và Skia làm vị trí từng grapheme lệch dần trên chữ dài | SFX thường ngắn (≤ 12 ký tự). Đo từng grapheme ở mỗi nơi, không dùng độ rộng đo từ nơi khác |
| Vẽ SVG từng grapheme chậm khi trang có nhiều SFX | Chỉ dùng đường vẽ grapheme khi `Warp ≠ none`. Không vẽ lại trong lúc kéo, chỉ khi thả |
| Hộp bao sau warp làm cảnh báo vùng cấm nhiều hơn trước | Dùng hộp bao thật (đa giác) cho vùng cấm, không dùng hộp chữ nhật lớn |
| Dấu tiếng Việt chồng trên chữ hoa Bangers bị cắt khi cong mạnh | Giới hạn `WarpAmount` cho `vi` hoặc thêm khoảng đệm trên. Kiểm bằng mắt trên ảnh golden |
| Admin sửa mục kho làm người dùng tưởng SFX cũ cũng đổi theo | Không cập nhật ngầm. Element chỉ chép kiểu lúc đặt |
| Nạp nhiều font để xem trước trong ô chọn font làm chậm trang | Chỉ nạp font khi mở danh sách, Google Fonts chia lát `unicode-range`. Giới hạn 6–8 font SFX |
| Cỡ bậc quy ra px không hợp mọi khổ trang (webtoon dọc rất cao) | Quy theo chiều cao **khung** thay vì trang khi trang là dạng dọc; chốt ở Q-T14 |
| Font không có dấu tiếng Việt làm vỡ chữ | Danh mục ghi hệ chữ, FE lọc và BE `Validated()` từ chối (§3.7) |
| Đổi hợp đồng event (`TextStyle`, bóng dịch) | Chỉ thêm trường nullable. Test đọc event cũ |

---

## 6. Quyết định đã chốt (Kiên, 2026-12-03)

| # | Câu hỏi | Quyết định |
|---|---|---|
| Q-T1, Q-T2 | Kho SFX lưu ở đâu, phạm vi nào | **Bảng dữ liệu riêng, một kho nhỏ dùng chung cả hệ thống**, Admin soạn. Không dùng Bible hay `TypographyPreset`. Trọng tâm là ô nhập: font và cỡ |
| Q-T3 | Có làm warp không | Có: warp tham số 7 dáng + độ cong + nghiêng chữ (§3.2). Làm sau phần kho và ô nhập. Thay ghi chú loại warp ở mục SFX-08 của plan 12 |
| Q-T4 | Viền kép, chữ rỗng ruột | Làm cả hai |
| Q-T5 | SFX dưới tranh | Bỏ. Khi cần, Artist vẽ tay trên lớp SFX riêng (Q6 plan 12) |
| Q-T6 | Trang chú giải SFX cuối chương | Không làm đợt này |
| Q-T7 | Nút "Xem bản gốc" ở Reader | Có. Ghi ở plan 07 (RDR-15) |
| Q-T8 | In phiên âm lên ảnh | Không. Chỉ lưu trong kho |
| Q-T9 | Ghi nguồn khi bản dịch dùng chữ từ kho | Thêm giá trị `SfxLibrary` vào enum `TranslationProvider` |
| Q-T10 | Giãn chữ (mở lại Q4 plan 12) | Có làm giãn chữ. Bóng đổ vẫn không làm |
| Q-T11 | Studio tải font riêng lên | Không. Chỉ font OFL trong danh mục |
| Q-T12 | Kho theo Studio/Series, người dùng đề xuất mục | Để đợt sau |
| Q-T13 | AI "SFX tiếp theo" ưu tiên mục kho | Có |
| Q-T14 | Hệ số bậc cỡ | S 0.025 · M 0.04 · L 0.06 · XL 0.085 × chiều cao trang (trang dọc: × chiều cao khung). Chỉnh sau khi thử trên trang thật |
| Q-T15 | Font SFX đợt đầu | Bangers, Dela Gothic One + 4–6 font từ danh sách ứng viên §3.7, chỉ font có subset `vietnamese` và qua kiểm bằng mắt. Tổng 6–8 font |
| Q-T16 (2026-12-04, đổi §3.0 mục 0) | Ô font / cỡ S–XL / nút "Nhất quán" trên màn Writer | **Bỏ khỏi màn Writer.** Chọn font và cỡ là việc của Letterer. Dòng `sfx` của Writer chỉ nhập chữ; gợi ý đã lưu (`SfxEntryId`, font, bậc cỡ) vẫn giữ khi lưu kịch bản. FE `f09c1085` gỡ `WriterSfxHintBar` |

---

## 7. Nguồn tham khảo

- Comic Book FX — cơ sở dữ liệu SFX comic: https://www.comicbookfx.com/
- Blambot — quy ước và thuật ngữ lettering comic: https://www.blambot.com/pages/comic-book-grammar-tradition
- The JADED Network — từ điển SFX Nhật–Anh: https://www.thejadednetwork.com/sfx/
- Wikipedia — Scanlation (quy trình làm sạch, dịch kiểu chữ): https://en.wikipedia.org/wiki/Scanlation
- 1stopAsia — chuyển ngữ SFX và ngôn ngữ hình ảnh trong manga: https://www.1stopasia.com/blog/sound-effects-and-visual-language-translating-the-untranslatable-in-manga/
- Middlebury (R. Guttentag) — bản địa hoá manga bằng Photoshop: https://sites.middlebury.edu/rebeccaguttentag/2019/05/11/from-jajan-to-ta-da
- MyAnimeList — "The Effects of Sound: Translating Sound Effects": https://myanimelist.net/featured/1972/The_Effects_of_Sound__Translating_Sound_Effects
- Anime News Network — Tokyopop ngừng dịch SFX ở dòng 100% Authentic (2002): https://animenewsnetwork.com/news/2002-10-19/no-sound-effect-translations-in-tokyopop-manga
- Anime News Network — Manga Answerman về SFX trong manga (2019): https://Animenewsnetwork.Com/answerman/2019-03-08/.144348
- MangaUpdates — thảo luận cộng đồng về SFX trong scanlation: https://www.mangaupdates.com/topic/xjlrrl2/new-poll-sfx-and-scanlators
- Gizmodo — nghề letterer manga: https://gizmodo.com/being-a-manga-letterer-is-more-than-having-a-fun-job-2000549285
- Packt, *Learn Clip Studio Paint* — Biến dạng lưới để uốn chữ SFX: https://packtpub.com/en-in/product/learn-clip-studio-paint-9781800564978/chapter/chapter-11-creating-your-own-sound-effects-11/section/using-the-mesh-transform-tool-to-warp-text-ch11lvl1sec83
- Clip Studio Tips — SFX với Clip Studio Paint: https://tips.clip-studio.com/en-us/articles/3996 · https://tips.clip-studio.com/en-us/articles/10781
- Khảo sát công cụ mã nguồn mở và font: xem `12_SFX_MULTILINGUAL_PLAN.md` §1 và §6.

## 8. Changelog

| Ngày | Task | Repo | Ghi chú |
|---|---|---|---|
| 2026-12-03 | Lập plan | hub | Đọc code `trungkien` (BE/FE), tham khảo nguồn ngoài, nối tiếp plan 12 |
| 2026-12-03 | Chốt Q-T3..Q-T15 | hub | Kiên đồng ý cả đề xuất (§6). Thêm RDR-15 vào plan 07 |
| 2026-12-03 | Chốt Q-T1/Q-T2 | hub | Kiên: kho SFX riêng, nhỏ, dùng chung cả hệ thống; trọng tâm ô nhập (font, cỡ). Thêm §3.0, §3.7, ô nhập ở bàn viết kịch bản, SFXT-K1/I1/I2 |
