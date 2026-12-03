# 14 · CÔNG CỤ SFX TRONG MÀN LETTERER (`SFXT`)

> **Spec:** Module 2 (Nhánh B – Vector Layer), BR-05 (bóng 1-1 dòng kịch bản, gồm SFX), BR-11 (version element), BR-20 (`TEXT_OVERFLOW`), BR-02 & BR-10 (AI chỉ đề xuất), BR-34 (ấn bản ngôn ngữ). `LETTERER_SPEC.md` §4.2, §5.5, §5.6.
> **Nối tiếp:** `12_SFX_MULTILINGUAL_PLAN.md` (SFX-01..10, quyết định Q1–Q9 ngày 2026-12-01). Plan này **không lặp lại** khảo sát công cụ mã nguồn mở và font ở plan 12. Nó bổ sung phần plan 12 chưa có: thư viện SFX dùng lại, biến dạng (warp/nghiêng), chế độ hiển thị gốc/dịch/song song, quy trình duyệt và hiển thị SFX khi xuất bản.
> **Liên quan:** TASK-14 (SFX, task cha), TASK-10 (TRN, đã xong), TASK-11 (màn Letterer, đã xong), TASK-21.9 (bug bàn chữ).
> **Repo:** `PanelForge_FA26SE251` (BE), `panelforge-fe` (FE). Không có phần Mobile.
> **Lập ngày:** 2026-12-03 · **Trạng thái:** nghiên cứu + kế hoạch, chưa code. Đọc code trên nhánh `trungkien` của BE và FE.

---

## 0. Tóm tắt

1. **SFX vẫn là element `SOUND_EFFECT`, không tạo loại element mới.** Các thuộc tính riêng của SFX (biến dạng, nghiêng, viền kép) thêm vào `TextStyle` dưới dạng trường nullable, giống cách plan 12 thêm hình bóng. Bản dịch tiếp tục nằm trên lớp bản dịch theo ngôn ngữ, liên kết về SFX gốc qua `SourceElementId` (đã có).
2. **Giai đoạn A và B của plan 12 phần lớn đã xong** trong TASK-10/TASK-11: thanh trượt nghiêng −45°…45°, ba màu SFX, bật/tắt viền, "Vừa bóng", `TranslationDisposition` (Thay thế / Giữ gốc / Không áp dụng) và đặt hàng loạt SFX của trang. Còn thiếu: trường `Gloss` (Q1 đã chốt nhưng chưa làm), thư viện SFX, warp, chế độ xem song song, gợi ý AI riêng cho SFX.
3. **Thư viện SFX có hai tầng.** (a) *Kiểu SFX* (preset font/màu/viền/warp) dùng lại entity `TypographyPreset` cấp Series, entity này đã có `UsageType = "SoundEffect"` nhưng màn Letterer chưa dùng tới. (b) *Từ điển SFX* của Series gồm chữ gốc, phiên âm, nghĩa và chữ tương đương theo ngôn ngữ. Đề xuất lưu từ điển thành mục Bible loại Thuật ngữ để không thêm entity (cần Kiên chốt, Q-T2).
4. **Warp dùng tham số, không dùng lưới (mesh).** Có một bộ cong cố định (cung, vòm, sóng, phình, cờ, dâng) và một hệ số −1..1. Mỗi ký tự được đặt và xoay theo một công thức chung, nên overlay FE (SVG), ảnh xuất FE (Canvas 2D) và ảnh xuất BE (Skia) cho cùng kết quả. Có bộ ảnh mẫu (golden) đối chiếu giữa ba nơi vẽ. Mesh warp tự do như Clip Studio không đồng bộ được giữa ba nơi vẽ và không lưu gọn trong event.
5. **Không đổi state machine nào.** Duyệt SFX đi qua cổng có sẵn: Editor duyệt trang chữ (bản gốc) và duyệt trang bản dịch (TRN). Plan chỉ thêm điều kiện kiểm khi nộp và công cụ xem cho Editor.

---

## 1. Tham khảo bên ngoài (tóm tắt bằng lời của plan)

### 1.1. Comic Book FX (comicbookfx.com)
- Đây là **cơ sở dữ liệu tra cứu** SFX trong comic Mỹ (khoảng 3.271 hiệu ứng từ 322 đầu truyện, phần lớn từ thập niên 1960 trở đi). Mỗi mục gắn với truyện và số phát hành, có cột **thẻ (tag)** và mô tả. Trang cho tìm kiếm nâng cao, duyệt theo hiệu ứng, theo thẻ và theo truyện. Một hiệu ứng có thể có nhiều **biến thể** (bản in lại khác màu, khác nét chữ).
- Trang không hướng dẫn font, viền hay warp, cũng không bàn chuyện chuyển ngữ.
- Hình ảnh thuộc bản quyền của nhà xuất bản, trang chỉ dùng cho mục đích giáo dục phi lợi nhuận và không có giấy phép cho dữ liệu → **PanelForge không lấy dữ liệu hay hình**.
- **Điều học được:** tổ chức thư viện theo *thẻ + mô tả nghĩa*, và gom các biến thể vào một mục. Áp vào từ điển SFX của Series: một mục = một âm (vd "ẦM"), có thẻ loại, nghĩa, và nhiều biến thể kiểu (preset).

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
- **Áp vào PanelForge:** ba chế độ của plan 12 (Thay thế / Giữ gốc + chú thích / Không áp dụng) khớp với thực tế ngành. Mặc định **không** chèn phiên âm vào ảnh xuất bản (tránh lỗi rối của cách xuất bản kể trên). Phiên âm chỉ lưu trong từ điển để người dịch tra cứu. Vì PanelForge tự sản xuất tranh với chữ nằm ở lớp vector riêng, việc "xoá chữ gốc" chỉ còn là chuyện của SFX Artist vẽ tay (đã chốt Q6: vẽ trên lớp riêng).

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
| T5 | **Không có từ điển SFX** (chữ gốc, phiên âm, nghĩa, chữ tương đương theo ngôn ngữ) | Người dịch tự nghĩ từ tượng thanh mỗi lần, các chương không thống nhất |
| T6 | **Bàn dịch không có chế độ xem song song** (bản gốc mờ dưới bản dịch). Editor cũng không có | Khó đặt SFX dịch đúng chỗ SFX gốc. Khó duyệt |
| T7 | **Không có gợi ý AI riêng cho SFX** (SFX-06 plan 12). Dịch nhanh của TRN dịch SFX như câu thường | Kết quả kém với từ tượng thanh |
| T8 | Không có kiểm SFX khi nộp: SFX "tiếp tuyến" mép khung, gloss đè vùng cấm | Lỗi hình thức lọt qua duyệt |

---

## 3. Thiết kế

### 3.1. Mô hình dữ liệu

**Không thêm loại element, không đổi state machine.** Mọi trường mới đều nullable (event cũ đọc ra null = hành vi cũ).

| Trường | Nằm ở | Kiểu / miền giá trị | Ý nghĩa |
|---|---|---|---|
| `Warp` | `TextStyle` | `none` \| `arc` \| `arch` \| `wave` \| `bulge` \| `flag` \| `rise` | Dáng cong của dòng chữ |
| `WarpAmount` | `TextStyle` | −1..1 (bước 0.05) | Độ cong. Âm = cong ngược |
| `Skew` | `TextStyle` | −30..30 độ | Nghiêng chữ kiểu "lao tới" (khác `Rotation` xoay cả khối) |
| `OuterStrokeColor`, `OuterStrokeWidth` | `TextStyle` | #RRGGBB, 0..16 | Viền ngoài thứ hai (viền kép kiểu SFX manga). Viền trong vẫn là `StrokeColor/StrokeWidth` |
| `TextOpacity` | `TextStyle` | 0..1, null = 1 | Độ đục ruột chữ. 0 + viền = SFX rỗng ruột (Q-T4). `FillOpacity` hiện có là của nền bóng, không dùng lại |
| `Gloss` | Bóng dịch (`TranslationElement`) | ≤ 40 ký tự, chỉ khi `KeepOriginal` | Chú thích nhỏ cạnh SFX gốc (Q1) |
| `GlossX`, `GlossY` | Bóng dịch | px trang, null = tự đặt ngay dưới SFX | Cho Letterer kéo chú thích ra khỏi vùng cấm |

**Gốc và bản dịch liên kết như sau:** SFX gốc là element `SOUND_EFFECT` trên trang. Mỗi ngôn ngữ có một bóng dịch với `SourceElementId` trỏ về SFX gốc, có `Disposition`, chữ, kiểu, vị trí và góc riêng (Q8). Khi ghép ảnh ngôn ngữ L:
- `Translated` → vẽ bóng dịch, **ẩn** SFX gốc.
- `KeepOriginal` → vẽ SFX gốc, thêm `Gloss` nếu có (font thoại của ngôn ngữ L, cỡ tối thiểu 14, viền trắng mỏng).
- `NotApplicable` → vẽ SFX gốc, không chú thích.
- `Pending` → không cho nộp trang (luật TRN đang có).

**Thư viện SFX** (hai tầng, xem Q-T1/Q-T2):
- *Kiểu SFX* = `TypographyPreset` với `UsageType = SoundEffect`. Mở rộng preset bằng một cột `StyleJson` chứa nguyên `TextStyle` đã `Validated()`, thay cho việc nhân đôi từng trường. Các trường cũ (FontFamily, FontSize…) giữ lại để tương thích. Letterer áp preset thì FE chép `StyleJson` vào element và ghi `Preset = tên preset`. Sửa preset **không** tự cập nhật element đã đặt (không có hiệu ứng ngầm). Có nút "Áp lại preset cho SFX của chương" chạy tường minh, mỗi element một version (BR-11).
- *Từ điển SFX* = mục Bible loại Thuật ngữ, gắn thẻ `sfx`, nội dung có cấu trúc: chữ gốc, phiên âm, nghĩa, thẻ loại (va chạm, nổ, chuyển động, máy móc, thiên nhiên, cơ thể/cảm xúc, im lặng/không khí), và chữ tương đương theo từng ngôn ngữ kèm preset gợi ý. Dùng Bible thì có sẵn duyệt Bible, revision append-only và đưa được vào ngữ cảnh AI.

### 3.2. Warp tham số — một công thức cho ba nơi vẽ

- Đo chữ như hiện tại (`layoutBalloonText`). Mỗi grapheme có tâm `(x, y)` trong hộp chữ chuẩn hoá (u = 0..1 theo bề ngang).
- Tính độ dời dọc `dy = A·h·f(u)` và góc tiếp tuyến `θ = atan(A·h·f'(u)/w)`. Với `bulge` thì tính thêm hệ số co giãn `s(u)`. Bảng `f`:
  `arc`: 4u(1−u) · `arch`: −4u(1−u) · `wave`: sin(2πu)/2 · `flag`: sin(2πu)·(u) · `rise`: u − 0.5 · `bulge`: dy = 0, s(u) = 1 + A·4u(1−u)·0.5.
- Mỗi grapheme được vẽ bằng `translate(x, y+dy) rotate(θ) scale(s)`, sau đó áp `Skew` lên cả dòng.
- FE overlay: vẽ SVG `<text>` từng grapheme (chỉ khi `Warp ≠ none`, còn lại giữ đường vẽ DOM hiện tại). FE xuất ảnh: Canvas 2D `setTransform` từng grapheme. BE: Skia `SKCanvas.Concat` từng grapheme.
- **Hộp bao để kiểm tràn và vùng cấm** = hộp bao của các grapheme sau biến đổi, rồi xoay theo `Rotation`.
- **Đồng bộ:** đặt công thức trong một file đặc tả ngắn (`LETTERER_SPEC.md` §5.6, mục con mới) kèm 6 bộ test vector (chữ, kiểu → toạ độ, góc từng grapheme, sai số ≤ 0.5px). FE (Vitest) và BE (xUnit) cùng chạy một bộ vector. Thêm ảnh golden cho từng warp ở BE.
- **Giới hạn:** không làm mesh tự do, không làm chữ chạy theo đường Bézier vẽ tay (TypeBubbleX có, nhưng không lưu gọn và không đồng bộ được Skia).

### 3.3. UI trong màn Letterer

Theo `DESIGN_RULES.md`: dùng primitive `src/shared/ui/`, icon Lucide, cam studio cho hành động chính, violet chỉ cho AI, chữ ≥ `text-xs`, mọi chuỗi song ngữ vi/en.

1. **Khối "Hiệu ứng âm thanh" ở Thuộc tính** (đã có màu, viền, nghiêng) thêm:
   - Ô chọn **Dáng chữ** (7 dáng, biểu tượng nhỏ vẽ bằng SVG tĩnh) + thanh **Độ cong** −1..1. Chỉ lưu khi thả tay (quy tắc canvas).
   - Thanh **Nghiêng chữ** −30°…30° (tách khỏi Góc xoay đã có).
   - **Viền ngoài** bật/tắt + màu (đen/trắng/màu nhấn) + độ dày.
   - **Rỗng ruột** bật/tắt (Q-T4).
   - Nút **Lên trên / Xuống dưới** để đổi `ZIndex` so với các bóng khác. Đặt SFX **dưới tranh** không làm được vì lớp chữ luôn nằm trên ảnh trang (xem Q-T5).
2. **Ngăn "Thư viện SFX"** (mở từ tab Thoại & SFX):
   - Tab **Kiểu**: preset `SoundEffect` của Series + kiểu có sẵn của FE. Bấm để áp cho SFX đang chọn, hoặc "Áp cho mọi SFX của trang/chương" (gọi tuần tự, mỗi element một version, gặp 409 thì dừng và báo).
   - Tab **Từ điển**: tìm theo chữ/phiên âm/nghĩa/thẻ loại. Bấm một mục thì đặt SFX mới với chữ và preset gợi ý của mục, hoặc thay chữ của SFX đang chọn.
   - Letterer **không sửa** từ điển trực tiếp. Có nút "Đề xuất thêm vào từ điển" tạo mục Bible nháp theo luồng Bible hiện có.
3. **Bàn dịch (L12):** thêm thanh chuyển chế độ xem cho SFX:
   - **Gốc**: chỉ lớp gốc.
   - **Dịch**: ảnh như độc giả sẽ thấy (theo Disposition).
   - **Song song**: SFX gốc mờ 35% nằm dưới bản dịch, để đặt bản dịch trùng hướng và cỡ.
   - Ô dịch SFX có thêm ô **Chú thích** (khi chọn Giữ gốc) và tay nắm kéo vị trí chú thích.
   - Nút **"Lấy dáng từ bản gốc"** chép `Warp/WarpAmount/Skew/Rotation` từ SFX gốc sang bóng dịch (ý tưởng "ước lượng kiểu từ bản gốc" của BallonsTranslator, plan 12 §1.1).
4. **Editor** (màn duyệt trang chữ và tab Bản dịch E12): cùng thanh chế độ xem Gốc/Dịch/Song song (chỉ đọc). Bộ lọc "Chỉ SFX" làm nổi các SFX trên trang. Nhận xét dùng ghim nhận xét trang (`PageComments`) có sẵn.

### 3.4. Luồng duyệt với Editor (không thêm trạng thái)

- **Bản gốc:** SFX đi cùng trang chữ trong cổng duyệt hiện có. Khi nộp trang, BE kiểm thêm: hộp bao SFX sau warp không tràn khung trang, có cảnh báo tiếp tuyến với mép khung (khoảng cách 0 < d < 6px → **cảnh báo**, không chặn).
- **Bản dịch:** nộp trang dịch thì chặn khi còn SFX `Pending` (đã có) và khi `Gloss` vượt 40 ký tự hoặc đè vùng cấm (**chặn**, giống chữ tràn cứng theo QĐ 6 của TASK-10.1). Editor trả sửa bằng ghim nhận xét trên SFX đó.
- **Từ điển SFX:** mục mới đi qua duyệt Bible hiện có. Chỉ mục đã duyệt mới hiện trong thư viện của Letterer (mục nháp chỉ người đề xuất thấy).

### 3.5. AI hỗ trợ (hợp với PanelForge.AI hiện có)

- Dùng lại đường dịch TRN (provider Gemini/OpenAI/Azure, quota dịch, `AiSuggestion` theo Q7). **Không thêm provider.**
- Prompt riêng cho `SOUND_EFFECT`. Đầu vào: chữ SFX gốc, mô tả hành động của khung (dòng kịch bản), các mục từ điển SFX khớp, ngôn ngữ đích. Đầu ra: phiên âm, nghĩa ngắn, 2–3 chữ tương đương (≤ 12 ký tự) và một phương án "giữ gốc + chú thích".
- Kết quả là `AiSuggestion`. Chỉ khi Letterer bấm "Dùng" mới ghi vào bóng dịch (và ghi `AiSuggestionDecision`). Chỉ bật với provider LLM: LibreTranslate dịch theo từ nên kết quả với SFX rất kém.
- Gợi ý **dáng/warp** bằng AI: **không làm**. Không có tín hiệu hình ảnh đáng tin, và dễ thành trang trí vô nghĩa (AGENTS.md §7.2).

### 3.6. Xuất bản

- **Ảnh độc giả và CBZ/PDF theo ngôn ngữ**: ghép ở server (`SkiaPageLetteringCompositor`) theo luật Disposition ở §3.1, gồm cả warp/nghiêng/viền kép/gloss. Ảnh gốc (`lang = original`) không đổi.
- **Không** đưa phiên âm vào ảnh. **Không** sinh trang chú giải cuối chương trong đợt này (Q-T6).
- Reader: có thể thêm nút "Xem bản gốc" dùng ảnh `lang=original` có sẵn. Đây là việc của plan 07, chỉ ghi lại ở đây (Q-T7).
- Font: giữ 4 font hiện có. Nếu thêm font SFX (vd Dela Gothic One, OFL, có tiếng Việt) thì thêm cùng lúc vào `AllowedFonts`, `Exports/Fonts` (kèm `OFL-*.txt`) và FE `index.html`.

---

## 4. Các đợt triển khai

BE và FE làm độc lập được nhờ **hợp đồng chốt trước trong plan này** (§3.1, §3.2). FE có thể làm đợt F1 song song với B1/B2.

| ID | Repo | Nội dung | Phụ thuộc | Ghi chú |
|---|---|---|---|---|
| **SFXT-B1** (TASK-14.2) | BE, QA | `TextStyle` thêm `Warp`, `WarpAmount`, `Skew`, `OuterStroke*`, `TextOpacity` (nullable, `Validated()`). `SkiaPageLetteringCompositor` vẽ theo §3.2. Test vector + ảnh golden. Hộp bao sau biến đổi dùng cho `TEXT_OVERFLOW` | Q-T3, Q-T4 | Không migration bảng (style nằm trong event/JSON) |
| **SFXT-B2** (TASK-14.3) | BE, DB, QA | `Gloss`, `GlossX`, `GlossY` trên bóng dịch (`UpsertTranslationElement`, event, DTO). Luật: chỉ khi `KeepOriginal`, ≤ 40 ký tự, kiểm vùng cấm khi nộp trang dịch. Compositor vẽ gloss | Q1 (đã chốt) | Event cũ đọc = null |
| **SFXT-B3** (TASK-14.4) | BE, DB, QA | `TypographyPreset.StyleJson` (TextStyle đầy đủ) + migration. API lọc theo `UsageType`. Quyền: Producer/Editor sửa, Letterer đọc | Q-T1 | Giữ các cột cũ |
| **SFXT-F1** (TASK-14.1) | FE, QA | Thư viện SFX tab Kiểu (preset FE + preset Series qua API hiện có, chỉ đọc), áp cho SFX đang chọn / cả trang / cả chương. Thanh chế độ xem Gốc/Dịch/Song song ở bàn dịch và E12. Nút Lên trên/Xuống dưới | — | Làm ngay được, chưa cần BE mới |
| **SFXT-F2** (TASK-14.5) | FE, QA | Điều khiển Dáng chữ/Độ cong/Nghiêng/Viền ngoài/Rỗng ruột. Vẽ warp trong overlay (SVG) và `compositePageRenderer` (Canvas 2D) theo §3.2, chạy cùng bộ test vector với BE. "Lấy dáng từ bản gốc" | Hợp đồng §3.1–3.2; merge sau SFXT-B1 | Mock API cho tới khi B1 xong |
| **SFXT-F3** (TASK-14.6) | FE, QA | Ô Chú thích + tay nắm kéo trong bàn dịch, hiển thị gloss ở chế độ Dịch/Song song | SFXT-B2 | |
| **SFXT-D1** (TASK-14.8) | BE, FE, QA | Từ điển SFX trên Bible (mục Thuật ngữ thẻ `sfx`, nội dung có cấu trúc). Tab Từ điển trong thư viện. "Đề xuất thêm" tạo mục nháp | Q-T2, SFXT-F1 | Nếu Q-T2 chọn entity riêng thì tách task BE |
| **SFXT-A1** (TASK-14.9) | BE, FE, QA | Gợi ý AI cho SFX qua `AiSuggestion` (§3.5) | SFXT-D1 (dùng từ điển làm ngữ cảnh); có thể làm trước bản không có từ điển | Chỉ provider LLM |
| **SFXT-R1** (TASK-14.7) | BE, FE, QA | Kiểm khi nộp: tiếp tuyến (cảnh báo), gloss đè vùng cấm (chặn). Bộ lọc "Chỉ SFX" cho Editor | SFXT-B1, SFXT-B2 | |
| **SFXT-S1** (TASK-14.10) | hub | Cập nhật `LETTERER_SPEC.md` §4.2/§5.6 (warp, gloss, thư viện), spec V2.6 Module 2 và Nhật ký quyết định với các Q-T đã chốt | Sau khi Kiên chốt Q-T | Docs |

**Thứ tự đề xuất:** SFXT-F1 ‖ SFXT-B1 ‖ SFXT-B2 → SFXT-F2, SFXT-F3 → SFXT-R1 → SFXT-B3 → SFXT-D1 → SFXT-A1. SFXT-S1 chạy ngay sau khi chốt câu hỏi.

---

## 5. Rủi ro

| Rủi ro | Giảm thiểu |
|---|---|
| Ba nơi vẽ (SVG, Canvas 2D, Skia) lệch nhau khi warp, nên ảnh xuất khác bàn chữ (không WYSIWYG) | Một công thức, chung bộ test vector, ảnh golden ở BE. Chấp nhận sai số ±1px như Q9 |
| Đo chữ khác nhau giữa trình duyệt và Skia làm vị trí từng grapheme lệch dần trên chữ dài | SFX thường ngắn (≤ 12 ký tự). Đo từng grapheme ở mỗi nơi, không dùng độ rộng đo từ nơi khác |
| Vẽ SVG từng grapheme chậm khi trang có nhiều SFX | Chỉ dùng đường vẽ grapheme khi `Warp ≠ none`. Không vẽ lại trong lúc kéo, chỉ khi thả |
| Hộp bao sau warp làm cảnh báo vùng cấm nhiều hơn trước | Dùng hộp bao thật (đa giác) cho vùng cấm, không dùng hộp chữ nhật lớn |
| Dấu tiếng Việt chồng trên chữ hoa Bangers bị cắt khi cong mạnh | Giới hạn `WarpAmount` cho `vi` hoặc thêm khoảng đệm trên. Kiểm bằng mắt trên ảnh golden |
| Preset Series sửa đổi làm người dùng tưởng SFX cũ cũng đổi theo | Không cập nhật ngầm. Hiện nhãn "khác preset" khi style element khác `StyleJson` |
| Từ điển trên Bible làm phình Bible và lẫn với thuật ngữ cốt truyện | Thẻ `sfx` riêng, bộ lọc riêng trong màn Bible (Q-T2) |
| Đổi hợp đồng event (`TextStyle`, bóng dịch) | Chỉ thêm trường nullable. Test đọc event cũ |

---

## 6. Câu hỏi cần Kiên chốt

| # | Câu hỏi | Đề xuất |
|---|---|---|
| Q-T1 | Kiểu SFX dùng lại `TypographyPreset` (thêm `StyleJson`) hay tạo bảng preset SFX riêng? Preset cấp Series hay cấp Studio? | Dùng lại `TypographyPreset`, cấp Series |
| Q-T2 | Từ điển SFX lưu ở Bible (mục Thuật ngữ, thẻ `sfx`) hay entity riêng `SfxLexiconEntry`? | Bible: có sẵn duyệt, revision và ngữ cảnh AI |
| Q-T3 | Plan 12 (mục SFX-08) loại warp vì cho là trang trí. Nay có làm warp tham số 7 dáng không? | Có, vì warp là một phần ngữ nghĩa của SFX (đường chuyển động). Q4 (bóng đổ, giãn chữ) vẫn giữ là không làm |
| Q-T4 | Có làm viền kép và chữ rỗng ruột không? | Có cả hai, chi phí nhỏ và là kiểu SFX phổ biến |
| Q-T5 | SFX "dưới tranh" (chữ nằm sau nhân vật): bỏ, hay dựa vào lớp SFX vẽ tay của Artist (Q6)? | Bỏ. Lớp chữ luôn ở trên ảnh. Khi cần SFX sau nhân vật, Artist vẽ tay trên lớp riêng |
| Q-T6 | Có sinh trang chú giải SFX cuối chương cho ấn bản dịch không? | Không làm đợt này |
| Q-T7 | Reader có nút "Xem bản gốc" không? | Có, nhưng đưa vào plan 07 (Reader), ngoài phạm vi plan này |
| Q-T8 | Phiên âm có in lên ảnh không (kiểu gốc / romaji / dịch)? | Không. Chỉ lưu trong từ điển để tra |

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
