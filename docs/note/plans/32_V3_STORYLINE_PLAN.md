# 32 · V3 — QUẢN LÝ CỐT TRUYỆN (`STY`)

> **Nguồn:** Master Spec V2.6 BR-01 (Canon bất biến), BR-02/BR-10 (AI chỉ đề xuất), BR-07/BR-37 (Writer sở hữu kịch bản), BR-11, BR-12 (Gate 3 chặn finding Blocking), BR-15, BR-18; Q16–Q24, Q32, Q33, Q40, Q53, Q56(6). Plan tổng [30](30_V3_MASTER_PLAN.md) V3-D3, V3-D4, Q61, Q62. Writer viết trước và Kho kịch bản: [Master Spec V3](../../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md) §5, §6 (§8 ở đây).
> **Liên quan:** [01](01_SCRIPT_PLAN.md) (kịch bản), [02](02_BIBLE_PLAN.md) (Bible), [28](archive/28_AI_UNIFY_PLAN.md) (AI), [15](archive/15_CHARACTER_ERA_PLAN.md) (thời kỳ nhân vật), [18](archive/18_BIBLE_WORK_CELLS_PLAN.md).
> **Lập ngày:** 2026-12-14.
> **Đo trên:** BE `trungkien` `e733808c` · FE `trungkien` `b2a0fc5b`.
> **Trạng thái (2026-12-25):** STY-00..06 và STY-10..17 đã có trong `trungkien`. STY-07, STY-08 hoãn tới khi chốt Q62. Còn sai: khôi phục lịch sử cốt truyện trả về bản trước bản được chọn (PLR-1). Backlog: TASK-89 và 89.1–89.8; STY-11..17 nằm trong task con của TASK-93 (plan 34 §11).

---

## 1. Hiện trạng

**Đã có, dùng lại được:**
- Bible theo chương: thời kỳ (`BibleEntryRevision.StageName`), bản gắn cho chương (`ChapterBibleBinding.BoundRevisionId`), bản riêng theo Panel (`PanelBibleVariant`), kế thừa bản về sau (`ChapterCastInheritanceResolver.cs:25-129`), khoá ở Gate 1 qua `SubmittedScriptManifest`.
- `NarrationMode` theo dòng: Present, Flashback, Dream, Imagination, Lie, Rumor, UnreliableNarrator. Các luật kiểm đã tôn trọng chế độ này.
- Kiểm nhất quán hai tầng:
  - luật bằng code (`ConsistencyChecker.cs:155-335`);
  - `ContinuityAgent` qua LLM, bằng chứng bắt buộc trích Bible.
  - Finding có triage, fingerprint, lịch sử append-only (`ConsistencyFinding.cs`). Khi Bible đổi thì tự kiểm lại (`BibleChangeConsistency.cs`).
- Góp ý: `ScriptComment` (theo dòng), `BibleConceptComment` (luồng 1 cấp, resolve), `PageComment`.
- AI chỉ đề xuất: `AiSuggestion` → quyết định append-only.

**Có nhưng hở:**
- **STY-F1.** `Series.StoryArc` và `Chapter.Outline` chỉ là chuỗi văn bản. BE có API sửa (`PUT /api/series/{id}/story-arc`, `PUT /api/chapters/{id}/outline`), FE có service, nhưng màn soạn kịch bản **không gọi**. Chỉ nhập lúc tạo Series hoặc chương.
- **STY-F2.** PlotFact bị gộp chung tab "terminology" của Bible (`bibleCategory.tsx:62-86`).
- **STY-F3.** `BibleDetailsParser` (`:168-246`) xoá `diesAtChapter`, `revivesAtChapter`, `availableFromChapter`, `revealedFromChapter`, `knownBy` khi lưu qua API. Vì vậy ba luật `CHARACTER_AFTER_DEATH`, `PROP_NOT_BEFORE`, `KNOWLEDGE_BEFORE_REVEAL` gần như không chạy. Cần xác nhận bằng test.
- **STY-F4.** AI không thấy chương trước: `AgentContext` (`WireContracts.cs:40-61`) chỉ có Bible, kịch bản chương hiện tại, StoryArc, Outline.

**Chưa có:** arc nhiều chương, thứ tự thời gian trong truyện, tóm tắt chương, tuyến truyện mở/đóng, vị trí và quan hệ nhân vật theo chương, góp ý chung cho lớp cốt truyện.

## 2. Mô hình quyền (Q61)

| Dữ liệu | Writer | Editor | Producer | Artist, Letterer | Publisher |
|---|---|---|---|---|---|
| Kịch bản, Bible | Như V2.6 | Như V2.6 | Như V2.6 | Như V2.6 | — |
| **Lớp cốt truyện** (arc, tuyến truyện, trạng thái nhân vật, tóm tắt chương) | Sở hữu: tạo, sửa, đóng, xoá | Góp ý, sửa | Góp ý, sửa | Góp ý, sửa | Đọc |
| Triage finding cốt truyện | Có (đánh dấu "cố ý") | Có | Có | — | — |

Ràng buộc khi vai khác sửa lớp cốt truyện:
- Mỗi lần sửa ghi bản revision append-only (BR-18) và token xmin (BR-11).
- Writer được báo kèm phần thay đổi, và hoàn tác được một lần bấm (tạo revision mới, không xoá lịch sử).
- Chỉ Writer xoá hoặc đổi trạng thái đóng/bỏ của tuyến truyện. **Cần chốt STY-Q2.**
- BE kiểm quyền qua `RequireWorkspaceRole`. FE chỉ phản chiếu.

## 3. Mô hình dữ liệu đề xuất

| Entity | Cột chính | Ghi chú |
|---|---|---|
| `StoryArc` | SeriesId, Title, Order, Goal, Status (Planned/Active/Closed), RowVersion | Một Series có nhiều arc. `Series.StoryArc` giữ làm "tiền đề tổng" |
| `StoryArcChapter` | ArcId, ChapterId | Bảng nối, vì một chương có thể thuộc hai arc chồng nhau |
| `Chapter.InStoryOrder?`, `Chapter.StoryTimeLabel?` | Thứ tự trong truyện, nhãn thời gian ("3 năm trước") | Tách khỏi `ChapterNumber`, vốn là thứ tự phát hành |
| `ChapterSummary` | ChapterId, ScriptVersionId, Text, Source (Manual/AiAccepted), RowVersion | Gắn với bản kịch bản đã Frozen. AI nháp qua `AiSuggestion` loại mới `ChapterRecap` |
| `PlotThread` | SeriesId, Title, Kind (Foreshadowing/Mystery/Promise/Subplot/Relationship), Status (Open/Resolved/Abandoned), OpenedInChapterId, PlannedPayoffChapter?, ResolvedInChapterId?, OwnerUserId, RowVersion | Tuyến truyện |
| `PlotThreadBeat` | ThreadId, ChapterId, ScriptLineId?, QuotedText, BeatKind (Setup/Hint/Escalate/Payoff/RedHerring), CreatedBy | Append-only. Neo vào dòng như `ScriptComment`: có `QuotedText` nên vẫn đúng khi chương đã Frozen (Q32) |
| `PlotThreadEntryLink` | ThreadId, BibleEntryId | Nhân vật, đạo cụ liên quan |
| `StoryFact` | SeriesId, SubjectEntryId, Predicate (At/Status/Knows/Has/RelatesTo), ObjectEntryId?, Value?, FromChapter, ToChapter?, Source, RowVersion | **Trạng thái nhân vật theo chương** dạng sự kiện có hiệu lực từ chương N. Gồm vị trí, sống/chết, bị thương, biết bí mật, có đạo cụ, quan hệ. Thay các khoá DetailsJson ở STY-F3 |
| `StoryRevision` | TargetType, TargetId, SnapshotJson, ChangedBy, ChangedAt, Reason? | Lịch sử chung cho lớp cốt truyện |
| `StoryComment` | TargetType (Arc/Thread/Fact/Summary/Chapter), TargetId, ParentCommentId?, Body, ResolvedAt? | Theo mẫu `BibleConceptComment` |

Lý do tách `StoryFact` khỏi `ChapterBibleBinding`: binding nằm trong manifest và hash Gate 1 (Q24.3). Ghi trạng thái vào đó sẽ làm lệch hash, buộc Writer gửi duyệt lại. Bảng riêng sửa được sau Gate 1 mà không phá Canon. **Cần chốt STY-Q3.**

## 4. Kiểm nhất quán (Q62)

**Tầng 1, luật code** (thêm vào `ConsistencyChecker`, dùng lại triage và fingerprint):

| Luật | Mức |
|---|---|
| Nhân vật xuất hiện sau khi chết (đọc `StoryFact` thay DetailsJson) | Blocking, miễn theo NarrationMode như hiện nay |
| Dùng đạo cụ trước khi có, biết bí mật trước khi lộ | Như trên |
| Nhân vật ở hai địa điểm trong cùng một chương, không có dòng di chuyển | Warning |
| Payoff của tuyến truyện đứng trước Setup | Warning |
| Tuyến truyện Open quá `PlannedPayoffChapter`, so với chương hiện tại theo §8 (N4) | Warning. Đồng thời tạo mục `attention_items` của plan 31 |

**Tầng 2, AI đọc chương trước:**
- Workflow mới `StoryContinuity`, chạy độc lập với workflow viết. Vai được chạy: Writer, Editor, Producer.
- Ngữ cảnh gửi AI:
  - tóm tắt các chương trước;
  - các dòng của chương trước có chung thực thể (chọn qua `ChapterBibleBinding` và `ScriptLineBibleLink` theo `FrozenScriptVersionId`);
  - tuyến truyện đang mở;
  - `StoryFact` đang có hiệu lực.
  - Có trần token và tính vào hạn mức AI hiện có.
- Bằng chứng mở rộng: thêm `ChapterEvidence(chapterId, scriptVersionId, lineId, quote)` bên cạnh `BibleEvidence`. Validator kiểm trích nguyên văn từ `ScriptVersion.RowsJson` đã Frozen.
- Kết quả là finding `AI_CONTINUITY_*` qua `SyncContinuityFindingsAsync`. Gợi ý sửa vẫn là `AiSuggestion` chờ Writer Accept (BR-02, Q29).
- AI cũng đề xuất (không tự ghi): tóm tắt chương, beat cho tuyến truyện, `StoryFact` mới rút từ kịch bản vừa Frozen.

## 5. Màn hình

- **Bảng cốt truyện của Series** (tab mới cạnh Bible):
  - dòng thời gian chương theo thứ tự phát hành và thứ tự trong truyện;
  - dải arc;
  - danh sách tuyến truyện với trạng thái;
  - lưới nhân vật × chương cho `StoryFact`.
- **Trong màn soạn kịch bản**:
  - cột bối cảnh hiện tiền đề, arc, outline chương (sửa được, nối API có sẵn, xử lý STY-F1), tóm tắt chương trước, tuyến truyện đang mở và trạng thái nhân vật có mặt;
  - bôi đen dòng để gắn beat.
- Dựng trên primitive mới của plan 33.

## 6. Task

| ID | Việc | Repo | Phụ thuộc | Trạng thái |
|---|---|---|---|---|
| STY-00 | Sửa STY-F3: viết test xác nhận, rồi giữ khoá dữ kiện khi chuẩn hoá DetailsJson. Làm ngay ở v2.x | BE | — | ❌ |
| STY-01 | Nối UI sửa StoryArc và Outline trong màn soạn kịch bản (STY-F1). Tách PlotFact khỏi tab terminology (STY-F2) | FE | — | ❌ |
| STY-02 | `StoryArc`, `StoryArcChapter`, thứ tự trong truyện, `ChapterSummary` cùng AI nháp tóm tắt | BE + DB + FE | Q61 | ❌ |
| STY-03 | `PlotThread`, `PlotThreadBeat`, `PlotThreadEntryLink`, gắn beat từ dòng kịch bản | BE + DB + FE | Q61 | ❌ |
| STY-04 | `StoryFact`, chuyển dữ kiện DetailsJson sang, lưới nhân vật × chương | BE + DB + FE | Q61, STY-Q3 | ❌ |
| STY-05 | `StoryRevision`, `StoryComment`, quyền đa vai, báo Writer, hoàn tác | BE + DB + FE | Q61 | ❌ |
| STY-06 | Luật code mới ở §4 | BE | STY-03, STY-04 | ❌ |
| STY-07 | Workflow `StoryContinuity` và `ChapterEvidence`. Mở rộng bộ đánh giá offline `ContinuityEval` | BE + AI | Q62, STY-02 | ❌ |
| STY-08 | Cho Writer triage finding cốt truyện ("cố ý") | BE + FE | Q62 | ❌ |
| STY-09 | Test module script, bible và AI | QA | Từng task | ❌ |
| STY-10 | Màn §5: tab Cốt truyện của Series (cấp 3, cạnh Tổng quan Series, spec V3 §13) và cột bối cảnh trong màn soạn kịch bản | FE | STY-02, STY-03, STY-04 | ❌ |
| STY-11 | Writer tạo chương (X1, spec V3 §5.1): mở `POST api/series/{id}/chapters` cho Writer là thành viên Series; Writer đặt, sửa số chương khi `PreProduction`; Writer xoá cứng chương trống do mình tạo. Nút Thêm chương ở màn Writer | BE + FE | X1 | ❌ |
| STY-12 | Truy vấn sẵn sàng: thêm `MANIFEST_IN_SYNC` dùng lại `SubmittedScriptManifestBuilder`; thêm truy vấn theo lô cho cả Series để dựng Kho kịch bản (O1–O3, X5, spec V3 §5.3); cho Producer, Writer, Editor của Series gọi (V-Q1) | BE | O1–O3, X5 | ❌ |
| STY-13 | Gate 1: bắt lý do khi chọn lệch thứ tự (so `ChapterNumber` thập phân, chương nhỏ hơn chưa `Frozen`, MK-8), ghi Audit Log; cảnh báo Ê-kíp thiếu Artist, Letterer (MK-9); lưu `RemindedAtThreshold` để không nhắc lặp (MK-4); `AddScriptComment` trả `409` khi kịch bản `Frozen` (MK-6), gộp báo góp ý cho Writer 5 phút (MK-7); nội dung báo "đã cập nhật bản gửi duyệt" khi gửi lại (MK-5); báo Producer khi `InReview` (gộp 5 phút); job nhắc N ngày và cài đặt N của Series (WQ3, X9, spec V3 §5.4, §5.5) | BE + DB | WQ3, X9, STY-12 | ❌ |
| STY-14 | Tab Kho kịch bản ba tầng trong Series cho Producer, Writer, Editor, nút theo vai (V-Q1, spec V3 §5.3: Producer *Bắt đầu sản xuất*, Editor *Góp ý kịch bản*, Writer *Viết kịch bản* và *Rút về bản thảo*), hộp thoại Gate 1 có cảnh báo lệch thứ tự và góp ý mở (X11, WQ3, WQ4, spec V3 §5.3, §5.4). Nhãn nút *Bắt đầu sản xuất*, *Đã khoá Canon* + `Lock`, *Kịch bản đã khoá* + `Snowflake` (spec V3 §13) | FE | STY-12, STY-13 | ❌ |
| STY-15 | Ẩn `DraftPerStep` (X12, X12a, spec V3 §6.3): bỏ lựa chọn này ở hộp tạo Series và ở `StartProductionModal` (màn Cài đặt Series đã bỏ từ Q56); xoá giá trị khỏi kiểu `AiImageLevel` của FE (`series.service.ts`) và chuỗi `levelDraftPerStep` ở `features.json`; `CreateSeriesCommand`, `UpdateSeriesCommand` trả `400`; đánh dấu deprecated `AiPageReviewRules`, `AiChapterSubmissionRules`, nhánh `DraftPerStep` trong `ChapterLockGate`, `StartChapterProductionCommand`; sửa `SeriesCommandTests` dòng 100–103 sang `SuggestOnly` và thêm ca `400` | BE + FE | X12, X12a | ❌ |
| STY-16 | Số trang chương (spec V3 §14): trường `Chapter.TargetPageCount` (mặc định 20, 1–100) + migration; chặn trang thứ 101 (`409`); cảnh báo PG-4 trong truy vấn sẵn sàng và `ChapterLockGate`; ô mục tiêu ở hộp tạo chương, "x trên y trang" ở Kho kịch bản và màn soạn | BE + DB + FE | STY-12 | ❌ |
| STY-17 | Góp ý kịch bản (spec V3 §5.7, GY-1..7): `ScriptComment.ScriptVersionId`, `ResolvedInVersionId`, trạng thái `UnresolvedAtFreeze` + migration (GY-2, GY-6); truy vấn đọc của Producer, Editor chỉ trả bản `LastSubmittedVersionId`, rỗng thì `409` (GY-1); một luật quyền góp ý dùng chung cho mọi endpoint (GY-5); `AddScriptComment` nhận bản gửi gần nhất, chặn khi chương chưa gửi lần nào và khi `Frozen` (GY-1, MK-6); `CloseScriptComment` báo người góp ý và người đã trả lời trong thẻ (GY-3); lệnh `ReopenScriptComment` một lần, bắt lý do, báo Writer (GY-4); Gate 1 chuyển góp ý còn mở sang `UnresolvedAtFreeze` trong cùng transaction với `Frozen`, đóng, rút, mở lại trả `409` khi `Frozen` (GY-6). Test module script | BE + DB | — (STY-13 làm sau, plan 34 P0-6, P0-7) | ❌ |

Backlog (TASK-89): STY-01..07 là 89.1–89.7, STY-08 gộp vào 89.7, STY-10 là 89.8. STY-00 là TASK-87.4 (F4). STY-09 nằm trong tiêu chí nghiệm thu của từng task.

## 7. Câu hỏi chờ Kiên

| # | Câu hỏi | Gợi ý |
|---|---|---|
| STY-Q1 | Tuyến truyện, trạng thái nhân vật có cần Editor khoá như Canon không | Không. Lớp cốt truyện là tài liệu làm việc, có lịch sử là đủ |
| STY-Q2 | Vai khác được đóng hoặc bỏ tuyến truyện không | Không. Chỉ Writer; vai khác góp ý đề nghị đóng |
| STY-Q3 | `StoryFact` được sửa sau Gate 1 không (khác kịch bản Frozen) | Được, vì không thuộc manifest Gate 1 |
| STY-Q4 | Finding cốt truyện mức Blocking có chặn Gate 3 như BR-12 không | Chỉ luật code mức Blocking chặn; finding AI mặc định Warning |
| STY-Q5 | AI đọc tối đa bao nhiêu chương trước | Tóm tắt toàn bộ; nguyên văn chỉ những dòng có chung thực thể, tối đa 5 chương gần nhất |

## 8. Writer viết trước, Kho kịch bản, Producer chọn chương (chốt 2026-12-16)

Nguồn: báo cáo `V3-Research/bao-cao/PanelForge_V3_Bao_Cao.html` mục 13, 14. Đặc tả đầy đủ ở [Master Spec V3](../../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md); Master Spec V2.6 giữ nguyên làm bản đối chiếu. Mục này giữ các luật riêng của lớp cốt truyện.

**Luồng:** Producer mở Series và lập ê-kíp. Từ đó Writer viết liên tục: tiền đề, arc, chương, tuyến truyện và kịch bản nhiều chương. Kịch bản gửi duyệt vào Kho kịch bản. Producer chọn chương ở tầng Sẵn sàng để qua Gate 1. Sau Gate 1, chế độ Thủ công chạy như V2.6 (Q41); chế độ AI làm sau.

**Luật của lớp cốt truyện:**

| Mã | Luật |
|---|---|
| A1 | Arc chuyển `Planned → Active` khi chương đầu tiên của arc qua Gate 1 (không phải khi lưu kịch bản đầu tiên, vì Writer viết trước nhiều arc) |
| A2 | Arc chỉ đóng khi mọi chương gắn vào arc đã Frozen. Không đổi |
| N4 | "Chương hiện tại" để tính tuyến quá hạn là **chương hiện tại liên tục**: số chương lớn nhất mà mọi chương có số nguyên đứng trước nó đã Frozen. Không tính chương `Archived`; số chương bị bỏ trống không chặn dãy; chương lẻ (như 5.5) không chặn dãy nhưng vẫn được xét khi đã Frozen. Nhờ vậy sản xuất lệch thứ tự không làm tuyến hẹn ở chương nhỏ hơn bị báo quá hạn sai |

**Còn mở:** WF3 (dấu mốc tuyến trong chương chưa Frozen chỉ tính là dự kiến), WQ7 (trần số chương `InProduction` cùng lúc), các tối ưu P1, P2 ở mục 13.9 của báo cáo trừ O9 (đã bỏ).

