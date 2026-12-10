# 5 Core Flow của PanelForge (CF1 – CF5)

| Mục | Nội dung |
|---|---|
| Phiên bản | Viết lại ngày 2026-12-09 (TASK-75), thay bản sơ đồ tuần tự cũ viết theo spec |
| Đối chiếu với | Code nhánh `trungkien` ngày 2026-12-09: BE `PanelForge_FA26SE251` `b369f965`, FE `panelforge-fe` `017fc7ab`, mobile `panelforge-mobile` `d8b2225` |
| Nghiệp vụ gốc | [Master Spec V2.6](../V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md) (bảng "Nhật ký quyết định" tới Q54), [State Machine](../standards/PanelForge_State_Machine_Naming_Standards.md), [Glossary](../standards/PanelForge_Ubiquitous_Language_and_State_Glossary.md) |
| Tài liệu liên quan | [Kịch bản demo](../spec/CORE_FLOWS_DEMO_SCRIPT.md), [luồng theo code 2026-12-01](../audit/workflow-2026-12/CURRENT_WORKFLOW.md), [plan theo module](../note/plans/) |

Tài liệu ghi **những gì code đang làm**. Khi spec và code lệch nhau, nội dung flow đi theo code và điểm lệch được ghi ở [mục 8](#8-điểm-lệch-giữa-spec-và-code). Phần đang được sửa ở phiên khác (chưa merge vào `trungkien`) ghi **"đang đổi"**.

Quy ước:

- Route BE viết dạng `VERB /api/...`. Route FE viết dạng `/workspaces/:ws/...` (bỏ tiền tố khi đã rõ).
- `[Producer]`, `[Editor, Producer]`... là danh sách vai trong `[RequireWorkspaceRole]`. Nếu route có `seriesId` / `chapterId` / `pageId` thì vai được kiểm theo **Series** (D10). Admin và Publisher bị chặn trừ khi endpoint mở riêng cho họ.
- Mã BR-xx, Qxx, Dxx tra trong Master Spec.

---

## 1. Tổng quan 5 flow

| Flow | Tên | Mục tiêu | Vai chính | Bắt đầu → Kết thúc | Cổng / máy trạng thái |
|---|---|---|---|---|---|
| **CF1** | Studio & Series Setup (Tiền kỳ) | Dựng Studio, Series, ê-kíp; viết kịch bản; chốt Series Bible; qua Gate 1 | Admin (gói), Producer, Writer, Artist, Editor | Người dùng nhận gói mở Studio → chương `InProduction`, kịch bản `Frozen`, lưới việc đã sinh | **Gate 1** *Bắt đầu sản xuất*; `ScriptStatus`, `BibleRevisionStatus`, `ChapterStatus` |
| **CF2** | Chapter Production | Giao việc trên lưới, vẽ Pencil → Ink/Color ∥ Letter theo từng trang | Producer, Editor, Artist, Letterer | Lưới việc vừa sinh → mọi ô trang đã nộp, chờ duyệt | `StageTaskStatus`, BR-19 phụ thuộc công đoạn, cổng nộp Pencil theo trang |
| **CF3** | Quality Control | Duyệt từng trang, trả sửa theo khung + lớp, duyệt cả chương | Editor (Producer dự phòng), Artist, Letterer | Ô ở `Submitted` → mọi ô `Approved`, không còn phiếu sửa mở | **Gate 2** (duyệt Pencil, duyệt Final), Q42 duyệt cả chương; `ChangeRequestStatus`; BR-06 |
| **CF4** | Version Control & Provenance | Giữ lịch sử không sửa được, định danh file bằng SHA-256, truy vết AI | Mọi vai (ngầm), Admin (xem audit) | Chạy ngầm suốt CF1–CF5 | Append-only ở `SaveChanges`, CAS, snapshot + `ManifestHash` |
| **CF5** | Approval, Release & Export | Duyệt chương, bàn giao, mở ấn bản dịch, đặt giá, phát hành, xuất file, độc giả mua và đọc | Producer, Editor, Letterer, Publisher, Reader, Admin | Mọi ô `Approved` → ấn bản `Published`, độc giả đọc trang trả phí | **Gate 3** `ChapterLockGate`; `EditionStatus`, `PageTranslationStatus`, `PaymentTransactionStatus` |

```mermaid
flowchart LR
    CF1["CF1 Studio, Series, kịch bản, Bible<br/>Gate 1 Bắt đầu sản xuất"] --> CF2["CF2 Sản xuất chương<br/>Lưới việc: Pencil → Ink/Color ∥ Letter"]
    CF2 --> CF3["CF3 Duyệt trang<br/>Gate 2, trả sửa theo khung"]
    CF3 -->|"trả sửa"| CF2
    CF3 --> CF5["CF5 Gate 3, bàn giao, ấn bản,<br/>giá, phát hành, xuất file, độc giả"]
    CF4["CF4 Phiên bản và truy vết<br/>chạy ngầm"] -.-> CF1
    CF4 -.-> CF2
    CF4 -.-> CF3
    CF4 -.-> CF5
```

### 1.1 Vai và phạm vi

| Vai | Cấp | Ghi chú theo code |
|---|---|---|
| Admin | Hệ thống (`SystemRole`) | Danh mục gói Studio, bảng API AI và tuyến, đối soát tiền vào tài khoản nền tảng, audit log. Không tạo được Studio. |
| Producer | Studio + Series | Người tạo Studio tự thành Producer. Tạo Series, mời người, Gate 1, giao việc, Gate 3, bàn giao, mở ấn bản, tài khoản ngân hàng Studio. |
| Publisher | Studio (`WorkspaceRole.Publisher`, Q44) | Đặt giá, phát hành, xem doanh thu. Không được thêm vào Series với vai sản xuất. |
| Writer, Artist, Letterer, Editor | Series (`series_members.role`, D10) | Studio chỉ nhận `Producer`, `Publisher`, `Member`. Vai chuyên môn gán khi thêm người vào từng Series. |
| Reader | Người dùng không thuộc Studio (D11) | Đọc catalog, nạp Ví, mở khoá chương. Có route công khai cho khách chưa đăng nhập. |

### 1.2 Máy trạng thái chính (giá trị trong code)

| Enum | Giá trị | Dùng ở |
|---|---|---|
| `ChapterStatus` | `PreProduction=0`, `InProduction=1`, `ChapterApproved=2`, `HandedOffAndPublished=3`, `Archived=5` | CF1, CF5 |
| `ScriptStatus` | `Draft=1`, `InReview=2`, `Frozen=3` (không có đường ra khỏi `Frozen`, Q32) | CF1 |
| `BibleRevisionStatus` | `Draft=1`, `ConceptSubmitted=2`, `ReworkRequired=3`, `CanonLocked=5` (không còn `Superseded`, Q53) | CF1 |
| `StageTaskStatus` | `Unassigned`, `Assigned`, `InProgress`, `Submitted`, `UnderReview`, `Approved`, `ReworkRequired`, `Cancelled` | CF2, CF3 |
| `ChangeRequestStatus` | `Open=1`, `Resolved=2`, `Verified=3`, `Rejected=4` | CF3 |
| `EditionStatus` | `Draft=0`, `InReview=1`, `EditorApproved=2`, `Approved=3`, `Published=4` | CF5 |
| `PageTranslationStatus` | `NotStarted`, `InProgress`, `Submitted`, `Approved`, `ReworkRequired` | CF5 |
| `PaymentTransactionStatus` | `Pending=1`, `Approved=2`, `Rejected=3`, `Expired=4` | CF1 (mua gói), CF5 |
| `ExportJobStatus` | `Queued`, `Processing`, `Completed`, `Failed`, `Cancelled` | CF5 |

---

## 2. CF1 — Studio & Series Setup (Tiền kỳ, tới Gate 1)

**Mục tiêu.** Không cho vẽ khi kịch bản và tạo hình nhân vật chưa chốt. Gate 1 chỉ **kiểm tra, khoá kịch bản, dựng lưới và chuyển chương sang Đang sản xuất**; việc giao người và hạn làm ở CF2 (TASK-22.9).

**Vai.** Admin (danh mục gói), Reader/người dùng mới (nhận gói), Producer, Writer, Artist, Editor.

**Bắt đầu.** Người dùng chưa có quyền tạo Studio nhận gói Miễn phí hoặc mua gói mở Studio.
**Kết thúc.** Chương `InProduction`, kịch bản `Frozen` (`FrozenScriptVersionId` ghi bản đã nộp), lưới việc đã sinh (trừ Series AI), audit `START_CHAPTER_PRODUCTION`.

### 2.1 Các bước

| # | Ai | Màn hình (FE) | API / lệnh (BE) | Kết quả |
|---|---|---|---|---|
| 1 | Admin | Quản trị → Gói Studio | `GET/POST/PUT /api/admin/studio-plans` | Danh mục gói: loại `OpenStudio` (mở Studio, có thể 0đ) hoặc `TopUp` (mua thêm). Seed mặc định: Miễn phí 0đ, Cơ bản 50.000đ, Nâng cao 100.000đ và 3 gói mua thêm (Q51). |
| 2 | Người dùng | `/catalog/pricing` (công khai) | `GET /api/catalog/studio-plans`, `POST /api/wallet/studio-plans/{id}/purchase` → `PurchaseStudioPlanCommand` | Gói Miễn phí: nhận 1 lần, không tạo giao dịch, chỉ audit. Gói trả phí: trừ Ví, giá lệch → 409 `PRICE_CHANGED`. Được `CanCreateStudio`, tài nguyên cộng vào `StudioResourcePool`. |
| 3 | Người dùng | Tạo Studio | `POST /api/workspaces` → `CreateWorkspaceCommand` | Kiểm: tài khoản active, không phải Admin, có `CanCreateStudio`, chưa vượt `MaxStudios` của gói cao nhất (409 `STUDIO_LIMIT_REACHED`), phần chia dung lượng/token vừa kho (409 `INSUFFICIENT_STUDIO_RESOURCES`). Người tạo thành Producer. |
| 4 | Producer | `/workspaces/:ws/members` (`StudioMembersView`) | `POST /api/workspaces/{id}/members` `[Producer]` → `AddWorkspaceMemberCommand` | Mời theo email với vai Studio `Producer` / `Publisher` / `Member`. Thành viên `Pending` tới khi `POST /api/workspaces/{id}/accept-invitation`. |
| 5 | Producer | Tạo Series | `POST /api/workspaces/{ws}/series` `[Producer]` → `CreateSeriesCommand` | `ReadingDirection` (`RightToLeft` cho Manga, còn lại `LeftToRight`) là hướng sản xuất; `ReaderLayout` (`Paged` / `VerticalScroll`, Webtoon mặc định cuộn dọc) chỉ là kiểu hiển thị (Q54). `ColorMode` `Monochrome` / `FullColor` / `ColorFirstPages` (Q46). |
| 6 | Producer | `series/:s/crew` (`SeriesCrewView`) | `POST /api/series/{seriesId}/members` → `AddSeriesMemberCommand` | Gán Writer / Artist / Letterer / Editor / Producer cho Series. Người phải là thành viên Studio đang Active; Publisher bị từ chối. |
| 7 | Writer | `series/:s/script/editor?chapterId=` (`ScriptEditorView`) | Tự lưu `PUT /api/chapters/{id}/script/working-copy`; **Lưu** `PUT /api/chapters/{id}/script` `[Writer]` → `SaveChapterScriptCommand` (`ChapterScriptSaver`) | Kịch bản Trang → Khung → Dòng. Lưu tạo `ScriptVersion` bất biến có `ContentHash` SHA-256 (D9c). Tên người nói chưa có trong Bible → tự tạo mục nháp (stub). Phiên bản cũ → 409 `CONFLICT`. |
| 8 | Writer | Trong ScriptEditor | `POST /api/series/{s}/bible/entries/{e}/define`, `.../variants` (tạo thời kỳ, `BindTo` chương hoặc khung), `.../crowd` | Viết định nghĩa cho stub, gắn cờ Quần chúng, tạo **thời kỳ** mới ngay trong kịch bản (Q40) và chọn thời kỳ cho chương/khung (Q18, Q23). |
| 9 | Editor | `series/:s/bible` (`SeriesBibleView`, `BibleDesignAssignment`) | `PUT .../entries/{e}/assignee`, `POST /api/series/{s}/bible/assignments` `[Editor]` → `AssignBibleDesignCommand` | Giao người vẽ (Artist của Series) và hạn cho mục / thời kỳ (TASK-44.6, Q47). |
| 10 | Artist | Series Bible, lối vào "Tạo hình cần vẽ" | `POST .../entries/{e}/concept` `[Artist]` → `SubmitBibleConceptCommand` | Bản tạo hình → `ConceptSubmitted`. Bản đã `CanonLocked` → 409. |
| 11 | Writer / Editor / Producer | Series Bible | `POST .../revisions/{r}/request-rework` `[Producer, Writer, Editor]` | `ReworkRequired`, lý do bắt buộc, báo Artist (BR-38). |
| 12 | Editor | Series Bible | `POST .../revisions/{r}/confirm` `[Editor]` → `ConfirmBibleEntryRevisionCommand(ConceptEventId)` | `CanonLocked`. Phải đúng bản đang xem (thiếu → 400, lệch → 409) và Editor ≠ Artist nộp (BR-06). |
| 13 | Writer | ScriptEditor | `POST /api/chapters/{id}/script/submit` `[Writer]` → `SubmitChapterScriptCommand` | Lưu và gửi duyệt trong 1 transaction: `Draft/InReview → InReview`, đóng băng `SubmittedScriptManifest` (D2). Bible chưa đủ chỉ **cảnh báo**. |
| 14 | Editor / Producer | ScriptEditor (chỉ đọc) | `POST /api/chapters/{id}/script-comments` `[Editor, Producer]` | Góp ý theo dòng. Writer đóng bằng `Fixed` / `Kept` (`.../close`), tác giả rút bằng `.../withdraw` (Q33). Writer rút bản gửi: `POST /api/chapters/{id}/recall-script` (`InReview → Draft`). |
| 15 | Producer | `series/:s/production?chapter=&tab=pre` (`PreProductionTab`, `StartProductionModal`) | `GET /api/chapters/{id}/readiness` → `GetChapterReadinessQuery` | Xem lý do chặn từ API, số góp ý còn mở, thời kỳ chương cần kèm trạng thái. |
| 16 | Producer | `StartProductionModal` → **Bắt đầu sản xuất** | `POST /api/chapters/{id}/start-production` `[Producer]` body `{ expectedSubmittedVersionId }` → `StartChapterProductionCommand` | Xem 2.2. Modal không còn chia việc; chỉ ghi chú "giao trên Lưới việc". |

### 2.2 Gate 1 — thứ tự kiểm tra (trong 1 transaction, khoá dòng chương)

1. Chương phải `PreProduction` (đã chạy → 409, Q32).
2. `expectedSubmittedVersionId` bắt buộc (400). Khác bản nộp mới nhất → 409 `SCRIPT_VERSION_OUTDATED` kèm thay đổi (Q26).
3. `ChapterCastGate`: còn mục nháp, mục chưa có bản, hoặc bản của chương / của khung chưa `CanonLocked` → 409 kèm danh sách `blockers` (BR-21, BR-35, Q21, Q23).
4. Manifest Bible hiện tại khác manifest lúc nộp → 409 `SCRIPT_MANIFEST_OUTDATED` (D2).
5. Chương chưa có trang → 400.
6. `FreezeChapterScriptCommandHandler` kiểm lại: `InReview`, ≥ 1 dòng, hash nội dung bằng bản đã nộp, cast gate.

Khi qua: kịch bản `Frozen` vĩnh viễn, chương `InProduction`, chụp cờ Quần chúng vào `chapter_bible_bindings`, báo Writer, **sinh lưới việc** (`GenerateStageTasksCommand`) trừ Series có `AiImageLevel = DraftPerStep` (Q45), ghi audit `START_CHAPTER_PRODUCTION { ChapterStatus, TaskCount }`, chạy kiểm tra nhất quán không chặn. Trường `Assignments` trong kết quả luôn rỗng (giữ cho client cũ).

Sau Gate 1, `ScriptLayoutLock` chặn mọi thêm/xoá/đổi thứ tự trang, thêm/xoá khung, gắn/gỡ dòng (`SCRIPT_FROZEN`). Trước Gate 1, Artist/Letterer/Editor không được làm bố cục (`FORBIDDEN`) (TASK-74.1).

### 2.3 Quy tắc chính

- **Q15, Q32, BR-37:** `ScriptStatus` chỉ `Draft ↔ InReview → Frozen`. Không mở lại kịch bản sau Gate 1.
- **Q16, Q19, BR-35:** tên mục Bible bất biến, unique theo tên chuẩn hoá; chỉ Writer bôi đen tham chiếu, gắn cờ Quần chúng, chọn thời kỳ.
- **Q20, Q34, BR-38:** Editor xác nhận = khoá Canon. Writer / Editor / Producer được yêu cầu vẽ lại.
- **Q40, Q53:** đổi thiết kế = tạo thời kỳ mới; xoá bản chưa chương nào dùng (`DELETE .../revisions/{r}`); chọn thời kỳ Mặc định (`PUT .../default-stage`).
- **D10, Q44:** vai chuyên môn theo Series, Publisher theo Studio.
- **D12, D13, Q51:** kho tài nguyên của chủ Studio; số Studio theo gói cao nhất; gói Miễn phí nhận 1 lần.

### 2.4 Ngoại lệ và nhánh lỗi

| Tình huống | Phản hồi |
|---|---|
| Mua gói khi giá vừa đổi | 409 `PRICE_CHANGED` |
| Tạo Studio vượt số Studio / kho không đủ | 409 `STUDIO_LIMIT_REACHED` / `INSUFFICIENT_STUDIO_RESOURCES` |
| Bật AI ảnh cho Series khi Studio không có AI | `AI_DISABLED` (đang đổi, xem 7.2) |
| Sửa kịch bản / tạo thời kỳ cho chương đã chạy | 409 `SCRIPT_FROZEN` |
| Writer sửa sau khi Producer mở modal | 409 `SCRIPT_VERSION_OUTDATED`, modal hiện bản mới để chốt lại |
| Còn nhân vật chưa khoá Canon | 409 + `blockers`; Producer thấy chương bị Bible chặn ở tab Tiền sản xuất và Tổng quan series (Q47) |
| Bible đổi sau khi nộp | 409 `SCRIPT_MANIFEST_OUTDATED`, Writer phải nộp lại |

### 2.5 Sơ đồ

```mermaid
sequenceDiagram
    autonumber
    actor U as Người dùng
    actor P as Producer
    actor W as Writer
    actor A as Artist
    actor E as Editor
    participant FE as Web Studio
    participant API as BE API

    U->>API: POST /api/wallet/studio-plans/{id}/purchase
    API-->>U: CanCreateStudio, cộng kho tài nguyên
    U->>API: POST /api/workspaces
    API-->>U: Studio mới, người tạo là Producer
    P->>API: POST /api/workspaces/{id}/members (Producer, Publisher, Member)
    P->>API: POST /api/workspaces/{ws}/series (ReadingDirection, ReaderLayout, ColorMode)
    P->>API: POST /api/series/{s}/members (Writer, Artist, Letterer, Editor)

    W->>FE: Viết Trang, Khung, Dòng trong ScriptEditor
    FE->>API: PUT /api/chapters/{id}/script
    API-->>FE: ScriptVersion mới, tự tạo mục Bible nháp cho tên mới
    W->>API: POST .../bible/entries/{e}/define hoặc /variants (thời kỳ)
    E->>API: POST /api/series/{s}/bible/assignments (giao người vẽ)
    A->>API: POST .../entries/{e}/concept
    alt Chưa đạt
        E->>API: POST .../revisions/{r}/request-rework (lý do)
        API-->>A: Thông báo vẽ lại
    else Đạt
        E->>API: POST .../revisions/{r}/confirm (conceptEventId)
        API-->>W: CanonLocked
    end
    W->>API: POST /api/chapters/{id}/script/submit
    API-->>E: Kịch bản InReview, đóng băng manifest
    E->>API: POST /api/chapters/{id}/script-comments
    W->>API: POST .../script-comments/{c}/close (Fixed hoặc Kept)

    P->>FE: tab Tiền sản xuất, bấm Bắt đầu sản xuất
    FE->>API: POST /api/chapters/{id}/start-production {expectedSubmittedVersionId}
    alt Bản lệch, Bible chặn hoặc manifest lệch
        API-->>FE: 409 SCRIPT_VERSION_OUTDATED / blockers / SCRIPT_MANIFEST_OUTDATED
    else Đủ điều kiện
        API->>API: Frozen, InProduction, sinh lưới việc, audit
        API-->>FE: 200, giao người trên Lưới việc
    end
```

---

## 3. CF2 — Chapter Production

**Mục tiêu.** Chia việc theo trang × công đoạn trên Lưới việc, để Artist và Letterer làm song song theo kịch bản đã khoá.

**Vai.** Producer (giao việc; Editor cũng được), Artist, Letterer, Editor (duyệt ở CF3).

**Bắt đầu.** Chương vừa qua Gate 1, lưới có ô `Unassigned`.
**Kết thúc.** Mọi ô trang đã nộp và đi qua CF3.

### 3.1 Lưới việc

Quy trình mặc định (`SeriesPipelineFactory`):

| Thứ tự | Công đoạn | Vai | Nhánh | Có cổng duyệt | Cấp |
|---|---|---|---|---|---|
| 1 | Pencil | Artist | chung | Có | Trang |
| 2 | Ink | Artist | A (tranh) | Không, nộp là `Approved` | Trang |
| 3 | Color | Artist | A (tranh) | Không | Trang, chỉ trang màu (Q46); tắt với Series không màu |
| 4 | Letter | Letterer | B (chữ) | Có (đây là cổng **Final**) | Trang |
| 5 | Review | Editor | — | Có | Chương; **tắt mặc định**, Producer bật thì mới có ô Q42 |
| 6 | Approved | — | — | — | Mốc cuối, không sinh ô |

Không có công đoạn Layout, Thumbnail hay Dịch trong lưới. Bản dịch đi theo ấn bản ở CF5.

### 3.2 Các bước

| # | Ai | Màn hình | API / lệnh | Kết quả |
|---|---|---|---|---|
| 1 | Producer (Editor) | `production?chapter=&tab=grid` (Phân công) | `GET .../task-grid/auto-assign-plan`; `POST /api/chapters/{id}/task-grid/lots` → `AssignStageTaskLotsCommand` `{ Lots[{PipelineStageId, AssigneeUserId, TaskIds, Brief, DueDate}], DryRun, Reassign, ... }` | Giao lô trang cho người đúng vai Series kèm hạn. Sửa brief/hạn: `PATCH .../lots/{lotId}`. Gỡ: `POST .../tasks/unassign`. |
| 2 | Artist / Letterer | `/my-work` hoặc bàn làm việc | `POST .../task-grid/tasks/{taskId}/start` → `StartStageTaskCommand` | Chỉ người giữ lô. BR-19: mọi công đoạn trước trực tiếp phải `Approved` và không lỗi thời (Ink←Pencil, Color←Ink, Letter←Pencil). |
| 3 | Artist | `series/:s/artist/desk` (`ArtistDeskView`) | `POST /api/pages/{pageId}/frame-template` → `ApplyFrameTemplateCommand`; gợi ý tách khung `POST /api/pages/{pageId}/split-artwork` (OpenCV trong BE, chỉ trả toạ độ) | Sau Gate 1 phải giữ đúng tập khung của kịch bản. **Thứ tự đọc do BE tính** (`PanelReadingOrder`) theo hướng Series; số client gửi bị bỏ qua (Q54). |
| 4 | Artist | ArtistDesk | `POST /api/chapters/{c}/pages/{p}/artwork` (multipart, `clientSha256`) | Ảnh theo khung hoặc cả trang, lưu CAS (CF4). |
| 5 | Artist | ArtistDesk → **Nộp Pencil** | `POST .../task-grid/tasks/submit` `{ TaskIds }` → `SubmitStageTasksCommand` | Xét **theo từng trang** (`ArtworkBlockReasonAsync`): trang có khung, thứ tự đọc > 0 và không trùng, mỗi khung có vị trí, mỗi khung có ảnh hoặc trang có ảnh cả trang, sau khi bị trả thì ảnh phải mới hơn lúc trả. Nộp nhiều trang là tất cả hoặc không, báo mọi trang bị chặn. Mỗi lần nộp tạo `StageTaskSubmission` (bố cục, phiên bản canvas, `scriptVersionId`). |
| 6 | Editor | CF3 | Duyệt Pencil | Mở song song Ink (nhánh A), Letter (nhánh B) và **bản dịch của trang** (Q41). |
| 7 | Artist | ArtistDesk | `tasks/submit` cho Ink, Color | Ink/Color không có cổng nên nộp là `Approved`. |
| 8 | Letterer | `series/:s/letterer/desk?chapter=&page=` (`LettererDeskView`) | `POST /api/pages/{pageId}/elements`, `PUT .../{id}/text|style|position`, `POST .../{id}/overflow-ack` | Bóng thoại là phần tử canvas lưu event stream Marten theo trang. `LetteringWarningRules` cảnh báo `TEXT_OVERFLOW`, `READING_ORDER_MISMATCH`, `OVERLAPS_KEY_ARTWORK_REGION`, `SFX_NEAR_PANEL_EDGE`. |
| 9 | Letterer | LettererDesk → Nộp | `tasks/submit` | Chặn khi: còn kiểm tra vừa bóng chưa xong, phần tử lệch kịch bản, `TEXT_OVERFLOW` chưa xác nhận kèm lý do, dòng thoại/SFX chưa có phần tử (`LetteringPagesBlockReasonAsync`). |
| 10 | Editor / Producer | Lưới việc | `POST .../tasks/{taskId}/rollback-to-pencil` `{Reason}`; `POST .../tasks/{taskId}/reopen`; `POST .../tasks/{taskId}/resolve-impact` `{Keep}` | Mở lại Pencil chỉ Editor/Producer, lý do bắt buộc, audit `PENCIL_REOPENED` (TASK-74.1). Ô phía sau bị gắn cờ `IsInputOutdated`, phải xem lại ảnh hưởng (giữ hoặc làm lại), audit `RESOLVE_IMPACT_REVIEW`. |

### 3.3 Nhánh Series AI ảnh (Q45)

Series có `AiImageLevel = DraftPerStep` không sinh lưới ở Gate 1. Editor sinh ảnh trên `series/:s/ai-images` (`EditorAiStudioView`, `CreateAiImageDraftCommand`, `UseAiImageDraftCommand`), nộp `SubmitAiChapterCommand`; Producer duyệt `ReviewAiPageCommand` / `ApproveAllAiPagesCommand`. **Đang đổi:** quyết định 2026-12-09 tách AI sinh ảnh khỏi `trungkien` (nhánh `feature/ai-config-*` gỡ lối vào, `feature/ai-image` giữ tính năng); cả hai chưa merge. Xem 7.2.

### 3.4 Quy tắc chính

- **BR-19:** công đoạn sau chỉ bắt đầu khi công đoạn trước trực tiếp đã duyệt; công đoạn tắt được bỏ qua.
- **BR-23, BR-31:** người giữ lô mới thao tác; Artist mặc định có quyền đặt chữ trên trang mình.
- **BR-05, BR-20:** bóng thoại gắn dòng kịch bản; tràn chữ chặn nộp nếu chưa xác nhận.
- **Q54, TASK-74.2:** một hàm `PanelReadingOrder` cho mọi nơi; `ReaderLayout` không ảnh hưởng sản xuất.
- **TASK-74.3:** cổng Pencil chỉ xét trang đang nộp, FE chỉ hiện lý do của BE.
- **BR-27:** mở lại ô đã duyệt gắn cờ ảnh hưởng cho các ô phía sau.

### 3.5 Ngoại lệ

| Tình huống | Phản hồi |
|---|---|
| Bắt đầu ô khi công đoạn trước chưa duyệt / đầu vào lỗi thời | 409 kèm lý do |
| Nộp Pencil thiếu ảnh khung, khung chưa có vị trí | 409 "Khung N chưa có artwork" / "chưa có vị trí", theo từng trang |
| Nộp lại y nguyên bài cũ | 409 |
| Thêm/xoá khung, đổi thứ tự trang sau Gate 1 | 409 `SCRIPT_FROZEN` |
| Artist tự mở lại Pencil đã duyệt | 403 (chỉ Editor/Producer) |
| Rollback khi ô phía sau đang `UnderReview` hoặc đã duyệt có cổng | 409 |

### 3.6 Sơ đồ

```mermaid
flowchart TD
    G1["Gate 1 xong: lưới trang × công đoạn, ô Unassigned"] --> AS["Producer giao lô + hạn<br/>POST task-grid/lots"]
    AS --> ST["Người nhận bấm bắt đầu<br/>POST tasks/{id}/start, kiểm BR-19"]
    ST --> PEN["Artist: khung mẫu, tách khung gợi ý,<br/>BE tự tính thứ tự đọc, tải ảnh"]
    PEN --> SUBP{"Nộp Pencil<br/>POST tasks/submit<br/>xét theo từng trang"}
    SUBP -->|"409 lý do theo trang"| PEN
    SUBP -->|"Submitted"| REVP["CF3: Editor duyệt Pencil"]
    REVP -->|"trả sửa"| PEN
    REVP -->|"Approved"| SPLIT{"Mở song song"}
    SPLIT --> INK["Nhánh A: Ink → Color (trang màu)<br/>nộp là Approved"]
    SPLIT --> LET["Nhánh B: Letterer đặt bóng thoại<br/>Marten stream theo trang"]
    SPLIT --> TR["Bản dịch của trang mở (CF5)"]
    LET --> SUBL{"Nộp Letter<br/>chặn tràn chữ chưa xác nhận,<br/>dòng chưa có bóng"}
    INK --> FIN["CF3: duyệt Final trên ô Letter<br/>cần nhánh A đã nộp"]
    SUBL --> FIN
    FIN -->|"lỗi lớp Tranh"| INK
    FIN -->|"lỗi lớp Chữ"| LET
    RB["Editor/Producer mở lại Pencil<br/>rollback-to-pencil + lý do"] -.-> PEN
    RB -.->|"cờ IsInputOutdated"| INK
```

---

## 4. CF3 — Quality Control

**Mục tiêu.** Duyệt từng trang theo ba cổng (Pencil, Final, bản dịch), trả sửa đúng khung và đúng lớp, không tự duyệt bài mình.

**Vai.** Editor (chính), Producer (dự phòng), Artist, Letterer, Writer (chỉ góp ý ghim).

**Bắt đầu.** Ô có cổng ở `Submitted`.
**Kết thúc.** Mọi ô trang `Approved`, không còn phiếu `Open`/`Resolved`; nếu bật ô Review chương thì Editor đã xác nhận duyệt chương.

### 4.1 Các bước

| # | Ai | Màn hình | API / lệnh | Kết quả |
|---|---|---|---|---|
| 1 | Editor | `/workspaces/:ws/review-queue` (`EditorReviewQueueView`) hoặc tab `review` của chương | `POST .../task-grid/tasks/{taskId}/open-review` → `ClaimStageTaskReviewCommand` | `Submitted → UnderReview`, giữ khoá duyệt. Nhả: `.../release-review`. |
| 2 | Editor | `chapters/:c/review/:taskId` (`ReviewView`) | — | Xem toàn trang / chỉ tranh / so với bản phác. |
| 3a | Editor | ReviewView → **Duyệt** | `POST .../tasks/{taskId}/approve` `{SubmissionId}` (hoặc lô `.../tasks/approve`) → `ApproveStageTaskCommand` | Kiểm lần lượt: chương còn sửa được; bài không cũ (409, BR-27); **BR-06** người duyệt ≠ người giữ lô và ≠ người nộp; không bị người khác giữ duyệt; nhánh song song đã nộp (`AwaitingSiblingBranch`); không còn kiểm tra vừa bóng; không còn phiếu mở; không còn dấu AI chưa xem. Qua: `Approved`, phiếu `Resolved → Verified`, mở công đoạn sau. |
| 3b | Editor | ReviewView → **Yêu cầu sửa** | `POST .../tasks/{taskId}/request-changes` `{ Items[{PanelId, Layer, Comment, Reason, Region?}], ReworkDueDate }` → `RequestStageTaskChangesCommand` | Bắt buộc khung + lớp (`Artwork` / `Lettering`) + nhận xét; vùng khoanh 0..1 tuỳ chọn (Q35, BR-39). Mỗi mục một `ChangeRequest`. Lỗi Tranh về ô cuối nhánh tranh (Ink hoặc Color), lỗi Chữ về ô Letter (Q41). Ô → `ReworkRequired`, `ReworkRound++`, hạn sửa mặc định +2 ngày. |
| 4 | Artist / Letterer | Bàn làm việc, vùng lỗi hiện đè lên khung | `tasks/submit` | Nộp lại: bài cũ `Superseded`, phiếu `Open → Resolved`. Không đồng ý: `POST /api/chapters/{c}/change-requests/{id}/object` (lý do bắt buộc, phiếu vẫn `Open`). |
| 5 | Editor / Producer | Phiếu sửa | `.../change-requests/{id}/keep`, `/reject` (người tạo phiếu hoặc Producer) | Đóng phiếu `Rejected` khi lỗi không cần sửa (Q35). |
| 6 | Editor (Producer dự phòng) | Trang đã duyệt | `POST .../tasks/{taskId}/reopen` `{Reason, PanelIds, Items}` → `ReopenStageTaskCommand` | Mở lại trang đã duyệt trước Gate 3: `Approved → ReworkRequired`, ô phía sau đã chạy gắn cờ lỗi thời, audit `STAGE_TASK_REOPENED` (Q27). |
| 7 | Producer / Editor / Writer | tab `read` (đọc liền chương) | `POST /api/chapters/{c}/page-comments` | Góp ý ghim theo vị trí ảnh (Q31). |
| 8 | Editor (Producer dự phòng) | Góp ý ghim | `POST /api/chapters/{c}/page-comments/{commentId}/rework` `{StageTaskId, Reason}` → `ConvertPageCommentToReworkCommand` | Chuyển góp ý thành phiếu sửa (Q48). Chương phải `InProduction`. Writer/Artist/Letterer gọi → 403. |
| 9 | Editor | tab `read` → **Xác nhận duyệt chương** | `POST .../task-grid/chapter-review/confirm` → `ConfirmChapterReviewCommand` | Chỉ khi có ô Review cấp chương (Producer bật công đoạn Review), mọi trang đã qua Final, ô giao cho đúng Editor đó (Q42). |

### 4.2 Ba cổng duyệt trang (Q41) theo code

| Cổng | Ô | Điều kiện |
|---|---|---|
| Duyệt Pencil | Pencil | Bài nộp mới nhất, BR-06, không phiếu mở |
| Duyệt Final | Letter | Thêm: ô cuối nhánh tranh (Ink/Color) đã `Submitted`/`UnderReview`/`Approved` |
| Duyệt bản dịch | `PageTranslationReview` của ấn bản | Độc lập với Letter gốc; xem CF5 |

### 4.3 Ngoại lệ

| Tình huống | Phản hồi |
|---|---|
| Tự duyệt bài mình nộp hoặc lô mình giữ | Bị từ chối ở BE (BR-06), không chỉ ẩn nút |
| Duyệt Letter khi nhánh tranh chưa nộp | 409 `AwaitingSiblingBranch` |
| Trả sửa thiếu khung / lớp / nhận xét, vùng ngoài 0..1 | 400 |
| Duyệt khi còn phiếu mở | 409 |
| Duyệt bài đã có bản nộp mới hơn | 409 |
| Chuyển góp ý ghim khi chương không `InProduction` hoặc góp ý đã chuyển | 409 |

### 4.4 Sơ đồ

```mermaid
sequenceDiagram
    autonumber
    actor E as Editor
    actor A as Artist
    actor L as Letterer
    participant FE as ReviewView
    participant API as TaskGridController

    E->>FE: Mở hàng chờ duyệt, chọn trang
    FE->>API: POST tasks/{id}/open-review
    API-->>FE: UnderReview, Editor giữ khoá
    alt Đạt
        FE->>API: POST tasks/{id}/approve {SubmissionId}
        API->>API: BR-06, bài mới nhất, nhánh song song, phiếu mở
        API-->>FE: Approved, mở công đoạn sau
    else Cần sửa
        E->>FE: Chọn khung, lớp, nhận xét, vùng khoanh tuỳ chọn
        FE->>API: POST tasks/{id}/request-changes {Items}
        alt Lớp Tranh
            API-->>A: ChangeRequest Open trên ô Ink hoặc Color
        else Lớp Chữ
            API-->>L: ChangeRequest Open trên ô Letter
        end
        opt Không đồng ý
            A->>API: POST change-requests/{id}/object (lý do)
        end
        A->>API: POST tasks/submit (bài mới)
        API-->>E: Phiếu Resolved, ô chờ duyệt lại
        E->>API: POST tasks/{id}/approve
        API-->>E: Approved, phiếu Verified
    end
    opt Trang đã duyệt có lỗi (trước Gate 3)
        E->>API: POST tasks/{id}/reopen hoặc page-comments/{c}/rework
        API-->>A: ReworkRequired, ô sau gắn cờ lỗi thời
    end
    opt Ô Review cấp chương được bật
        E->>API: POST task-grid/chapter-review/confirm
    end
```

---

## 5. CF4 — Version Control & Provenance

**Mục tiêu.** Mọi lịch sử chỉ thêm, không sửa; file định danh bằng SHA-256; khôi phục luôn tạo bản mới; truy được AI đã đề xuất gì và ai chấp nhận.

**Vai.** Chạy ngầm cho mọi vai. Producer/Editor xem lịch sử chương; Admin xem audit log.

**Bắt đầu / kết thúc.** Không có điểm bắt đầu riêng: mỗi thao tác ở CF1–CF5 ghi vết trong cùng transaction.

### 5.1 Thành phần theo code

| Thành phần | Code | Quy tắc |
|---|---|---|
| Chặn sửa lịch sử | `PanelForgeDbContext.EnforceAppendOnly()` chạy trong `SaveChanges`/`SaveChangesAsync` | Không sửa, không xoá: `ChapterSnapshot`, `SubmittedScriptManifest`, `AuditLog`, `BibleRevisionEvent`, `ConsistencyFindingEvent`. `ScriptVersion` chỉ cho đổi `SubmittedAt/SubmittedById`; `AssetReference` chỉ cho đổi `PanelId`. Ngoại lệ duy nhất: event nháp của bản Bible đang bị xoá (Q53). BR-01, BR-18. |
| Phiên bản kịch bản | `ScriptVersion` (`VersionNumber`, `ContentHash`, `RowsJson`); `Chapter.FrozenScriptVersionId` | Lưu = commit, nộp = đánh dấu bản đã nộp. Nội dung trùng thì dùng lại bản cũ. Khôi phục: `POST /api/chapters/{id}/script-versions/{v}/restore` (chỉ trước Gate 1). |
| File tranh (CAS) | `Asset` unique (`WorkspaceId`, `Sha256`); `AssetReference` theo trang/khung/công đoạn | Upload multipart qua BE, server tính lại SHA-256, lệch → 400 (BR-04). Tải lại cùng file chỉ thêm tham chiếu. Khôi phục: `POST /api/chapters/{c}/artwork/{assetReferenceId}/restore` tạo bản n+1 (BR-08). |
| Canvas trang | Marten, một stream theo trang (`MartenPageRepository`, `PageProjection`) | Phần tử chữ, bóng thoại, lớp dịch. Lịch sử: `GET /api/pages/{id}/history`, `.../compare`, `POST .../versions/{v}/restore`. Phần còn lại dùng EF Core chung transaction. |
| Bài nộp | `StageTaskSubmission` | Mỗi lần nộp ghi ảnh, bố cục khung, phiên bản canvas, bản kịch bản đã khoá, `AttemptNumber`; bản cũ `Superseded`. |
| Snapshot | `ChapterSnapshot` (`ManifestJson`, `ManifestHash` SHA-256, `LanguageCode`) | Tạo ở Gate 3 và khi duyệt ấn bản dịch. `GET /api/chapters/{id}/snapshots/{snapshotId}` kiểm lại hash. Xuất file từ chối khi hash lệch. |
| Bible | `BibleRevisionEvent.EventHash` | Hash từng event (kiểm bằng `HasValidHash()`). |
| AI | `AiSuggestion` (payload + hash bất biến), `AiSuggestionDecision`, provider/model/`PromptVersion` trên `AiAgentStep` | Chấp nhận đề xuất ghi kịch bản rồi tự lưu `ScriptVersion` (Q29). Truy vết: `GET /api/series/{s}/ai/chapters/{c}/provenance` (Run → Step → Suggestion → Decision → Revision → Snapshot). |
| Audit | `AuditLog` tự sinh cho mọi thay đổi entity trong `SaveChangesAsync`, cộng các mã nghiệp vụ (`START_CHAPTER_PRODUCTION`, `PENCIL_REOPENED`, `STAGE_TASK_REOPENED`, `SET_EDITION_MONETIZATION`, `STUDIO_BANK_ACCOUNT_CHANGED`...) | Admin: `GET /api/admin/audit-logs`, `.../export` (CSV); FE `admin?tab=audit` (`AdminAuditLogView`). |
| Khoá kịch bản | `ScriptLayoutLock`, `ScriptLineRules` | Sau Gate 1 kịch bản và bố cục chỉ đọc (Q32). |
| Đồng thời | `xmin` / `RowVersion`, `expectedVersion` của stream Marten | Lệch phiên bản → 409 (BR-11). |

FE: `ChapterHistoryDrawer` (Producer, Editor), `ChapterProvenanceModal` + `PageHistoryPanel`.

### 5.2 Sơ đồ

```mermaid
flowchart LR
    subgraph IN["Thao tác ở CF1-CF5"]
        S1["Lưu kịch bản"]
        S2["Tải ảnh tranh"]
        S3["Đặt bóng thoại"]
        S4["Nộp ô việc"]
        S5["Gate 3 / duyệt ấn bản"]
        S6["Chấp nhận đề xuất AI"]
    end
    S1 --> SV["ScriptVersion + ContentHash"]
    S2 --> CAS["Asset (workspace, sha256)<br/>+ AssetReference"]
    S3 --> MT["Marten stream theo trang"]
    S4 --> SUB["StageTaskSubmission<br/>bản cũ Superseded"]
    S5 --> SNAP["ChapterSnapshot + ManifestHash"]
    S6 --> AI["AiSuggestion + Decision<br/>→ ScriptVersion mới"]
    SV --> GUARD{"EnforceAppendOnly<br/>trong SaveChanges"}
    SNAP --> GUARD
    CAS --> GUARD
    GUARD -->|"sửa hoặc xoá lịch sử"| ERR["Exception, huỷ transaction"]
    GUARD -->|"thêm mới"| AUD["AuditLog cùng transaction"]
    RES["Khôi phục bản cũ"] -->|"luôn tạo bản n+1"| SV
    RES --> CAS
    RES --> MT
```

---

## 6. CF5 — Approval, Release & Export

**Mục tiêu.** Duyệt khoá chương, bàn giao cho Publisher, làm ấn bản dịch, đặt giá, phát hành, xuất file, để độc giả mua và đọc; tiền về đúng tài khoản.

**Vai.** Producer, Editor, Letterer (dịch), Publisher, Reader, Admin.

**Bắt đầu.** Chương `InProduction`, mọi ô `Approved`.
**Kết thúc.** Ấn bản `Published`; độc giả có `ChapterEntitlement` và đọc trang trả phí; giao dịch `Approved`.

### 6.1 Các bước

| # | Ai | Màn hình | API / lệnh | Kết quả |
|---|---|---|---|---|
| 1 | Producer | `production?chapter=&tab=postproduction` → Kiểm tra trước | `GET /api/chapters/{id}/lock-gate` → `GetChapterLockGateQuery` | Danh sách chặn / cảnh báo (6.2). |
| 2 | Producer | **Duyệt chương** | `POST /api/chapters/{id}/approve` `[Producer]` → `ApproveChapterCommand` | Khoá dòng chương, chạy kiểm tra nhất quán, `ChapterLockGate`. Qua: `ChapterApproved`, `ChapterSnapshot` + `ManifestHash`, ấn bản gốc `vi` → `Approved` (D5), báo ê-kíp. |
| 3 | Producer | Link xem thử (`PreviewLinksModal`) | `POST /api/chapters/{id}/preview-links` (email, 1–720 giờ, mặc định 72) | Chỉ lưu hash token. Người nhận mở `/review/invite/:token` (`PublicPreviewView`), ảnh phủ watermark chữ "Bản xem thử – email – không chia sẻ" bằng lớp CSS/SVG. Thu hồi: `.../{linkId}/revoke`. |
| 4 | Producer | **Bàn giao Publisher** | `POST /api/chapters/{id}/hand-off` → `HandOffChapterCommand` | Cần `ChapterApproved`; `IsHandedOff = true`, báo Publisher. Lần 2 → 409. |
| 5 | Producer | tab `translations` | `POST /api/chapters/{id}/editions/open` `{ items[{LanguageCode, AssigneeUserId, DueDate}] }` → `OpenEditionsCommand` | Mở nhiều ngôn ngữ (`en`, `ja`) một lần, tất cả hoặc không, lỗi trả theo từng ngôn ngữ (Q49). Chia trang: `PUT .../editions/{lang}/pages/assignee`. |
| 6 | Letterer | `letterer/desk?chapter=&page=&lang=` | `PUT /api/pages/{p}/translations/{lang}/elements/{id}`; `POST .../editions/{lang}/pages/{pageId}/submit` → `SubmitPageTranslationCommand` | Bản dịch mở ngay khi Pencil trang được duyệt (Q41). Gợi ý dịch AI chỉ điền sẵn (Q30). |
| 7 | Editor (Producer) | Duyệt bản dịch trang | `POST .../editions/{lang}/pages/{pageId}/review` → `ReviewPageTranslationCommand` | `Approved` hoặc `ReworkRequired` (phải chỉ bóng dịch cần sửa). |
| 8 | Editor | Duyệt ấn bản | `POST .../editions/{lang}/review` → `ReviewEditionCommand` | `InReview → EditorApproved`; BR-06 người duyệt ≠ người dịch. |
| 9 | Producer | Nghiệm thu ấn bản | `POST .../editions/{lang}/approve` → `ApproveEditionCommand` | Cần `EditorApproved`, mọi trang dịch `Approved`, mọi trang gốc qua Final. Tạo snapshot theo ngôn ngữ → `Approved`. Giao cho Publisher: `.../editions/{lang}/hand-over`. |
| 10 | Publisher | `series/:s/chapters/:c/publishing` (`PublisherChapterManageView`) | `PUT /api/publisher/chapters/{c}/editions/{lang}/monetization` → `SetEditionMonetizationCommand` | Free (giá 0) hoặc trả phí 1.000–1.000.000đ, `0 ≤ trang xem thử < số trang`. Đổi trên ấn bản đã phát hành cần lý do. Audit `SET_EDITION_MONETIZATION`. Trả lại cho Producer: `.../send-back` (lý do). |
| 11 | Publisher | Như trên → Phát hành ngay / Hẹn giờ | `POST /api/chapters/{id}/editions/{lang}/publish` hoặc `/schedule` → `PublishEditionCommand` | `EditionMonetizationGate` chặn khi chưa đặt giá (D4). `Approved → Published`, `PublishedAt` tương lai = hẹn giờ (catalog ẩn tới giờ). |
| 12 | Producer (Editor chỉ JSON) | Xuất bản → Xuất file (`ChapterExportPanel`) | `POST /api/chapters/{c}/exports` → `CreateExportJobCommand`; `GET .../exports/{jobId}/file` | `PDF`, `CBZ` (kèm `ComicInfo.xml`), `WEBTOON`, `PAGE_IMAGES`, `OPEN_JSON`; `ExportWorker` chạy nền. Cần chương đã duyệt/phát hành và `ManifestHash` khớp. |
| 13 | Reader / khách | `/catalog`, `/catalog/series/:id`, `/catalog/read/:chapterId` (công khai); mobile `explore`, `comic_reader_page` | `GET /api/catalog/series`, `.../chapters/{id}`, `.../chapters/{id}/pages/{pageId}/image?lang=` | `ChapterReadAccess`: trang khoá → 403 `CHAPTER_LOCKED`; ngôn ngữ chưa phát hành → 404 `EDITION_NOT_PUBLISHED`, không rơi về ngôn ngữ gốc (D9b). Khách bấm đăng nhập → `/login?redirect=...` rồi quay lại đúng trang. |
| 14 | Reader | `/catalog/wallet` (cần đăng nhập), mobile `wallet_topup_dialog` | `POST /api/wallet/topup` → `CreateTopupCommand` (1.000–50.000.000đ, mục đích `Topup` hoặc `ChapterUnlock`) | Tạo giao dịch `Pending` + mã VietQR. Nạp Ví luôn về tài khoản nền tảng. Mọi đơn (nạp Ví, mở khoá) về **tài khoản nền tảng** (Q57). |
| 15 | SePay | — | `POST /api/payments/sepay/webhook` (`Authorization: Apikey`) → `ProcessSePayWebhookCommand` | Khớp mã đơn `PF…`, tài khoản nhận, số tiền → `Approved`; không khớp → giữ `Pending`. Chống gửi lặp. |
| 16 | Admin; Producer / Publisher chỉ xem | Admin tab Thanh toán; `/workspaces/:ws/revenue/payments` (`StudioPaymentsView`, chỉ xem) | `POST /api/platform/payments/{txId}/approve|reject`; `GET /api/workspaces/{ws}/payments` | Admin duyệt tay gói Studio và tài nguyên; nạp Ví và mở khoá do SePay tự xác nhận. Studio không duyệt (Q57). |
| 17 | Reader | Mở khoá chương | `POST /api/wallet/unlock-chapter` → `UnlockChapterCommand` | Trừ Ví theo giá server, chống mở trùng, giá đổi → 409 `PRICE_CHANGED`. Tạo `ChapterEntitlement` cho đúng ngôn ngữ. |
| 18 | Producer / Publisher | `/workspaces/:ws/revenue`, `.../revenue/readers`, `series/:s/revenue` | `GET /api/publisher/revenue` (+ `/timeseries`), `GET /api/workspaces/{id}/reader-stats/timeseries`, `.../studio-sales` | Lượt đọc (heartbeat `POST /api/catalog/chapters/{id}/read-heartbeat`), doanh thu tách theo ngôn ngữ và nơi tiền về. |

Producer khai tài khoản nhận tiền Studio: `PUT /api/workspaces/{ws}/payments/bank-account` → `UpdateStudioBankAccountCommand` (chỉ Producer, bắt buộc 2FA, lưu thêm dòng mới, audit `STUDIO_BANK_ACCOUNT_CHANGED` chỉ 4 số cuối). Publisher chỉ xem.

### 6.2 Gate 3 — `ChapterLockGate`

| Loại | Mã |
|---|---|
| Chặn | `NO_PAGES`, `TASK_GRID_NOT_APPROVED`, `OPEN_CHANGE_REQUESTS` (Open hoặc Resolved), `BLOCKING_FINDINGS`, `IMPACT_FLAGS` (ô gắn cờ lỗi thời) |
| Chặn, chỉ Series AI ảnh | `AI_CHAPTER_NOT_SUBMITTED`, `AI_PAGES_NOT_APPROVED` |
| Cảnh báo | `PAGES_WITHOUT_WORK`, `SCRIPT_NOT_FROZEN`, `PENDING_AI_SUGGESTIONS` |

### 6.3 Quy tắc chính

- **D1, Q10, BR-34:** xuất bản thuộc ấn bản ngôn ngữ; Chapter dừng ở `ChapterApproved`, bàn giao là sự kiện.
- **D5, Q14:** ấn bản gốc `Approved` ngay ở Gate 3; ấn bản dịch `Draft → InReview → EditorApproved → Approved → Published`.
- **D4, BR-33:** phải đặt Free/Trả phí trước khi phát hành; tiền VNĐ, không token.
- **D9b:** mua ngôn ngữ nào đọc ngôn ngữ đó, không fallback.
- **Q44, BR-32:** Publisher thao tác trong Studio mình; mọi thao tác sản xuất → 403.
- **Q57 (thay Q52):** mọi tiền VietQR về tài khoản nền tảng; Studio chỉ xem sổ giao dịch; Admin duyệt tay gói Studio/tài nguyên, còn lại SePay tự xác nhận.
- **BR-09:** ảnh gốc qua link ký ngắn hạn; link xem thử gắn email, có watermark.
- **Mở lại chương:** `POST /api/chapters/{id}/reopen` chỉ Producer, cần lý do, `ChapterApproved → InProduction`; ấn bản chưa phát hành về `Draft`, link xem thử bị thu hồi. Chương `HandedOffAndPublished` không mở lại được. Lưu trữ: `.../archive` / `.../restore` (D3).

### 6.4 Ngoại lệ

| Tình huống | Phản hồi |
|---|---|
| Duyệt chương khi còn ô chưa duyệt / phiếu mở / cờ lỗi thời | 409 kèm mã chặn đầu tiên |
| Bàn giao lần 2 | 409 |
| Mở nhiều ngôn ngữ, 1 ngôn ngữ lỗi | Không ngôn ngữ nào được mở, lỗi theo từng ngôn ngữ |
| Phát hành khi chưa đặt giá / giá sai | `MissingPricing` / `InvalidPrice` / `InvalidPreview` |
| Đọc trang khoá / ngôn ngữ chưa phát hành | 403 `CHAPTER_LOCKED` / 404 `EDITION_NOT_PUBLISHED` |
| Mở khoá khi giá vừa đổi / thiếu tiền | 409 `PRICE_CHANGED` / yêu cầu nạp Ví |
| Webhook không khớp đơn | Giao dịch giữ `Pending`, đối soát tay (xem lệch L12) |
| Xuất file khi hash snapshot lệch | Từ chối |
| Lưu trữ chương đã phát hành | 409 |

### 6.5 Sơ đồ

```mermaid
sequenceDiagram
    autonumber
    actor P as Producer
    actor E as Editor
    actor L as Letterer
    actor Pub as Publisher
    actor R as Reader
    participant API as BE API
    participant Pay as SePay / VietQR

    P->>API: GET /api/chapters/{id}/lock-gate
    P->>API: POST /api/chapters/{id}/approve
    alt Còn mã chặn
        API-->>P: 409 TASK_GRID_NOT_APPROVED / OPEN_CHANGE_REQUESTS / IMPACT_FLAGS
    else Qua Gate 3
        API->>API: ChapterApproved, ChapterSnapshot + ManifestHash, ấn bản vi Approved
        API-->>P: 200
    end
    opt Link xem thử
        P->>API: POST /api/chapters/{id}/preview-links (email, hạn)
    end
    P->>API: POST /api/chapters/{id}/hand-off
    API-->>Pub: Thông báo chương đã bàn giao

    P->>API: POST /api/chapters/{id}/editions/open (en, ja)
    L->>API: POST editions/{lang}/pages/{p}/submit
    E->>API: POST editions/{lang}/pages/{p}/review
    E->>API: POST editions/{lang}/review
    P->>API: POST editions/{lang}/approve
    API->>API: Snapshot theo ngôn ngữ, ấn bản Approved

    Pub->>API: PUT /api/publisher/chapters/{c}/editions/{lang}/monetization
    Pub->>API: POST /api/chapters/{id}/editions/{lang}/publish hoặc /schedule
    API-->>R: Ấn bản Published xuất hiện ở catalog

    R->>API: GET /api/catalog/chapters/{id}/pages/{p}/image?lang=vi
    API-->>R: 403 CHAPTER_LOCKED với trang ngoài phần xem thử
    alt Đủ số dư Ví
        R->>API: POST /api/wallet/unlock-chapter {ExpectedPriceVnd}
        API-->>R: Entitlement, đọc tiếp
    else Thanh toán VietQR
        R->>API: POST /api/wallet/topup
        API-->>R: Mã QR (tài khoản Studio nếu đã khai, không thì nền tảng)
        R->>Pay: Chuyển khoản
        Pay->>API: POST /api/payments/sepay/webhook
        API->>API: Khớp mã đơn, tài khoản, số tiền
        alt Không khớp
            API-->>P: Pending, Producer hoặc Admin đối soát tay
        end
    end
    P->>API: POST /api/chapters/{c}/exports (PDF, CBZ, WEBTOON, OPEN_JSON)
```

---

## 7. Phần dùng chung giữa các flow

### 7.1 Việc của tôi (CF6 cũ, cửa vào CF2/CF3)

`/my-work` (`MyWorkHubView`) gọi `GET /api/me/work` (`GetMyWorkQuery`), gom việc của mọi Studio người đó tham gia: lô việc, hàng chờ duyệt, kịch bản, ô việc Bible (TASK-44.2). Bấm thẻ mở thẳng bàn làm việc; ô việc chuyển `Assigned → InProgress` qua `StartStageTaskCommand`.

### 7.2 Cấu hình AI (Admin) — ảnh hưởng CF1, CF2, CF5

Theo code trên `trungkien`:

- Admin khai API ở một bảng `AiProviderCredential` (Gemini, OpenAI) và đặt tuyến `AiRoute` cho ba chức năng `Text`, `Image`, `Translation`: một API chính, tối đa một dự phòng (Q50, TASK-61). Route: `GET/POST /api/admin/ai-providers`, `PUT/DELETE .../{id}`, `POST .../{id}/test`, `GET /api/admin/ai-routes`, `PUT .../{capability}`, `PUT .../{capability}/enabled`. FE `AIConfigurationView` + `ai-config/`.
- Chưa có tuyến → 503 `AI_NOT_CONFIGURED`; chính và dự phòng cùng lỗi → `AI_PROVIDERS_UNAVAILABLE`; tuyến tắt → 403 `AI_DISABLED`.
- Hạn mức AI của Studio (`WorkspaceAiConfig`) do Admin sửa qua `PUT /api/admin/workspaces/{id}/ai-config`; Producer gọi `PUT /api/workspaces/{id}/ai-config` → 403. Token chia theo Studio từ `StudioResourcePool`.
- Token trong gói Studio chỉ dành cho AI kịch bản; AI dịch và AI ảnh không định giá (Q51).

**Đang đổi (quyết định Admin/Producer 2026-12-09, nhánh `feature/ai-config-be` `43c7b268` và `feature/ai-config-fe` `0343ce26`, chưa merge vào `trungkien`):** bỏ bật/tắt AI theo Studio; các Studio của một chủ dùng chung kho token; gỡ ô ép vừa bóng (`EnforceBalloonFit`) khỏi cấu hình dịch của Producer; từ cấm giữ ở cấp Studio; AI sinh ảnh tách sang nhánh `feature/ai-image`. Khi các nhánh này merge, mục này và mục 3.3 cần cập nhật.

### 7.3 Bảo mật đường dẫn (TASK-63, TASK-66)

- `RequireWorkspaceRoleFilter` tìm Studio từ `workspaceId` / `id` / `seriesId` / `chapterId` / `pageId` trên route rồi kiểm thành viên và vai; `RequireStudioPublisherAttribute` làm tương tự cho Publisher (kể cả `editionId`). Handler kiểm đối tượng con thuộc đúng đối tượng cha trên route (chặn IDOR).
- Không đưa id người dùng lên URL: dùng `api/me/...`, `api/users/me/...`.
- Reader: `/`, `/catalog`, `/catalog/series/:id`, `/catalog/read/:chapterId`, `/catalog/pricing`, `/review/invite/:token` là công khai; `/catalog/wallet`, `library`, `profile`, `notifications` cần đăng nhập và quay lại đúng trang sau đăng nhập.

---

## 8. Điểm lệch giữa spec và code

Phát hiện khi viết lại tài liệu này (2026-12-09). Cột "Đề xuất" chỉ là gợi ý, chưa ai chốt.

| # | Spec ghi | Code `trungkien` | Đề xuất |
|---|---|---|---|
| L1 | D5/Q14: đổi `EditorApproved` thành `Reviewed` | `EditionStatus.EditorApproved` vẫn dùng | Sửa spec theo code hoặc đổi tên enum |
| L2 | Q21(1): Gửi duyệt kịch bản chỉ thành công khi Bible chương đã đủ | Nộp chỉ cảnh báo; chặn cứng ở Gate 1 | Ghi rõ trong spec là chặn ở Gate 1 |
| L3 | BR-27(1): Artist tự quay Ink về Pencil | Chỉ Editor/Producer mở lại Pencil (TASK-74.1, Kiên chốt 2026-12-09) | Sửa BR-27(1) |
| L4 | BR-09: link xem thử tối đa 72 giờ | 1–720 giờ, mặc định 72 | Chốt một con số |
| L5 | Q2/BR-39: mỗi khung một `ChangeRequest` | Mỗi mục trả sửa một phiếu, không gộp khi trùng khung | Chấp nhận hoặc thêm gộp theo khung |
| L6 | Q42: Bảng việc có cột Duyệt cả chương | Công đoạn Review cấp chương **tắt mặc định** trong `SeriesPipelineFactory` | Quyết định bật mặc định hay giữ tuỳ Producer |
| L7 | "EditionSnapshot" (sơ đồ cũ, Q28) | Không có class riêng, dùng `ChapterSnapshot` có `LanguageCode` | Sửa tên trong spec |
| L8 | Chuỗi hash sự kiện Bible | `EventHash` theo từng event, không nối chuỗi | Sửa chữ "chuỗi" trong spec |
| L9 | BR-02 & BR-10: lưu `promptHash`; `AiSuggestionDecision` append-only | Lưu `PromptVersion` trên `AiAgentStep`; `AiSuggestionDecision` không nằm trong `EnforceAppendOnly` | Thêm vào danh sách chặn hoặc sửa spec |
| L10 | Q25/Q29: `ContentRevision` không còn dùng cho kịch bản | Chấp nhận đề xuất AI vẫn tạo `ContentRevision` rồi mới ghi `ScriptVersion` | Rà khi gỡ Scene (GĐ4 cũng đụng `content_revisions`) |
| L11 | BR-04, sơ đồ cũ: upload qua pre-signed URL thẳng lên R2 | Upload multipart qua BE | Sửa sơ đồ kiến trúc storage |
| L12 | Q57: nạp Ví và mở khoá do SePay tự xác nhận | Đối soát tay Admin chỉ nhận `StudioPackage`/`StudioResources`; đơn **Nạp Ví** và mở khoá trả vào tài khoản nền tảng **không ai duyệt tay được**, chỉ dựa vào SePay | Đúng thiết kế Q57; rủi ro đơn kẹt `Pending` khi SePay không khớp, quyết định riêng nếu cần duyệt tay |
| L13 | Q50: bảng API gồm Gemini, Cloudflare, OpenAI | Chỉ Gemini, OpenAI | Sửa spec |
| L14 | Q44: bỏ `SystemRole.Publisher` | Một số route Publisher vẫn dùng `[Authorize(Roles="Publisher")]` cùng `[RequireStudioPublisher]` | Kiểm lại claim còn được cấp không |
| L15 | Quyết định Admin/Producer cấu hình AI 2026-12-09 | Chưa ghi vào nhật ký quyết định của spec (sau Q54 chưa có); code chưa merge | Thêm mục Q55 khi merge |
| L16 | Brief ghi "từ cấm giữ ở cấp Studio" | Nhánh `feature/ai-config-fe` gỡ ô từ cấm của Studio (`ImageBlockedTerms` ở cấp Studio) | Cần Kiên xác nhận ý định trước khi merge |
| L17 | Q45: Series AI ảnh dùng `ChapterLockGate` riêng | Có, nhưng `/task-grid/generate` gọi tay trên Series AI có thể vẫn sinh ô (chưa kiểm) | Kiểm khi tách AI ảnh |
| L18 | D13 (TASK-74.4): gỡ hẳn Scene | `Scene.cs`, `ScenesController` vẫn còn trên `trungkien`; GĐ4 đang làm ở sandbox `scene-gd4` | Đang đổi |
| L19 | Code chết | `SubmitScriptCommand` cũ (`FreezeScriptCommands.cs`) không controller nào gọi | Dọn ở task dọn code |

---

## 9. Đang đổi (chưa merge vào `trungkien` ngày 2026-12-09)

| Thay đổi | Task / nhánh | Ảnh hưởng tài liệu |
|---|---|---|
| Gỡ hẳn Scene khỏi BE, FE, DB; `ScriptLine` gắn thẳng chương, `content_revisions` đánh số theo chương | TASK-74.4 (GĐ4), sandbox `panelforge-agent-scene-gd4` | CF1 bước 7, CF4 (bảng append-only, provenance `?sceneId=`) |
| Admin/Producer cấu hình AI: bỏ bật/tắt AI Studio, kho token chung, gỡ ép vừa bóng | `feature/ai-config-be`, `feature/ai-config-fe` | Mục 7.2, CF1 bước 5 (`AI_DISABLED`) |
| Tách AI sinh ảnh khỏi `trungkien` | `feature/ai-image` | Mục 3.3, Gate 3 mã AI |
