# KẾ HOẠCH Ô VIỆC SERIES BIBLE SUY RA TỪ TRẠNG THÁI (BIBLE WORK CELLS)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Prefix:** `BWC` · **Lập ngày:** 2026-12-05 · **Trạng thái (2026-12-07):** **xong.** TASK-44 và mọi subtask 44.1–44.9 Done; BWC-QA (TASK-44.5) chạy tay đủ vòng với 4 vai, hai lỗi tìm ra (44.5.1, 44.5.2) đã sửa. TASK-44.10 (BWC-FIN) hoàn thiện luồng mở hồ sơ và tự làm mới. Code merge cục bộ vào trungkien (BE `d3e8a7ca`, FE `6f0cb704`), chưa push. §8: Kiên đã chốt Q-a…Q-e, tất cả đã có code.
> **Yêu cầu (Kiên, qua phiên Main):** đưa Series Bible vào "ô việc" của từng vai. Chỉ lên kế hoạch, không code.
> **Hướng đã duyệt:** không thêm entity phân công, không đổi máy trạng thái. *(Ban đầu: không phân công Bible chính thức. Q-a 2026-12-05 đổi: Editor được giao người vẽ cho mục/thời kỳ, lưu bằng cột nullable trên bảng Bible có sẵn.)* Lưới V3 chỉ dành cho sản xuất sau Gate 1. Ô việc Bible **suy ra** từ trạng thái mục Bible, áp dụng cho **mọi mục Bible** (Nhân vật, Bối cảnh, Đạo cụ), không chỉ thời kỳ.
> **Nguồn:** Master Spec V2.6 (Module 1 §3–4, §5.2, BR-21, BR-35, BR-36, BR-38, Q16, Q20, Q34, Q40, D2, D10), plan `02_BIBLE_PLAN.md`, `15_CHARACTER_ERA_PLAN.md` (TASK-41.3 hàng đợi vẽ, TASK-41.4 danh sách thời kỳ ở Tiền sản xuất), `17_CONTRIBUTOR_SCREENS_PLAN.md` (`CTR`, mô hình `myTodos` dùng chung).
> **Backlog:** TASK-44 (cha) · BWC-BE = TASK-44.1 · BWC-BE-MW = TASK-44.2 · BWC-FE-MW = TASK-44.3 · BWC-FE-TB = TASK-44.4 · BWC-QA = TASK-44.5 · BWC-ASSIGN-BE = TASK-44.6 · BWC-ASSIGN-FE = TASK-44.7 (Q-a) · BWC-QC-FE = TASK-44.8 (Q-c) · BWC-QD-FE = TASK-44.9 (Q-d).
> **Đo trên:** `PanelForge_FA26SE251` trungkien `08725612`, `panelforge-fe` trungkien `9e55a6ae`. Không sửa file nào trong hai repo code.

---

## 1. Hiện trạng

| Vai | Việc Bible thật sự phải làm | Đang thấy ở đâu | Khoảng trống |
|---|---|---|---|
| **Artist** | Vẽ concept cho bản Nháp / Cần vẽ lại | `GET /api/series/{sid}/bible/design-queue` (`GetBibleDesignQueueQuery`, gồm cả `panelUsages` từ TASK-41.1); thẻ "Yêu cầu thiết kế" trong `MyWorkView` cấp series; lối "Tạo hình cần vẽ (N)" ở bàn vẽ (TASK-41.3) | Không có ở `/my-work` xuyên studio (`GetMyWork` không có Bible), không có trên Bảng việc |
| **Editor** | Khoá Canon bản đã nộp concept (Q20, chỉ Editor, khác người vẽ) | Chỉ mở màn Bible rồi tìm mục "Chờ duyệt"; có thông báo `BibleConceptSubmitted` | Không có hàng "Chờ khoá Canon" ở bất kỳ danh sách việc nào |
| **Writer** | Hoàn thiện mục nháp tự tạo từ kịch bản (`IsStub`, BR-35/36); xem bản bị trả vẽ lại | `MyWorkView` cấp series lấy `design-queue` rồi lọc `ReworkRequired`; banner "N chưa khoá" trong bàn viết | `design-queue` loại `IsStub`, nên mục nháp Writer cần hoàn thiện **không xuất hiện ở đâu** ngoài Bible và Gate |
| **Producer** | Biết chương nào đang bị Bible chặn Gate 1 | `GET /api/chapters/{cid}/readiness` (check `BIBLE_CANON_LOCKED`, blocker `BIBLE_REFERENCE_BLOCKED`), danh sách thời kỳ ở tab Tiền sản xuất (TASK-41.4) | Chỉ xem được từng chương; không có danh sách "Bible chặn Gate 1" theo series/studio |

Ghi chú hiện trạng:

- `GetMyWork` (`Features/TaskGrid/Queries/GetMyWork/GetMyWorkQuery.cs`) gom **lô lưới V3** + **hàng chờ duyệt** Editor + **chương kịch bản** Writer, theo studio. Không có Bible.
- Bảng việc (`shared/features/task-board/`) chỉ dựng từ `SeriesActiveTaskDto` (ô lưới công đoạn) + trang dịch ấn bản. `BoardColumnId` không có cột Bible.
- `MyWorkView.tsx` (≈1 680 dòng) tự gọi `design-queue` hai lần (Writer, Artist) và lọc phía client. Plan 17 (`CTR`) định thu gọn màn này và dựng `myTodos` dùng chung, nên hai plan phải đi cùng nhau (§7).
- `design-queue` hiện **đưa cả `ConceptSubmitted` chưa khoá vào hàng của Artist** (cho phép nộp lại). Đó là việc của Editor, không phải của Artist. Ô việc sẽ tách rõ hai loại này (§3).

---

## 2. Nguyên tắc

1. **Suy ra từ trạng thái.** Ô việc Bible không có trạng thái riêng. *(Sửa 2026-12-07 theo Q-a: mục/thời kỳ có thể có người vẽ được giao và hạn tuỳ chọn do Editor đặt, lưu trên `bible_entries`/`bible_entry_revisions`; khi đã giao thì `ArtistDesign` chỉ là việc của người đó. Bản gốc ghi "không giao, không hạn riêng".)* Nó chỉ là một "góc nhìn" lên `BibleEntryRevision.ReviewStatus` + `BibleEntry.IsStub/IsCrowd` + `ChapterCastGate`. Đổi trạng thái Bible thì ô tự đổi, không cần đồng bộ.
2. **Một nguồn, mọi bề mặt.** Một query BE duy nhất sinh ô việc; "Việc của tôi" (series và xuyên studio), Bảng việc, badge sidebar và bàn vẽ đều đọc từ đó. Số đếm phải khớp nhau (bài học TASK-21.2).
3. **Ai làm được thì mới thấy là việc của mình.** Lọc theo vai series (D10) và đúng luật quyền đã có: Artist vẽ, Editor khoá (trừ người đã vẽ bản đó, Q20 / tự duyệt), Writer hoàn thiện mục nháp, Producer chỉ xem.
4. **Không đụng lưới V3.** Ô Bible không vào `StageTask`, không vào lô (`MyTaskLotDto`), không có nút giao việc. Trên Bảng việc chúng là thẻ chỉ đọc, bấm thì mở Bible đúng mục.
5. **Không đổi nghiệp vụ.** Không vai mới, không trạng thái mới, không đổi Gate 1 (AGENTS.md §8).

---

## 3. Bốn loại ô việc

| `kind` | Ai thấy là "của tôi" | Điều kiện suy ra (mỗi mục, mỗi giai đoạn lấy bản mới nhất — `LatestRevisionPerStage()`) | Hành động khi bấm |
|---|---|---|---|
| `ArtistDesign` · **Cần vẽ concept** | Artist của series | Mục không `IsStub`, không `IsCrowd`, thuộc Character/Location/Prop; bản ở `Draft` hoặc `ReworkRequired` | Mở bàn nộp concept của mục (Bible, đúng giai đoạn). `ReworkRequired` lên đầu, kèm lý do vẽ lại |
| `EditorLock` · **Chờ khoá Canon** | Editor của series, **trừ** người là `ArtistUserId` của concept (trừ khi `AllowSoloCreatorReview`) | Bản ở `ConceptSubmitted`, chưa `IsLocked` | Mở màn duyệt concept (khoá / yêu cầu vẽ lại) với `conceptEventId` hiện hành |
| `WriterComplete` · **Hoàn thiện mục nháp** | Writer của series | Mục `IsStub` và không `IsCrowd` (tạo tự động từ người nói / tên trong kịch bản, BR-35/36), chưa có mô tả đủ để Artist vẽ | Mở form hoàn thiện mục (tên, mô tả, tuổi/ghi chú) hoặc đánh dấu "đám đông" |
| `GateBlock` · **Bible chặn Gate 1** | Producer (xem), Editor/Writer cùng series (xem) | Mỗi chương Tiền sản xuất chưa đóng băng có ít nhất một start blocker Bible từ `ChapterCastGate` | Mở tab Tiền sản xuất của chương (đã có danh sách thời kỳ, TASK-41.4) |

Thêm cho người xem ngoài vai (không tính là "của tôi"): Writer và Producer thấy `ArtistDesign`/`EditorLock` ở chế độ **chỉ xem** trong Bảng việc (lọc `who=others`), để biết mục mình cần đang kẹt ở đâu.

Mỗi ô mang theo **chương đang chờ** (`waitingChapterNumbers`) và **Panel dùng** (`panelUsages`) như `design-queue` hiện có, nên Artist/Editor biết ưu tiên mục nào trước. Hạn của ô là hạn Editor đặt khi giao người vẽ; chưa đặt thì hiển thị hạn sớm nhất của chương đang chờ, chỉ đọc (Q-c, chốt 2026-12-07).

---

## 4. Hợp đồng API đề xuất (BE)

### 4.1. Query dùng chung

`Features/Bible/Queries/GetBibleWorkCells/GetBibleWorkCellsQuery.cs`

```csharp
public sealed record GetBibleWorkCellsQuery(IReadOnlyCollection<Guid> SeriesIds, Guid UserId)
    : IRequest<Result<IReadOnlyList<BibleWorkCellDto>>>;

public enum BibleWorkCellKind { ArtistDesign, EditorLock, WriterComplete, GateBlock }

public sealed record BibleWorkCellDto(
    BibleWorkCellKind Kind,
    bool IsMine,                         // vai series của UserId làm được việc này (luật §3)
    Guid SeriesId, string SeriesTitle,
    Guid? EntryId, Guid? RevisionId,     // null với GateBlock
    string? EntryName, BibleEntryCategory? Category, string? StageName,
    BibleRevisionStatus? Status, int? VersionNumber,
    string? ReworkFeedback, Guid? ConceptEventId, Guid? ConceptArtistUserId,
    IReadOnlyList<decimal> WaitingChapterNumbers,
    IReadOnlyList<DesignQueuePanelUsageDto> PanelUsages,
    Guid? ChapterId, decimal? ChapterNumber, int? BlockerCount,   // chỉ GateBlock
    DateOnly? EarliestWaitingDueDate,    // Q-c
    DateTime UpdatedAt);
```

- Nhận **danh sách series** để `GetMyWork` gọi một lần cho mọi series của người dùng (một truy vấn entries + revisions + bindings + panel variants, không lặp theo series như vòng lô hiện tại).
- Phần dựng `ArtistDesign`/`EditorLock` tách từ thân `GetBibleDesignQueueQueryHandler` thành một builder nội bộ dùng chung; `design-queue` giữ nguyên hợp đồng (bàn vẽ TASK-41.3 đang dùng).
- `GateBlock` dùng `ChapterCastGate` (start blockers) cho các chương `PreProduction` chưa `IsScriptFrozen` — cùng nguồn với readiness để số khớp Tiền sản xuất.

### 4.2. Endpoint

| Method | Route | Quyền | Trả |
|---|---|---|---|
| `GET` | `/api/series/{seriesId}/bible/work-cells?mine=true` | `[RequireWorkspaceRole]` (mọi thành viên series) | `BibleWorkCellDto[]`; `mine=true` chỉ trả `IsMine` |
| `GET` | `/api/me/work` (có sẵn) | như cũ | `MyWorkStudioDto` thêm trường **tuỳ chọn** `BibleCells: BibleWorkCellDto[]?` (chỉ `IsMine`) — thêm cuối record, mặc định `null`, không phá client cũ |

Không thêm bảng. *(Q-a thêm migration `20261205091733_AddBibleArtistAssignment`: 4 cột nullable trên `bible_entries` và `bible_entry_revisions`. `design-queue` chỉ thêm trường tuỳ chọn ở cuối DTO.)*

### 4.3. Hợp đồng TypeScript

`src/types/bible.ts`: `BibleWorkCellKind`, `BibleWorkCellDto` (camelCase, khớp DTO). `bible.service.ts`: `getBibleWorkCells(seriesId, { mine })`. `MyWorkStudioDto` FE thêm `bibleCells?: BibleWorkCellDto[]`.

---

## 5. Giao diện (FE)

| Bề mặt | Thay đổi | File |
|---|---|---|
| Việc của tôi · cấp series | Thay hai lần gọi `design-queue` bằng `getBibleWorkCells(seriesId, { mine: true })`; nhóm theo `kind`. Thêm khối **Chờ khoá Canon** cho Editor và **Mục nháp cần hoàn thiện** cho Writer; Artist giữ "Yêu cầu thiết kế" (chỉ `ArtistDesign`, không còn `ConceptSubmitted`) | `shared/features/collaboration/MyWorkView.tsx` (hoặc khối tách ra theo `CTR`) |
| Việc của tôi · xuyên studio | Đọc `bibleCells` từ `/api/me/work`; dòng việc có chip "Bible", hạn theo Q-c (hạn Editor đặt, không có thì hạn chương) | `MyWorkHubView` + bộ chuẩn hoá `myTodos` của `CTR` |
| Bảng việc | Thêm cột `bible` vào `BoardColumnId`/`BOARD_COLUMNS`; `BoardTask` dựng từ ô với id `bible:<revisionId|chapterId>`, `assigneeId` rỗng; làn: `Draft`→`todo`, `ReworkRequired`→`fix`, `ConceptSubmitted`→`review`, `GateBlock`→`waiting`. Thẻ chỉ đọc, `assignRules` bỏ qua id `bible:*`; bấm → `series/:sid/bible?entry=&revision=` hoặc tab Tiền sản xuất | `shared/features/task-board/taskBoardModel.ts`, `useTaskBoardData.ts`, `TaskCard.tsx`, `assignRules` |
| Sidebar | Badge cạnh "Series Bible" = số ô `IsMine` (cùng query) | `contributorSeriesNav` / sidebar series |
| Tiền sản xuất (Producer) | Giữ TASK-41.4; thêm danh sách `GateBlock` ở Tổng quan series của Producer (Q-d, TASK-44.9, đã làm) | `roles/producer/views/SeriesOverviewView.tsx` + `series-overview/BibleGateBlockPanel.tsx` |

Làm mới: invalidate query `bibleWorkCells` khi có mutation Bible (nộp concept, khoá, vẽ lại, tạo nháp, đánh dấu đám đông) và khi nhận thông báo Bible qua SignalR. Mọi chuỗi mới có vi + en.

---

## 6. Các đợt triển khai

```mermaid
flowchart LR
    BE1["BWC-BE<br/>GetBibleWorkCells + endpoint + test"] --> BE2["BWC-BE-MW<br/>GetMyWork.BibleCells (batch)"]
    BE1 --> FE1["BWC-FE-MW<br/>Việc của tôi (series + xuyên studio)"]
    BE2 --> FE1
    BE1 --> FE2["BWC-FE-TB<br/>Cột Bible trên Bảng việc + badge"]
    FE1 --> QA["BWC-QA<br/>Đếm khớp 4 bề mặt, 4 vai"]
    FE2 --> QA
```

| ID | Repo | Việc | Test hẹp |
|---|---|---|---|
| **BWC-BE** | BE | Query `GetBibleWorkCells` (builder chung với `design-queue`), endpoint `work-cells`, luật `IsMine` theo vai series + chặn tự duyệt | Unit in-memory: 4 `kind`; crowd/stub; chương đóng băng không tính; Editor đã vẽ bản đó không thấy `EditorLock`; `design-queue` cũ không đổi |
| **BWC-BE-MW** | BE | `MyWorkStudioDto.BibleCells` gọi query một lần cho mọi series; studio chỉ có việc Bible vẫn được trả | Unit `GetMyWork`: Artist chỉ có ô Bible vẫn thấy studio |
| **BWC-FE-MW** | FE | Service + types; MyWorkView và MyWorkHubView dùng ô việc; khối Editor/Writer mới | Vitest `MyWorkView` và hub cho 3 vai |
| **BWC-FE-TB** | FE | Cột Bible trên Bảng việc, thẻ chỉ đọc, badge sidebar | Vitest `taskBoardModel`, `useTaskBoardData`, `assignRules` |
| **BWC-QA** | BE+FE | Chạy tay 4 vai trên local, đối chiếu số đếm giữa sidebar / Việc của tôi / Bảng việc / Tiền sản xuất | Ghi kết quả vào task |

Thứ tự: BWC-BE trước (ghi hợp đồng vào task), rồi BE-MW và FE-TB song song, FE-MW sau BE-MW. FE-MW đụng cùng file với `CTR` (plan 17): làm **sau** hoặc **gộp** vào đợt `CTR` sửa `MyWorkView`/`MyWorkHubView`, không chạy song song trên cùng file.

---

## 7. Rủi ro

| Rủi ro | Giảm thiểu |
|---|---|
| Số đếm lệch giữa các bề mặt (bàn vẽ dùng `design-queue`, nơi khác dùng `work-cells`) | Một builder chung; test khẳng định `design-queue` = `ArtistDesign` ∪ `ConceptSubmitted` của cùng series |
| Người dùng tưởng ô Bible là việc được giao (có người, có hạn) | Thẻ khác hình: chip "Bible", không ô người nhận, không nút giao; tooltip "Suy ra từ trạng thái Bible" |
| `GetMyWork` chậm thêm khi nhiều series | Query nhận danh sách series, 4–5 truy vấn cố định, không vòng theo series; đo bằng seed nhiều series trước khi bật |
| Editor là người vẽ concept (studio nhỏ) không thấy việc khoá | Đúng luật Q20; nếu `AllowSoloCreatorReview` bật thì vẫn thấy. Hiển thị dòng "Cần Editor khác khoá" cho Producer |
| Plan 17 (`CTR`) đang đổi `MyWorkView` cùng lúc | Ghi phụ thuộc trong backlog; FE-MW cắm vào `myTodos` của `CTR` thay vì sửa khối cũ |
| Writer tạo thời kỳ sau khi đã gửi duyệt → Gate 1 chặn bằng `SCRIPT_DRAFT_AHEAD`, không phải Bible | `GateBlock` chỉ đếm blocker Bible; Tiền sản xuất đã liệt kê blocker API (sửa 2026-12-05, `9e55a6ae`) |

---

## 8. Câu hỏi và quyết định của Kiên

| # | Câu hỏi | Quyết định |
|---|---|---|
| **Q-a** | Có giao người vẽ cho mục Bible không? | **Chốt 2026-12-05 (Kiên): có.** Editor giao Artist của Series cho cả mục hoặc từng thời kỳ (thời kỳ ghi đè mục), có hạn tuỳ chọn. Chặn cứng: chỉ người được giao được nộp concept (403); chưa giao thì Artist nào cũng nộp. `ArtistDesign.isMine` = người được giao, hoặc mọi Artist nếu chưa giao. BE xong ở TASK-44.6 (migration `AddBibleArtistAssignment`), FE ở TASK-44.7 |
| **Q-b** | Bản `ConceptSubmitted` có còn hiện trong hàng của Artist (để nộp lại) không? | **Chốt 2026-12-07 (Kiên): đồng ý.** Vẫn hiện trong hàng của Artist ở chế độ "Đang chờ khoá", chỉ xem và nộp lại, không đếm vào số việc của Artist. **Code khớp:** `design-queue` gồm `ConceptSubmitted` (`GetBibleDesignQueueQuery.cs:46-48`); ô việc suy ra bản `ConceptSubmitted` thành `EditorLock`, không thành `ArtistDesign` (`GetBibleWorkCellsQuery.cs:128-141`), nên không vào số đếm của Artist |
| **Q-c** | Ô Bible có hạn không? | **Chốt 2026-12-07 (Kiên): hạn là hạn Editor đặt khi giao người vẽ (Q-a).** Khi đặt hạn, Editor thấy hạn của chương đang chờ mục/thời kỳ đó để tham khảo. Ô việc hiển thị `assignmentDueDate ?? earliestWaitingDueDate` (`taskBoardModel.ts:103`, `myTodos.ts:295`): chưa đặt hạn thì vẫn hiện hạn chương, chỉ đọc. **Xong (TASK-44.8, 2026-12-07):** `design-queue` thêm `EarliestWaitingDueDate` ở cuối DTO (BE `e4215b67`); form giao (modal giao nhiều dòng và khối giao trong Chi tiết mục) hiện "Chương đang chờ: Ch.N · hạn chương sớm nhất …" hoặc "Chưa có chương nào cần mục này." (FE `1bef32c4`), chip hạn định dạng Intl (FE `bcf01f60`) |
| **Q-d** | Producer thấy `GateBlock` ở đâu ngoài tab Tiền sản xuất? | **Chốt 2026-12-07 (Kiên): đồng ý.** Tổng quan series của Producer + một cột lọc trên Bảng việc; không thêm vào "Việc của tôi" của Producer. **Code:** làn `GateBlock` trên Bảng việc đã có (`taskBoardModel.ts:94,106`); **Xong (TASK-44.9, 2026-12-07):** khối "Bible chặn Gate 1" ở cột phải `SeriesOverviewView.tsx` (`series-overview/BibleGateBlockPanel.tsx`, FE `32587cdb`), dùng chung query key với Bảng việc, mỗi dòng mở tab Tiền sản xuất của chương, ẩn khi không có chương bị chặn |
| **Q-e** | Writer có thấy `ReworkRequired` của Artist là việc của mình không (để sửa mô tả nếu lý do vẽ lại là do mô tả sai)? | **Chốt 2026-12-07 (Kiên): không.** Mô tả nhân vật là nguyên tác do Writer quyết định, nên không bị coi là sai; khi có yêu cầu vẽ lại, Artist là người sửa. `ReworkRequired` chỉ là việc của Artist. **Code khớp:** Writer chỉ có ô `WriterComplete` cho mục nháp (`IsStub`); `ReworkRequired` suy ra thành `ArtistDesign` (`GetBibleWorkCellsQuery.cs:123-134`) |

---

## 9. Changelog

### TASK-44.12 · Quản lý sản xuất Series Bible

- Editor chọn **Quản lý sản xuất** tại Series Bible để xem nhân vật và các thời kỳ. Bảng hiển thị tiến độ nộp, trạng thái sản xuất và Canon, đồng thời dùng cùng quyền và quy tắc phân công với Hồ sơ chi tiết.
- **Việc của tôi → Series Bible** lấy việc theo Artist của từng Series. Mỗi thời kỳ hiện một lần, kể cả việc đã nộp hoặc hoàn thành. Dòng việc mở thẳng Hồ sơ chi tiết của thời kỳ. Bắt đầu thực hiện ghi sự kiện 'DesignStarted' vào lịch sử phiên bản, còn nộp, yêu cầu sửa và khóa Canon đi qua các lệnh duyệt hiện có.
- Thời kỳ mới kế thừa Artist và hạn từ nhân vật nếu chưa có phân công riêng. Giao lại chỉ đổi các thời kỳ đang kế thừa. Chỉnh hạn cho cùng Artist giữ tiến độ đã bắt đầu. Thời kỳ đã nộp hoặc đã khóa tuân theo điều kiện giao lại hiện hành.
- Hàng đợi thiết kế có bộ lọc tùy chọn cho việc của Artist đang đăng nhập và cho bản đã khóa. Các bề mặt quản lý sản xuất làm mới theo tín hiệu thông báo nếu dùng cache truy vấn và tải lại định kỳ khi đang mở.

| Ngày | Nội dung |
|---|---|
| 2026-12-05 | Lập plan (BE `08725612`, FE `9e55a6ae`). Kiên chốt Q-a: có giao người vẽ cho mục/thời kỳ (TASK-44.6, 44.7). |
| 2026-12-06 | FE xong BWC-FE-MW `55c08550`, BWC-FE-TB `f9e25a3b`, BWC-ASSIGN-FE `b507386c`; test đối chiếu số đếm tự động `ec519da6`. |
| 2026-12-07 | Cập nhật trạng thái theo rà soát backlog: header, nguyên tắc 1 và §4.2 sửa theo Q-a; §8 ghi hiện trạng code cho Q-b…Q-e. Còn BWC-QA chạy tay 4 vai và xác nhận Q-b…Q-e. |
| 2026-12-07 | Kiên chốt Q-b (đồng ý), Q-c (hạn Editor đặt, Editor thấy hạn chương để tham khảo), Q-d (đồng ý), Q-e (mô tả là nguyên tác của Writer, Artist sửa). Q-b, Q-e code đã khớp. Phần còn thiếu: TASK-44.8 (Q-c), TASK-44.9 (Q-d). |
| 2026-12-07 | Xong TASK-44. BE `e4215b67` (design-queue trả `EarliestWaitingDueDate`), FE `1bef32c4` (form giao hiện chương đang chờ và hạn chương, sửa `{{x}}` khối `bible.assignDesign`), `32587cdb` (khối GateBlock ở Tổng quan series Producer), `bcf01f60` (định dạng ngày chip hạn); merge cục bộ trungkien BE `d3e8a7ca`, FE `35a92259`, chưa push. QA tay 4 vai trên fixture "QA BWC 44" (One Piece Ch.90) qua đủ vòng giao → nộp → trả sửa → nộp lại → khoá; 44.5.1, 44.5.2 nghiệm thu. Còn lưu ý: thẻ EditorLock mở màn xem trước, phải bấm "Mở hồ sơ" mới khoá được. |
| 2026-12-07 | Xong TASK-44.10 (BWC-FIN, chỉ FE) `ac5b5be7`, merge trungkien `6f0cb704`, chưa push. Ô việc Bible và thông báo Bible mở thẳng hồ sơ (`bible?workbench=<entry>&revisionId=<rev>`) cho mọi vai, hết bước "Mở hồ sơ". Tín hiệu `NotificationsChanged` làm mới `bible-work-cells`, `bible-design-queue`, `me/work` (§5). `bible.json` bỏ `{{x}}`. Còn lại: thông báo mở thời kỳ mặc định vì `NotificationDto` không có `revisionId`; `{{x}}` ở locale artist/publisher/shared/workspace chưa sửa. |
| 2026-12-07 | Xong TASK-44.11 (BWC-FIN2, chỉ FE) `c22b050b`, merge trungkien `82c68c98`, chưa push. Đổi hết `{{x}}` sang `{x}` ở mọi locale, thêm test chặn `{{x}}` quay lại; sửa test MyWorkView còn chờ tham số thứ ba của `submitStageTasks`. |
