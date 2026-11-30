# 12 · CHỮ HIỆU ỨNG (SFX) & DÀN CHỮ ĐA NGÔN NGỮ (`SFX`)

> **Spec:** Module 2 (Nhánh B – Vector Layer), BR-05 (bóng 1-1 dòng kịch bản, gồm SFX), BR-20 (Geometry Guard, `TEXT_OVERFLOW`), BR-02 & BR-10 (AI chỉ đề xuất, người quyết), BR-34 (bóng thoại & ấn bản ngôn ngữ). `LETTERER_SPEC.md` §4.2, §4.3, §5.5, §5.6.
> **Liên quan:** TASK-10 (TRN – dịch thuật; quyết định ở TASK-10.1, Disposition ở TASK-10.3, dịch AI ở TASK-10.4/10.5/10.7), TASK-11 (Letterer: lt-04 = TASK-11.5 đang làm, lt-05 = TASK-11.6 chưa làm), `04_ARTWORK_PLAN.md` (ART-06 Check Balloon Fit, ART-14/15 bản dịch).
> **Repo:** `PanelForge_FA26SE251` (BE), `panelforge-fe` (FE). Không có phần Mobile.
> **Lập ngày:** 2026-12-01 · **Trạng thái:** khảo sát + kế hoạch, chưa có task nào bắt đầu. Đọc code tại worktree `fe-letterer-screens` và `be-letterer-api`.

---

## 0. Tóm tắt

1. Backend **đã nhận góc xoay** cho element (`MoveElement.NewRotation`) và lớp bản dịch, nên ghi chú "góc nghiêng SFX ẩn vì thiếu backend" ở `LETTERER_SPEC.md` §5.6 đã lỗi thời. Việc còn thiếu nằm ở FE: overlay đặt chữ không vẽ góc xoay, cũng không gửi `newRotation`.
2. Thuật toán "cỡ chữ lớn nhất còn vừa bóng" **đã có ở cả hai phía** (FE `fitFontSize`, BE `SkiaPageLetteringCompositor.FitFontSize`). Nút "Vừa bóng" chỉ cần FE lưu cỡ chữ đã tính vào `fontSize`, không cần trường mới.
3. Chưa có cách lưu "giữ SFX gốc + chú thích nhỏ" cho bản dịch. Cách lưu này phụ thuộc `TranslationDisposition` của TASK-10.3, task này chưa làm.
4. Hiện chỉ hỗ trợ `vi` và `en`. Toàn bộ font (Bangers, Mali, Patrick Hand, Be Vietnam Pro) là font Latin/Việt, nên **chữ dọc CJK và font Nhật/Hàn/Trung chỉ cần làm khi mở thêm ngôn ngữ**.
5. Xoá chữ trên ảnh bằng ML (inpainting) **không nên làm trong phạm vi đồ án**. PanelForge tự sản xuất tranh, và chữ nằm ở lớp vector tách khỏi tranh. Chỉ SFX do Artist vẽ tay mới bị "nướng" vào tranh, và cách rẻ hơn ML là quy định vẽ SFX tay trên lớp riêng (SFX-09).

---

## 1. Khảo sát công cụ mã nguồn mở

Giấy phép và ngày cập nhật lấy từ GitHub API và trang repo ngày 2026-12-01. "Chưa xác minh" nghĩa là README/tài liệu không ghi và không đọc mã nguồn để kiểm.

### 1.1. Bảng so sánh

| Công cụ | Ưu điểm đáng học (cụ thể) | Xử lý SFX | Dàn chữ | Mô hình ML | Giấy phép | Bảo trì | Tái dùng code? |
|---|---|---|---|---|---|---|---|
| **Koharu** – gốc `koharu-rs/koharu` (≈6.9k★); bản fork `mvanhorn/koharu` | (1) Chuỗi **font dự phòng theo hệ chữ**: font Antique của hệ chữ → Antique Latin → Arial → font hệ thống → emoji. (2) **Tự co theo khung** ("Auto" = cỡ lớn nhất khung chứa được). Bản dịch quá nhỏ thì nới lề bóng hoặc nới hộp, vẫn tràn thì **giữ cỡ và vẽ viền báo tràn**, không thu nhỏ vô hạn. (3) Ngắt từ bằng gạch nối khi không ngắt thì chữ quá nhỏ. (4) Tự thêm viền khi chữ đè lên tranh. (5) Faux bold/italic khi font không có kiểu đó | Chọn **kiểu font theo loại chữ** (Mincho/Rounded/Brush) khi bộ nhận diện đủ tự tin, ngược lại dùng Antique. Không có logic đặt hay định cỡ riêng cho SFX | Dọc CJK cột phải→trái, Latin xoay 90°, **tate-chū-yoko** (2–3 ký tự `!?`/số đứng chung một ô), dấu nhấn theo ngôn ngữ, RTL | comic-text-bubble-detector, PP-DocLayoutV3; OCR PaddleOCR-VL, Manga OCR, MIT 48px; inpaint lama-manga, AOT, FLUX.2 Klein; LLM qua llama.cpp/OpenAI/Gemini/Claude | Gốc: **MIT hoặc Apache-2.0** (LICENSE-MIT + LICENSE-APACHE, đổi khoảng 2026-08). Fork mvanhorn: **GPL-3.0** (bản chụp cũ). Trọng số mô hình có giấy phép riêng, vd Qwen-Image 2.1 chỉ cho nghiên cứu | Gốc: push 2026-11-27. Fork: 2026-10-30 | Gốc thì được (MIT/Apache, giữ NOTICE). Nhưng mã là Rust/Tauri nên **thực tế chỉ học ý tưởng**. Không lấy gì từ bản fork GPL |
| **BallonsTranslator** `dmMaze` (≈5.3k★) | (1) **Ước lượng kiểu chữ từ bản gốc** (màu, viền, góc, hướng, căn lề) khi dịch một chạm. (2) Bảng định dạng **"định dạng chung" khi không chọn khối chữ** và bộ kiểu có sẵn. (3) Chỉnh định dạng hàng loạt. (4) Tách bố cục chữ thành mô hình rõ ràng: tài liệu → lưới ô ký tự (grapheme) → dòng/cột → vẽ. Vị trí đặt và bộ đệm là **dữ liệu suy ra, không lưu**. (5) Có test riêng cho chữ dọc (`test_vertical_alignment.py`…). (6) Bảng thuật ngữ, ngữ cảnh nhiều trang cho LLM | **YSGDetector lọc chữ tượng thanh** trong manga Nhật (tải mô hình thủ công). Không có công cụ dàn chữ riêng cho SFX | Dọc: mỗi grapheme một ô, cột phải→trái, lớp ngữ nghĩa cho dấu câu, TCY, 2 chế độ chữ Latin (đứng/xoay). Hiệu ứng: trong suốt, bóng đổ, biến dạng (warp) | Phát hiện: comic-text-detector, YSG, koharu-layout. OCR: MIT, manga_ocr, PaddleOCRVL, Hayai. Inpaint: AOT, PatchMatch, LaMa | **GPL-3.0** | push 2026-11-26 | **Chỉ học ý tưởng** (GPL, Python/Qt) |
| **comic-translate** `ogkalu2` (≈3k★) | (1) Gửi **cả trang** (có thể kèm ảnh) cho LLM để dịch có ngữ cảnh. (2) Thuật toán co chữ đơn giản: giảm 0.75pt mỗi bước tới khi vừa khung, có **min/max font theo từng khối**. (3) Ngắt dòng có gạch nối (`hyphen_textwrap.py`). (4) Chế độ Manual để sửa tay kết quả tự động | Không có xử lý riêng (chưa xác minh trong mã nguồn) | Ngang là chính; có `is_vertical_block` theo ngôn ngữ. Viền chữ có màu và độ dày | RT-DETR-v2 (11k ảnh comic); OCR manga-ocr/Pororo/PPOCRv5/Gemini; inpaint LaMa, AOT | **Apache-2.0** | push 2026-11-09 | Được phép (Apache, giữ NOTICE), nhưng là Python/PySide. Chỉ chuyển ý tưởng thuật toán, mà FE đã có bản tốt hơn (tìm nhị phân) |
| **manga-image-translator** `zyddnys` (≈10.7k★) | (1) Renderer **`manga2eng`: dàn theo bóng** thay vì theo dòng chữ gốc. (2) **Cỡ chữ tối thiểu theo khổ ảnh** (cạnh dài / 200) và `font_size_offset`. (3) `direction: auto/horizontal/vertical`. (4) Giãn dòng riêng cho ngang (0.01) và dọc (0.2). (5) Hai tham số `uppercase/lowercase`. (6) Từ điển thay thế trước/sau dịch, bảng thuật ngữ. (7) Chuỗi/định tuyến dịch theo ngôn ngữ. (8) Translator `original` (giữ nguyên chữ gốc) | **Bỏ qua** qua `ignore_bubble` (chữ ngoài bóng), `filter_text` (regex), `min_text_length`. Không thay SFX | Ngang/dọc, căn lề, RTL mặc định | Nhiều detector/OCR (32/48px, mocr); inpaint LaMa large, SD; nhiều bộ dịch online/offline | **GPL-3.0** | push 2026-11-18 (README ghi 2025-05-10) | **Chỉ học ý tưởng** |
| **TypeBubbleX** (`XandeKK/TypeX` đã đổi tên) | Gần stack PanelForge nhất: **React 19 + TS + Vite + Tailwind 4**, canvas PixiJS 8. (1) **Viền nhiều lớp** (ngoài/giữa/trong). (2) Tô đặc/gradient/hoa văn. (3) Chữ chạy theo đường Bézier, warp phối cảnh + motion blur. (4) Undo/redo theo lệnh, **gộp các thay đổi thuộc tính liên tiếp**. (5) Bật/tắt so sánh "bản gốc ⇄ bản đã làm sạch" mà không phá dữ liệu | Bộ làm sạch phát hiện vùng tượng thanh/SFX thành mask. Không có công cụ dàn SFX riêng | Ngang và dọc RTL | ONNX cục bộ (onnxruntime-node), OCR | **Không có LICENSE** (API trả `null`) → mặc định giữ mọi quyền | push 2026-11-30 | **Không được chép**. Chỉ tham khảo UX |
| **Deep Manga Translator** `chunkanglu` | Tách SFX khỏi lời thoại **mới chỉ là kế hoạch** ("Separate text segmentation between sfx and actual text" ở mục Future Plans). Có mô hình phân đoạn bóng Detectron2 | Chưa làm | Chưa xác minh | Detectron2 | **Không có LICENSE** | push 2024-04-30 (ngừng) | Không. Không có gì cụ thể để học |
| **MangaTranslator** `meangrinch` | (1) **Phát hiện chữ ngoài bóng (OSB)** bằng một tuỳ chọn riêng, có **thư mục font riêng cho chữ ngoài bóng**. Ý này gần với "SFX dùng font khác". (2) Chế độ **chỉ làm sạch** (không dịch). (3) Phóng to vùng chữ trước khi OCR/inpaint | OSB có font riêng. Không ghi rõ là SFX | Căn lề, word wrap, gói font tuỳ chỉnh. Tự co, viền, xoay, dọc **chưa xác minh** | YOLOv8/Manga109/AnimeText, SAM 2.1/3, RT-DETR-v2; OCR Manga OCR/Hayai/PaddleOCR-VL; inpaint LaMa, FLUX, Qwen-Image… | **Apache-2.0** | push 2026-11-30 | Được phép (Apache), nhưng là Python. Học ý tưởng "font riêng cho chữ ngoài bóng" |
| **MagicTranslator** `ChiriVulpes` | README không mô tả quy trình, ghi chú, SFX hay OCR (**chưa xác minh**) | Chưa xác minh | Chưa xác minh | Chưa xác minh | **Không có giấy phép chính thức**. README ghi điều khoản không chính thức: được dùng lại mã nếu ghi công, không chép cả mã để làm app tương tự | push 2025-12-28 | Không chép |

### 1.2. Viên gạch cho web (FE PanelForge)

| Thành phần | Kết quả kiểm | Giấy phép | Dùng cho PanelForge |
|---|---|---|---|
| **CSS `writing-mode: vertical-rl` + `text-orientation` + `text-combine-upright`** | Chuẩn của trình duyệt. `text-combine-upright: digits 2` chính là tate-chū-yoko | — | Overlay đặt chữ (`LetteringBalloonOverlay` là DOM/SVG, không phải Konva) **vẽ chữ dọc không cần thư viện** khi có ngôn ngữ CJK |
| **Konva.Text** (`konva@10.12.0`, MIT) | Tài liệu API **không có chữ dọc**: `direction` chỉ có giá trị ngang (`rtl`). Có `stroke`, `strokeWidth`, `fillAfterStrokeEnabled`, shadow (`shadowColor/Blur/Offset/Opacity`), `rotation`, `letterSpacing`, `wrap`, `ellipsis` | MIT | Konva hiện **không dùng cho lớp chữ**. Không nên chuyển lớp chữ sang Konva nếu cần chữ dọc |
| **@mogamoga1024/vertical-text-canvas** `1.0.11` | Tạo canvas chữ dọc, có phiên bản chỉ viền (stroke) và hàm đo kích thước. README không ghi giãn dòng, căn lề, dấu câu dọc hay kana nhỏ. Có thể không chạy được trong Web Worker. Repo 3★, push 2025-12-08 | npm: **MIT hoặc WTFPL** | Ứng viên cho xuất ảnh (`compositePageRenderer.ts`, canvas 2D) nếu cần chữ dọc. Quá nhỏ và ít người dùng → chỉ là phương án dự phòng |
| **modern-text** `2.3.0` | Đo và vẽ rich text lên canvas **không cần DOM** (chạy được trong Worker/Node). Có `vertical-rl`, viền (`textStrokeWidth/Color`), lớp `effects` (dùng làm bóng đổ), 34 kiểu biến dạng (arch, wave…). `text-orientation` không được nhắc tới | **MIT** | Ứng viên tốt hơn cho xuất ảnh chữ dọc/hiệu ứng phía FE. Phải đo bundle size trước khi thêm (quy tắc 13 của FE: không thêm dependency khi nền tảng đã đủ) |

### 1.3. Font OFL (kiểm từ `google/fonts` METADATA.pb và CSS Google Fonts)

| Font | Hệ chữ (subset) | Hợp SFX/comic? | Ghi chú |
|---|---|---|---|
| Bangers *(đang dùng)* | latin, latin-ext, **vietnamese** | SFX Latin | Chỉ có chữ in hoa, dáng display. Nên kiểm bằng mắt dấu tiếng Việt chồng trên chữ hoa |
| Mali, Patrick Hand, Be Vietnam Pro *(đang dùng)* | latin, latin-ext, vietnamese (Mali có thêm thai) | Thoại | — |
| **Dela Gothic One** | **japanese** + vietnamese + latin/latin-ext + cyrillic/greek | **SFX Nhật** (đậm, khối) | OFL. Một font dùng được cho cả SFX tiếng Việt và tiếng Nhật |
| **M PLUS Rounded 1c** | **japanese** + vietnamese + nhiều hệ khác | Thoại Nhật | OFL |
| Reggae One, Mochiy Pop One | japanese + latin (Reggae có cyrillic). **Không có vietnamese** | SFX Nhật | OFL. Chỉ dùng cho ấn bản `ja` |
| **Dongle** | **korean** + vietnamese + latin | Thoại Hàn tròn | OFL |
| Black Han Sans | korean + latin. Không có vietnamese | SFX Hàn (rất đậm) | OFL |
| ZCOOL KuaiLe | chinese-simplified + latin | SFX/thoại Trung vui | OFL |
| Noto Sans JP / KR / SC | CJK tương ứng + vietnamese | Dự phòng chung | OFL. File lớn |

Google Fonts đã **chia font CJK thành khoảng 90–125 lát `unicode-range`** (đếm số `@font-face`: Dela Gothic One 123, Black Han Sans 88, ZCOOL KuaiLe 93). Trình duyệt chỉ tải lát chứa ký tự cần dùng, nên phía FE không phải tự cắt font. Phía BE (SkiaSharp đọc TTF trong `Exports/Fonts`) phải mang file TTF đầy đủ hoặc tự cắt (xem §4).

### 1.4. Những ưu điểm nên áp vào PanelForge (đã lọc theo phạm vi)

1. **Tràn thì giữ cỡ chữ và báo lỗi, không thu nhỏ vô hạn** (Koharu). Đúng với quyết định 6 của TASK-10.1: chữ tràn cứng chặn nộp và duyệt.
2. **Cỡ chữ tối thiểu theo khổ trang** (manga-image-translator: cạnh dài / 200). PanelForge dùng số cố định `MinFontSize = 14`. Trang 1200×1800 cho 9px, nên mức 14 vẫn an toàn hơn. Giữ mức 14, chỉ ghi lại để đối chiếu.
3. **Kiểu font theo loại chữ và theo hệ chữ, có chuỗi dự phòng** (Koharu, font OSB riêng của MangaTranslator). Áp vào PanelForge: kiểu SFX mặc định theo ngôn ngữ ấn bản.
4. **Translator "original"** (manga-image-translator) cùng ghi chú SFX "giữ gốc + chú thích nhỏ" trong Bible mẫu (`layout-html/letterer.html:331`). Hai ý này chính là `KeepOriginal` + chú thích.
5. **Dịch theo ngữ cảnh cả trang, có bảng thuật ngữ** (comic-translate, BallonsTranslator, manga-image-translator). Áp vào gợi ý dịch SFX: dùng mục Bible loại Thuật ngữ làm bảng từ tượng thanh.
6. **Bảng định dạng chung khi không chọn gì, và chỉnh hàng loạt** (BallonsTranslator). Áp vào: "áp kiểu SFX cho mọi SFX của trang/chương".
7. **Chữ dọc bằng mô hình ô grapheme + lớp ngữ nghĩa dấu câu + TCY** (BallonsTranslator, Koharu). Trên web, phần này do CSS `writing-mode` lo. Chỉ cần tự viết khi xuất ảnh (Skia/canvas).
8. **Viền chữ nhiều lớp và bóng đổ** (TypeBubbleX, BallonsTranslator), cùng **undo gộp thay đổi thuộc tính liên tiếp** (TypeBubbleX). Hợp với quy tắc "chỉ lưu khi thả" của canvas PanelForge.

---

## 2. Hiện trạng SFX trong PanelForge (đọc code)

Đường dẫn FE tính từ `.worktrees/fe-letterer-screens/src/`, BE tính từ `.worktrees/be-letterer-api/src/`.

### 2.1. Đã có

| Hạng mục | Bằng chứng |
|---|---|
| `SOUND_EFFECT` là element chữ (gắn `ScriptLineId`, có lớp dịch, kiểm tràn) | BE `PanelForge.Domain/Entities/Content/Page.cs:24-27` (`TextElementTypes`) |
| Phân loại dòng kịch bản: tiền tố `SFX:` → `SOUND_EFFECT`, bỏ tiền tố khi đặt chữ | FE `shared/lib/lettering/textStyle.ts:214-224` |
| Kiểu SFX có sẵn: Bangers 56px, đậm, đỏ `#DC2626`, viền trắng 4px, giãn dòng 1.0. BE xuất ảnh dùng cùng mặc định | FE `textStyle.ts:102-114`, `:126-130`; BE `PanelForge.Infrastructure/Exports/SkiaPageLetteringCompositor.cs:131,144` |
| Hình bóng SFX mặc định `spiky` | BE `SkiaPageLetteringCompositor.cs:131`; `TextStyle.cs:20-22` |
| `TextStyle`: font/cỡ/đậm/nghiêng (italic)/căn lề/màu/**viền chữ** (`StrokeColor`, `StrokeWidth` 0..12)/giãn dòng/preset/hình bóng/nền/viền bóng/đuôi | BE `PanelForge.Domain/Entities/Content/TextStyle.cs:9-28`, kiểm hợp lệ `:51-82` |
| **Góc xoay element ở BE**: `ElementState.Rotation`; `AddElement` có `Rotation`; **`MoveElement` nhận `NewRotation`** (null = giữ nguyên); event `ElementMovedEvent.NewRotation` | `ElementState.cs:24`; `AddElementCommand.cs:24`; `MoveElementCommand.cs:21`; `Page.cs:180-204`, `:601`; `Events/ElementMovedEvent.cs:21` |
| Góc xoay **trên lớp bản dịch** (riêng theo ngôn ngữ) | `Page.cs:335-370` (`UpsertTranslationElement(..., rotation, ...)`); `ChapterEditionDtos.cs:67-68` |
| FE đã khai báo `newRotation` trong `MoveElementRequest` | FE `services/element.service.ts:152` |
| Xuất ảnh có xoay chữ | FE `shared/utils/compositePageRenderer.ts:208`, `:355`; BE `SkiaPageLetteringCompositor.cs:162` |
| Bàn dịch hiển thị bóng xoay | FE `shared/features/language-edition/TranslationDeskView.tsx:115-120` |
| Tự co chữ vừa bóng: `fitFontSize` (tìm nhị phân 14..160), `layoutBalloonText` (tràn thì thu nhỏ khi hiển thị, không bao giờ lớn hơn cỡ đã chọn), `fitBoxHeight` | FE `shared/lib/lettering/balloonRender.ts:377-413`; BE `SkiaPageLetteringCompositor.cs:334,352` |
| Nút "vừa bóng theo chữ" (nới bóng) khi chữ đang bị thu nhỏ | FE `shared/features/lettering/LetteringPropertyPanel.tsx:630-635`, `useLetteringBalloons.ts:668` |
| Kéo thả SFX tự do (không theo kịch bản) | FE `shared/features/lettering/LetteringScriptPanel.tsx:736-754`; nội dung mặc định `'BAM!'` ở `useLetteringBalloons.ts:479-480` |
| Bộ đếm SFX của trang ở tab Kịch bản | FE `roles/letterer/views/production/LettererScriptTab.tsx:147-154` |
| Dịch máy một câu (LibreTranslate) vào ô nháp, người dùng tự lưu | FE `TranslationDeskView.tsx:354-363`; `services/translation.service.ts:37-56`; BE `PanelForge.API/Controllers/TranslationsController.cs` |
| Font có sẵn cho BE xuất ảnh (kèm OFL) | BE `PanelForge.Infrastructure/Exports/Fonts/*.ttf` + `OFL-*.txt`; FE nạp Google Fonts ở `index.html:19` |

### 2.2. Thiếu hoặc lệch

| # | Thiếu/lệch | Bằng chứng | Hệ quả |
|---|---|---|---|
| G1 | **Overlay đặt chữ không vẽ `rotation`**: không có `rotate`/`transform` trong file | FE `shared/features/lettering/LetteringBalloonOverlay.tsx` (grep `rotat` = 0 kết quả) | Nếu element có góc xoay thì bàn chữ hiện thẳng nhưng ảnh xuất ra bị xoay, tức **không WYSIWYG** |
| G2 | Không nơi nào gửi `newRotation` | FE grep `newRotation` chỉ thấy `element.service.ts:152` | Chưa có UI góc nghiêng SFX (mock: −15°/−8°/0°/8°) |
| G3 | `LETTERER_SPEC.md` §4.2 dòng 286 và §5.6 dòng 320 ghi `moveElement` chỉ nhận x/y/w/h | Mâu thuẫn với BE `MoveElementCommand.cs:21` | Spec cần sửa: góc nghiêng làm được ngay |
| G4 | "Vừa bóng" (tự co chữ) đang bị ẩn vì "thiếu backend" | `LETTERER_SPEC.md:320`; TASK-11.5 | Thực tế chỉ cần lưu `fontSize = fitFontSize(...)` qua `updateElementStyle`. BE không cần trường mới |
| G5 | `TextStyle` không có bóng đổ, giãn chữ (letter-spacing), hướng viết (dọc) | `TextStyle.cs:9-28` | SFX chỉ có viền, chưa có bóng đổ. Chưa có chữ dọc |
| G6 | Font chỉ 4 font Latin/Việt, BE kiểm `AllowedFonts` | `TextStyle.cs:30-33` | Chưa có ấn bản CJK. Cũng chưa cần vì ngôn ngữ chỉ có `vi`, `en` (`Enums/ContentLanguages.cs:9-17`; FE `translation.service.ts:3`) |
| G7 | Chưa có `TranslationDisposition` (KeepOriginal/Translated/NotApplicable) | BE `Features/Chapters/Common/EditionWorkGuard.cs:397` ("Nơi thay thế khi TASK-10.3…"); TASK-10.3 trạng thái To Do | Chưa có chế độ "giữ SFX gốc" (mock `letterer.html:446` có nút "Giữ SFX gốc") |
| G8 | Dịch máy ghi thẳng vào ô nháp, không qua `AiSuggestion` (không lưu provider/model/quyết định) | FE `TranslationDeskView.tsx:357-359` | Lệch BR-02/BR-10 nếu coi dịch máy là AI. TASK-10.7 sẽ thay |
| G9 | Không có gợi ý dịch riêng cho SFX. Mock chỉ có "SFX đã có / Chưa có SFX" | `layout-html/letterer.html:607` | Letterer phải tự nghĩ từ tượng thanh tương đương |
| G10 | Hai nguồn phân loại SFX: tiền tố `SFX:` trong lời thoại, và `kind === 'Sfx'` của dòng kịch bản | FE `textStyle.ts:215` vs `LettererScriptTab.tsx:39` | Có thể lệch đếm. Nên lấy loại dòng từ BE làm chuẩn |
| G11 | BR-34(2) ghi vị trí `{x,y,w,h}` và kiểu chữ **dùng chung** giữa các ngôn ngữ, nhưng code cho mỗi lớp dịch có vị trí/cỡ/góc/kiểu riêng | Spec dòng 389 vs `Page.cs:335-370` | Spec lệch code. Cần Kiên chốt và cập nhật spec (Q-n) |

---

## 3. Kế hoạch áp dụng (theo giá trị / chi phí)

Ưu tiên: giai đoạn A gần như chỉ sửa FE và gỡ chặn cho lt-04. B và C phụ thuộc TRN. D là tuỳ chọn khi mở thêm ngôn ngữ. E không làm.

### Giai đoạn A — SFX trên bàn chữ (gắn với lt-04 / TASK-11.5)

#### SFX-01 · Góc nghiêng SFX — FE + QA · ❌
**Phụ thuộc:** lt-03 (xong), làm trong lt-04. BE đã sẵn.
- [ ] [FE] `LetteringBalloonOverlay.tsx`: vẽ `transform: rotate(<rotation>deg)` quanh tâm bóng, cả phần bóng lẫn chữ. Tay nắm kéo/đổi cỡ vẫn đúng toạ độ: chuyển toạ độ con trỏ về hệ toạ độ chưa xoay trước khi tính.
- [ ] [FE] `LetteringPropertyPanel.tsx`: SegTabs góc −15°/−8°/0°/8° (theo mock `letterer.html:519`), chỉ hiện với `SOUND_EFFECT`. Gọi `moveElement` với `newRotation` cùng x/y/w/h hiện tại và `expectedElementVersion` (BR-11). Gặp 409 thì tải lại.
- [ ] [FE] `useLetteringBalloons.ts`: thêm `rotateElement(id, deg)`. Cập nhật lạc quan, lỗi thì hoàn tác.
- [ ] [FE] Kiểm tra va chạm vùng cấm và gợi ý vị trí khi bóng xoay: dùng hộp bao của hình chữ nhật đã xoay.
- [ ] [QA] Vitest: overlay có `rotate(8deg)`; panel gửi `newRotation`; 409 thì tải lại. xUnit (nếu thiếu): `MoveElement` có `NewRotation` → `ElementState.Rotation` đổi, `null` giữ nguyên.
- [ ] [FE] Sửa `LETTERER_SPEC.md` §4.2 dòng 286 và §5.6 dòng 320: góc nghiêng không còn ẩn.
- **Rủi ro:** tay nắm lệch khi xoay, cảnh báo vùng cấm sai vì dùng hộp chưa xoay.

#### SFX-02 · Màu SFX 3 lựa chọn + viền nền — FE · ❌ (thuộc lt-04)
- [ ] [FE] Màu Đen/Cam/Đỏ lấy từ token (`--studio-ink`, `--studio-accent`, rose) và lưu vào `color` dạng hex. "Viền nền" = `strokeColor`/`strokeWidth`. Không cần BE.
- [ ] [QA] `LetteringPropertyPanel.test.tsx`: chọn màu → patch `color`.

#### SFX-03 · "Vừa bóng" = lưu cỡ chữ vừa khung — FE · ❌
**Phụ thuộc:** không. Thay cho mục "ẩn" ở §5.6.
- [ ] [FE] Nút/ô "Vừa bóng" ở Thuộc tính và ô dịch: tính `fitFontSize(text, style, shape, w, h)` rồi `updateElementStyle({ fontSize })` (bản gốc) hoặc `saveTranslationElement({ style })` (bản dịch). Không lưu localStorage.
- [ ] [FE] Theo ý Koharu: nếu `fitFontSize` chạm `MinFontSize` (14) mà vẫn tràn thì **không** lưu thu nhỏ. Thay vào đó báo "Lố chữ" (viền rose) và gợi ý "Nới bóng" (`fitBoxHeight`) hoặc "Rút gọn" (AI, có người chấp nhận).
- [ ] [QA] Vitest `balloonRender`: chữ dài → cỡ giảm nhưng ≥ 14; chạm 14 vẫn tràn → trả trạng thái tràn.
- **Rủi ro:** FE đo bằng trình duyệt còn BE đo bằng Skia, cỡ tính ra có thể lệch 1–2px, nên BE vẫn có thể báo `TEXT_OVERFLOW`. Cách giảm: chừa biên an toàn 1 bậc (lưu `fit - 1`) hoặc để BE là nguồn chuẩn của cảnh báo.

#### SFX-04 · Áp kiểu SFX hàng loạt — FE · ❌ (nhỏ, tuỳ chọn)
- [ ] [FE] Nút "Áp kiểu này cho mọi SFX của trang" (ý tưởng format chung của BallonsTranslator). Gọi `updateElementStyle` lần lượt từng element, mỗi lần có version riêng, gặp 409 thì dừng và báo.

### Giai đoạn B — SFX trong bản dịch (gắn TRN + lt-05)

#### SFX-05 · Chế độ SFX theo ấn bản: Thay thế / Giữ gốc + chú thích / Không áp dụng — BE + DB + FE + QA · ❌
**Phụ thuộc:** TASK-10.3 (`TranslationDisposition` trên bóng dịch), TASK-11.6 (lt-05). Q1, Q2 đã chốt (§5).
- [ ] [BE] Dùng `TranslationDisposition` của TASK-10.3 cho `SOUND_EFFECT`:
  - `Translated`: SFX thay bằng chữ ngôn ngữ đích, kiểu/góc riêng theo ngôn ngữ (đã có trên lớp dịch).
  - `KeepOriginal` + lý do: giữ SFX gốc. Tuỳ chọn **chú thích nhỏ** (gloss).
  - `NotApplicable` + lý do: vd SFX là một phần của tranh.
- [ ] [BE] Chú thích nhỏ, phương án đề xuất (Q1): trường `Gloss` (≤ 40 ký tự) trên bóng dịch `KeepOriginal`. BE xuất ảnh vẽ gloss cỡ nhỏ (cỡ tối thiểu 14) ngay dưới hoặc cạnh SFX gốc, font thoại của ngôn ngữ đích. Phương án khác: tạo một element `NARRATION_BOX` nhỏ riêng. Cách này không cần trường mới nhưng mất liên kết với SFX.
- [ ] [BE] Luật nộp trang (quyết định 5 TASK-10.1): `KeepOriginal`/`NotApplicable` phải có lý do. Gloss không bắt buộc.
- [ ] [FE] Ô dịch SFX ở `TranslationDeskView`: 3 nút "Dịch SFX" / "Giữ SFX gốc" / "Không áp dụng" và ô gloss. Đồng hồ vừa bóng không áp cho SFX giữ gốc (khớp mock `letterer.html:607`).
- [ ] [FE] Mặc định theo Bible: mục phong cách có chữ "SFX" (mock `STY-SFX`, `letterer.html:331`: "Bản dịch giữ SFX gốc, thêm chú thích nhỏ") → gợi ý `KeepOriginal`, nhưng **người bấm mới ghi**.
- [ ] [QA] xUnit: nộp trang có SFX `KeepOriginal` thiếu lý do → 409; event cũ không có trường → đọc được. Vitest: chọn "Giữ SFX gốc" → gửi disposition + gloss.
- **Rủi ro:** TASK-10.3 chưa làm, đổi hợp đồng event. Gloss đè lên tranh (cần kiểm vùng cấm).

#### SFX-06 · Gợi ý dịch SFX bằng AI (người chấp nhận) — BE + FE + QA · ❌
**Phụ thuộc:** TASK-10.4/10.5 (provider, quota, endpoint dịch), TASK-10.7 (gợi ý AI trong bàn dịch). BR-02/BR-10.
- [ ] [BE] Prompt riêng cho `SOUND_EFFECT`: đầu vào gồm chữ SFX gốc, **dòng mô tả hành động của khung** (từ kịch bản), mục Bible Thuật ngữ/Phong cách liên quan SFX (bảng thuật ngữ, ý tưởng của comic-translate/BallonsTranslator), ngôn ngữ đích. Đầu ra gồm 2–3 phương án (từ tượng thanh tương đương và gợi ý giữ gốc + gloss), mỗi phương án ngắn (≤ 12 ký tự cho chữ thay thế).
- [ ] [BE] Lưu thành `AiSuggestion` (provider, model, promptHash). Chỉ khi Letterer bấm "Dùng" mới ghi vào bóng dịch và `AiSuggestionDecision` (Accepted/Edited/Rejected). Tính vào quota dịch theo quyết định 1 của TASK-10.1 (token với Gemini).
- [ ] [FE] Khối violet "AI gợi ý SFX" với các phương án → "Dùng"/"Bỏ qua". Chỉ Letterer được giao chạy được (quyết định 4).
- [ ] [QA] xUnit: gợi ý không đổi bóng khi chưa chấp nhận; chấp nhận ghi provenance. Vitest: "Bỏ qua" không gọi API lưu bóng.
- **Rủi ro:** LibreTranslate dịch từng từ nên dịch SFX rất kém. Gợi ý SFX nên chỉ bật với provider LLM (Gemini). Chi phí token.

#### SFX-07 · Đồng hồ vừa bóng & cảnh báo tràn cho bản dịch — FE · ❌ (thuộc lt-05)
- [ ] [FE] Dùng `layoutText` để hiện "Vừa bóng · x/y dòng" / "Lố chữ · x/y dòng". Thêm nút "Vừa bóng" (SFX-03) cho ô dịch.
- [ ] [FE] Theo quyết định 6 (TASK-10.1): tràn cứng thì không cho xác nhận bỏ qua. Bỏ đường `overflowAckReason` cho bản dịch khi BE đổi luật.
- [ ] [QA] Vitest trên `TranslationDeskView`/hàm thuần.

### Giai đoạn C — Kiểu SFX phong phú hơn (BE lưu được)

#### SFX-08 · Mở rộng `TextStyle`: bóng đổ, giãn chữ, font theo ngôn ngữ — BE + FE + QA · ⏸️ (sau A, B)
**Phụ thuộc:** SFX-01..03. Cần Kiên chốt Q4.
- [ ] [BE] Thêm trường nullable vào `TextStyle` (event cũ đọc = null): `ShadowColor` (#RRGGBB), `ShadowOffsetX/Y` (±20px), `ShadowBlur` (0..12), `LetterSpacing` (−0.1..0.5 em). Kiểm hợp lệ trong `Validated()`. Không thêm warp/gradient/Bézier (TypeBubbleX) vì là trang trí, trái AGENTS.md §7.2, và khó in đúng.
- [ ] [BE] `SkiaPageLetteringCompositor`: vẽ bóng đổ (`SKImageFilter.CreateDropShadow`) và giãn chữ khớp FE.
- [ ] [FE] `textStyleCss` thêm `textShadow`, `letterSpacing`. `compositePageRenderer` thêm `ctx.shadow*`, `ctx.letterSpacing` (Canvas 2D `letterSpacing` mới có gần đây trên các trình duyệt → kiểm tính năng, không có thì vẽ từng ký tự).
- [ ] [FE/BE] **Kiểu SFX mặc định theo ngôn ngữ**: bảng `ngôn ngữ → font SFX, font thoại` (ý chuỗi dự phòng của Koharu). Với `vi`/`en`: Bangers (SFX) và Mali (thoại).
- [ ] [QA] xUnit `TextStyle.Validated` biên; so sánh ảnh xuất trước/sau một mẫu SFX.
- **Rủi ro:** FE (CSS) và BE (Skia) vẽ bóng đổ khác nhau, nên cần ảnh mẫu đối chiếu.

### Giai đoạn D — Chỉ khi mở ngôn ngữ CJK (`ja`/`ko`/`zh`)

#### SFX-09 · Chữ dọc CJK & font CJK — BE + FE + QA · ⏸️
**Phụ thuộc:** quyết định mở thêm ngôn ngữ (Q5). `ContentLanguages` thêm mã.
- [ ] [BE] `TextStyle.WritingMode` (`horizontal` | `vertical`, null = ngang). Thêm font OFL vào `AllowedFonts` (đề xuất: Dela Gothic One cho SFX `ja`/`vi`, M PLUS Rounded 1c cho thoại `ja`, Dongle cho `ko`, Black Han Sans cho SFX `ko`, ZCOOL KuaiLe cho `zh`). Kèm file `OFL-*.txt`.
- [ ] [FE] Overlay: `writing-mode: vertical-rl; text-orientation: mixed; text-combine-upright: digits 2` (TCY). `fitFontSize`/`layoutText` thêm nhánh đo theo cột.
- [ ] [FE] Xuất ảnh (`compositePageRenderer.ts`): Canvas 2D không vẽ được chữ dọc. Chọn một trong hai: tự đặt từng grapheme (cột phải→trái, xoay Latin 90°, bảng dấu câu theo lớp như BallonsTranslator), hoặc dùng `modern-text` (MIT) sau khi đo bundle.
- [ ] [BE] `SkiaPageLetteringCompositor`: tự viết bố cục dọc tương tự (Skia không có sẵn).
- [ ] [QA] Ảnh mẫu dọc: dấu `ー`, `！？`, số 2 chữ số, kana nhỏ.
- **Chi phí ước tính:** cao (2–3 tuần người). Chỉ làm nếu đồ án cam kết ấn bản CJK.

### Giai đoạn E — Không làm trong phạm vi đồ án

#### SFX-10 · Nhận diện/xoá SFX vẽ tay trên ảnh (inpainting) — ⏸️ không làm
- **Lý do không cần:** PanelForge sản xuất tranh từ đầu. Thoại và SFX dạng chữ nằm ở **lớp vector tách riêng** (spec Module 2, Nhánh B; BR-05), nên các ấn bản chỉ thay lớp chữ, không phải xoá chữ trên ảnh như công cụ scanlation.
- **Chi phí nếu làm:** cần sidecar Python có GPU (LaMa/AOT/FLUX), cộng thêm mô hình phát hiện chữ (RT-DETR/YOLO/CTD) và một mô hình riêng tách SFX khỏi thoại. Bản thân Deep Manga Translator mới chỉ đặt việc tách này vào kế hoạch, BallonsTranslator thì dùng YSGDetector tải thủ công. Giấy phép trọng số lẫn lộn (vd Qwen-Image chỉ cho nghiên cứu). Ảnh trang phải gửi sang dịch vụ ML, trái tinh thần BR-09 về bảo vệ ảnh gốc. Quy mô ước tính 4–8 tuần người, chất lượng không chắc.
- **Thay thế rẻ (đề xuất đưa vào `04_ARTWORK_PLAN.md` nếu Kiên đồng ý, Q6):** quy định SFX vẽ tay nằm trên **lớp tranh riêng "SFX vẽ tay"** (một asset/lớp `ARTWORK_LAYER` gắn cờ SFX). Ấn bản dịch chọn hiện lớp đó (`KeepOriginal`) hoặc ẩn rồi đặt SFX chữ thay thế (`Translated`). Không cần ML.

### Tổng hợp task

| ID | Repo | File chính | Phụ thuộc | Giai đoạn |
|---|---|---|---|---|
| SFX-01 | FE, QA | `LetteringBalloonOverlay.tsx`, `LetteringPropertyPanel.tsx`, `useLetteringBalloons.ts`, `LETTERER_SPEC.md` | lt-04 (TASK-11.5) | A |
| SFX-02 | FE, QA | `LetteringPropertyPanel.tsx`, tokens | lt-04 | A |
| SFX-03 | FE, QA | `balloonRender.ts`, `LetteringPropertyPanel.tsx`, `TranslationDeskView.tsx` | — | A |
| SFX-04 | FE | `LettererLetterPanels.tsx`, `useLetteringBalloons.ts` | SFX-02 | A (tuỳ chọn) |
| SFX-05 | DB, BE, FE, QA | `Page.cs`, `TranslationElementUpsertedEvent`, `EditionWorkGuard.cs`, `TranslationDeskView.tsx` | TASK-10.3, TASK-11.6 | B |
| SFX-06 | BE, FE, QA | `PanelForge.AI/*`, `Features/AiAgents`, `TranslationDeskView.tsx` | TASK-10.4, 10.5, 10.7 | B |
| SFX-07 | FE, QA | `TranslationDeskView.tsx`, `balloonRender.ts` | TASK-11.6, SFX-03 | B |
| SFX-08 | BE, FE, QA | `TextStyle.cs`, `SkiaPageLetteringCompositor.cs`, `textStyle.ts`, `compositePageRenderer.ts` | A, B | C |
| SFX-09 | BE, FE, QA | `ContentLanguages.cs`, `TextStyle.cs`, `Exports/Fonts`, overlay, renderer | Q5 | D |
| SFX-10 | — | — | — | E (không làm) |

---

## 4. Rủi ro giấy phép & hiệu năng

**Giấy phép**
- **GPL-3.0** (BallonsTranslator, manga-image-translator, bản fork `mvanhorn/koharu`): không chép mã, không dịch máy mã sang TS/C#. Chỉ học ý tưởng từ README/tài liệu, và tự viết lại từ đặc tả.
- **Apache-2.0 / MIT** (comic-translate, MangaTranslator, Koharu gốc `koharu-rs` MIT-hoặc-Apache, modern-text, Konva, vertical-text-canvas): được dùng, phải giữ thông báo bản quyền/NOTICE. Nếu chuyển một thuật toán cụ thể (vd ngắt dòng có gạch nối) thì ghi nguồn trong comment.
- **Không có giấy phép** (TypeBubbleX, Deep Manga Translator, MagicTranslator): mặc định giữ mọi quyền. Chỉ tham khảo UX, không chép.
- **Koharu đổi giấy phép**: bản gốc hiện là MIT/Apache, bản fork cũ là GPL. Nếu tham chiếu mã, chỉ lấy từ commit sau khi đổi giấy phép (LICENSE đổi ngày 2026-08-13/14) và ghi commit.
- **Trọng số mô hình** có giấy phép riêng, khác giấy phép mã. Đây là một lý do nữa để không làm SFX-10.
- **Font**: chỉ dùng OFL (kiểm `METADATA.pb` của `google/fonts`), mang theo `OFL-*.txt` như thư mục `Exports/Fonts` đang làm. OFL cho phép nhúng/cắt font nhưng font đã cắt không được dùng lại "Reserved Font Name" (kiểm từng font trước khi cắt và đặt lại tên nếu cần).

**Hiệu năng**
- Lớp chữ hiện là DOM/SVG (`LetteringBalloonOverlay`), không phải Konva, nên `rotate()` và `writing-mode` rẻ. **Không chuyển lớp chữ sang Konva**, vì `Konva.Text` không có chữ dọc.
- `fitFontSize` tìm nhị phân, mỗi bước gọi `layoutText` (đo chữ). Gọi khi gõ trong ô dịch thì cần debounce (khoảng 150ms) và dùng lại bộ đo. Không gọi khi kéo bóng, chỉ gọi khi thả (đúng quy tắc canvas).
- **Font CJK nặng**: Noto Sans JP/SC đầy đủ khoảng 5–20MB/kiểu (chưa đo chính xác cho từng font). FE: dùng Google Fonts (đã chia khoảng 90–125 lát `unicode-range`) và chỉ nạp khi trang đang ở ấn bản CJK. BE (Skia): file nằm trên server nên dung lượng chấp nhận được, nhưng ảnh Docker/bản build sẽ lớn. Có thể cắt font tại lúc build (`pyftsubset` với tập ký tự JIS X 0208 cấp 1–2 / KS X 1001 / GB2312) để còn khoảng 1–3MB (ước lượng, chưa đo).
- Bóng đổ CSS trên nhiều bóng gây vẽ lại nặng khi kéo. Chỉ bật cho SFX và tắt trong lúc kéo.

---

## 5. Quyết định đã chốt (Kiên, 2026-12-01)

| # | Câu hỏi | Quyết định |
|---|---|---|
| Q1 | Lưu chú thích SFX "giữ gốc" ở đâu | Trường `Gloss` (≤ 40 ký tự) trên bóng dịch `KeepOriginal`; ảnh xuất vẽ chú thích nhỏ cạnh SFX gốc |
| Q2 | Mặc định SFX trong ấn bản dịch | SFX chữ trên canvas mặc định **Thay thế**; SFX vẽ tay trên ảnh mặc định **Giữ gốc + chú thích**; chưa lấy theo Series Bible. Luôn cần người bấm |
| Q3 | Góc nghiêng SFX | Kéo tự do −45°…45°, bước 5°, có nút về 0° |
| Q4 | Bóng đổ / giãn chữ (SFX-08) | Không làm đợt này |
| Q5 | Ấn bản CJK | Không cam kết trong đồ án; giữ `vi`/`en`, kiến trúc font theo ngôn ngữ chừa chỗ cho CJK (SFX-09 hoãn) |
| Q6 | SFX vẽ tay | Quy định Artist vẽ SFX trên lớp riêng; bỏ hẳn xoá chữ bằng ML (SFX-10) |
| Q7 | Dịch máy LibreTranslate | Dịch máy và AI đều thành gợi ý (`AiSuggestion`), người dịch chấp nhận mới ghi vào bóng — gộp vào TASK-10.7 |
| Q8 | BR-34(2) lệch code | Sửa đặc tả theo code: mỗi ngôn ngữ có vị trí, góc, kiểu chữ riêng (ghi Q mới vào Nhật ký quyết định spec) |
| Q9 | Vừa bóng chỉ ở FE | Chấp nhận lệch đo FE/BE ±1px; BE vẫn là nguồn chuẩn cảnh báo tràn khi nộp |

---|---|---|
| Q1 | SFX "giữ gốc + chú thích": lưu chú thích là trường `Gloss` trên bóng dịch, hay một element dẫn truyện nhỏ riêng? | Trường `Gloss` (giữ liên kết với SFX, tính trong disposition) |
| Q2 | Mặc định cho SFX trong ấn bản dịch: thay thế hay giữ gốc + chú thích? Có lấy theo mục Phong cách của Series Bible không? | Theo Bible nếu có mục SFX, không có thì "Thay thế". Luôn cần người bấm |
| Q3 | Góc nghiêng SFX: chỉ 4 mức −15°/−8°/0°/8° (mock) hay cho kéo tự do (giới hạn ±45°)? | 4 mức trước, kéo tự do sau |
| Q4 | Có thêm bóng đổ/giãn chữ vào `TextStyle` (SFX-08) trong đợt này không? | Hoãn tới sau A, B |
| Q5 | Đồ án có cam kết ấn bản Nhật/Hàn/Trung không? (quyết định có làm SFX-09 chữ dọc + font CJK) | Không. Giữ `vi`/`en` |
| Q6 | SFX vẽ tay: có quy định Artist vẽ trên lớp riêng để ấn bản ẩn/hiện được không? Xác nhận bỏ inpainting ML (SFX-10)? | Có lớp riêng; bỏ ML |
| Q7 | Dịch máy LibreTranslate hiện ghi thẳng vào ô nháp: có coi là "AI" phải qua `AiSuggestion` (BR-02/10) không? | Có, gộp vào TASK-10.7 |
| Q8 | BR-34(2) ghi vị trí/kiểu chữ dùng chung giữa ngôn ngữ, nhưng code cho mỗi ngôn ngữ vị trí/góc/kiểu riêng. Cập nhật spec theo code? | Cập nhật spec theo code (ghi Q-n mới) |
| Q9 | "Vừa bóng" làm bằng FE lưu `fontSize` (không thêm cờ BE `AutoFit`), chấp nhận lệch đo FE/BE ±1px? | Có; BE là nguồn chuẩn cảnh báo tràn |

---

## 6. Nguồn

- Koharu: https://github.com/koharu-rs/koharu · https://koharu.rs/guides/typesetting · fork https://github.com/mvanhorn/koharu
- BallonsTranslator: https://github.com/dmMaze/BallonsTranslator · `doc/ui/text_layout.md`
- comic-translate: https://github.com/ogkalu2/comic-translate · `modules/rendering/render.py`
- manga-image-translator: https://github.com/zyddnys/manga-image-translator
- TypeBubbleX (TypeX): https://github.com/XandeKK/TypeBubbleX
- Deep Manga Translator: https://github.com/chunkanglu/Deep-Manga-Translator
- MangaTranslator: https://github.com/meangrinch/MangaTranslator
- MagicTranslator: https://github.com/ChiriVulpes/MagicTranslator
- vertical-text-canvas: https://github.com/mogamoga1024/VerticalTextCanvas · npm `@mogamoga1024/vertical-text-canvas`
- modern-text: https://github.com/qq15725/modern-text
- Konva Text API: https://konvajs.org/api/Konva.Text.html
- Google Fonts metadata: https://github.com/google/fonts (`ofl/<font>/METADATA.pb`)

## 7. Changelog

| Ngày | Task | Repo | Ghi chú |
|---|---|---|---|
| 2026-12-01 | Lập plan | hub | Khảo sát công cụ, đối chiếu code `fe-letterer-screens` / `be-letterer-api` (d2fb858) |
| 2026-12-01 | Chốt Q1–Q9 | hub | Kiên đồng ý cả 9 đề xuất (§5) |
