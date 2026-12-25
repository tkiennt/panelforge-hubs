# 34 · V3 — CHUYỂN HỆ THỐNG SANG V3 THEO LUỒNG (`MIG`)

> **Đặc tả:** [Master Spec V3](../../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md) §3, §5, §6.3, §7, §13, §14. Luồng vẽ ở `V3-Research/bao-cao/PanelForge_V3_Luong.html` (chỉ ở máy).
> **Mock:** `V3-Research/mock-ui/PanelForge.html`, ảnh `Kich-ban.png`, `Lien-ket.png`, `Lien-ket-Series.png`, `Kho-kich-ban*.png` (chỉ ở máy).
> **Plan liên quan:** [30](30_V3_MASTER_PLAN.md) (tổng) · [31](31_V3_UNHAPPY_CASE_PLAN.md) (`UHC`) · [32](32_V3_STORYLINE_PLAN.md) (`STY`) · [33](33_V3_UI_REDESIGN_PLAN.md) (`RDS`, `RDS-V`).
> **Lập ngày:** 2026-12-16. **Đo trên:** BE `PanelForge_FA26SE251` `trungkien` `8fcd2064` · FE `panelforge-fe` `trungkien` `6d1a26a7`.
> **Trạng thái (2026-12-25):** P0, P1-COL và P1 xong. P2, P3 chưa mở, phần lớn phụ thuộc các mục tạm giữ của plan 31. MIG-Q1..Q5 chốt 2026-12-16 (§10). Task backlog P0 ở §11.

---

## 1. Plan này làm gì

Plan 31–33 chia việc theo module. Plan này xếp lại các việc đó thành **lát dọc theo luồng**, mỗi lát chạy được từ đầu tới cuối. Lát đầu là luồng Producer tạo Series và Writer soạn kịch bản. Lát sau là phần nối dây kịch bản có cấu trúc của Writer theo mock.

- Việc đã có ID ở plan 32, 33 thì chỉ trỏ tới, không chép lại nội dung.
- Việc chưa có ở đâu thì đặt mã `MIG-xx` ở đây.
- Plan 30 §4 (sửa F1–F7 ở v2.x) chạy riêng, không nằm trong thứ tự này.

## 2. Mức ưu tiên

Thay bảng cũ ngày 2026-12-16 theo MIG-Q5: P0 gộp luồng Kiên nêu với luồng plan này đề xuất trước đó.

| Mức | Nghĩa | Phạm vi |
|---|---|---|
| **P0** | Không có thì chưa gọi là V3. Một luồng chạy từ tạo Series tới Gate 1, kịch bản có liên kết | Producer tạo Series, thêm Writer. Writer tự dựng arc, chương, tuyến truyện, Series Bible, rồi viết kịch bản theo trang, khung có nối dây tới Bible và tuyến. Gửi duyệt, góp ý, Kho, Gate 1. Kèm refactor cấu trúc BE, FE ở chỗ luồng đi qua (§5) |
| **P1-COL** | Hợp tác Writer–Studio (spec §15, COL-Q1, COL-Q2) | Không gian cá nhân, đề nghị hợp tác, nhập bản sao vào Studio, phiên bản kịch bản VER-1..4. Chưa làm kết thúc hợp tác |
| **P1** | Hoàn thiện lớp cốt truyện | Tóm tắt chương sau Gate 1, phần còn lại của tab Cốt truyện (dòng thời gian, lưới nhân vật × chương), STY-05 lịch sử và quyền sửa của Editor, Producer |
| **P2** | Làm đủ V3 | `StoryFact`, nhắc kho, vai Artist, Letterer, Editor, Publisher, plan 31 |
| **P3** | Ngoài spec hoặc pha mở rộng | Beat chương (V3-D8), cỡ cảnh của khung, AI kiểm cốt truyện (Q62), các đợt giao diện còn lại của plan 33 |

**Cập nhật 2026-12-18 (SCP-1):** làm §6C trước. Plan 31 (S1–S10, P1–P8, C1–C4, UHC-07/08) làm sau §6C. Luồng tiền và Reader dừng: 87.2, M2, M4, M9 không làm ở V3; phần đã merge giữ nguyên.

Thứ tự trong mỗi mức là thứ tự làm. Mỗi đợt:
1. Refactor cấu trúc ở file đợt đó đụng tới, commit riêng, không đổi hành vi.
2. BE làm trước và ghi Hợp đồng API vào task.
3. FE nối API.
4. Test đơn vị file đụng tới, chạy theo module.
5. Kiên duyệt bằng ảnh chụp.

## 3. Hiện trạng đo được

| Phần | Có sẵn | Chưa có |
|---|---|---|
| Tạo Series | `CreateSeriesCommand` (còn nhận `AiImageLevel`, có `DraftPerStep`); `CreateSeriesModal` | Chặn `DraftPerStep` (STY-15) |
| Điều hướng | `buildNav.ts` (590 dòng), 4 cấp, mục `crew` ở cấp Series | Thanh tiêu đề Series 3 tab, popup Ê-kíp (RDS-V01, V02); Producer 1 Studio vào thẳng (RDS-V03) |
| Chương | `POST api/series/{id}/chapters` chỉ Producer; hai bản `CreateChapterModal` (`roles/producer/modals/` 184 dòng, `shared/features/script-list/` 137 dòng) | Writer tạo chương (STY-11); `TargetPageCount` (STY-16) |
| Kịch bản có cấu trúc | `Page` → `Panel` → `ScriptLine`; `ScriptLineBibleLink` (dòng ↔ mục Bible, giữ `SurfaceText`); `ChapterScriptWorkingCopy` (bản Writer đang sửa, tách khỏi bản gửi); `ScriptVersion`, `SubmittedScriptManifest`; `ScriptEditorView.tsx` 3.626 dòng; `ScreenplayFlowEditor.tsx` 1.412 dòng có `scrollToLine`; `ScriptRightBiblePanel.tsx` 728 dòng | Màn xem theo khung, cột *Liên kết khung*, bảng Liên kết |
| Series Bible | Writer tạo, định nghĩa mục; kịch bản sinh mục nháp; Editor khoá Canon (V2.6). `BibleController.cs` 1.023 dòng; `SeriesBibleView.tsx` 2.760 dòng, `BibleEntityDetailModal.tsx` 3.302 dòng | Liên kết tuyến ↔ mục Bible (`PlotThreadEntryLink`) |
| Đọc và góp ý | `ScriptComment` có đóng, rút. Hai màn đọc: `roles/editor/views/production/ScriptTab.tsx` 741 dòng, `roles/producer/views/chapter-production/ScriptTab.tsx` 402 dòng; `SubmittedScriptPane.tsx` nằm trong `roles/editor` | GY-1..7 (STY-17, RDS-V43) |
| Kho, Gate 1 | Truy vấn sẵn sàng theo chương; `StartProductionModal` | Truy vấn theo lô (STY-12); tab Kho (STY-14, RDS-V10); MK-8, MK-9 (STY-13, RDS-V11) |
| Lớp cốt truyện | Chỉ chuỗi `Series.StoryArc` và Outline | Mọi thực thể §7.2 |
| API kịch bản | `ChaptersController.cs` 705 dòng, 45 route: vòng đời chương, kịch bản, dòng, phiên bản, bản làm việc, góp ý chung một controller | — |
| `Panel` | `PanelNumber`, `ReadingOrder`, `Direction` (chữ tự do) | Cỡ cảnh như mock |

## 4. P0 · Luồng chung từ tạo Series tới Gate 1

```text
Producer vào Studio → tạo Series (Thủ công) → thêm Writer vào Ê-kíp
→ Writer dựng khung truyện: arc, chương (gắn arc, số trang mục tiêu), tuyến truyện
→ Writer dựng Series Bible: nhân vật, bối cảnh, nối mục Bible vào tuyến
→ Writer viết kịch bản theo trang, khung; dòng nối mục Bible, khung gắn dấu mốc tuyến; xem bảng Liên kết
→ Gửi duyệt → Producer, Editor đọc bản gửi gần nhất và góp ý → Writer đóng góp ý
→ Kho kịch bản → Gate 1 → Frozen
```

Ở P0 chỉ Writer ghi lớp cốt truyện. Producer, Editor đọc arc, tuyến, bảng Liên kết. Quyền sửa có ghi `StoryRevision` (Q61) làm ở P1 cùng STY-05.

### Đợt P0-1 · Producer tạo Series, thêm Writer

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| STY-15 | `CreateSeries`, `UpdateSeries` trả `400` khi nhận `DraftPerStep` | BE | — |
| MIG-01 | Một endpoint thành viên Series cho popup Ê-kíp; bỏ bảng trùng ở màn Thiết lập cũ | BE | — |
| RDS-V03, V12 | Producer 1 Studio vào thẳng Studio; hộp tạo Series bỏ lựa chọn AI | FE | STY-15 |
| RDS-V01, V02 | Thanh tiêu đề Series 3 tab theo vai; Ê-kíp thành popup, bỏ mục `crew` | FE | MIG-01, R-FE5 |

### Đợt P0-2 · Writer tạo chương

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| STY-11 | Writer là thành viên Series được tạo chương, đổi số chương, xoá chương trống do mình tạo | BE | — |
| STY-16 | `Chapter.TargetPageCount`; chặn trang thứ 101; cảnh báo PG-4 | BE + DB | — |
| RDS-V16, V20, V21 | Một `CreateChapterModal` (R-FE1) có ô số trang mục tiêu; Writer thấy *Thêm chương*; "x trên y trang" | FE | STY-11, STY-16 |

### Đợt P0-3 · Arc và chương

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| STY-02 (phần P0) | `StoryArc`, `StoryArcChapter`, `Chapter.InStoryOrder`, `StoryTimeLabel`: Writer tạo, sắp, đóng, mở lại arc, gắn chương vào arc. Đặt trong ngữ cảnh Story mới (R-BE2). `ChapterSummary` để P1 | BE + DB + FE | P0-2 |

### Đợt P0-4 · Tuyến truyện và Series Bible

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| STY-03 | `PlotThread`, `PlotThreadBeat`, `PlotThreadEntryLink`: Writer tạo tuyến, gắn mục Bible, đóng, bỏ, mở lại; dấu mốc S, H, E, P, R neo dòng kèm trích nguyên văn | BE + DB + FE | STY-02 |
| — | Series Bible dùng luồng V2.6 có sẵn. Việc mới chỉ là nối mục Bible vào tuyến (trong STY-03) và tạo mục Bible từ cột *Liên kết khung* (trong MIG-11) | — | — |

### Đợt P0-5 · Kịch bản có liên kết

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| R-FE3 | Tách `ScriptEditorView.tsx` trước khi thêm chế độ mới (§5.2) | FE | — |
| MIG-10 | Truy vấn `GetChapterStoryboard(chapterId)`: trang, khung, dòng; mục Bible gộp theo khung kèm trạng thái Canon; dấu mốc tuyến neo dòng. Writer đọc bản đang làm, vai khác đọc bản gửi gần nhất (GY-1) | BE | STY-03 |
| MIG-11 | Màn soạn chế độ **Theo khung** cạnh chế độ văn bản: đầu màn, phân trang, thẻ khung, cột *Liên kết khung* (mục Bible, tuyến; tạo mục Bible mới từ dòng đang chọn). *Sửa khung* chuyển sang chế độ văn bản tại dòng đầu khung (MIG-Q3) | FE | MIG-10, R-FE3 |
| MIG-12 | Gắn, rút dấu mốc tuyến từ cột *Liên kết khung*; rút bắt lý do; lỗi B1–B4 hiện tại chỗ | FE | STY-03, MIG-11 |
| MIG-13 | Truy vấn `GetSeriesLinkGraph(seriesId)`: arc, chương, tuyến kèm dấu mốc, mục Bible qua `PlotThreadEntryLink` và `ChapterBibleBinding` | BE | STY-02, STY-03 |
| MIG-14 | Bảng Liên kết tầng **Toàn Series** trong tab Cốt truyện (MIG-Q1): 3 cột, chọn nút thì sáng nút nối và vẽ đường SVG; đi bằng bàn phím; dưới 768px bỏ đường nối, thành danh sách (gộp MIG-16) | FE | MIG-13, RDS-V01 |
| MIG-15 | Bảng Liên kết tầng **Storyboard chương**, mở từ màn soạn: lưới trang × khung; *Mở trong kịch bản* về MIG-11 đúng khung | FE | MIG-10, MIG-14 |

### Đợt P0-6 · Gửi duyệt và góp ý

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| R-BE1, R-BE3 | Tách controller kịch bản; một luật quyền đọc và góp ý (§5.1) | BE | — |
| STY-17 | GY-1..7 phía BE, theo spec §5.7 và phần chốt thêm 2026-12-16 (`ResolvedInVersionId`, `UnresolvedAtFreeze`) | BE + DB | R-BE3 |
| R-FE2 | Một màn đọc bản gửi dùng chung cho Producer và Editor (§5.2) | FE | — |
| RDS-V43, V23 | Góp ý phía FE; nhãn *Kịch bản đã khoá* | FE | STY-17, R-FE2 |

### Đợt P0-7 · Kho kịch bản và Gate 1

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| STY-12 | Truy vấn sẵn sàng theo lô cho cả Series, `MANIFEST_IN_SYNC`; Producer, Writer, Editor gọi được | BE | — |
| STY-13 | Gate 1: MK-8 (lệch thứ tự so số thập phân, bắt lý do), MK-9 (cảnh báo Ê-kíp), chữ báo gửi lại. Chuyển góp ý mở sang `UnresolvedAtFreeze` nằm ở STY-17 | BE + DB | STY-12, STY-17 |
| STY-14 + RDS-V10 | Tab Kho ba tầng, nút theo vai, khối *Kịch bản ngoài kho*, ô N chỉ Producer sửa | FE | STY-12, RDS-V01 |
| RDS-V11 | Hộp Gate 1: lý do lệch thứ tự, số góp ý mở, PG-4, cảnh báo Ê-kíp | FE | STY-13 |

### E2E P0

Một spec đi trọn luồng:
1. Producer tạo Series, thêm Writer.
2. Writer tạo arc "Phần 1", tạo chương 6, 7 gắn vào arc.
3. Writer tạo tuyến, nối một mục Bible nhân vật vào tuyến.
4. Writer viết 2 trang chương 7, nối dòng với mục Bible, gắn dấu mốc S vào tuyến.
5. Bảng Toàn Series sáng đúng arc, chương, tuyến, mục Bible.
6. Writer gửi duyệt. Editor góp ý trên v1. Writer đóng góp ý. Editor mở lại một lần. Writer giữ nguyên.
7. Producer chọn chương 7 ở Kho, nhập lý do lệch thứ tự. Kịch bản `Frozen`; góp ý còn mở thành `UnresolvedAtFreeze`.

Chạy kèm các case theo vai ở plan 33 §6.5.

## 5. Refactor cấu trúc BE và FE

Refactor đi cùng đợt đầu tiên đụng tới file đó. Không refactor phần luồng P0 không đi qua: `BibleController.cs`, `SeriesBibleView.tsx`, `BibleEntityDetailModal.tsx` để plan 33 RDS-17.

Luật chung:
- Commit refactor tách khỏi commit tính năng.
- Route API, `data-testid` và hành vi giữ nguyên.
- Chạy test module `script` (hoặc module của file) trước và sau.

### 5.1. Backend

| ID | Việc | Vì sao | Đợt |
|---|---|---|---|
| R-BE1 | Tách `ChaptersController.cs` (45 route): phần vòng đời chương ở lại; kịch bản, dòng, phiên bản, bản làm việc, góp ý sang `ChapterScriptController`. Giữ nguyên URL | STY-17 và MIG-10 thêm route kịch bản; controller đã gom nhiều ngữ cảnh | P0-6, làm sớm hơn nếu MIG-10 tới trước |
| R-BE2 | Ngữ cảnh **Story** mới: `Domain/Entities/Story/` (`StoryArc`, `StoryArcChapter`, `PlotThread`, `PlotThreadBeat`, `PlotThreadEntryLink`, sau này `StoryFact`, `ChapterSummary`, `StoryRevision`, `StoryComment`), `Application/Features/Story/`, `StoryController` với route `api/series/{seriesId}/story/...`. Luật L1–L13, B1–B4 và máy trạng thái §7.3 nằm trong entity | `Entities/Content` đã có 40 entity; lớp cốt truyện là ngữ cảnh riêng theo Q61. Không dựng thư mục rỗng trước: entity đầu tiên (`StoryArc`) mở ngữ cảnh | P0-3 |
| R-BE3 | Một luật quyền đọc, góp ý kịch bản, dùng chung cho truy vấn đọc bản gửi và `ScriptCommentFeatures` (GY-5): thành viên Series vai Editor hoặc Producer, chưa `Frozen`, có `LastSubmittedVersionId` | Hiện mỗi chỗ kiểm một kiểu; FE và BE lệch (GY-5) | P0-6 |
| R-BE4 | Gộp endpoint thành viên Series về một (MIG-01) | Popup Ê-kíp và màn Thiết lập cũ đọc hai nguồn | P0-1 |

### 5.2. Frontend

| ID | Việc | Vì sao | Đợt |
|---|---|---|---|
| R-FE1 | Một `CreateChapterModal` ở `shared/features/script-list/`; xoá bản ở `roles/producer/modals/` (RDS-V16) | Producer và Writer dùng chung, ô số trang mục tiêu chỉ viết một lần | P0-2 |
| R-FE2 | Màn đọc bản gửi dùng chung: chuyển `SubmittedScriptPane.tsx` sang `shared/features/script-review/`; hai `ScriptTab.tsx` (Editor, Producer) dùng chung nó, một route (GY-7) | Hai màn đọc lệch quyền góp ý (GY-5) | P0-6 |
| R-FE3 | Tách `ScriptEditorView.tsx` (3.626 dòng) thành thư mục `roles/writer/views/script-editor/`: view gốc chỉ ghép; hook dữ liệu (bản làm việc, góp ý, thông tin chương); phần đầu màn, phân trang, chế độ văn bản. Chế độ Theo khung (MIG-11) là file mới trong thư mục này | Không thêm chế độ thứ hai vào file 3.626 dòng; test `ScriptEditorView.test.tsx` (2.060 dòng) phải xanh không sửa | P0-5 |
| R-FE4 | Thư mục `shared/features/story/` cho arc, tuyến, bảng Liên kết; `services/story.service.ts` và endpoint trong `api/endpoints.ts` | Màn soạn và tab Cốt truyện cùng dùng | P0-3 |
| R-FE5 | Thanh tiêu đề Series 3 tab trong `app/nav/`; bỏ mục `crew` khỏi `buildNav.ts` | RDS-V01, V02 | P0-1 |

Bỏ qua: tách `chapter.service.ts` (1.061 dòng). Làm khi R-BE1 xong mà file vẫn khó sửa.

## 6. P1-COL · Hợp tác Writer–Studio

Spec §15. Làm trước P1 cốt truyện. Không làm: kết thúc hợp tác, đề xuất gộp, nhập lại chương (§15.4).

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| COL-01 | `StudioWorkspace.Kind` (`Studio`, `Personal`), lệnh *Viết riêng* tạo workspace cá nhân không cần `CanCreateStudio`, tối đa 1. Chủ workspace cá nhân tạo được Series; chặn Gate 1, ê-kíp, tải ảnh trong workspace cá nhân | BE + DB | — |
| COL-02 | FE: nút *Viết riêng*; `buildNav.ts`, `memberLanding.ts` có ngữ cảnh cá nhân, ẩn mục Studio | FE | COL-01 |
| COL-03 | `SeriesCollaboration` (`Pending`, `Active`, `Declined`, `Withdrawn`), `TermsAcceptedAt`, chương mẫu; lệnh Đề nghị, Rút, Từ chối; query đọc chương mẫu chỉ đọc cho Producer; thông báo; COL-06 | BE + DB | COL-01 |
| COL-04 | Lệnh Chấp nhận: nhập bản sao một giao dịch (Series `CoProduced`, `SourceSeriesId`, `OriginAuthorUserId`, arc, tuyến, Bible chữ, chương v1 `Import` `InReview`), thêm Writer vào Studio và ê-kíp; lệnh *Gửi sang Studio* cho chương mới | BE | COL-03 |
| COL-05 | FE: hộp Đề nghị hợp tác (tick điều khoản COL-09), hộp thư đề nghị ở Studio, màn đọc chương mẫu, nhãn "Nguyên tác: …" ở đầu Series và catalog | FE | COL-03, COL-04 |
| VER-1..4 | `ScriptVersion.Source`; lịch sử hiện nhãn nguồn và số góp ý mở / đã sửa theo bản; Producer, Editor xem lịch sử bản đã gửi và so sánh hai bản gửi; khôi phục không mở lại góp ý | BE + DB + FE | — |
| E2E-COL | Viết riêng → Đề nghị → Chấp nhận → Góp ý → Writer sửa thành v2 → Khôi phục v1 thành v3 → Gửi duyệt → Gate 1 | FE e2e | Tất cả trên |
| COL-16 | Writer sửa tên, mô tả Series cá nhân hoặc `CoProduced` mình là tác giả gốc; cờ `canEditBasics` | BE + FE | COL-01, COL-04 |

**Trạng thái 2026-12-17: xong** (TASK-94, 94.1–94.7). BE `9cfdf8be`, `84c6e93c`, `3435d2bd`; FE `c9e4d632`, `142264e3`, `05a5266c`. Migration `AddScriptVersionSource`, `AddPersonalWorkspaceAndSeriesCollaboration`, `AddCoProducedSeriesImport`. E2E hai luồng 17/17 trên Postgres thật, có kiểm hoàn tác khi nhập lỗi muộn; ảnh ở `_scratch/e2e-col/`.

Hợp đồng API:

| Method | Route | Ai |
|---|---|---|
| POST | `api/workspaces/personal` | Mọi tài khoản, tối đa 1 |
| POST | `api/series/{seriesId}/collaborations` | Chủ nguyên tác |
| GET | `api/series-collaborations/mine` | Writer |
| GET | `api/workspaces/{workspaceId}/collaborations` | Producer Studio |
| GET | `api/series-collaborations/{id}/samples/{chapterId}` | Producer Studio được đề nghị |
| POST | `api/series-collaborations/{id}/withdraw` | Chủ nguyên tác, khi `Pending` |
| POST | `api/series-collaborations/{id}/decline` | Producer, kèm lý do |
| POST | `api/series-collaborations/{id}/accept` | Producer; nhập bản sao một giao dịch |
| POST | `api/series/{sourceSeriesId}/chapters/{chapterId}/send-to-studio` | Chủ nguyên tác, hợp tác `Active`; gửi lại trả `409` |

Việc còn lại (chưa có task): E2E cho *Gửi sang Studio* và nhãn Nguyên tác trên catalog; bảng xếp hạng chưa có `originAuthorName`; màn người duyệt chưa hiện số góp ý theo bản; nhập chưa chép biến thể nhân vật theo khung và cast.

## 6C. Trọng tâm 2026-12-18 · Đưa truyện vào Studio và kịch bản Writer

Spec SCP-1, COL-12, COL-18. Lỗi dưới đây đọc từ code `trungkien` ngày 2026-12-18.

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| WST-1 | Chấp nhận hợp tác chỉ nhập chương đã có `ScriptVersion`. Hiện chương trống cũng vào Studio thành `InReview`, và `SourceChapterId` làm *Gửi sang Studio* trả `409` mãi, nên viết xong không gửi được nữa | BE | — |
| WST-2 | *Gửi sang Studio* chép mục Bible chữ chương dùng mà Studio chưa có. Hiện mục Writer thêm sau lúc hợp tác bị bỏ liên kết, nhân vật mới chỉ còn mục rỗng | BE | — |
| WST-3 | API trả trạng thái từng chương của nguyên tác: chưa có kịch bản, gửi được, đã ở Studio. FE bỏ cách đoán theo `createdAt`, vì tải lại trang thì chương đã gửi hiện lại nút gửi | BE + FE | WST-1 |
| WST-4 | Hộp xác nhận khi Producer Chấp nhận: số chương sẽ nhập, số mục Bible, Writer vào ê-kíp. Hiện bấm một lần là nhập, không rút được | FE | WST-3 |
| WST-5 | Màn người duyệt hiện số góp ý theo bản (VER-2) | FE | — |
| WST-6 | E2E: chấp nhận khi có chương trống; viết tiếp rồi gửi kèm nhân vật mới; tải lại trang vẫn đúng trạng thái; Studio góp ý rồi qua Gate 1 | FE e2e | WST-1..5 |
| WST-7 | Hộp đề nghị hợp tác đang chờ nằm gần đầu màn tổng quan Studio, thấy ngay ở 1440x900 không cần cuộn | FE | WST-4 |

**Trạng thái 2026-12-19:** WST-1 đến WST-7 đã merge vào `trungkien`, chưa push (BE `93003301`, FE `a20adade`). E2E trên Postgres local: `13-col-flow2-collab.spec.ts` 12/12, `14-writer-v3-flow.spec.ts` 10/10. Migration `AddStageTaskReviewClaimedAt` mới áp dụng ở DB local `panelforge`; VM test và chính chưa có.

API: `GET api/series/{sourceSeriesId}/studio-chapters` trả `chapterId, chapterNumber, title, state, studioChapterId`, với `state` là `NoScript`, `Ready` hoặc `InStudio`; chỉ chủ nguyên tác, chưa có hợp tác `Active` thì `409`. `SeriesCollaborationDto` thêm `importChapterCount` và `importBibleEntryCount`, chỉ có khi `Pending`.

Arc và tuyến của chương gửi sau do Writer gắn trong Studio, không tự chép.

## 6B. P1 · Hoàn thiện lớp cốt truyện

| ID | Việc | Repo | Phụ thuộc |
|---|---|---|---|
| STY-02 (phần còn lại) | `ChapterSummary` gắn bản kịch bản đã chốt; AI nháp tóm tắt dạng đề xuất | BE + DB + FE | P0-7 |
| STY-05 | `StoryRevision`, `StoryComment`; Editor, Producer sửa lớp cốt truyện có báo Writer, Writer hoàn tác (Q61) | BE + DB + FE | P0-4 |
| STY-10 (RDS-V22) | Phần còn lại của tab Cốt truyện: dòng thời gian, dải arc, lưới nhân vật × chương; cột bối cảnh trong màn soạn | FE | STY-05 |

## 7. P2 · Làm đủ V3

| Nhóm | Việc |
|---|---|
| Cốt truyện | STY-04 `StoryFact` và *Thông tin mới* trên bảng Liên kết |
| Nhắc kho | MIG-02: job nhắc Producer khi chương nằm kho quá N ngày, lưu `RemindedAtThreshold` (MK-4, phần BE ở STY-13) |
| Vai khác | Plan 33 §6 đợt V3, V4, V5 (Artist, Letterer, Editor, Publisher) |
| Tình huống hỏng | Plan 31, nhóm rủi ro Cao trước; RDS-V04, V13, V14 |
| Số trang ở Gate 3 | RDS-V15 |

## 8. P3 · Mở rộng, ngoài spec

| Việc | Vì sao để sau |
|---|---|
| Dải *Mạch truyện* và số beat (`ChapterBeat`) | V3-D8 xếp vào pha mở rộng |
| Cỡ cảnh trên khung | Spec chưa có trường; MIG-Q2 xếp P3 |
| AI kiểm cốt truyện đọc chương trước (STY-07, STY-08) | Q62 chưa chốt |
| Bản sắc mới (RDS-01..23) | Bỏ Figma 2026-12-25, theo plan 33 §2B; màn MIG viết trên primitive hiện có và đổi hình theo codemod RDS-08 |

## 9. Mock cần sửa trước khi làm theo

- Mock dùng dữ liệu chuyển thể từ Naruto. Ảnh chụp đưa vào tài liệu nộp cần dữ liệu mẫu tự viết.
- Kho kịch bản chưa theo MK-2 (chữ "Sẵn sàng", gộp "và N chương khác"), MK-3 (ô N chỉ đọc cho Writer, Editor).
- Thẻ góp ý chưa có "trên bản vX", nút *Mở lại* (GY-2, GY-4). Hộp Gate 1 chưa có cảnh báo Ê-kíp (MK-9).
- Thanh trên của mock có tab *Kịch bản*, *Liên kết*, *Series Bible* ngang hàng Kho kịch bản. Bản thật theo §13 (MIG-Q1).

## 10. Câu hỏi đã chốt

| # | Câu hỏi | Chốt 2026-12-16 |
|---|---|---|
| MIG-Q1 | Bảng Liên kết đặt ở đâu khi thanh tiêu đề Series chỉ có 3 tab | Toàn Series là chế độ xem trong tab Cốt truyện; Storyboard chương mở từ màn soạn |
| MIG-Q2 | Có thêm cỡ cảnh cho khung không | Để P3. Khi làm: enum `Panel.ShotType` (Toàn cảnh, Trung cảnh, Cận cảnh, Đặc tả, Góc thấp, Góc cao), không đoán từ `Direction` |
| MIG-Q3 | Chế độ Theo khung có sửa tại chỗ không | Không. *Sửa khung* chuyển sang chế độ văn bản tại đúng dòng; giữ một trình soạn để không lệch dữ liệu |
| MIG-Q4 | Thứ tự P0 → P1 → P2 → P3 như trên | Theo §2. Plan 30 Q64 chốt theo plan này |
| COL-Q1, COL-Q2 | Writer có được tạo Series riêng rồi hợp tác với Studio không | Chốt 2026-12-17: có, qua không gian cá nhân và nhập bản sao (spec §15); 1 Studio mỗi nguyên tác; Series sản xuất thuộc Studio, không rút về; ảnh thuộc Studio |
| MIG-Q5 | P0 gồm những gì | Kiên chốt: Producer tạo Series → Writer tự dựng arc, chương, tuyến truyện, Series Bible và kịch bản có liên kết; gộp với Kho, Gate 1, góp ý. Kèm refactor BE, FE ở chỗ luồng đi qua (§4, §5) |

## 11. Theo dõi

Task cha TASK-93. Task con theo đợt:

| Đợt | Task backlog | Việc trong plan | Trạng thái |
|---|---|---|---|
| P0-1 | TASK-93.1, TASK-93.2 | STY-15, RDS-V03, V12; MIG-01, RDS-V01, V02, R-BE4, R-FE5 | ✅ BE 92d1f622, FE a9c27af9 (2026-12-16) |
| P0-2 | TASK-93.3 | STY-11, STY-16, RDS-V16, V20, V21, R-FE1 | ✅ BE 67bf4ab1, FE f1f3026a (2026-12-16) |
| P0-3 | TASK-89.2 (phần P0) | STY-02 trừ `ChapterSummary`, R-BE2, R-FE4 | ✅ BE 59e60b76, FE a04d771e (2026-12-17) |
| P0-4 | TASK-89.3 | STY-03 | ✅ BE ec6d3fa4, FE e5452e29, gắn mốc từ dòng c4727729 (2026-12-17) |
| P0-5 | TASK-93.4 → 93.5, 93.6, 93.7 → 93.8 | R-FE3; MIG-10, 11; MIG-12; MIG-13, 14, 16; MIG-15 | ✅ 93.4 56dff9bc; BE storyboard + link graph 93646981; 93.7 e5452e29; 93.8 1f2e6387; 93.5, 93.6 c4727729 (2026-12-17) |
| P0-6 | TASK-93.9 → 93.10 | R-BE1, R-BE3, STY-17; R-FE2, RDS-V43, V23 | ✅ 93.9 BE c30e12bb, 93.10 FE 7a812356 (2026-12-17) |
| P0-7 | TASK-93.11 → 93.12 | STY-12, STY-13; STY-14, RDS-V10, V11 | ✅ 93.11 BE e2baf130, 93.12 FE c34c8f7e (2026-12-17) |
| E2E | TASK-93.13 | E2E P0 | ✅ spec 8c6cf36c, 14/14; sửa 2c83435a, bbd0cdee (2026-12-17) |
| P1-COL | TASK-94, 94.1–94.7 | §6 | ✅ BE 9cfdf8be, 84c6e93c, 3435d2bd; FE c9e4d632, 142264e3, E2E 05a5266c 17/17 (2026-12-17) |
| P1 | TASK-89.2 (phần còn lại), 89.5, 89.8 | §6B | ✅ (3 task Done trong backlog) |
| P2 | — | §7 | ❌ |
| P3 | — | §8 | ❌ |

P0-5 và P0-6 không phụ thuộc nhau, làm song song được: một người lo kịch bản có liên kết, một người lo góp ý.
