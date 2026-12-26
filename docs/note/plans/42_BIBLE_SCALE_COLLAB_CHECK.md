# 42 — Kiểm đề xuất "Bible lớn không chặn sản xuất" so với code và spec

> Trạng thái: **Báo cáo kiểm, Kiên đã chốt hướng (§8), chưa code, chưa tạo task.** Lập 2026-12-26.
> Phạm vi đọc: BE `PanelForge_FA26SE251`, FE `panelforge-fe` (nhánh `trungkien`), spec `docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md`, plan `02_BIBLE_PLAN.md`, plan `41_SERIES_WORK_SLOTS_PLAN.md`. Dữ liệu đọc bằng `SELECT` (phiên chỉ đọc) trên DB `panelforge`.
> Đường dẫn BE viết gọn: `App/` = `src/PanelForge.Application/Features/`, `Dom/` = `src/PanelForge.Domain/Entities/`. FE: `src/`.

---

## 1. Kết luận ngắn

- **Cơ chế 1, 2 và 3 đã có ở BE.** Gate 1 chỉ xét các mục chương N dùng. Có cờ Quần chúng ở cấp Series. Mục chữ (Thuật ngữ, Quy tắc, Sự kiện) tự miễn khoá Canon. Kế thừa bản từ chương trước đã chạy. Thứ còn thiếu chủ yếu là **dòng tóm tắt** trên màn Gate 1.
- **Cơ chế 4 có một phần.** Hàng đợi vẽ đã biết mục nào đang chờ chương nào (`WaitingChapterNumbers`) nhưng chưa xếp theo đó, và chưa lọc theo Arc hay Chương.
- **Cơ chế 5 chưa có và trái spec.** Gate 1 là cổng cấp chương: đóng băng cả kịch bản, khoá binding và sinh lưới cho mọi trang.
- **Phần "khi hợp tác" có một phần, và một ý trái spec.** Hệ thống không tự giao việc vẽ cho Artist. Nhưng khi Producer nhận hợp tác, mọi chương được nhập ở trạng thái `InReview` (spec §15.1 bước 6, COL-12). Vì vậy hàng đợi vẽ hiện cả kho mục có hình ngay lúc nhận.
- **Kịch bản demo chạy được gần như bằng code hiện có**, nếu có seed đúng và thêm dòng tóm tắt. Có 2 chỗ phải đổi lời kịch bản: nút *Bắt đầu sản xuất* bị tắt chứ không trả 409, và chỉ **Writer** gắn được Quần chúng.
- **Dữ liệu seed hiện tại không dựng được demo.** Hai truyện cá nhân `b5000000-…-0001` và `-0002` có 12 và 10 mục, tất cả ở Draft, 0 binding, 0 trang (§5).

---

## 2. Bảng đối chiếu từng cơ chế

| # | Cơ chế | Trạng thái | Bằng chứng | Còn thiếu |
|---|---|---|---|---|
| 1 | Gate 1 theo chương: chỉ đòi `CanonLocked` cho mục chương N dùng | **Đã có** | `App/Chapters/Services/ChapterCastGate.cs:87-264` `EvaluateStartAsync` chỉ duyệt `ChapterBibleBindings` của `chapterId` (dòng 99-105). `StartChapterProductionCommand.cs:101-106` gọi gate rồi trả `409` kèm danh sách blocker. Binding sinh từ người nói, dòng bôi đen và biến thể theo Panel: `ChapterCastService.cs:58-185` | Không thiếu ở BE |
| 2a | `IsCrowd` miễn Gate 1, lưu cấp Series, gỡ được | **Đã có** | Cờ ở `Dom/Bible/BibleEntry.cs:24`, đổi qua `SetCrowd` (dòng 131). Lệnh `App/Bible/Commands/SetBibleEntryCrowd/SetBibleEntryCrowdCommand.cs:34-84`: bật hoặc tắt, cập nhật `is_crowd_at_bind` cho mọi chương chưa Frozen, chương đã Frozen giữ nguyên. API `POST api/series/{id}/bible/entries/{entryId}/crowd` (`BibleController.cs:515`). Gate bỏ qua dòng crowd (`ChapterCastGate.cs:155`). Hàng đợi vẽ bỏ mục crowd (`BibleDesignItems.cs:48`). FE: Writer bật hoặc tắt ở `SeriesBibleView.tsx:2493` → `BibleEntityDetailModal.tsx:1981`, và ở bước gửi duyệt `SubmitDraftEntries.tsx:58`. Khi nhập sang Studio, cờ đi theo bản sao (`BibleEntry.CopyTextTo`, dòng 122) | Chỉ **Writer** bật được (Q19, chốt 2026-12-03). Producer đứng ở màn Gate 1 không tự gắn được |
| 2b | Mục Lore, Quy tắc, Thuật ngữ chỉ duyệt chữ | **Đã có, theo thể loại** | `BibleEntry.IsVisualDesign` (`BibleEntry.cs:219`) = Nhân vật, Bối cảnh, Đạo cụ. Mục `Terminology`, `StyleRule`, `PlotFact` không vào hàng đợi vẽ, không cần khoá, Gate không chặn (`ChapterCastGate.cs:205`). `GetChapterCastQuery.cs:253` trả `CanonLocked` cho chúng. `ConfirmBibleEntryRevisionCommand.cs:73` từ chối khoá mục chữ | **Đạo cụ phụ** luôn là mục có hình. Muốn miễn thì hiện chỉ có `IsCrowd` (xem §4) |
| 3 | Kế thừa: chương sau tự gắn bản của chương trước | **Đã có** | `Infrastructure/Services/ChapterCastInheritanceResolver.cs:25-…`: binding `chosen_by_writer = false` lấy bản của chương gần nhất phía trước, tính lại tới khi chương Frozen (Q23, Q24, Q53). Gate ghi nguồn "kế thừa từ chương N" (`ChapterCastGate.cs:185-195`). DTO có `InheritedFromChapterNumber` (`GetChapterCastQuery.cs:81`). FE `chapterEraRows.ts:32-38` hiện nguồn kế thừa trong `ChapterEraTable` | Không thiếu |
| 4 | Hàng đợi ưu tiên cho Artist, tách Kho Series Bible | **Có một phần** | Hàng đợi `App/Bible/Queries/GetBibleDesignQueue/GetBibleDesignQueueQuery.cs` trả `WaitingChapterNumbers` cho từng thời kỳ (chương chưa Frozen đang gắn bản đó, `BibleDesignItems.cs:57-…`). FE hiện "chờ chương N": `ArtistBibleOverview.tsx:245`, `BibleOverviewEntryCard.tsx:48`, thông báo `BibleOverviewToolbar.tsx:122` (có nút "Xem các mục này") | BE xếp theo Rework → Draft → ngày sửa (`GetBibleDesignQueueQuery.cs:107-111`), FE chỉ đưa Rework lên đầu (`ArtistBibleOverview.tsx:99`). **Chưa xếp mục đang chặn chương lên đầu**. Chưa lọc theo Saga, Arc, Chương. Hàng đợi liệt kê **mọi** mục có hình chưa khoá, kể cả mục không chương nào dùng |
| 5 | Mở sản xuất cuốn chiếu theo trang (Layout, Pencil mở; Ink khoá) | **Chưa có, trái spec** | Gate 1 xét cả chương rồi đóng băng kịch bản (`StartChapterProductionCommand.cs:148`), sinh lưới cho mọi trang (dòng 161). `TaskGrid/` không có luật nào đọc Bible theo trang | Xem §3, mục T3 |

### 2.1. Phần "khi hợp tác"

| Ý trong đề xuất | Trạng thái | Bằng chứng | Còn thiếu hoặc lệch |
|---|---|---|---|
| Writer chỉ viết mô tả chữ, không tự khoá Canon | **Đã có** | Không gian cá nhân chỉ chữ (COL-01). Gate 1 chặn Series cá nhân: `StartChapterProductionCommand.cs:71`. Khoá Canon chỉ Editor (Q20, `ConfirmBibleEntryRevisionCommand`) | Không thiếu |
| Hợp tác không đổ cả kho Bible vào việc của Artist | **Có một phần** | Nhận hợp tác chép mọi mục dạng chữ về Nháp (`SeriesImportCommands.cs:175-184`, COL-17). Không ai được giao vẽ tự động: giao là việc của Editor (`AssignBibleDesignCommand`). Nhắc hạn chỉ chạy cho mục **đã giao** (`BibleDesignDueDetector.cs:20`) | Hàng đợi chung vẫn hiện cả kho mục có hình (xem cơ chế 4) |
| Chỉ khi chương N vào Kho (InReview) hoặc vào chuẩn bị sản xuất mới tạo hàng đợi theo binding chương N | **Lệch spec** | Spec §15.1 bước 6 và COL-12: nhận hợp tác thì nhập **mọi chương đã có kịch bản**, mỗi chương v1 `Import` ở `InReview` (`SeriesImportCommands.cs:286-291` `SubmitImportAsync`). Nên lúc nhận, mọi chương đã ở Kho và mọi mục chương dùng đều "đang chờ" | Muốn đúng ý đề xuất mà không đổi COL-12: **lọc hàng đợi** chỉ còn mục có `WaitingChapterNumbers`, hoặc chỉ mục của chương Producer đã chọn. Không cần đổi luồng nhập |

### 2.2. Từng bước demo

| Bước | Trạng thái | Bằng chứng | Còn thiếu |
|---|---|---|---|
| Seed 12–15 mục, chương 1 đã khoá 2–3 nhân vật và 1 bối cảnh | **Chưa có dữ liệu** | DB không có Series nào khớp (§5) | Seed mới, §6 |
| Chương 2 dài 1–2 trang, 4 thực thể: 2 kế thừa, 1 "Lính gác A", 1 "Kuro" chờ Model Sheet | **Code đủ, chưa có dữ liệu** | Kế thừa: cơ chế 3. "Lính gác A" phải là mục đã định nghĩa (`DefineBibleEntry`, `IsStub = false`), xem §6.1 | Seed. Chương 2 phải có trang (spec §5.4 điều 6, `CHAPTER_PAGES_READY`) |
| Bấm *Bắt đầu sản xuất* thì bị 409, chỉ hiện 2 mục vướng | **Khác cách hiện** | Spec §5.3 O3: chương trượt `BIBLE_CANON_LOCKED` nằm tầng **Chờ Bible**, nút Gate 1 **tắt**. FE `PreProductionTab.tsx` tắt nút khi `!canStartProduction` và liệt kê `readiness.blockers` (khoảng dòng 273-283 và 295). 409 chỉ xảy ra khi gọi thẳng API | Đổi lời demo: "chương ở tầng Chờ Bible, nút tắt, hiện 2 mục vướng". Số mục vướng đúng bằng 2 nhờ gate chỉ xét chương 2 |
| Gắn Quần chúng cho Lính gác A | **Đã có** | `SetBibleEntryCrowd`. Chương 2 ở `InReview`, chưa Frozen, nên `is_crowd_at_bind` được cập nhật. Gắn crowd không đổi `BoundRevisionId`, nên kiểm manifest D2 (`SubmittedScriptManifestBuilder.cs:80`, so theo `RevisionId`) không trượt, Writer không phải gửi lại | Phải đổi sang tài khoản **Writer** (Q19). Producer chỉ đọc |
| Artist tải Model Sheet cho Kuro, Editor khoá Canon | **Đã có** | Nộp concept, `ConfirmBibleEntryRevisionCommand`. Khoá đổi trạng thái của **cùng** revision, không sinh revision mới, nên manifest D2 vẫn khớp | Artist và Editor phải là hai người (BR-06). Sau plan 41 còn phải ở hai khe khác nhau (§7) |
| Gate 1 xanh, bắt đầu sản xuất | **Đã có** | `StartChapterProductionCommand` | Không thiếu |
| Dòng tóm tắt "Thực thể Chương 2: 4 mục (2 kế thừa · 1 quần chúng · 1 chờ khoá) — 10 mục khác trong Bible không chặn chương này" | **Có một phần** | `GetChapterReadinessQuery.cs:75-85, 218-237` trả `RequiredTotal`, `ReadyCount`, `CrowdOptionalCount`, `NonVisualReadyCount`, số chờ vẽ, chờ duyệt, vẽ lại. FE hiện danh sách crowd (`PreProductionTab.tsx:285-288`, key `production.preTab.crowdCanonExempt`) và bảng thời kỳ có nguồn kế thừa | Thiếu số **kế thừa**, thiếu số **mục khác trong Bible**, thiếu chính dòng tóm tắt |

---

## 3. Chỗ trái spec hoặc trái quyết định đã chốt

| Mã | Ý trong đề xuất | Trái với | Ghi chú |
|---|---|---|---|
| T1 | Producer bấm Quần chúng ngay trên màn Gate 1 (cách kịch bản demo ngầm hiểu) | **Q19** (plan 02): Writer quản lý cờ Quần chúng, Producer chỉ đọc. Chốt lại 2026-12-03 trong `SetBibleEntryCrowdCommand.cs:13` | Demo đổi tài khoản Writer. Nếu muốn Producer bấm được thì cần Kiên chốt lại Q19 |
| T2 | "Bấm Bắt đầu sản xuất thì bị 409" | **O3** (spec §5.3): tầng Chờ Bible tắt nút Gate 1 | Không phải trái về nghiệp vụ, chỉ khác cách hiện. Giữ O3 |
| T3 | Cơ chế 5: mở Layout/Pencil cho trang có nhân vật chưa khoá | **BR-21, BR-35, Q23**: Gate 1 kiểm mọi bản chương dùng. **Q32, X7**: kịch bản Frozen tại Gate 1, không mở lại. **§5.4**: Gate 1 sinh lưới cho cả chương. **Q41**: Layout, Pencil → Duyệt Pencil → Ink. AI chỉ dùng bản đã khoá (`BibleEntry.IsVisualDesign` ghi chú dòng 215-218) | Làm cơ chế 5 thì phải tách Gate 1 thành hai mức (vào sản xuất, rồi mở Ink theo trang), thêm luật chặn ô Ink theo trang, sửa máy trạng thái chương. Đây là đổi định nghĩa hệ thống (AGENTS.md §8). Đề nghị để Future Work |
| T4 | Chỉ tạo hàng đợi khi chương N vào Kho | **§15.1 bước 6, COL-12**: nhận hợp tác thì nhập mọi chương ở `InReview` | Không cần đổi COL-12, chỉ lọc hàng đợi (§2.1) |
| T5 | Đạo cụ phụ "chỉ duyệt chữ" | Spec và code coi Đạo cụ là mục có hình (§4 mục 2 bảng vòng đời, `IsVisualDesign`) | Dùng `IsCrowd` cho đạo cụ phụ, xem §4 |

Không thấy chỗ nào đề xuất cho Writer tự khoá Canon hay cho Producer khoá. Phần đó khớp Q20. Era (thời kỳ, Q53) không bị đụng: kế thừa đi theo bản của chương trước, đúng Q23.

---

## 4. `RequiresVisualRef` hay chỉ `IsCrowd`

**Khuyến nghị: không thêm `RequiresVisualRef`. Dùng thể loại như hiện có, cộng `IsCrowd` cho mục có hình mà không cần vẽ (lính gác, đạo cụ phụ).**

Lý do:
1. **Phần "chỉ duyệt chữ" đã có theo thể loại.** Thuật ngữ, Quy tắc, Sự kiện tự miễn qua `IsVisualDesign`. Cờ mới sẽ lặp lại luật này.
2. **`IsCrowd` đã phủ đủ chỗ cần miễn:** Gate 1 (`ChapterCastGate.cs:57, 155`), hàng đợi vẽ (`BibleDesignItems.cs:48`), giao vẽ (`BibleEntry.cs:141`), nhắc hạn (`BibleDesignDueDetector.cs:20`), ảnh AI (`AiImageDraftRules.cs:305`). Nó lưu cấp Series, chụp lại ở binding lúc Frozen (`FreezeScriptCommands.cs:91`) và đi theo bản sao khi hợp tác.
3. **Cờ mới tốn hơn nó lợi:** migration, thêm vào `ChapterCastGate`, `GetChapterCast`, `GetChapterReadiness`, `BibleDesignItems`, `AiSnapshotBuilder`, FE `chapterEraRows.ts`. Thêm một tổ hợp cờ phải giải thích ở buổi bảo vệ.

**Giới hạn của `IsCrowd`, cần Kiên biết:** mục crowd bị bỏ khỏi bảng thuật ngữ (`GetBibleGlossaryQuery.cs:41`), bảng thuật ngữ dịch (`TranslationGlossaryRules.cs:30`), Bible theo Panel (`GetPanelBibleQuery.cs:103-106`) và một luật nhất quán (`ConsistencyChecker.cs:289`). Một đạo cụ có tên riêng, cần hiện trong bảng thuật ngữ nhưng không cần vẽ (ví dụ một thanh kiếm có tên), sẽ mất khỏi các chỗ đó nếu gắn crowd. Khi gặp trường hợp này mới tính cờ riêng. Với demo và với lính gác, `IsCrowd` là đủ.

---

## 5. Dữ liệu thật (đọc ngày 2026-12-26, DB `panelforge`, chỉ `SELECT`)

**Hai truyện cá nhân của seed Writer mới:**

| Series | Workspace | Mục Bible | Chương | Binding | Trang |
|---|---|---|---|---|---|
| `b5000000-…-0001` *Mạch Nước Phố Vạn Thủy* | Personal | 12 (6 Nhân vật, 3 Bối cảnh, 1 Sự kiện, 1 Quy tắc, 1 Thuật ngữ) | 10, đều `PreProduction` / `Draft`, 4–8 dòng | **0** | **0** |
| `b5000000-…-0002` *Tiệm May Gió Bắc* | Personal | 10 (6 Nhân vật, 2 Bối cảnh, 1 Quy tắc, 1 Thuật ngữ) | 8, đều `PreProduction` / `Draft`, 3–7 dòng | **0** | **0** |

- Mọi revision ở `Draft`, không mục nào `is_crowd`, không có mục "Kuro" hay "Lính gác".
- 0 binding vì binding chỉ sinh khi lưu hoặc gửi kịch bản qua `ChapterCastService.RecomputeAsync`. Seed ghi thẳng `script_lines`, không đi qua bước đó.
- Không có trang nào, nên dù nhập sang Studio thì Gate 1 vẫn trượt `CHAPTER_PAGES_READY`.
- Số mục (12 và 10) vừa đủ cho phần "Y mục khác trong Bible", nhưng thiếu toàn bộ trạng thái khoá và binding.

**Các Series Studio có sẵn:** nhiều nhất là *Dragonball* với 7 mục, 4 đã khoá, 3 crowd, 27 binding. Các Series test khác (`COL2 Bến Sông …`, `P0 Đèn Lồng Gió …`) chỉ có 1–4 mục. Không Series nào có đủ 12–15 mục cùng tỉ lệ khoá như kịch bản demo.

**Kết luận:** cần một seed riêng cho demo. Không dùng lại được hai truyện cá nhân mà không qua luồng hợp tác, khoá Canon chương 1 và Gate 1 chương 1.

---

## 6. Việc tối thiểu để chạy đúng kịch bản demo

Chưa tạo task. Ước lượng tính theo ngày công của một người.

| Mã | Repo | Việc | Ước lượng |
|---|---|---|---|
| D1 | [SEED] | Seed Series Studio "Bible lớn", **15 mục, 3 chương**, chi tiết ở §6.1. Tài khoản: Producer, Writer, Artist, Editor là 4 người (BR-06). **Phải đi qua lệnh thật** (lưu và gửi kịch bản, định nghĩa mục, nộp concept, `ConfirmCanon`, Gate 1 chương 1). Như vậy binding, kế thừa và `SubmittedScriptManifest` khớp nhau, và kiểm manifest D2 không trả 409 | 1,25 ngày |
| D2 | [BE] | Thêm vào `ChapterBibleSummaryDto` (`GetChapterReadinessQuery.cs:75`): `InheritedCount` (binding có `InheritedFromChapterNumber`), `OtherEntryCount` (số mục của Bible Series không có binding ở chương này). Thêm test cho handler | 0,5 ngày |
| D3 | [FE] | Dòng tóm tắt trên `PreProductionTab.tsx`, đọc D2: "Thực thể Chương N: X mục (a kế thừa · b quần chúng · c chờ khoá) — Y mục khác trong Bible không chặn chương này". Song ngữ vi/en | 0,5 ngày |
| D4 | [BE] | Xếp hàng đợi vẽ (`GetBibleDesignQueueQuery.cs:107`): khoá thứ nhất là số chương nhỏ nhất trong `WaitingChapterNumbers`, **so theo giá trị số `decimal` tăng dần**, không so chuỗi (để Ch.10 không đứng trước Ch.2). Mục không chặn chương nào xếp sau cùng. Cùng số chương thì `ReworkRequired` trước `Draft`, rồi tới `ConceptSubmitted` | 0,25 ngày |
| D5 | [FE] | `ArtistBibleOverview.tsx:99` xếp cùng luật D4. FE nhận `waitingChapterNumbers` kiểu `number[]` (`bible.service.ts:776`): so số, không so chuỗi. Badge `Chặn Ch.02` / `Blocks Ch.02` (số chương nhỏ nhất, 2 chữ số), song ngữ vi/en | 0,25 ngày |

**Tổng:** D1–D5, khoảng 2,75 ngày. Từ BSC-3, D4 và D5 là bắt buộc. D1 tách theo BSC-6 (§8.2).

### 6.1. Dữ liệu seed demo

| Chương | Trạng thái | Trang | Mục dùng | Trạng thái mục |
|---|---|---|---|---|
| Ch.01 | `InProduction` (đã qua Gate 1) | 2 | 3 nhân vật chính, 1 bối cảnh | `CanonLocked` |
| Ch.02 | `InReview` | 1–2 | 2 nhân vật của Ch.01 (kế thừa), "Lính gác A", "Kuro" | 2 kế thừa đã khoá. Lính gác A và Kuro: đã định nghĩa (`IsStub = false`), revision `Draft`. Kuro đã giao Artist |
| Ch.03 | `InReview`, rất ngắn | 1 | 1 nhân vật của Ch.01 (kế thừa), "Mục X", "Mục Y" | X, Y: đã định nghĩa, `Draft`, chưa vẽ |
| — | Không chương nào dùng | — | 6 mục: 3 mục có hình `Draft`, 3 mục chữ (Thuật ngữ, Quy tắc, Sự kiện) | Mục có hình nằm cuối hàng đợi, mục chữ không vào hàng đợi |

**Tổng 14 mục:** 4 ở Ch.01, 2 mới ở Ch.02, 2 mới ở Ch.03, 6 chưa dùng. Con số này nằm trong khoảng 12–15 của BSC-6, và giữ đúng câu "Ch.02 dùng 4 mục" của demo.

Dòng tóm tắt của Ch.02 là: "Thực thể Chương 2: 4 mục (2 kế thừa · 1 quần chúng · 1 chờ khoá) — 10 mục khác trong Bible không chặn chương này" (sau khi Writer gắn Quần chúng cho Lính gác A).

**Hàng đợi Artist phải hiện đúng thứ tự** (lúc Artist mở, tức sau khi Writer đã gắn Quần chúng cho Lính gác A nên Lính gác A đã rời hàng đợi):
1. Kuro — `Chặn Ch.02`
2. Mục X, Mục Y — `Chặn Ch.03`
3. 3 mục có hình chưa chương nào dùng, không badge

Nếu mở hàng đợi **trước** bước gắn Quần chúng thì Lính gác A cũng hiện ở nhóm `Chặn Ch.02`, cạnh Kuro. Đây cũng là một điểm có thể nói khi demo: gắn Quần chúng thì mục rời hàng đợi vẽ ngay.

**Vì sao Lính gác A phải là mục đã định nghĩa, không để mục nháp.** Kiểm lại code: gửi duyệt **không** chặn khi còn mục nháp (`IsStub = true`). `SubmitChapterScriptCommand.cs:58-63` chỉ thêm cảnh báo từ `EvaluateSubmitAsync`, đúng Q21-V3. `FreezeScriptCommands.cs:151-153` ghi rõ "Nộp KHÔNG chặn theo cổng Bible". Lý do thật để định nghĩa trước:
- Mục nháp vướng Gate 1 với lý do "chờ Writer định nghĩa", không phải "chờ Artist vẽ". Lời demo sẽ lệch.
- Hàng đợi vẽ bỏ mục nháp (`BibleDesignItems.LoadAsync(includeStubs: false)`). Lính gác A nháp sẽ không bao giờ hiện cho Artist, nên không minh hoạ được "gắn Quần chúng thay vì vẽ".
- Mục nháp do người nói sinh ra có thể bị dọn khi không còn tham chiếu (`ChapterCastService.cs:190-235`). Seed dễ mất mục giữa chừng.

Vì vậy seed gọi `DefineBibleEntry` cho Lính gác A (`IsStub = false`, revision `Draft` chưa vẽ). Ch.02 qua bước gửi duyệt sạch, không cảnh báo, và vẫn nằm tầng Chờ Bible.

**Không cần cho demo:** cơ chế 5, cờ `RequiresVisualRef`, lọc Saga/Arc, đổi luồng nhập hợp tác.

**Kịch bản demo nên sửa lời như sau:**
1. Producer mở Ch.02 ở Kho: tầng *Chờ Bible*, nút *Bắt đầu sản xuất* tắt, đúng 2 mục vướng (Lính gác A, Kuro). Backend vẫn chặn bằng `409` nếu gọi thẳng API.
2. Đổi sang Writer: gắn Quần chúng cho Lính gác A ở Series Bible.
3. Đổi sang Artist: hàng đợi xếp Kuro `Chặn Ch.02` → Mục X, Mục Y `Chặn Ch.03` → các mục chưa gắn chương. Tải Model Sheet cho Kuro.
4. Đổi sang Editor: khoá Canon Kuro.
5. Producer tải lại: tầng *Sẵn sàng*, dòng tóm tắt "4 mục (2 kế thừa · 1 quần chúng · 1 chờ khoá) — 10 mục khác trong Bible không chặn chương này". Bấm *Bắt đầu sản xuất*.

**Checklist trước demo:**
- [ ] Mở 4 tài khoản bằng **4 Browser Profile riêng** (Chrome, Edge) hoặc **Firefox Multi-Account Containers**. Không mở 4 cửa sổ thường cùng một profile: chúng dùng chung cookie và localStorage nên sẽ đá phiên của nhau.
- [ ] Đăng nhập sẵn cả 4, mở sẵn đúng màn: Kho kịch bản (Producer), Series Bible (Writer), Hàng đợi vẽ (Artist), Series Bible (Editor).
- [ ] Có sẵn file Model Sheet của Kuro trong `demo-assets/`.
- [ ] Ch.02 và Ch.03 ở tầng Chờ Bible, Ch.01 `InProduction`. Hàng đợi Artist hiện đúng thứ tự ở §6.1.

---

## 7. Ảnh hưởng từ plan 41 (khe việc thay `series_members`)

| Chỗ của đề xuất | Code hiện tại | Sau plan 41 |
|---|---|---|
| Gắn Quần chúng | `SetBibleEntryCrowdCommand.cs:36` gọi `HasSeriesRoleAsync([Writer])` | Thành khe `Script` (SWS-D2, bước chuyển §3.1 giữ chữ ký). Luật Q19 không đổi |
| Khoá Canon | `ConfirmBibleEntryRevisionCommand` kiểm Editor | Thành khe `Review` (SWS-D10). Luật dính Duyệt (SWS-D5): Editor đã khoá Canon ở Series thì **không nhận Vẽ/Chữ ở Series đó nữa** |
| Giao vẽ Kuro | `AssignBibleDesignCommand.cs:59` đọc Artist từ `SeriesMembers` | Thành khe `Artwork`, gọi `EnsureCanTakeAsync`. `BibleEntry.AssignedArtistUserId` tính là đang giữ `Artwork` (plan 41 §3.2), nên Artist đó **không được nhận `Review`** (SWS-D4) |
| Hàng đợi "của tôi" | `GetBibleDesignQueueQuery.cs:30-32` đọc thẳng `SeriesMembers` với `Role == Artist` | Phải chuyển sang `HasWorkAsync(Artwork)`. Plan 41 đã liệt kê (§2.1, nhóm `Bible/`) |
| Màn Gate 1 | `GetChapterReadinessQuery.cs:171` gọi `GetSeriesMemberRoleAsync` | Plan 41 bước 2 thêm `GetSeriesWorkTypesAsync`. D2 nên chờ hoặc viết theo chữ ký mới |
| Hợp tác | `SeriesImportCommands.cs:223-226` thêm Writer làm `SeriesMember(Writer)` | Thành `Member` cộng khe `Script` (plan 41 §2.1.4) |
| Seed D1 | Seed hiện ghi `series_members` | Seed phải ghi `series_work_slots`. **Nên làm D1 sau M1 của plan 41**, hoặc viết seed qua lệnh giao việc để tự theo mô hình mới |

Không có xung đột về nghiệp vụ: cả 4 người trong demo giữ 4 việc khác nhau, đúng luật SWS-D4.

---

## 8. Quyết định của Kiên (chốt 2026-12-26)

| Mã | Chọn | Nội dung chốt | Việc kéo theo |
|---|---|---|---|
| BSC-1 | 1A | **Giữ Q19:** chỉ Writer bật hoặc tắt cờ Quần chúng. Ở demo, đổi sang tab Writer để gắn cho Lính gác A, và nói rõ đây là tách quyền để bảo vệ nội dung của tác giả. | Không sửa code |
| BSC-2 | 2A | **Mở sản xuất cuốn chiếu theo trang** (cơ chế 5) đưa vào Future Work. Không sửa spec hay code cho demo. | Ghi vào danh sách Future Work của spec V3 khi cập nhật spec |
| BSC-3 | 3B, xếp tối ưu | Hàng đợi vẽ của Artist **vẫn hiện cả kho**, nhưng xếp theo `ChapterNumber` nhỏ nhất đang bị chặn, tăng dần. Mỗi mục có badge `Chặn Ch.02` / `Blocks Ch.02` (số chương nhỏ nhất đang chặn). So số chương theo giá trị `decimal`, không so chuỗi; cùng chương thì `ReworkRequired` trước `Draft`. Mục không chặn chương nào xếp sau cùng. Lý do: COL-12 đưa mọi chương nhập vào `InReview` cùng lúc, nên nếu không xếp thì mục của Ch.02 trôi lẫn với mục của Ch.03–05. | D4 và D5 ở §6 thành **bắt buộc** |
| BSC-4 | 4A | **Chỉ dùng cờ Quần chúng**, không thêm `RequiresVisualRef`. Đạo cụ có tên riêng mà không cần vẽ, nhưng phải giữ trong bảng thuật ngữ, thì tạo ở nhóm **Thuật ngữ**. Nhóm này đã nằm trong bảng thuật ngữ (`GetBibleGlossaryQuery.cs:21-22`) và không cần khoá Canon. | Ghi hướng dẫn này vào hướng dẫn tạo mục Bible cho Writer |
| BSC-5 | 5A | **Lời demo theo O3:** "Chương ở tầng Chờ Bible, nút *Bắt đầu sản xuất* tắt, liệt kê đúng 2 mục vướng. Backend vẫn chặn bằng `409` nếu gọi thẳng API." | Sửa kịch bản demo ở §6 (đã theo lời này) |
| BSC-6 | 6A, tách bước | **Bước 1, làm ngay:** soạn toàn bộ nội dung kịch bản demo, danh sách 14 mục Bible cho 3 chương theo §6.1 (tên, thể loại, mô tả, chương dùng, trạng thái cần có) và thư mục `demo-assets/` (Model Sheet cho các mục đã khoá và cho Kuro). **Bước 2, sau migration đầu tiên của plan 41 (M1 `AddSeriesWorkSlots`):** code seeder 4 tài khoản Producer, Writer, Artist, Editor, với Artist ≠ Editor (BR-06), ghi khe việc thay `series_members`. | D1 ở §6 tách thành D1a và D1b, xem dưới |

### 8.1. Mốc cắt cho BSC-6

- **Mốc cắt đề xuất:** M1 của plan 41 phải merge vào `trungkien` của BE **trước hết ngày 2026-12-30**. **Ngày này chưa được Kiên xác nhận**; Kiên sửa theo lịch bảo vệ.
- **Qua mốc mà M1 chưa merge:** chuyển sang phương án B. Viết seeder ngay trên `series_members`, đi qua lệnh giao việc thật (không ghi thẳng bảng), để khi plan 41 chạy migration chép dữ liệu thì seed tự theo mô hình mới.
- **Kiểm sau seed (cả A lẫn B):** Artist không giữ `Review`, Editor không giữ `Artwork` ở Series demo, đúng SWS-D4 và BR-06.

### 8.2. Danh sách việc sau khi chốt

| Mã | Repo | Việc | Khi nào | Ước lượng |
|---|---|---|---|---|
| D1a | [SEED] | Nội dung kịch bản demo cho Ch.01–Ch.03, 14 mục Bible theo §6.1, `demo-assets/`. **Nội dung xong:** [42A_BIBLE_SCALE_DEMO_CONTENT.md](42A_BIBLE_SCALE_DEMO_CONTENT.md). Còn thiếu ảnh `kuro.png` | Ngay | 0,5 ngày |
| D1b | [SEED] | Seeder 4 tài khoản và Series demo 3 chương, chạy qua lệnh thật. Lính gác A, Kuro, Mục X, Mục Y định nghĩa bằng `DefineBibleEntry` | Sau M1 plan 41, hoặc qua mốc cắt thì theo B | 0,75–1 ngày |
| D2 | [BE] | `InheritedCount`, `OtherChapterEntryCount` trong `ChapterBibleSummaryDto` | Theo chữ ký quyền mới của plan 41 nếu đã có | 0,5 ngày |
| D3 | [FE] | Dòng tóm tắt Gate 1 trên `PreProductionTab.tsx` ("Y mục khác trong Bible không chặn chương này"), song ngữ | Sau D2 | 0,5 ngày |
| D4 | [BE] | Xếp hàng đợi vẽ theo chương nhỏ nhất đang bị chặn (BSC-3) | Ngay | 0,25 ngày |
| D5 | [FE] | Xếp cùng luật D4 (so số), badge `Chặn Ch.02` / `Blocks Ch.02` ở `ArtistBibleOverview.tsx` | Sau D4 | 0,25 ngày |

Tổng: khoảng 2,75–3 ngày. Chưa tạo task backlog.
