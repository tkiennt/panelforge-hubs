# 32 · V3 — QUẢN LÝ CỐT TRUYỆN (`STY`)

> **Nguồn:** Master Spec V2.6 BR-01 (Canon bất biến), BR-02/BR-10 (AI chỉ đề xuất), BR-07/BR-37 (Writer sở hữu kịch bản), BR-11, BR-12 (Gate 3 chặn finding Blocking), BR-15, BR-18; Q16–Q24, Q32, Q33, Q40, Q53, Q56(6). Plan tổng [30](30_V3_MASTER_PLAN.md) V3-D3, V3-D4, Q61, Q62.
> **Liên quan:** [01](01_SCRIPT_PLAN.md) (kịch bản), [02](02_BIBLE_PLAN.md) (Bible), [28](28_AI_UNIFY_PLAN.md) (AI), [15](15_CHARACTER_ERA_PLAN.md) (thời kỳ nhân vật), [18](18_BIBLE_WORK_CELLS_PLAN.md).
> **Lập ngày:** 2026-12-14.
> **Đo trên:** BE `trungkien` `e733808c` · FE `trungkien` `b2a0fc5b`.
> **Trạng thái:** Kế hoạch, chưa code. Phụ thuộc Q61, Q62. Backlog: TASK-89 và 89.1–89.8.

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
| Tuyến truyện Open quá `PlannedPayoffChapter` | Warning. Đồng thời tạo mục `attention_items` của plan 31 |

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
| STY-10 | Màn §5: tab Cốt truyện của Series và cột bối cảnh trong màn soạn kịch bản | FE | STY-02, STY-03, STY-04 | ❌ |

Backlog (TASK-89): STY-01..07 là 89.1–89.7, STY-08 gộp vào 89.7, STY-10 là 89.8. STY-00 là TASK-87.4 (F4). STY-09 nằm trong tiêu chí nghiệm thu của từng task.

## 7. Câu hỏi chờ Kiên

| # | Câu hỏi | Gợi ý |
|---|---|---|
| STY-Q1 | Tuyến truyện, trạng thái nhân vật có cần Editor khoá như Canon không | Không. Lớp cốt truyện là tài liệu làm việc, có lịch sử là đủ |
| STY-Q2 | Vai khác được đóng hoặc bỏ tuyến truyện không | Không. Chỉ Writer; vai khác góp ý đề nghị đóng |
| STY-Q3 | `StoryFact` được sửa sau Gate 1 không (khác kịch bản Frozen) | Được, vì không thuộc manifest Gate 1 |
| STY-Q4 | Finding cốt truyện mức Blocking có chặn Gate 3 như BR-12 không | Chỉ luật code mức Blocking chặn; finding AI mặc định Warning |
| STY-Q5 | AI đọc tối đa bao nhiêu chương trước | Tóm tắt toàn bộ; nguyên văn chỉ những dòng có chung thực thể, tối đa 5 chương gần nhất |
