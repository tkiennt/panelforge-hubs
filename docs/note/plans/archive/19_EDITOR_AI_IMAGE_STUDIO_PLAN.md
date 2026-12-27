# 19 · KẾ HOẠCH LUỒNG SERIES SẢN XUẤT BẰNG AI SINH ẢNH — EDITOR AI STUDIO, BIBLE AI & GỠ AI KHỎI ARTIST (`AIIMG`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Nguồn đặc tả:** [`PANELFORGE_MASTER_SPECIFICATION_V2_6.md`](../../../V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md) (**Q45**, BR-02, BR-06, BR-10, BR-15, §5.1, §5.3), [`DESIGN_RULES.md`](../../../spec/DESIGN_RULES.md) (§1.5, §3.4, §4.9, §8, §9), [`17_CONTRIBUTOR_SCREENS_PLAN.md`](17_CONTRIBUTOR_SCREENS_PLAN.md) (§3.7), [`SIDEBAR_CONVENTION.md`](../../SIDEBAR_CONVENTION.md).
> **Repo:** `PanelForge_FA26SE251`, `panelforge-fe` (Mobile không can thiệp studio authoring).
> **Trạng thái:** 🚧 Gần xong. AIIMG-01, 02, 04, 06 xong; 05, 07 xong phần chính (2026-12-06). AIIMG-09, 03 và 10 xong ngày 2026-12-07 (TASK-55.1–55.6, §6.8). Còn AIIMG-08: nghiệm thu đầu-cuối trên Postgres (TASK-55.7). Lập và chốt ngày 2026-12-06.

---

## 1. Tổng quan Nghiệp vụ & Các Quyết định Đã Chốt (2026-12-06, Q45)

### 1.1. Ba nguyên tắc đã chốt cho luồng sản xuất ảnh bằng AI
1. **AI xuất ảnh thuần:** Mọi ảnh AI sinh ra là **ảnh tranh thuần không có chữ, không có bong bóng thoại hay SFX vẽ đè lên ảnh**. Chương dùng ảnh AI không bắt buộc phải đi qua công đoạn Letterer trước khi Producer duyệt và bàn giao (Letterer đặt bóng thoại vector & dịch thuật chỉ là tùy chọn nếu Producer có giao việc).
2. **Giữ công tắc AI ở cấp Series (`Series.AiImageLevel`), không làm ở cấp Chapter:** Producer bật/tắt AI sinh ảnh ngay ở cấp **Series** (không thêm cờ mới ở bảng `Chapter`, không sửa `CreateChapterModal`).
3. **Series Bible cũng do AI sinh ảnh dựa vào mô tả của Editor:** Trên các Series bật AI, **Editor** nhập/chỉnh mô tả tạo hình (nhân vật, địa điểm, đạo cụ) để AI sinh ảnh Model Sheet gắn vào `BibleEntryRevision` (`CanonLocked`), sau đó AI đọc Script + chính các Model Sheet này để sinh ảnh cho từng panel chương.

### 1.2. Luồng chuẩn 6 bước

```mermaid
flowchart LR
    P1["1. Producer bật AI ở cấp Series<br/>(Series.AiImageLevel != Off)"] --> W1["2. Writer viết Script<br/>(Page → Panel → ScriptLine + Bible)"]
    P1 --> B1["2b. Editor mô tả tạo hình<br/>→ AI sinh Model Sheet Series Bible"]
    W1 --> E1["3. Editor mở Editor AI Studio<br/>(tab=ai-studio)"]
    B1 --> E1
    E1 --> AI["4. AI đọc Script + Model Sheet Bible<br/>xuất ẢNH THUẦN cho Panel"]
    AI --> E2["5. Editor đối chiếu (Script / Bible / Vision)<br/>& chỉnh Prompt sửa lại"]
    E2 -->|"Chưa đạt"| AI
    E2 -->|"Đạt & Chốt ảnh"| P2["6. Producer duyệt (4-mắt BR-06)<br/>& Bàn giao Publisher"]
```

### 1.3. Ranh giới vai trò sau Q45

| Vai trò | Sở hữu & Thao tác trên Series bật AI | Bị chặn / Gỡ bỏ |
|---|---|---|
| **Producer** | Bật/tắt `Series.AiImageLevel` (khi Studio bật AI), tạo chương, chốt Gate 1, **duyệt kết quả ảnh AI của Editor (tuân thủ 4-mắt BR-06)**, trả sửa kèm ghi chú nếu chưa đạt, **Chốt chương (Gate 3) & Bàn giao Publisher** | Không tự viết kịch bản thay Writer; không tự duyệt ảnh do chính mình sinh |
| **Writer** | Viết Script (`Page -> Panel -> ScriptLine`), bôi đen/gắn liên kết nhân vật/địa điểm/đạo cụ vào Series Bible (`script_line_bible_links`, `chapter_bible_bindings`, `panel_bible_variants`) | Không sinh ảnh AI |
| **Editor** | **Độc quyền sinh ảnh AI thuần** cho **Series Bible** (từ mô tả của Editor) và cho **Panel chương** trên màn hình **Editor AI Studio** (từ Script + Model Sheet Series Bible), đối chiếu (Side-by-side / Version Graph / Vision), **nhập/chỉnh prompt sinh lại**, chọn bản ảnh chốt | Không tự duyệt chương/ảnh mình sinh (4-mắt BR-06); không khóa/bàn giao thay Producer |
| **Artist** | Vẽ tay truyền thống, tách khung tranh (`OpenCvPanelSplitter` / `panelDetection.ts`), tự kiểm Vision Consistency (`ArtistVisualConsistencyPanel`) | **Gỡ hoàn toàn mọi tính năng sinh ảnh AI** (`AiImageDraft`, `RunThumbnail`, `ImagePrompt`, `PanelAiTools`, tải PNG AI, `pf_pending_ai_downloads_v1`, `AiBackgroundQuestionsModal`) |

### 1.4. Vòng đời đầy đủ của một Series sản xuất bằng AI sinh ảnh (End-to-End)

1. **Giai đoạn A — Khởi tạo & Cấu hình Series (Producer):**
   - Studio bật `WorkspaceAiConfig.IsEnabled == true`, cấu hình provider/model sinh ảnh & hạn mức `AiImages` / `AiTokens`.
   - Producer tạo Series hoặc mở `SeriesSettingsView`, bật `Series.AiImageLevel != Off` (**chỉ đặt ở cấp Series**, tuyệt đối không thêm cờ AI ở cấp `Chapter`).
   - Đội hình tối thiểu cho Series dùng AI sinh ảnh là **Producer + Writer + Editor** (không bắt buộc phân công `Artist` / `Letterer`).
2. **Giai đoạn B — Tạo hình Series Bible bằng AI (Writer + Editor):**
   - Tạo `BibleEntry` (`Character` / `Location` / `Prop`) và bộ quy chuẩn phong cách `ConsistencyRules` (Style rules).
   - **Editor** nhập hoặc chỉnh mô tả tạo hình trực tiếp trên màn hình Series Bible để AI sinh **Model Sheet thuần** (nền sạch, không chữ/watermark), xem lại và chỉnh mô tả sinh lại nếu chưa đạt.
   - Sau khi ưng ý, Editor áp ảnh vào `BibleEntryRevision` và khóa `CanonLocked` để làm ảnh tham chiếu nhất quán cho toàn bộ các chương trong Series.
3. **Giai đoạn C — Tiền kỳ & Kịch bản Chương (Producer + Writer):**
   - Producer tạo chương (`PreProduction`); Writer soạn kịch bản `Page -> Panel -> ScriptLine` và gắn liên kết nhân vật/địa điểm/đạo cụ vào Series Bible (`script_line_bible_links`, `chapter_bible_bindings`, `panel_bible_variants`).
   - Producer chốt **Gate 1 (`PreProduction → InProduction`)**: chỉ kiểm kịch bản hợp lệ và `ChapterCastGate` (Bible có bản hiệu lực), **không** chặn bởi việc thiếu `Artist` / `Letterer`.
4. **Giai đoạn D — Sản xuất Ảnh Thuần theo Panel (Editor AI Studio):**
   - Editor mở `tab=ai-studio` trong `EditorChapterProductionView`.
   - Hệ thống nạp `ScriptLines` + `BibleEntryRevision` + Model Sheet `CanonLocked` + `ConsistencyRules` để sinh **ảnh tranh thuần không có chữ, không có bong bóng thoại hay SFX**.
   - Editor đối chiếu (Side-by-side / Slider / Overlay / kiểm Vision Consistency ngay trên `AiImageDraft (Ready)`), sửa Prompt và bấm `Regenerate` (lưu `ParentDraftId` + provenance) cho đến khi đạt → bấm **Chọn làm ảnh chính** (`UseAiImageDraft`) → đủ toàn bộ panel thì gửi Producer duyệt.
5. **Giai đoạn E — Duyệt 4-mắt (BR-06), Chốt chương & Bàn giao (Producer + Publisher):**
   - Producer (phải khác tài khoản Editor đã sinh/chốt ảnh) xem lại toàn bộ trang ảnh AI ở `PostProductionTab`. Nếu chưa đạt: trả sửa kèm ghi chú → quay lại Giai đoạn D.
   - Nếu đạt: Producer duyệt ảnh AI → kiểm **Gate 3 (`ChapterLockGate`)** (mọi panel có nội dung đã có ảnh chốt, không còn draft `Queued`/`Running`, có duyệt 4-mắt, không bị chặn bởi ô Artist/Letterer trống) → `ApproveChapter` → `HandOffChapter` sang Publisher (Letterer đặt bóng thoại/dịch thuật chỉ là tùy chọn nếu Producer giao riêng).

---

## 2. Kiểm tra & Kế hoạch Logic Backend (`PanelForge_FA26SE251` — chưa code)

### 2.1. Sửa 5 lỗi P0/P1 tồn đọng ở hạ tầng sinh ảnh AI hiện tại
1. **[P0] Crash lặp vô hạn `AiImageDraftWorker` khi `panel.SceneId == null`:**
   - *Vị trí:* `PanelForge.Domain/Entities/Ai/AiWorkflowRun.cs:67-68` và `ProcessNextAiImageDraftCommand.cs:103-107`.
   - *Giải pháp:* Bổ sung `or AiWorkflowType.ImageDraft` vào điều kiện miễn `sceneId` tại `AiWorkflowRun.cs:67` (cũng cần cho cả luồng sinh ảnh Series Bible không có `SceneId`/`ChapterId`).
2. **[P0] Vi phạm Unique Index `(RunId, StepIndex)` khi Fallback Model kích hoạt:**
   - *Vị trí:* `CopilotGate.cs:87`, `ProcessNextAiImageDraftCommand.cs:150-194`, `AiAgentStepConfiguration.cs:51`.
   - *Giải pháp:* Thêm tham số `int stepIndex = 1` vào `CopilotGate.RecordStepAsync` và truyền chỉ số tăng dần theo từng lần thử model trong `ProcessNextAiImageDraftCommand`.
3. **[P0] Lệch giới hạn `References.Count` (BE gửi tới 4 vs `PanelForge.AI` chặn > 3):**
   - *Vị trí:* `ProcessNextAiImageDraftCommand.cs:128-143`, `AiImageDraftRules.cs:31`, `PanelForge.AI/Program.cs:109`.
   - *Giải pháp:* Đồng bộ trần `References` (cho phép tối đa 4–5 ảnh: 1 ảnh gốc cần sửa + tối đa 3–4 character sheet từ Series Bible) ở cả BE và `PanelForge.AI`.
4. **[P0] `UseAiImageDraftCommand` thiếu Transaction (`ITransactionalCommand` / `IUnitOfWork`), `LockChapterAsync` & Guard BC-03:**
   - *Vị trí:* `UseAiImageDraftCommand.cs:24, 91-106`, `BalloonFitRules.cs:20-49`.
   - *Giải pháp:* Implement `ITransactionalCommand` (hoặc bọc `_unitOfWork.ExecuteInTransactionAsync`), gọi `_db.LockChapterAsync` trước khi tính `NextVersionAsync`, và kiểm tra trạng thái trang/chương chưa khóa duyệt (BC-03).
5. **[P0/P1] Vượt giới hạn `Prompt.Length > 4000` & nhãn tham chiếu sai trong `GeminiImageGenerator`:**
   - *Vị trí:* `PanelForge.AI/Program.cs:109`, `AiImageDraftRules.cs:82`, `PanelForge.AI/Gateway/ImageGenerators.cs:74`.
   - *Giải pháp:* Bảo đảm tổng độ dài `EditablePrompt + LockedConstraints` không vượt trần kiểm tra (hoặc nâng trần ở `PanelForge.AI`), và phân biệt nhãn loại ảnh tham chiếu trong `ImageReference` (`CharacterSheet` vs `PreviousPanel` vs `EditSource`) thay vì hardcode `"Ảnh tham chiếu nhân vật"` cho tất cả.

### 2.2. Giữ cấu hình AI ở cấp Series (`Series.AiImageLevel`)
- **Không sửa `Chapter` entity**, không thêm cột `AllowAiImageGeneration`, không sửa `CreateChapterCommand` / `CreateChapterModal`.
- Kiểm tra bật AI thông qua `series.AiImageLevel != AiImageLevel.Off` (kết hợp `WorkspaceAiConfig.IsEnabled == true`).
- Rà soát `SeriesSettingsView` & `UpdateSeriesCommand`: đơn giản hóa thông điệp UI từ "nháp theo công đoạn Artist" sang "Bật sinh ảnh AI (Editor sinh ảnh Bible & Chương)". Không ép buộc cấu hình `PipelineStage.AiImageTool` cho các stage vẽ tay của Artist.

### 2.3. Chuyển quyền sinh ảnh sang `Editor` & Gỡ hoàn toàn khỏi `Artist`
1. **Gỡ khỏi `Artist`:**
   - Trên `AiImageDraftsController`: chặn `WorkspaceRole.Artist` ở toàn bộ endpoint (`Create`, `Preview`, `CreateBatch`, `Use`, `Regenerate`, `Discard`, `Download`, `DownloadPage`), trả `403 Forbidden`.
   - Chặn `WorkspaceRole.Artist` trên `POST /api/series/{seriesId}/ai/thumbnail` (`RunThumbnailCommand.cs:69-71`) và `AiWorkflowType.Artist` / `AiSuggestionKind.ImagePrompt` (`AiWorkflowPolicy.cs:20,36,46`).
   - Giữ nguyên quyền của Artist trên `POST /api/panels/{panelId}/check-image-consistency` (tự kiểm Vision) và `POST /api/pages/{pageId}/split-artwork` (tách khung).
2. **Mở cho `Editor` không phụ thuộc `StageTask` của Artist:**
   - Trong `CreateAiImageDraftCommand`, `UseAiImageDraftCommand`, `DiscardAiImageDraftCommand`:
     - Kiểm `series.AiImageLevel != AiImageLevel.Off` (`403 AI_DISABLED` nếu tắt).
     - Kiểm quyền `Editor` (hoặc `Producer` cấu hình/dự phòng — vẫn tuân thủ 4-mắt BR-06 khi duyệt) qua `HasSeriesRoleAsync`.
     - **Gỡ bỏ** bắt buộc `ThumbnailRules.HeldStageAsync` (không đòi Editor giữ ô vẽ Artist).
     - **Gỡ bỏ** chặn `MustBeMonochrome` / cấm `Finished` cho `Purpose == Draft` khi Editor sinh ảnh chương hoặc ảnh Series Bible.

### 2.4. Sinh ảnh Model Sheet Series Bible bằng AI dựa trên mô tả của Editor
Hiện tại `Series Bible` chỉ hỗ trợ `Artist` upload ảnh thủ công hoặc `Writer` sinh text nháp (`RunBibleStubDraft`). Kế hoạch bổ sung luồng AI sinh ảnh cho Bible:

1. **Dữ liệu & Lưu trữ:**
   - Mở rộng `AiImageDraft` (hoặc thêm bảng/cột nullable `BibleEntryId`, `BibleRevisionId`, `TargetKind = Panel | BibleEntry`) cho phép tạo draft nhắm vào một `BibleEntry` (`Character` / `Location` / `Prop`) của Series; cho phép `ChapterId`/`PageId`/`PanelId` nullable khi `TargetKind == BibleEntry` (và hỗ trợ cả `AiWorkflowRun` không gắn Chapter/Scene).
2. **Logic sinh ảnh (`CreateBibleAiImageDraftCommand` / `ProcessNextAiImageDraftCommand`):**
   - Chỉ `Editor` của Series được gọi khi `series.AiImageLevel != AiImageLevel.Off` (`403` cho role khác).
   - Input nhận: `entryId`, mô tả tạo hình của Editor (`description` / `artistNotes` / `prompt`), `style` / `aspectRatio` (ví dụ Character turnaround/portrait, Location sheet, Prop sheet), và tùy chọn ảnh tham chiếu của biến thể trước (khi tạo biến thể mới như "Lúc nhỏ" từ bản gốc).
   - Prompt ràng buộc **ảnh Model Sheet thuần** (nền sạch, rõ khuôn mặt/trang phục/đạo cụ, không text/watermark/bong bóng thoại).
   - Kiểm tra 2 MB storage pre-check, quota `AiImages` & token, provenance (`provider`, `model`, `seed`, `promptHash`) dùng chung hạ tầng `AiImageDraftWorker`.
3. **Áp dụng vào Series Bible (`UseBibleAiImageDraftCommand`):**
   - Editor xem preview, chỉnh mô tả/prompt và `Regenerate` nhiều lần nếu cần.
   - Khi bấm **Dùng cho mục Bible**, tạo `Asset` (CAS SHA-256, `Origin = AiGenerated`) và tạo/cập nhật `BibleEntryRevision` kèm ảnh Model Sheet mới (và ghi `SourceAiImageDraftId` / provenance); Editor có thể duyệt khóa `CanonLocked` ngay sau khi kiểm tra đạt để mọi chương dùng được làm tham chiếu.

### 2.5. Nối dữ liệu `Script → Panel → Series Bible` & Ràng buộc Xuất Ảnh Thuần
1. **Đọc Script trực tiếp cho Panel (`AiImageDraftRules.LoadSceneAsync`):**
   - Truy vấn `Panel` (`Direction`, `BoundingBox`, `ReadingOrder`, `SceneId`), toàn bộ `ScriptLine` thuộc panel (`Where(l => l.PanelId == panelId)` theo `LineOrder`: `Action`, `Dialogue`, `Thought`, `Narration`, `Sfx`, `SpeakerLabel`), kèm `Scene.Heading`/`Scene.Summary`, `Chapter.Outline`, `Series.StoryArc`, `ConsistencyRules` (Style rules).
2. **Đọc Series Bible hiệu lực cho Panel (`LoadCharactersAsync` + `LoadSheetsAsync`):**
   - Gom `BibleEntryId` từ `ScriptLineBibleLinks` của các dòng trong panel + `SpeakerLabel` khớp `BibleEntry.NormalizedName` + `PanelBibleVariants` + `ChapterBibleBindings` (`BR-15`, bỏ qua `IsCrowd`).
   - Đọc đặc tả ngoại hình từ `BibleEntryRevision.SnapshotJson` (`Description`, `ArtistNotes`) thay vì `entry.Description` cũ; đính kèm ảnh Model Sheet (kể cả Model Sheet do AI sinh cho Bible) vào `References` gửi sang `PanelForge.AI`.
3. **Ép quy tắc Ảnh Thuần trong Prompt:**
   - Trong `AiImageDraftRules.LockedConstraints`: luôn chèn chỉ thị bắt buộc xuất **ảnh minh họa thuần không có chữ, không có khung thoại, không có bong bóng thoại, không có hiệu ứng chữ SFX, không có watermark** (*pure text-free manga/webtoon panel illustration, strictly no speech bubbles, no text, no captions, no SFX lettering*).
   - Tách riêng phần hội thoại trong `ScriptLine` vào ngữ cảnh biểu cảm/hành động nhân vật (để AI hiểu biểu cảm và tương tác của nhân vật khi nói), nhưng **không yêu cầu AI vẽ chữ thoại lên tranh**.
4. **Nâng cấp đối chiếu & prompt sửa lại (`Regenerate` + Vision trên Draft):**
   - `POST /api/series/{seriesId}/ai-image-drafts/{draftId}/regenerate`: mở rộng nhận `string? EditedPrompt` và `bool UseParentAsReference = true` (cho phép gửi ảnh `ParentDraft` kèm Model Sheet Series Bible sang `GeminiImageGenerator` để sửa trực tiếp theo prompt của Editor).
   - Bổ sung kiểm tra **Vision Consistency trên nháp `AiImageDraft (Ready)`** (`POST /api/series/{seriesId}/ai-image-drafts/{draftId}/check-consistency`) để Editor đối chiếu sai lệch nhân vật với Model Sheet Series Bible trước khi bấm chốt `Use`.

### 2.6. Gate 1, Chốt ảnh & Producer Duyệt (4-mắt BR-06) + Bàn giao
1. **Gate 1 (`StartChapterProductionCommand`):**
   - Khi `series.AiImageLevel != AiImageLevel.Off`: cho phép chuyển `ChapterStatus: PreProduction → InProduction` mà **không bắt buộc có `artistStages` hay phân công `Artist` / `Letterer`**. Vẫn kiểm `Script` hợp lệ (`InReview` → `Frozen`) và `ChapterCastGate.EvaluateStartAsync` (Bible có bản hiệu lực).
2. **Chốt ảnh vào Panel (`UseAiImageDraftCommand` & `FinalArtwork`):**
   - Gắn `AssetReference` vào stage AI / stage hiển thị cuối của pipeline để `FinalArtwork.SelectAsync` và `ChapterSnapshotBuilder` nhận diện đủ mọi panel/trang khi đọc chương, export và phát hành (ảnh thuần, không đòi hỏi bóng thoại Letterer).
3. **Producer duyệt & bàn giao (`ApproveChapterCommand`, `ChapterLockGate`, 4-mắt BR-06):**
   - **Quy tắc 4-mắt BR-06:** Với ảnh AI do **Editor** sinh & chốt, **Producer** là người duyệt từng trang/chương và có thể trả sửa (ghi chú yêu cầu Editor chỉnh prompt lại).
   - Cập nhật `ConfirmChapterReviewCommand` & `ChapterLockGate.cs`:
     - Trên Series bật AI có chương dùng ảnh AI: không chặn bởi `TASK_GRID_NOT_APPROVED` của ô Artist/Letterer trống và bỏ cảnh báo `PAGES_WITHOUT_WORK` theo Artist/Letterer; thay bằng kiểm:
       1. Mọi Panel có nội dung của chương đều đã có ảnh AI được Editor chốt (`AssetReference`);
       2. Không còn `AiImageDraft` ở trạng thái `Queued`/`Running` (và cảnh báo nếu còn `Ready` chưa quyết định);
       3. Đã có quyết định duyệt của **Producer** (khác người dùng Editor đã tạo/chốt ảnh).
   - Đủ điều kiện Gate 3 → Producer bấm `ApproveChapter` (`ChapterApproved`) và `HandOffChapter` (`ChapterHandedOff`) sang Publisher bình thường.

### 2.7. Bảng Hợp đồng API dự kiến (Tóm tắt)

| Endpoint | Thay đổi dự kiến |
|---|---|
| `POST /api/series/{seriesId}/bible/entries/{entryId}/ai-image-drafts` *(Mới)* | **Editor** nhập/chỉnh mô tả tạo hình để AI sinh Model Sheet Series Bible; hỗ trợ `preview`, `use` (gắn vào `BibleEntryRevision`), `discard`, `regenerate`. |
| `POST /api/series/{seriesId}/panels/{panelId}/ai-image-drafts` (+ `/preview`, `/batch`, `/use`, `/discard`, `/regenerate`) | Đổi RBAC: **chỉ `Editor`**, chặn `Artist` (`403`). Đọc ngữ cảnh từ Script + Series Bible, ép xuất **ảnh thuần**. `Regenerate` nhận thêm `editedPrompt` & `useParentAsReference`. |
| `POST /api/series/{seriesId}/ai-image-drafts/{draftId}/check-consistency` *(Mới)* | Chạy Vision Consistency so `AiImageDraft (Ready)` với Model Sheet Series Bible trước khi chốt. |
| `POST /api/chapters/{chapterId}/ai-pages/{pageId}/review` *(hoặc mở rộng TaskGrid review)* | Cho phép **Producer** duyệt hoặc yêu cầu Editor sửa lại ảnh AI của trang/chương (kiểm 4-mắt BR-06). |
| `POST /api/series/{seriesId}/ai/thumbnail` & `AiWorkflowType.Artist` | Gỡ/chặn `Artist` (`403`), hợp nhất vào luồng Editor AI Studio. |

---

## 3. Kế hoạch Xây dựng Màn hình mới cho Editor (`Editor AI Studio` & Bible AI — chưa code)

### 3.1. Routing & Vị trí trong Kiến trúc 4 cấp (`17_CONTRIBUTOR_SCREENS_PLAN.md`)
- **Màn hình chương (`EditorChapterProductionView`):**
  - URL: `/workspaces/:workspaceId/series/:seriesId/production?chapter=<chapterId>&tab=ai-studio&page=<n>`
  - Mở rộng `ProductionTab` trong `src/app/routePaths.ts` thêm `'ai-studio'`.
  - **Điều kiện hiển thị:** Tab **Sinh ảnh AI** (`ai-studio`) chỉ hiển thị khi `series.aiImageLevel !== 'Off'`, đặt ngay sau tab `Kịch bản (script)` và trước `Duyệt trang (review)`.
  - Bật `canvasAutoCollapse` khi `tab === 'ai-studio'` để thu gọn `ChapterRail` ở độ rộng `1024–1599px` (không thêm mục sidebar thừa).
- **Màn hình Series Bible (`EditorSeriesBibleView` / `BibleEntryReviewPanel`):**
  - Bổ sung panel **"Sinh Model Sheet bằng AI"** cho **Editor** khi `series.aiImageLevel !== 'Off'` — nhập mô tả nhân vật/địa điểm/đạo cụ, sinh nháp ảnh thuần Model Sheet, xem lại & chỉnh mô tả sinh lại, bấm **Áp dụng làm Model Sheet** (gắn vào `BibleEntryRevision` và khóa `CanonLocked`).

### 3.2. Thiết kế Bố cục 3 cột cho `Editor AI Studio` (`DESIGN_RULES.md §3.4`)

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Toolbar (PageHeader / Studio Bar): [Trang 1 ▾] · Tiến độ: 4/6 panel đã chốt · Ảnh thuần│
│                                    [✦ Sinh hàng loạt]   [Gửi Producer duyệt]           │
├──────────────────┬──────────────────────────────────┬──────────────────────────────────┤
│ CỘT TRÁI (w-72)  │ VÙNG GIỮA (flex-1)               │ CỘT PHẢI (w-80 / w-96, tone="ai")│
│                  │                                  │                                  │
│ 1. Panel trang   │ [Xem đơn | So mẫu Bible | So bản]│ • Nhân vật Bible tham chiếu      │
│  [P1] Đã chốt ✓  │ ┌──────────────────────────────┐ │   [An v2 🔒] [Bà Lan v1 🔒]      │
│  [P2] Chờ chọn   │ │                              │ │ • Prompt sinh ảnh thuần (sửa đc) │
│  [P3] Cần sửa !  │ │    AuthenticatedImage        │ │   [Textarea...]                  │
│                  │ │    + ImageViewerLightbox     │ │ • Ràng buộc ảnh thuần (chỉ đọc)  │
│ 2. Kịch bản      │ │                              │ │ • [✦ Sinh ảnh] / Chỉnh sửa nhanh │
│  (đọc từ Script) │ └──────────────────────────────┘ │   [✓ Sửa dựa trên ảnh đang xem]  │
│                  │ Filmstrip lịch sử draft của panel│ • Provenance: provider · model   │
│ 3. Mẫu Series    │ [v1] [v2 (đang xem)] [v3]        │   · seed · promptHash            │
│    Bible         │ [Kiểm tra Vision Consistency]    │ • [Chọn làm ảnh chính] [Bỏ nháp] │
└──────────────────┴──────────────────────────────────┴──────────────────────────────────┘
```

### 3.3. Quy chuẩn UI, Primitives & Tái sử dụng (`src/shared/ui/`)
- **Primitives bắt buộc:** `PageHeader`, `SectionHeader`, `Card`, `CardHeader`, `CardBody`, `Button` (`variant="ai"` + `Sparkles` cho sinh ảnh AI, `variant="primary"` cho CTA cam `Gửi Producer duyệt`), `Badge`, `StatusBadge`, `Tabs`/`SegTabs`, `Field`, `Textarea`, `EmptyState`, `Skeleton`, `Spinner`, `Alert`, `ConfirmDialog`, `Drawer`. Không phá vỡ `src/shared/ui/` và tuân thủ `studio-tokens.css` + i18n VI/EN (`npm run i18n:check`).
- **Thành phần tái sử dụng / tách shared:**
  1. Di chuyển `PanelModelSheetBlock` (`src/roles/artist/components/desk/PanelModelSheetBlock.tsx`) lên `src/shared/features/series-bible/PanelModelSheetBlock.tsx` để dùng chung giữa Artist (chương vẽ tay) và Editor AI Studio.
  2. Tái dùng `AuthenticatedImage`, `ImageViewerLightbox`, `AiVersionGraphModal` (3 chế độ `side-by-side` / `slider` / `overlay`), `VisualChecksTab`.
  3. Tạo module sạch tại `src/roles/editor/views/ai-studio/`: `EditorAiStudioTab.tsx`, `AiPanelListColumn.tsx`, `AiCompareViewport.tsx`, `AiPromptInspector.tsx`, và component `BibleAiSheetGenerator.tsx` cho màn `EditorSeriesBibleView`.
- **Cập nhật Producer UI đi kèm:**
  - `SeriesSettingsView.tsx`: giữ công tắc `Series.AiImageLevel` ở cấp Series, cập nhật mô tả nhãn phù hợp luồng mới (Editor sinh ảnh Bible & Chương thuần, Producer duyệt).
  - `PreProductionTab.tsx` (Gate 1): hiển thị trạng thái "Series đang bật AI ảnh thuần" và cho phép bắt đầu sản xuất không cần phân công Artist/Letterer.
  - `PostProductionTab.tsx`: bổ sung khối duyệt 4-mắt cho trang/ảnh AI của Editor (`Duyệt ảnh AI` / `Yêu cầu Editor sửa lại` kèm lý do) trước khi `Chốt chương` → `Bàn giao Publisher`.

---

## 4. Kế hoạch Gỡ phần sinh ảnh AI khỏi Artist (`panelforge-fe` — chưa code)

### 4.1. Danh sách chính xác phần PHẢI GỠ khỏi Artist

| File FE | Thành phần / Code cần gỡ |
|---|---|
| `src/roles/artist/views/ArtistDeskView.tsx` | Import & render `<PanelAiTools />`, `<AiBackgroundQuestionsModal />`, `AiImageLevel`, `seriesAiImageLevel`, theo dõi `pf_pending_ai_downloads_v1` (`pendingAiDownloadRev`, `declineDownloadedAi`), banner `artist-desk-decline-ai-bar`, tham số thứ 8 vào `uploadArtwork`, gọi `getAiBackgroundQuestions`. |
| `src/roles/artist/components/desk/ArtistDeskInspector.tsx` | Tab `'ai'` (`inspector-tab-ai`), props AI (`aiPanel`, `canUsePanelAi`, `aiImageLevel`, `currentStageTool`, `aiNameById`, `chapterVersion`, `readingDirection`, `onReloadArtworks`) và nhánh render `<PanelAiTools />`. |
| `src/shared/features/ai-agents/PanelAiTools.tsx` | Gỡ hoàn toàn (không còn nút `ImagePrompt`, `RunThumbnail` hay nháp ảnh AI trên bàn Artist). |
| `src/shared/features/ai-agents/AiBackgroundQuestionsModal.tsx` | Gỡ hoàn toàn (chỉ tồn tại cho luồng Artist tải ảnh AI về vẽ đè). |
| `src/shared/features/collaboration/ArtworkPanel.tsx` | Gỡ `pf_pending_ai_downloads_v1` subscription, checkbox `artwork-panel-decline-ai-box` và tham số `declineDownloadedAi` khi Artist upload. *(Giữ badge nguồn AI read-only).* |
| `src/shared/features/collaboration/TaskGridWorkCards.tsx` | Gỡ gọi `getAiBackgroundQuestions` và `<AiBackgroundQuestionsModal />` khi submit lô việc Artist. |
| `src/services/aiImageDrafts.service.ts` & `src/services/artwork.service.ts` | Gỡ toàn bộ helper `localStorage` `pf_pending_ai_downloads_v1` và tham số `declineDownloadedAi` ở `uploadArtwork`. *(Giữ nguyên toàn bộ HTTP API client của `aiImageDraftsService` cho Editor).* |
| `src/roles/artist/components/desk/ArtworkVersionStrip.tsx` | Gỡ `aiDownloadDraftIds` / `declineDownloadedAi` helpers; chỉ giữ strip xem/khôi phục phiên bản vẽ tay. |
| Unit tests liên quan | Cập nhật `ArtistDeskView.test.tsx`, `ArtistDeskInspector.test.tsx`, `ArtworkPanel.test.tsx`, `aiImageDrafts.service.test.ts`, `artwork.service.test.ts`, gỡ `AiBackgroundQuestionsModal.test.tsx`. |

### 4.2. Danh sách phần PHẢI GIỮ LẠI cho Artist
- **Tách khung tự động (OpenCV/XY-cut):** `detectPanelsFromSketchImage`, `handleAutoDetectPanels`, `handleRecutPanels`, `panelService.splitArtwork`, `panelDetection.ts`, `SplitPanelStrip.tsx`, `PanelFrameOverlay.tsx`, `ArtistLayoutToolbar.tsx`.
- **Tự kiểm nhất quán hình ảnh (Vision Consistency):** `ArtistVisualConsistencyPanel.tsx`, `handleSelfCheckSelectedPanel`, tab `'vision'` trong `ArtistDeskInspector.tsx`.
- **Vẽ tay & Tham chiếu:** `ArtistCanvasViewport`, `ArtworkCanvas`, `ArtworkCanvasDropzone`, `ArtworkVersionStrip` (restore v1/v2), `ArtistScriptReader`, `PanelModelSheetBlock` (dùng từ `shared`), `ChangeRequestRegionOverlay`, `SafeZoneOverlay`, `LetteringBalloonOverlay`.

---

## 5. Lộ trình Triển khai & Tiêu chí Nghiệm thu

### 5.1. Lộ trình Triển khai theo Pha

| Mã Task | Pha | Phạm vi | Nội dung chính |
|---|---|---|---|
| `AIIMG-01` ✅ (BE `5345cd14`, 2026-12-06) | Pha 1 (BE) | `PanelForge.Domain` / `AI` / `Application` | Vá 5 lỗi P0/P1 hạ tầng (`ImageDraft` `SceneId`, `stepIndex` fallback, `References.Count`, `UseAiImageDraft` transaction + lock, trần Prompt & label Gemini). |
| `AIIMG-02` ✅ (BE `830594bd`, FE `ce664b0b`, 2026-12-06) | Pha 1 (BE) | `Bible` + `AiImages` | `ai_image_drafts` nhận mục Bible (`bible_entry_id`, chapter/page/panel nullable, check constraint đúng một đích). Editor sinh Model Sheet từ mô tả của Writer + yêu cầu thêm; worker sinh không cần `AiWorkflowRun` (run bắt buộc có Chapter), lượt gọi ghi thẳng `AiUsageRecord`. "Dùng" chép ảnh vào kho Bible theo SHA và **nộp làm Concept** cho bản hiện hành (không tự khoá Canon: Editor khác xác nhận, BR-06); bản đã khoá Canon → 409. |
| `AIIMG-03` ✅ (BE `fbb07443`, FE `5532b3c0`, 2026-12-07) | Pha 1 (BE) | `AiImageDraftRules` + `Regenerate` | Nối ngữ cảnh thật `ScriptLines` + `ScriptLineBibleLinks` + `BibleEntryRevision.SnapshotJson`; ép ràng buộc **ảnh thuần** (không chữ/bóng thoại); nâng cấp `Regenerate` (`EditedPrompt` + `UseParentAsReference`) + Vision Consistency trên `AiImageDraft`. |
| `AIIMG-04` ✅ (BE `1669f316`, `919064fc`, `61e9b7a6`) | Pha 1 (BE) | `AiImageDraftsController`, `AiWorkflowPolicy`, `Gate 1/3` | Chỉ Editor sinh/chốt ảnh (Artist, Producer 403). Gate 1: Series bật AI bắt đầu sản xuất không cần giao Artist (không tạo lưới). Producer duyệt từng trang (`ai_page_reviews`, append-only, người sinh/chốt ảnh không tự duyệt, BR-06); Gate 3 chặn `AI_PAGES_NOT_APPROVED`. Còn mở: Download / RunThumbnail vẫn theo ô Artist. |
| `AIIMG-05` ✅ phần chính (FE `2fec835e`) | Pha 2 (FE) | `Artist` cleanup | Đã gỡ khối nháp ảnh AI khỏi bàn Artist (`AiImageDraftsSection`, props liên quan trong `PanelAiTools`). Chưa gỡ: công cụ prompt/thumbnail, `AiBackgroundQuestionsModal`, `pf_pending_ai_downloads_v1`. |
| `AIIMG-06` ✅ (FE `02998e7c`, `ff659659`) | Pha 2 (FE) | `Producer` UI | Một công tắc AI ở modal tạo Series và Cài đặt Series; màn `/series/:id/ai-images` của Producer: bảng tiến độ theo chương, hàng duyệt trang (Duyệt / Trả sửa kèm lý do), model ghim, số liệu dùng ảnh. Gate 1 cho Series AI không cần giao Artist. |
| `AIIMG-07` ✅ phần chính (FE `02998e7c`, `ff659659`, `ce664b0b`) | Pha 2 (FE) | `Editor Bible AI` + `Editor AI Studio` | AI Studio là màn riêng `/series/:id/ai-images` (3 cột chương/trang/panel · ảnh + dải nháp · kịch bản/prompt/chốt/bỏ), báo trang bị Producer trả sửa; tab **Model Sheet Bible** (chọn mục, sinh, nộp làm Concept). Vision trên nháp, sinh lại có tham chiếu và so nháp đã thêm ở AIIMG-03 (2026-12-07). |
| `AIIMG-08` | Pha 3 (QA) | `Unit & E2E` | Chạy module tests: `run_module_tests.ps1 -Module ai,bible,chapter,consistency,release`; FE `tsc --noEmit`, `npm run i18n:check`, Vitest theo các spec bị tác động. |
| `AIIMG-09` ✅ (BE `fbb07443`, FE `842f6b5d`, 2026-12-07) | Pha 2 (BE+FE) | `ai-progress` + màn AI sinh ảnh | Bước **Kịch bản** trong luồng chương AI, dùng luồng thường (§6.8). |
| `AIIMG-10` ✅ (BE `76e2a08f` + `c410c4b1`, FE `e07556a3`, 2026-12-07) | Pha 2 (BE+FE) | `Artist` cleanup còn sót | Gỡ nốt quyền và UI sinh ảnh AI khỏi Artist (§4.1, §6.8 mục 8). |

### 5.2. Tiêu chí Nghiệm thu (Acceptance Criteria / DoD)
- **RBAC:** Tài khoản `Artist` nhận `403` trên mọi endpoint sinh ảnh AI; bàn vẽ Artist không còn `PanelAiTools`, `AiBackgroundQuestionsModal`, `pf_pending_ai_downloads_v1`, nhưng giữ nguyên tách khung (OpenCV) và tự kiểm Vision.
- **Công tắc cấp Series:** Schema `Chapter` và `CreateChapterModal` không thay đổi; khi `Series.AiImageLevel == Off`, tab `ai-studio` và khối Bible AI ẩn, còn API trả `403 AI_DISABLED`.
- **Series Bible AI:** Editor sinh được Model Sheet thuần từ mô tả → áp vào `BibleEntryRevision` → khóa `CanonLocked` → ảnh Model Sheet tự động xuất hiện trong `References` khi sinh ảnh Panel chương.
- **Ảnh thuần & Prompt:** Mọi prompt cho Panel và Series Bible đều mang ràng buộc ảnh thuần không chữ/bong bóng thoại/SFX; `Regenerate` nhận `EditedPrompt` + `UseParentAsReference` và lưu đầy đủ `ParentDraftId` + provenance.
- **4-mắt & Gate 1/3:** Producer khởi động sản xuất, duyệt và bàn giao chương ảnh AI thành công mà không cần phân công Artist/Letterer; hệ thống chặn tự duyệt nếu `Producer == Editor` đã tạo/chốt ảnh (BR-06).

---

## 6. Luồng đã triển khai (2026-12-06) & Đối chiếu kế hoạch

> Ghi theo code trên `trungkien` (BE `830594bd`, FE `ce664b0b`). Mục này là luồng thật; §1–§4 là kế hoạch gốc.

### 6.1. Luồng thật: Editor tạo → tự đối chiếu, sửa → chốt (nộp) → Producer duyệt / trả sửa → Producer chốt chương & bàn giao

```mermaid
flowchart TD
    A["Producer bật AI cho Series<br/>(công tắc ở modal tạo Series / Cài đặt Series)"] --> B["Writer viết định nghĩa mục Bible<br/>+ kịch bản chương"]
    B --> C["Editor · AI Studio · tab Model Sheet Bible<br/>sinh Model Sheet từ mô tả của Writer + yêu cầu thêm"]
    C -->|"Nộp làm Concept"| D["Editor KHÁC xác nhận → khoá Canon (BR-06)"]
    B --> E["Producer bắt đầu sản xuất (Gate 1)<br/>không cần giao Artist, không tạo lưới việc"]
    D --> F
    E --> F["Editor · AI Studio · tab Ảnh panel<br/>chương → trang → panel: Sinh ảnh / Sinh lại kèm yêu cầu"]
    F --> G["Editor xem nháp, Bỏ hoặc Chốt làm ảnh chính<br/>(ảnh gắn vào bước vẽ Artist cuối)"]
    G -->|"Trang đủ ảnh chốt, không còn job chạy"| H["Trang tự chuyển 'Chờ duyệt'"]
    H --> I["Producer · màn AI sinh ảnh<br/>bảng tiến độ chương + hàng duyệt trang"]
    I -->|"Trả sửa (bắt buộc lý do)"| J["Editor thấy lý do trên AI Studio"]
    J --> F
    I -->|"Duyệt (người sinh/chốt ảnh không tự duyệt)"| K["Trang 'Đã duyệt'"]
    K -->|"Mọi trang đã duyệt"| L["Gate 3 hết chặn AI_PAGES_NOT_APPROVED<br/>Producer ApproveChapter → HandOffChapter → Publisher"]
    G -.->|"Editor chốt lại ảnh sau khi duyệt"| H
```

Trạng thái trang (`AiPageState`): `Empty` → `InProgress` → `AwaitingReview` → `Approved` / `ChangesRequested`. Quyết định duyệt lưu append-only trong `ai_page_reviews`; chốt ảnh mới sau quyết định làm quyết định đó hết hiệu lực (trang quay về chờ duyệt), không sửa dòng cũ.

### 6.2. Đối chiếu với kế hoạch

| Bước kế hoạch | Kế hoạch (§1–§3) | Đã làm | Ghi chú |
|---|---|---|---|
| Công tắc AI | Ở cấp Series | ✅ Đúng | Một công tắc bật/tắt (bật = `DraftPerStep`), ở modal tạo Series và Cài đặt Series (quyết định của user) |
| Vị trí AI Studio | Tab `ai-studio` trong `EditorChapterProductionView` | 🔀 Khác | Màn riêng `/series/:id/ai-images` + mục sidebar, dùng chung cho Editor và Producer (quyết định của user) |
| Model Sheet Bible: mô tả | Editor nhập mô tả tạo hình | 🔀 Khác | Lấy định nghĩa của **Writer** (BIB-10, Q19 Writer định nghĩa mục) + **yêu cầu thêm** của Editor |
| Model Sheet Bible: áp dụng | Editor áp vào revision và **tự khoá Canon** | 🔀 Khác | Nộp làm **Concept**; Editor khác khoá Canon (BR-06, luật sẵn có). Series chỉ có 1 Editor cần cờ `AllowSoloCreatorReview` |
| Bible AI và `AiWorkflowRun` | Run không gắn Chapter/Scene | 🔀 Khác | Không tạo run (cột `chapter_id` của run bắt buộc, có FK); lượt gọi ghi thẳng `AiUsageRecord`, nguồn gốc ở nháp + sự kiện Concept |
| Quyền sinh/chốt ảnh | Chỉ Editor, Artist 403 | ✅ / ⚠️ | Sinh, chốt, Model Sheet: chỉ Editor. **Còn mở:** Download, DownloadPage, RunThumbnail, AiWorkflowType.Artist vẫn theo ô Artist |
| Ngữ cảnh prompt panel | ScriptLines + Bible links + SnapshotJson | ✅ Đã làm (2026-12-07) | Khối `Panel script` (bỏ SFX) + mô tả Bible theo bản hiệu lực, bỏ mục đám đông (AIIMG-03) |
| Đối chiếu & sửa | Side-by-side / Vision / Regenerate có tham chiếu | ✅ Đã làm (2026-12-07) | Vision trên nháp (chỉ tham khảo), sinh từ ảnh đang xem, so nháp bằng `AiVersionGraphModal` (AIIMG-03) |
| "Gửi Producer duyệt" | Nút gửi rõ ràng | 🔀 Khác | Không có nút: trang **tự** sang "Chờ duyệt" khi đủ ảnh chốt và không còn job chạy |
| Gate 1 | Không cần Artist/Letterer | ✅ Đúng | `pageAssignments` rỗng chỉ cho Series bật AI; không tạo lưới việc |
| Duyệt 4-mắt | Producer duyệt/trả sửa trong `PostProductionTab` | ✅ / 🔀 | Duyệt theo **trang**, trên màn AI sinh ảnh (không ở `PostProductionTab`). Endpoint `POST /api/chapters/{id}/pages/{pageId}/ai-review` (khác tên dự kiến) |
| Gate 3 | Đủ ảnh chốt, không còn Queued/Running, Producer đã duyệt; **cảnh báo** nháp Ready chưa quyết | ✅ / ⚠️ | Chặn `AI_PAGES_NOT_APPROVED` gồm cả 3 điều kiện. Chưa có cảnh báo nháp Ready còn treo |
| Bàn giao | `ApproveChapter` → `HandOffChapter` | ✅ Giữ nguyên | Dùng lệnh sẵn có; `ApproveChapter` vẫn chạy kiểm nhất quán kịch bản. Chưa chạy thử đầu-cuối trên Postgres |
| Gỡ AI khỏi Artist | Gỡ toàn bộ (§4.1) | ⚠️ Một phần | Đã gỡ khối nháp ảnh. Còn: công cụ prompt/thumbnail, `AiBackgroundQuestionsModal`, `pf_pending_ai_downloads_v1`, `PanelModelSheetBlock` chưa chuyển sang shared |

### 6.3. Khoảng trống của luồng (cần quyết hoặc làm tiếp)
1. **Thông báo:** duyệt / trả sửa trang và Model Sheet sinh xong chưa gửi thông báo; `ReviewAiPage` chưa gọi `TaskGridAutomation` nên Producer không được báo "chương đủ điều kiện chốt" như chương thường.
2. **Nộp có chủ đích:** hiện trang tự chờ duyệt khi đủ ảnh. Nếu muốn Editor "nộp" rõ ràng (để còn thử thêm nháp trước khi Producer thấy), cần thêm hành động "Gửi duyệt trang / chương".
3. **Series 1 Editor:** Model Sheet nộp xong không khoá Canon được nếu không bật `AllowSoloCreatorReview`.
4. ~~**Quyền Artist còn sót** ở Download / RunThumbnail và phần UI Artist liệt kê ở §4.1.~~ Đã gỡ 2026-12-07 (AIIMG-10).
5. ~~**AIIMG-03**~~ xong 2026-12-07. Còn **AIIMG-08** (chạy migration + luồng đầu-cuối trên Postgres).

### 6.4. Quyết định 2026-12-06 (luồng sản xuất bằng AI) và trạng thái

User chốt 8 điểm cho Series bật AI. Đã làm ở BE `625a719b`, FE `f6ec39bc` (`trungkien`), trừ điểm 8.

| # | Quyết định | Trạng thái |
|---|---|---|
| 1 | Editor **tự khoá Canon** cho Model Sheet AI (không cần Editor thứ hai) | ✅ `ConfirmBibleEntryRevision` cho tự khoá khi Series bật AI và Concept hiện hành là nháp Model Sheet AI đã dùng (`used_bible_revision_id` + sha khớp). Audit `CANON_LOCK_SELF_APPROVED` có `aiModelSheet: true`. FE: nút "Khoá Canon" ở tab Model Sheet Bible |
| 2 | Producer **không duyệt lại** Canon, chỉ nhận thông báo + audit | ✅ Thông báo `BibleCanonSelfLocked` cho Producer/Owner |
| 3 | Editor **nộp cả chương**, chỉ khi mọi trang đủ ảnh chốt và không còn job chạy | ✅ `POST /api/chapters/{id}/ai-submission`; 409 nếu còn trang thiếu ảnh / đang sinh / bị trả chưa sửa. Thông báo `AiChapterSubmitted` cho Producer |
| 4 | Sau khi nộp, ảnh **bị khoá**; Editor bấm **"Chỉnh sửa"** để rút về | ✅ Sinh / chốt nháp panel trả 409 `AI_CHAPTER_SUBMITTED` khi chương đã nộp hoặc bị trả; `POST .../ai-submission/reopen`. Duyệt cũ giữ hiệu lực ở trang không đổi ảnh |
| 5 | Producer **trả từng trang** kèm lý do | ✅ Chỉ duyệt / trả khi chương đã nộp (409 `AI_CHAPTER_NOT_SUBMITTED`). Trả sửa báo Editor (`AiPageReturned`); chương sang `Returned` |
| 6 | Producer **"Duyệt cả chương"**: duyệt nốt các trang rồi khoá chương (Gate 3); bàn giao vẫn riêng | ✅ `POST /api/chapters/{id}/ai-review/approve-all` (bốn mắt BR-06) rồi FE gọi `ApproveChapter` |
| 7 | Nháp chưa dùng giữ lại, **tự bỏ khi chương được duyệt** | ✅ `ApproveChapter` của Series AI chuyển nháp `Ready` của chương sang `Discarded` (hết hạn) và báo Editor (`AiChapterApproved`) |
| 8 | **AI sinh lời thoại + SFX** | ✅ (v1) User chọn **lớp chữ tự động**, làm **trước khi nộp**. Editor của Series AI mở bàn chữ (`letterer/desk`), nút "Tạo lớp chữ tự động" đặt mọi dòng thoại / suy nghĩ / dẫn truyện / SFX của trang thành phần tử chữ thật (cùng cấu trúc bóng hiện có, kéo thả / sửa được). Nộp chương dùng cổng nộp Lettering (đủ chữ, không tràn chưa xác nhận); lớp chữ khoá khi đã nộp. BE `48b04136`, FE `3131d1e6`. Bóng **không** do AI sinh: chữ lấy từ kịch bản, vị trí theo luật chỗ trống trong panel (user chốt 2026-12-06, không làm AI đặt bóng) |

Trạng thái nộp chương (`AiChapterSubmissionState`) tính từ dòng mới nhất của bảng append-only `ai_chapter_submissions` (`Submitted` / `Reopened`): không có hoặc `Reopened` → `Editing`; `Submitted` → `Submitted`, hoặc `Returned` nếu có quyết định trả sửa sau lúc nộp. `GET /api/series/{id}/ai-progress` có thêm `submissionState`, `submittedAt`.

Khoảng trống §6.3 mục 1–3 đã đóng bằng các điểm trên (thông báo hai chiều, nộp có chủ đích, Series một Editor).

### 6.5. Rà soát luồng (2026-12-06) và chỗ đã sửa

| # | Lỗ hổng | Sửa |
|---|---|---|
| 1 | Producer trả một trang rồi đổi ý duyệt trang đó: chương vẫn "bị trả", "Duyệt cả chương" bị chặn mãi | "Bị trả" tính theo quyết định **mới nhất** của từng trang sau lần nộp (BE `67337986`) |
| 2 | Editor rút về "Chỉnh sửa" khi mọi trang đã duyệt: Producer vẫn duyệt chương (Gate 3) trong lúc Editor đang sửa | Gate 3 chặn `AI_CHAPTER_NOT_SUBMITTED` khi chương đang ở `Editing` |
| 3 | Sửa chữ sau khi trang đã duyệt: duyệt cũ vẫn còn hiệu lực (chỉ đổi ảnh mới làm mất duyệt) | Mỗi lần nộp lưu phiên bản stream của từng trang (`ai_chapter_submissions.page_versions`, migration `AddAiChapterSubmissionPageVersions`); trang đổi phiên bản so với lần nộp trước quyết định → chờ duyệt lại |
| 4 | Producer chỉ thấy ảnh từng panel, không thấy chữ | Hàng duyệt hiện **trang hoàn chỉnh** (ảnh chốt + lớp chữ) (FE `bea2dd90`) |
| 5 | Rút về không báo Producer | Thông báo `AiChapterReopened` (47) |
| 6 | Câu chữ AI Studio dùng `{{x}}` nên hiện nguyên ngoặc | Đổi sang `{x}` |

Còn để ý: luồng chưa chạy đầu-cuối trên Postgres/app thật (AIIMG-08); Editor bị trả vẫn phải bấm "Chỉnh sửa" mới sửa được (có chủ đích, tránh Producer duyệt trúng lúc đang sửa).

### 6.6. Làm gọn giao diện luồng AI (2026-12-06, FE `3fa83836`)

- Dải 4 bước dùng chung `shared/features/ai-agents/AiChapterSteps.tsx` (Chốt ảnh → Lớp chữ → Nộp chương → Producer duyệt), nút của bước hiện tại nằm bên phải, một dòng gợi ý bên dưới. Thay cho các khung thông báo dài ở cả Editor và Producer.
- Producer: bỏ thẻ trạng thái, khung "Ai làm gì" và bảng hạn mức/chi phí (đã có ở Cài đặt Series); trạng thái AI hiện cạnh liên kết Cài đặt. Ô lý do chỉ mở sau khi bấm "Trả sửa" → "Gửi trả sửa". Ảnh từng panel gập dưới ảnh trang hoàn chỉnh.
- Editor: bỏ nút Chốt/Bỏ khi ảnh đã là ảnh chính, bỏ câu lặp "ảnh không có chữ"; sửa chữ cũ ("Letterer đặt lời thoại sau", "Editor khác khoá Canon").
- Theo Lucian UX/UI và mẫu chung của web (FE `49931c71`): dải bước port từ Lucian #444 *Checkout steps* (vạch nối tô dần, dấu ✓ bật lên ở bước xong, bước hiện tại có vòng thở; thêm trạng thái "cần sửa" màu đỏ khi bị trả); dải ảnh nháp của Editor dùng chip `v1, v2…` theo Lucian #176 như bàn vẽ Artist; mục đang chọn dùng nền `studio-accent-soft` thay tím (tím chỉ cho nút AI); bảng chương của Producer dùng `DataTable`.
- Không đổi nghiệp vụ hay API.


### 6.7. Dịch trong series ảnh AI (2026-12-06, BE `db034944`, `6229ae25`; FE `00e9e749`)

> **Đã thay (2026-12-27, plan 41 SWS-D13):** Editor giữ việc Duyệt nên không dịch nữa; Producer giao bản dịch cho người khác.

Quyết định của người dùng: series bật ảnh AI không có Letterer, nên **Editor dịch trước khi nộp chương**, chỉ các ngôn ngữ Producer đã mở (BR-34). Producer duyệt bản gốc và bản dịch cùng lúc.

- Producer mở ấn bản như cũ (tab Ngôn ngữ của chương) và giao người dịch; series AI cho chọn Editor (`isTranslationAssigneeRole(role, aiSeries)`, BE `EditionWorkGuard.AssigneeErrorAsync` / `IsTranslatorRole`).
- Editor dịch ở **bàn dịch của Letterer** (`letterer/desk?chapter=…&lang=xx`), dùng được Dịch tự động và gợi ý SFX. Màn AI sinh ảnh thêm bước **Dịch** (chỉ hiện khi có bản đã mở) và nút "Dịch EN".
- Trang dịch sửa được khi chương AI đang ở "Đang làm"; đã nộp / bị trả thì khoá với lý do `aiSubmitted` (bấm "Chỉnh sửa" để mở lại).
- "Nộp chương" nộp luôn mọi trang dịch chưa nộp (`AiTranslationRules.SubmitAsync`); trang do người khác dịch phải được người đó nộp trước. "Chỉnh sửa" rút các trang dịch về.
- Producer: màn duyệt có tab Bản gốc / từng ngôn ngữ để xem trang hoàn chỉnh với lớp chữ bản dịch. Duyệt trang = duyệt luôn trang dịch; "Duyệt cả chương" duyệt chương rồi nghiệm thu các ấn bản đã đủ trang (`ApproveEdition`, tạo snapshot).
- Không đổi DB/enum; thêm giá trị `aiSubmitted` cho `editLockReason` của trang dịch.

### 6.8. Quyết định 2026-12-07: hoàn thiện phần còn thiếu (task backlog AIIMG)

Người dùng chốt: **làm nốt phần còn thiếu của Plan 19, gồm cả phần soạn kịch bản chưa có trong luồng AI; UI và logic lấy từ luồng sản xuất truyện bình thường**, không dựng màn hay luật riêng cho Series AI khi luồng thường đã có.

Hiện trạng làm căn cứ (rà code `trungkien` BE `565a4c7c`, FE `05b99f09`):
- Writer vẫn soạn kịch bản ở `ScriptEditorView`, Editor duyệt ở `ScriptReviewView`, Producer chốt Gate 1 ở `StartProductionModal`, giống Series thường. Nhưng màn AI sinh ảnh (`/series/:id/ai-images`, Editor và Producer) không biết gì về kịch bản: `GET /api/series/{id}/ai-progress` không trả trạng thái kịch bản, dải bước `AiChapterSteps` bắt đầu ở "Chốt ảnh", chương còn ở tiền sản xuất không có lối sang soạn / duyệt kịch bản.
- Prompt ảnh panel vẫn chưa đọc dòng kịch bản và liên kết Bible của panel (AIIMG-03).
- Artist còn sót công cụ AI (§6.3 mục 4).

| # | Quyết định | Task |
|---|---|---|
| 1 | Luồng chương Series AI có bước **Kịch bản** đứng trước "Chốt ảnh", dùng nguyên luồng thường: Writer soạn ở `ScriptEditorView`, Editor duyệt ở `ScriptReviewView`, Producer chốt Gate 1 ở `StartProductionModal`. Không thêm màn soạn kịch bản riêng cho AI, không cho AI tự viết kịch bản trong phạm vi này | AIIMG-09 |
| 2 | Màn AI sinh ảnh hiện trạng thái kịch bản của từng chương (lấy từ `Chapter.ScriptStatus`) và dẫn sang màn kịch bản của vai tương ứng; Editor chỉ sinh ảnh khi chương đã qua Gate 1 | AIIMG-09 |
| 3 | Ngữ cảnh prompt panel đọc kịch bản và Bible theo cách luồng thường đang đọc cho bàn vẽ Artist (dòng kịch bản của panel, liên kết Bible, bản Bible hiệu lực của chương); cột kịch bản và khối Model Sheet trên AI Studio dùng lại component của bàn vẽ (`ArtistScriptReader`, `PanelModelSheetBlock` chuyển sang `shared/`) | AIIMG-03 |
| 4 | Kiểm nhất quán nhân vật trên nháp dùng lại kiểm Vision của luồng thường (`ArtistVisualConsistencyPanel`, `POST /api/panels/{panelId}/check-image-consistency` làm mẫu); kết quả **chỉ cảnh báo**, không chặn Editor chốt ảnh | AIIMG-03 |
| 5 | Sinh lại có thể gửi ảnh nháp cũ làm tham chiếu kèm yêu cầu sửa; so nháp dùng lại `AiVersionGraphModal` | AIIMG-03 |
| 6 | Giữ nhà cung cấp hiện có (Gemini `gemini-2.5-flash-image`, dự phòng Cloudflare FLUX-1-schnell). Không thêm provider, không làm sửa vùng ảnh (inpainting) trong đợt này | — |
| 7 | Giữ Q45: ảnh AI là thành phẩm do Editor chốt, không qua Artist | — |
| 8 | Gỡ nốt AI khỏi Artist: Download / DownloadPage / RunThumbnail / `AiWorkflowType.Artist` trả 403 cho Artist; bàn vẽ bỏ `PanelAiTools`, `AiBackgroundQuestionsModal`, `pf_pending_ai_downloads_v1` | AIIMG-10 |
| 9 | Nghiệm thu đầu-cuối trên Postgres và app local: Series AI từ tạo Series → kịch bản → Gate 1 → ảnh → lớp chữ → nộp → Producer duyệt → bàn giao | AIIMG-08 |

Không đụng phần "ẩn mẫu quy trình khi bật AI" ở modal tạo Series: thuộc TASK-53.2.

**Trạng thái 2026-12-07 (đã merge vào `trungkien`, chưa push):**

| Task | Việc | Commit (merge) |
|---|---|---|
| AIIMG-09 BE (TASK-55.1) | `ai-progress` trả `scriptStatus`; sinh ảnh cho chương còn PreProduction trả 409 `AI_CHAPTER_NOT_STARTED` | `fbb07443` (`5eb3b164`) |
| AIIMG-09 FE (TASK-55.2) | Bước Kịch bản đứng đầu `AiChapterSteps`; lối sang màn duyệt kịch bản và Gate 1; nút sinh khoá khi chưa qua Gate 1 | `842f6b5d` (`ca59b3cd`) |
| AIIMG-03 BE (TASK-55.3) | Prompt đọc kịch bản và Bible; regenerate nhận `editedPrompt` + `useParentAsReference`; `POST /api/series/{id}/ai-image-drafts/{draftId}/check-consistency` (chỉ Editor, không ghi finding) | `fbb07443` (`5eb3b164`) |
| AIIMG-03 FE (TASK-55.4) | AI Studio thêm khối Bible (`PanelModelSheetBlock` chuyển sang `shared/features/series-bible/`), sinh từ ảnh đang xem, kiểm Vision, so nháp | `5532b3c0` (`ad0e44bb`) |
| AIIMG-10 BE (TASK-55.5) | Download/DownloadPage chỉ Editor; RunThumbnail 403 mọi vai; Artist không chạy workflow AI | `76e2a08f`, `c410c4b1` (`2f110a68`) |
| AIIMG-10 FE (TASK-55.6) | Bỏ `PanelAiTools`, tab AI, `AiBackgroundQuestionsModal`, `pf_pending_ai_downloads_v1` khỏi bàn vẽ Artist | `e07556a3` (`3c1ae8cb`) |
| AIIMG-08 (TASK-55.7) | Chưa chạy: test tích hợp Postgres trên máy này lỗi xác thực mật khẩu; API/AI local đang do phiên khác chạy | — |
