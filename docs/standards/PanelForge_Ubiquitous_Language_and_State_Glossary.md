# PanelForge — Bộ Ngôn Ngữ Chung (Ubiquitous Language) & Quy Chuẩn Trạng Thái Hệ Thống

> **Dự án:** PanelForge Manga Production Platform (`FA26SE251` / `GFA26SE140`)  
> **Mục đích:** Thiết lập từ vựng chuẩn hóa duy nhất (Single Source of Truth) giữa **Mã nguồn (.NET, React, Flutter)**, **Tài liệu đồ án (Report 3 SRS, Report 4 SDD)**, và **Văn bản cam kết Hội đồng (BM04 Review 2)**.  
> **Áp dụng:** Giải quyết triệt để lỗi dùng sai trạng thái, lẫn lộn giữa thực thể cha - con, và không đồng nhất danh từ.  
> **Tài liệu bổ trợ chuyên sâu:** Xem [Quy chuẩn Đặt tên State Machine & Khung Chuẩn Hóa](./PanelForge_State_Machine_Naming_Standards.md) (Ánh xạ ngữ pháp Parts of Speech, Casing, XState v5 `dot.case`, Guards/Actions).

---

## 1. NGUYÊN TẮC CỐT LÕI VỀ TRẠNG THÁI (CORE STATE PRINCIPLES)

Theo hướng dẫn chuyên đề Workflow của Trường (*slide W03, W07, W13*):
1. **Một thực thể (Entity) chỉ sở hữu vòng đời của chính nó:** Không được gán trạng thái của thực thể con (`Assignment`, `Script`) vào thực thể cha (`Chapter`).
2. **Năm khái niệm không được trùng lặp:**
   - **ChapterStatus:** Chương đang sản xuất, đã duyệt hay đã phát hành ra công chúng?
   - **ScriptLifecycle:** Kịch bản đang soạn, đã đóng băng hay đang xin mở lại?
   - **AssignmentStatus:** Người được giao việc (Artist/Letterer) đang làm đến đâu?
   - **StageProgressStatus:** Khung tranh / Trang đang ở nấc thang công đoạn nào?
   - **SubmissionStatus:** Bản nộp bài nào đang chờ duyệt, bản nào bị thay thế?
3. **Mỗi bước chuyển trạng thái (Transition) bắt buộc có:** Sự kiện kích hoạt (Event/Trigger), Điều kiện tiên quyết (Guards/BR), và Quyết định phân quyền (Actor/RBAC).

---

## 2. BỘ NGÔN NGỮ CHUNG (UBIQUITOUS LANGUAGE)

### 2.1. Phân vai & Người dùng (Roles & Actors)

> 💡 **Quy Chuẩn Phân Tầng Vai Trò Hai Cấp (Two-tier Role Scoping - Spec D10 / UIQ-11i):**  
> 1. **Cấp Studio (`StudioWorkspace`):** Chỉ gồm **`Producer`**, **`Publisher`** và **`Member`** (plan 41 SWS-D1). Mời vào Studio chỉ cần email, không chọn vai nghề.  
> 2. **Cấp Bộ Truyện (`Series`):** Quyền nghề tính từ **khe việc** (`SeriesWorkSlot`, bảng `series_work_slots`) và các việc đang mở. Có 5 loại khe (`WorkType`): `Script` (Kịch bản), `Artwork` (Vẽ), `Lettering` (Chữ), `Translation` (Dịch), `Review` (Duyệt). Bảng `series_members` và `SeriesRole` không còn dùng (SWS-D2). Tên vai Writer, Artist, Letterer, Editor vẫn dùng trong giao diện để gọi người đang giữ khe tương ứng.

| Thuật ngữ Tiếng Anh | Tiếng Việt chuẩn | Phạm vi | Mô tả trách nhiệm |
|---|---|---|---|
| **Administrator** | Quản trị viên hệ thống | Toàn hệ thống | Quản lý tài khoản, tài khoản ngân hàng nền tảng, đối soát VietQR, quyền tạo Studio và quota AI (Q44). Không can thiệp nội dung. |
| **Producer** | Giám đốc sản xuất / Chủ Studio | Workspace / Series | Quản lý workspace, tạo Series, bật/tắt công tắc cho phép dùng AI sinh ảnh ở **cấp Series** (`Series.AiImageLevel`, Q45), tạo chương, đóng băng kịch bản (Gate 1, *Bắt đầu sản xuất*); chỉ đọc Series Bible ngoài quyền yêu cầu vẽ lại concept (Q20, Q22), giao việc Page/Panel, **duyệt ảnh AI thuần của Editor (tuân thủ 4-mắt BR-06, Q45)**, nghiệm thu chương (Gate 3) và bàn giao cho Publisher (Quyết định 2026-11-15: Producer bàn giao, Publisher phát hành; mở lại InProduction vẫn do Producer). Có quyền chuyển đổi bình luận trang (Pinned Page Comments) thành yêu cầu làm lại (Rework). Kịch bản khoá cứng sau Gate 1, không mở lại kịch bản (Q32). |
| **Member** | Thành viên Studio | Workspace | Thành viên nội bộ của Studio. Không mang vai nghề; quyền trong từng Series tính từ việc đang giữ (`WorkType`, SWS-D2). |
| **Writer** | Tác giả kịch bản | Series (giữ việc `Script`) | Độc quyền sáng tác kịch bản (`Page -> Panel -> Content`), bôi đen tham chiếu Bible, gắn cờ Quần chúng, viết định nghĩa mục nháp, đổi biến thể theo chương khi cần (mặc định tự đề xuất, Q22), góp ý / yêu cầu vẽ lại concept Bible (Q19, Q20). |
| **Artist** | Họa sĩ (Chì / Mực) | Series (giữ việc `Artwork`) | Vẽ Concept Art Bible, dựng khung Frame Template, tách khung tranh (OpenCV/XY-cut), thực hiện Pencil & Ink vẽ tay trên Page được giao (mặc định có cả `graphic:write` và `letter:write` theo BR-31) và tự kiểm thiết kế bằng Vision. **Đã gỡ hoàn toàn tính năng sinh ảnh AI khỏi Artist (Q45).** Khi kiêm nhiệm công đoạn Lettering, được miễn gate tải ảnh và kiểm tra bóng thoại vector (BR-19, BR-31). Bàn vẽ tự động kích hoạt `InProgress` khi mở (UIQ-11). |
| **Letterer** | Người đặt thoại & SFX | Series (giữ việc `Lettering`; người dịch giữ `Translation`) | Vai trò phụ việc tùy chọn (`letter:write` only): bố trí Position Record bóng thoại `{x,y,w,h}`, nội dung đa ngôn ngữ và SFX. |
| **Editor** | Biên tập viên | Series (giữ việc `Review`; không kiêm Vẽ, Chữ, Dịch ở cùng Series, SWS-D4) | Xác nhận concept Series Bible = khoá Canon (Q20); duyệt Gate 2 (`CompositeUnderReview`), chọn Panel đích tạo Change Request (sinh nhiều CR chung `group_id` nếu nhiều Panel; bỏ ngưỡng 15% theo Q35), duyệt bản dịch `ChapterEdition`. Trên các Series được Producer bật AI (Q45): **độc quyền dùng AI sinh ảnh Model Sheet Series Bible dựa vào mô tả của Editor và dùng Editor AI Studio để sinh ảnh thuần cho chương từ Script + Series Bible, đối chiếu và chỉnh prompt sửa lại** rồi gửi Producer duyệt. Hỗ trợ chế độ đọc truyện tranh liên tục (Series Continuous Reader) và Comic Review Mode (UIQ-11o). |
| **Publisher** | Thành viên phụ trách phát hành | Studio được mời (Q44) | Xem gói bàn giao, trả ấn bản về Producer kèm lý do, đặt giá và số trang xem thử, rồi phát hành hoặc hẹn giờ theo `editionId`. Quyền áp dụng cho các Series thuộc Studio đã cấp vai. |
| **External Reviewer** | Người đánh giá bên ngoài | Ngoài nền tảng | Nhận link xem thử có watermark (`PreviewLink`), gửi nhận xét trước ngày xuất bản. Không có tài khoản WS. |
| **Reader** | Độc giả | Web Catalog / Mobile Reader | Đăng ký tài khoản `User`, chọn ngôn ngữ đọc, nạp Ví VNĐ (`wallets`) và mở khóa từng ấn bản ngôn ngữ (`edition_entitlements`). |

---

### 2.2. Danh mục Thực thể Nghiệp vụ (Business Entities)

| Thực thể (Entity) | Cấp độ (Scope) | Định nghĩa chuẩn |
|---|---|---|
| **StudioWorkspace** | Toàn cục | Không gian làm việc khép kín của một Studio, độc lập về dữ liệu, thành viên và quota. |
| **Series** | Workspace | Một bộ truyện tranh, có cấu trúc pipeline công đoạn, hướng đọc (RTL/LTR), Bible riêng. |
| **SeriesWorkSlot** (khe việc) | Series | Người giữ một loại việc ở Series. `IsDefault` = khe mặc định cấp Series do Producer giao; khe không mặc định sinh khi nhận việc cấp chương. Kết thúc khe ghi `EndedAt`, không xoá dòng. |
| **StageTaskLot** (lô việc) | Chapter | Một lần giao cho một người: một công đoạn trên một dải trang, bắt buộc có hạn `DueDate` (ASG-09). |
| **StageTask** (ô việc) | StageTaskLot | Một trang ở một công đoạn. `ReadyAt` = lúc mọi tiền đề đã duyệt, ô được bắt đầu. Trong tài liệu cũ gọi là `Assignment`. |
| **ReviewerLockPolicy** | Series | Phạm vi khoá Duyệt: `SeriesScoped` hoặc `ChapterScoped` (SWS-D15). |
| **SlaPreset** | Series | Bộ ngưỡng nhắc việc theo nhịp ra chương: `Weekly`, `BiWeekly`, `Monthly` (SWS-D17). |
| **StudioCalendar** | Studio | Lịch làm việc của Studio: múi giờ, bỏ cuối tuần, ngày nghỉ (`StudioHoliday`). Dùng để tính hạn và ngưỡng nhắc việc (SWS-D18). |
| **AttentionDigest** | Studio | Bản tin đầu ngày gom các nhắc việc không gấp của một người thành một thông báo (SWS-D19). |
| **Không gian cá nhân** (`StudioWorkspace.Kind = Personal`) | Toàn cục | Workspace riêng của một người, tạo bằng *Viết riêng*, tối đa 1. Chỉ có chữ: không ê-kíp, không Gate 1, không tải ảnh (Spec V3 §15, COL-01). |
| **SeriesCollaboration** | Series nguyên tác | Đề nghị hợp tác từ Series cá nhân tới một Studio: `Pending`, `Active`, `Declined`, `Withdrawn`; lưu chương mẫu và `TermsAcceptedAt` (COL-03, COL-09). |
| **Series `CoProduced`** (Nguyên tác) | Workspace | Bản sao nhập vào Studio khi Chấp nhận hợp tác; giữ `SourceSeriesId`, `OriginAuthorUserId`; hiện "Nguyên tác: <Writer>". Thuộc Studio, không rút về (COL-07, COL-10). |
| **SeriesBible** | Series | Hồ sơ kinh thánh bối cảnh của Series; lưu trữ thiết kế nhân vật, sự kiện, địa điểm, luật thế giới. |
| **BibleEntry** | SeriesBible | Một nhân vật / địa điểm / đạo cụ (hoặc thuật ngữ, quy tắc, sự kiện); có tên bất biến, unique theo `normalized_name`, không có bí danh hay code rườm rà. Phụ đề gộp vào mô tả. Có cờ **Quần chúng** (`is_crowd`) và cờ nháp chờ định nghĩa (`IsStub`) (Q16). |
| **BibleDetails** | BibleEntry | Đặc tả chi tiết tinh giản trong `DetailsJson`, chuẩn hóa gồm `Age` (độ tuổi/giai đoạn) và `ArtistNotes` (ghi chú vẽ có cấu trúc) qua `BibleDetailsParser`. |
| **BibleEntryRevision** | BibleEntry | Một bản tạo hình của mục, gắn **nhãn biến thể** (`StageName` / `stageName`, ví dụ "Lúc nhỏ"), ảnh concept CAS SHA-256 (01 ảnh Concept duy nhất, đã loại bỏ `SPEC_DELIVERABLES`); không gắn số chương (Q16, BR-15). Đặc tả ngoại hình lưu trong `DetailsJson` gồm `Age` (nhân vật) và `ArtistNotes` (ghi chú vẽ). Có thuộc tính tính toán `IsLocked` (`ReviewStatus == CanonLocked`). Hỗ trợ đồng thuận mềm (`Soft Endorsement`) của Writer. |
| **Danh sách thực thể chương** (`chapter_bible_bindings`) | Chapter | Các mục Bible có trong kịch bản chương (người nói tự khớp/tự tạo, đoạn Writer bôi đen) và bản tạo hình chương dùng; khoá cùng kịch bản ở Gate 1 (BR-35). |
| **Chapter** | Series | Một chương truyện (gồm `ChapterStatus`: `PreProduction`, `InProduction`, `ChapterApproved`, `Archived`; kết thúc tại `ChapterApproved`, D1, D3). |
| **SubmittedScriptManifest** | Chapter | Bản ghi đóng băng kịch bản & danh mục thực thể Bible tại thời điểm nộp (Gate 1 submit): lưu SHA-256 kịch bản + danh mục thực thể Bible và SHA-256 từng mục; phát hiện xung đột trả 409 Conflict (Quyết định 2026-11-15 (D2)). |
| **ChapterHandedOff** | Chapter | Sự kiện miền / bản ghi kiểm toán ghi nhận Producer bàn giao chương đã đạt Gate 3 cho Publisher (lưu `handed_off_at`, `handed_off_by`, D1). |
| **ChapterEdition** | Chapter | Ấn bản ngôn ngữ của chương (`Draft`, `InReview`, `Reviewed`, `Approved`, `Published`); lưu con trỏ `current_published_snapshot_id` (D1, D5). |
| **ScriptVersion** | Chapter | Phiên bản kịch bản bất biến tạo mỗi lần Writer lưu (mã băm SHA-256); chương giữ con trỏ bản đã gửi duyệt (Q15, D9c). |
| ~~**Script Refreeze**~~ | Chapter | (Đã bỏ theo Q32) Quy trình Producer chốt lại kịch bản cũ khi đang `InProduction`. Theo Q32, kịch bản khoá cứng sau Gate 1, không mở lại và không chốt lại. |
| ~~**Split Script Impact**~~ | Script / Assignment | (Đã bỏ theo Q32) Cơ chế phân loại tác động do sửa kịch bản. Theo Q32, kịch bản không sửa sau Gate 1, không còn cờ ảnh hưởng do kịch bản. |
| **Cross-Studio My Work Hub** | Toàn hệ thống (`/my-work`) | Trung tâm tổng hợp công việc cá nhân xuyên suốt mọi Studio (`GET /api/me/work`), gom nhóm theo trạng thái (Đang làm, Cần sửa, Chờ duyệt) và hỗ trợ lọc theo Studio / Role (UIQ-11q). |
| **Series Continuous Reader** | Series (`/series/:id/read`) | Chế độ đọc truyện liên tục toàn bộ các chương của bộ truyện dành cho Producer và Editor, hỗ trợ xem trước sản phẩm thực tế như độc giả. |
| **Pinned Page Comments** (`page_comments`) | Page / Series | Hệ thống bình luận định vị toạ độ trên trang tranh (`pinX`, `pinY`), hỗ trợ Producer chuyển đổi trực tiếp bình luận thành yêu cầu sửa bài (`ConvertCommentToRework`). |
| **Series Reading Direction Enum** | Series | Chuẩn hóa enum hướng đọc: `RightToLeft = 0` (Manga, mặc định hệ thống), `LeftToRight = 1` (Webtoon/Western), `Vertical = 2` (UIQ-11l). |
| **Artist Lettering Exemption** | Assignment / Submit | Quy tắc miễn gate kiểm tra tải ảnh khi Artist kiêm nhiệm công đoạn Lettering (BR-19, BR-31, UIQ-11j), thay bằng kiểm tra bóng thoại vector. |
| **AllowSoloCreatorReview** | Series | Cấu hình cho phép tác giả độc lập (solo creator) tự duyệt concept/kịch bản của chính mình, ngoại lệ cho nguyên tắc 4 mắt. |
| **PageReviewStatus** / **PanelStageProgress** | Page / Panel | Tách bạch trạng thái duyệt cấp Trang (`Draft`, `Reviewing`, `Approved`, `ChangesRequested`) và tiến độ kỹ thuật cấp Khung ảnh (`InProgress`, `Submitted`, `InReview`, `ChangesRequested`, `Approved`). Trang đạt Approved ⇔ 100% Panel Approved (D6). |
| **ChapterEdition** | Chapter × Lang | Ấn bản theo từng ngôn ngữ (`original_language` / `release_languages`) với trạng thái xuất bản và giá VNĐ riêng (Q9, Q10). |
| **ContentLanguage** (Ngôn ngữ nội dung) | Series / ChapterEdition | Ngôn ngữ của chữ trong truyện, khác ngôn ngữ giao diện. Chỉ gồm `vi` (Tiếng Việt, ngôn ngữ gốc cố định), `en` (English) và `ja` (日本語 / Tiếng Nhật); danh mục ở `GET /api/languages` (Q49). |
| **Ngôn ngữ dịch** (Translation language) | Series | Ngôn ngữ trong `release_languages` khác ngôn ngữ gốc: `en`, `ja`. Producer mở nhiều ngôn ngữ dịch của một chương trong một lần, mỗi ngôn ngữ có người dịch và hạn riêng; sau đó mỗi ấn bản đi riêng theo D5 (Q49). |
| **Scene (Ẩn dưới DB)** | Chapter | Một Scene mặc định ẩn do hệ thống tạo cho mỗi Chapter (`scene_id` NOT NULL dưới DB theo D2); không hiển thị trên UI kịch bản và đã bỏ `ChapterScript` (D5). |
| **PanelContent** | Panel | Đơn vị nội dung trong Panel (`ACTION_DIRECTION`, `DIALOGUE/THOUGHT`, `NARRATION`, `SFX`), chữ thuần; thoại ghi tên người nói `speaker_label`. Liên kết Bible: người nói tự khớp/tự tạo, lời dẫn do Writer bôi đen tham chiếu; gom ở Danh sách thực thể chương (Q16). |
| **Page** | Chapter | Một trang truyện vật lý trong chương; chứa một hoặc nhiều khung tranh (Panel). |
| **Panel** | Page | Một khung tranh; đơn vị cơ sở để giao việc, kiểm tra chất lượng và cô lập sửa chữa. |
| **Assignment** | Chapter / Panel | Thẻ phân công công việc cụ thể cho một thành viên ở một công đoạn (PipelineStage). |
| **Submission** | Assignment | Lần nộp bài của nghệ sĩ (gắn asset hash và số revision cụ thể). |
| **ChangeRequest** | Submission | Phiếu yêu cầu chỉnh sửa do Editor phát hành, khoanh vùng lỗi trên panel hoặc ảnh. |
| **StageProgress** | Panel × Stage | Tiến độ kiểm duyệt cổng kỹ thuật của một panel qua từng công đoạn. |
| **AiWorkflowRun** | Scene / Chapter | Một phiên chạy ngầm của tiến trình AI nhiều bước (Multi-agent run). |
| **AiSuggestion** | AiWorkflowRun | Một đề xuất cụ thể do AI đưa ra; bắt buộc chờ con người phê chuẩn. |
| **PreviewLink** | Chapter | Đường dẫn xem trước bảo mật có giới hạn thời gian, sinh watermark cho người ngoài. |
| **PreviewFeedback** | PreviewLink / Mobile | Nhận xét của độc giả/reviewer gắn với vị trí panel hoặc chương đang xem. |

---

## 3. BẢNG QUY CHUẨN TRẠNG THÁI TOÀN HỆ THỐNG (STATE ENUMS & MACHINES)

### 3.1. ChapterStatus (Vòng đời Chương — chuẩn V2.6 Final, Quyết định 2026-11-15 (D1, D3))
*Thực thể: `Chapter` — Người quyết định: `Producer` (Gate 3, bàn giao, mở lại InProduction, lưu trữ/khôi phục)*

```mermaid
stateDiagram-v2
    [*] --> PreProduction: Khởi tạo chương
    PreProduction --> InProduction: Producer duyệt Gate 1 (Script Freeze)
    InProduction --> ChapterApproved: Producer nghiệm thu Gate 3 (100% Page Approved)
    ChapterApproved --> InProduction: Producer mở lại chương kèm lý do Audit (BR-12)
    PreProduction --> Archived: Producer xóa/lưu trữ chương (D3)
    InProduction --> Archived: Producer lưu trữ chương (D3)
    ChapterApproved --> Archived: Producer lưu trữ chương (D3)
    Archived --> PreProduction: Producer khôi phục chương (khi chưa InProduction)
    Archived --> InProduction: Producer khôi phục chương
    ChapterApproved --> [*]: Bàn giao phát sinh sự kiện ChapterHandedOff (D1)
```

| Tên trạng thái | Ý nghĩa chuẩn | Quyền chuyển | Ghi chú & Điểm sửa |
|---|---|---|---|
| `PreProduction` | Đang chuẩn bị kịch bản & Series Bible trước Gate 1. | Mặc định | Khóa sửa kịch bản khi sang `InProduction`. |
| `InProduction` | Chương đang trong quá trình vẽ tranh & đặt thoại. | Producer | Bắt đầu từ Gate 1 sau khi duyệt kịch bản và khóa Bible. |
| `ChapterApproved` | Producer xác nhận toàn bộ trang đã hoàn tất, đạt Gate 3 và sẵn sàng bàn giao cho Publisher. | Producer | Gộp `Locked` cũ vào `ChapterApproved` theo **Q1**. Vòng đời Chapter dừng tại đây (D1). Bàn giao phát sinh sự kiện `ChapterHandedOff` (lưu `handed_off_at`, `handed_off_by`). Mở lại `InProduction` độc quyền của Producer (không có luồng Publisher trả về bàn giao). |
| `Archived` | Chương bị đưa vào kho lưu trữ (soft deletion giữ nguyên toàn bộ lịch sử revision, audit log và provenance, Quyết định 2026-11-15 (D3)). | Producer | Chương rỗng ở `PreProduction` được xóa cứng khỏi CSDL; chương đã có dữ liệu / `InProduction` chỉ được chuyển sang `Archived`. Có thể khôi phục bất kỳ lúc nào. Chương đã có ấn bản `Published` không bao giờ được xóa. |

---

> **Hiện trạng code (BE `120b359d`, 2026-11-29), khác quyết định D1/D3 và đang chờ chốt:**
> - Enum `ChapterStatus`: `PreProduction = 0`, `InProduction = 1`, `ChapterApproved = 2`, `HandedOffAndPublished = 3`. Không có `Archived`.
> - `HandOff()` giữ `ChapterApproved` và ghi `IsHandedOff`, `HandedOffAt`, `HandedOffById`.
> - Khi Publisher phát hành hoặc hẹn giờ, `Publish()` chuyển chương sang `HandedOffAndPublished`. Reader chỉ thấy chương khi `PublishedAt` đã tới. Trạng thái này không mở lại được.
> - Xoá chương còn sửa được là xoá mềm. Code chưa có lệnh lưu trữ hoặc khôi phục chương.

### 3.1.b. ChapterEditionStatus (Vòng đời Ấn bản Ngôn ngữ — Quyết định 2026-11-15 (D1, D4, D5))
*Thực thể: `ChapterEdition` — Người quyết định: `Letterer/Translator` (nộp bản dịch), `Editor` (duyệt Reviewed), `Producer` (duyệt Approved), `Publisher` (cấu hình giá, phát hành/hẹn giờ Published)*

```mermaid
stateDiagram-v2
    [*] --> Draft: Khởi tạo ấn bản
    Draft --> Approved: Ấn bản gốc — Gate 3 Chapter đạt (D5)
    Draft --> InReview: Ấn bản dịch — nộp đủ bản dịch
    InReview --> Draft: Editor yêu cầu sửa bản dịch (ChangeRequest)
    InReview --> Reviewed: Editor duyệt (đổi từ EditorApproved, lưu reviewed_by + reviewer_role, D5)
    Reviewed --> Approved: Producer duyệt phát hành ấn bản dịch (Gate 3 chương đã đạt)
    Approved --> Published: Publisher phát hành ngay / đến giờ hẹn (đã cấu hình Free/Paid, D1, D4)
    Published --> [*]
```

| Tên trạng thái | Ý nghĩa chuẩn | Quyền chuyển | Ghi chú & Điểm sửa |
|---|---|---|---|
| `Draft` | Đang chuẩn bị nội dung hoặc bản dịch. | Mặc định | Ấn bản gốc tự động tạo cùng Chapter; ấn bản dịch do dịch giả nhập. |
| `InReview` | Ấn bản dịch đã nộp bản dịch hoàn chỉnh, chờ thẩm định. | Letterer / Translator | Chỉ dành cho ấn bản dịch. |
| `Reviewed` | Ấn bản dịch đã được Editor thẩm định đạt chất lượng (đổi tên từ `EditorApproved`, lưu `reviewed_by` + `reviewer_role`, Quyết định 2026-11-15 (D5)). | Editor (hoặc Producer dự phòng) | Tuân thủ luật 4 mắt BR-06: Editor duyệt phải khác người nhập bản dịch. |
| `Approved` | Producer phê duyệt cho phép xuất bản ấn bản (ấn bản gốc tự động đạt `Approved` khi Gate 3 đạt, D5). | Producer | Tạo `EditionSnapshot` chứa bản ghép render hoàn chỉnh. |
| `Published` | Ấn bản đã phát hành ra công chúng trên Reader (hoặc đến giờ hẹn). | Publisher | Lưu con trỏ `current_published_snapshot_id` (D1). Bắt buộc cấu hình Free/Paid trước khi xuất bản (D4). |

> [!WARNING]
> **ĐIỂM SỬA QUAN TRỌNG:** Loại bỏ hoàn toàn chữ `Locked` khỏi vòng đời Chapter. Không đưa `Frozen` hay `InProgress` vào `ChapterStatus`!

---

> **Hiện trạng code (BE `120b359d`, 2026-11-29), khác quyết định D1/D5 và đang chờ chốt:**
> - Enum là `EditionStatus`: `Draft = 0`, `InReview = 1`, `EditorApproved = 2`, `Approved = 3`, `Published = 4`. Chưa đổi `EditorApproved` thành `Reviewed`, chưa lưu `reviewed_by` và `reviewer_role`.
> - Con trỏ snapshot là `CurrentSnapshotId`. Code chưa có `EditionSnapshot` riêng.
> - Ấn bản gốc được phát hành hoặc hẹn giờ cùng chương. Hẹn giờ ấn bản dịch chưa được hỗ trợ và trả 409 (GAP-01).
> - Ấn bản đã `Published` không mở lại được.

### 3.2. ScriptStatus (Vòng đời Kịch bản trên Chapter — Q15)
*Thực thể: `Chapter.ScriptStatus` — Quyết định: `Writer` (gửi / hủy gửi), `Producer` (bắt đầu sản xuất / mở lại)*

```mermaid
stateDiagram-v2
    [*] --> Draft: Writer viết; mỗi lần Lưu tạo ScriptVersion (SHA-256)
    Draft --> InReview: Writer Gửi duyệt (push bản mới nhất; Danh sách thực thể chương đã chốt: mục nháp đã định nghĩa hoặc Quần chúng — Q21, Q22)
    InReview --> InReview: Writer lưu tiếp / Gửi duyệt lại; Editor góp ý theo dòng
    InReview --> Draft: Writer Rút về bản thảo (recall-script)
    InReview --> Frozen: Producer Bắt đầu sản xuất (Gate 1; PreProduction -> InProduction; Bible đã khoá Canon)
    Frozen --> [*]: Khoá vĩnh viễn, chỉ đọc (Q32)
```

| Trạng thái | Ý nghĩa |
|---|---|
| `Draft` | Writer viết và lưu tự do; chưa gửi Editor. |
| `InReview` | Đã gửi; Editor đọc đúng bản đã gửi và góp ý theo dòng (không đổi trạng thái, không bắt buộc). Writer vẫn sửa, lưu và gửi lại; Writer có thể Rút về bản thảo. |
| `Frozen` | Kịch bản chỉ đọc (sửa trả **409**), chương `InProduction`. Khoá vĩnh viễn, chỉ đọc (Q32: không có unfreeze/refreeze). |

`IsScriptFrozen` là cột phụ bằng `ScriptStatus == Frozen`, giữ cho truy vấn cũ. Producer chỉ đọc nội dung kịch bản (BR-07).

---

### 3.3. BibleRevisionStatus (Vòng đời Series Bible)
*Thực thể: `BibleEntryRevision` — Quyết định: `Writer` (định nghĩa, góp ý, yêu cầu vẽ lại), `Artist` (nộp phiên bản concept, trả lời góp ý), `Editor` (góp ý, yêu cầu vẽ lại, **xác nhận = khoá Canon**), `Producer` (chỉ yêu cầu vẽ lại) — Q19, Q20, Q22*

```mermaid
stateDiagram-v2
    [*] --> Draft: Writer đặc tả / hệ thống tự tạo (IsStub chờ định nghĩa)
    Draft --> ConceptSubmitted: Artist nộp phiên bản concept (CAS SHA-256), mục đã có định nghĩa
    ConceptSubmitted --> ConceptSubmitted: Writer/Editor góp ý, Artist trả lời (theo phiên bản)
    ConceptSubmitted --> ReworkRequired: Writer, Editor hoặc Producer yêu cầu vẽ lại kèm nhận xét (Q22)
    ReworkRequired --> ConceptSubmitted: Artist nộp phiên bản concept mới
    ConceptSubmitted --> CanonLocked: Editor xác nhận = khoá canon (🔒 Bất biến, Q20)
    CanonLocked --> Superseded: Bản thay thế cùng biến thể được khoá (chương gắn bản cũ giữ nguyên, Q23)
```

| Tên trạng thái | Ý nghĩa chuẩn | Actor thực hiện |
|---|---|---|
| `Draft` | Bản mô tả của Writer (chờ Artist vẽ concept). Mục tự tạo từ người nói / bôi đen bắt đầu ở đây với cờ `IsStub` (chờ Writer viết định nghĩa; Artist chưa nộp concept được, `409`). | Writer / hệ thống |
| `ConceptSubmitted` | Artist đã nộp một **phiên bản concept** (bất biến, `v1, v2…`, ảnh CAS SHA-256). Góp ý và trả lời gắn theo phiên bản, không đổi trạng thái. Writer có thể bấm **Đồng thuận mềm (`Soft Endorsement`)**; cờ này tự động xóa nếu bị yêu cầu vẽ lại. | Artist (nộp), Writer (đồng thuận mềm) |
| `ReworkRequired` | Bản vẽ bị trả về kèm nhận xét; Artist nộp phiên bản mới. Hàng đợi thiết kế ưu tiên mục này lên đầu. | Writer, Editor hoặc Producer |
| `CanonLocked` | Editor xác nhận phiên bản đang nộp và khoá vĩnh viễn làm bản mẫu chính thức của Series (khác Artist đã nộp, BR-06). Với Studio độc lập có bật `AllowSoloCreatorReview`, tác giả được phép tự xác nhận. Không thể unlock; sửa thiết kế cùng biến thể qua `/supersede`, huỷ qua `/cancel-replacement`, tạo hình khác thì thêm biến thể mới. | Editor (hoặc Solo Creator) |
| `Superseded` | Bản thay thế cùng biến thể đã được khoá; không chọn tay được nữa, chương đang gắn bản này vẫn dùng — không tự chuyển (Q23) (suy ra từ sự kiện, không phải giá trị enum). | Hệ thống (khi Editor khoá bản thay thế) |

> `WriterEndorsed` bị bỏ theo Q20 (Editor xác nhận là khoá luôn). Dữ liệu cũ đang `WriterEndorsed` chuyển về `ConceptSubmitted` để Editor xác nhận lại.

Cờ **Quần chúng** (`is_crowd`) trên mục (chỉ Writer bật/tắt, Q19): không cần thiết kế, không vào hàng đợi Artist, không chặn Gate 1; chương đã chốt giữ giá trị cờ lúc chốt.

---

### 3.4. AssignmentStatus (Trạng thái Nhiệm vụ phân công)
*Thực thể trong code: `StageTask` (ô việc) gộp trong `StageTaskLot` (lô việc). Tên `Assignment` chỉ còn trong tài liệu cũ.*

```mermaid
stateDiagram-v2
    [*] --> Assigned: Producer giao việc
    Assigned --> InProgress: Người nhận bắt đầu làm (Stage trước đã Approved)
    Assigned --> Blocked: Dependency chưa hoàn thành
    Blocked --> InProgress: Hết chặn
    InProgress --> Submitted: Người nhận nộp bài (Đủ artifact)
    Submitted --> UnderReview: Editor mở xem bài nộp
    UnderReview --> Approved: Editor duyệt đạt (Khác người nộp, BR-26)
    UnderReview --> ReworkRequired: Editor trả về kèm ChangeRequest
    ReworkRequired --> InProgress: Người nhận vào sửa
    Approved --> ReworkRequired: Kịch bản đổi (Impact Review đánh dấu)
    Assigned --> Cancelled: Producer hủy việc
    Approved --> [*]
```

| Tên chuẩn thống nhất | Tên cũ / Alias trong code | Ý nghĩa chuẩn |
|---|---|---|
| `Assigned` | `Assigned` | Đã giao việc, chờ người nhận bắt đầu. |
| `Blocked` | `Blocked` | Bị chặn do khâu trước chưa xong hoặc phụ thuộc kịch bản. |
| `InProgress` | `InProgress` | Người nhận đang thực hiện công việc. |
| `Submitted` | `Submitted` | Đã nộp bài, tạo Submission Pending. |
| `UnderReview` | `Reviewing` (trong BM04) | Editor đang thẩm định bài nộp. |
| `Approved` | `Approved` / `Done` | Editor duyệt đạt, mở khóa stage kế tiếp. |
| `ReworkRequired` | `ReworkRequired` | Bị trả về từ cổng duyệt hoặc bị cờ Impact Review do kịch bản đổi. |
| `Cancelled` | (Planned RF-17) | Producer hủy bỏ nhiệm vụ hoặc tái phân công. |

> [!TIP]
> **THỐNG NHẤT DANH TỪ:** Thống nhất dùng **`UnderReview`** (trong code) hoặc cho phép hiển thị trên UI là **`In Review` / `Reviewing`**. Trong tài liệu SDD & SRS, ghi rõ: `UnderReview (Reviewing)`.

---

> **Hiện trạng code (BE `120b359d`, 2026-11-29):**
> - `AssignmentStatus` (V2) có giá trị 1–7, không có `Cancelled`. Huỷ việc là ghi `CancelReason` rồi xoá mềm, không áp dụng cho việc đã `Approved`.
> - Lưới giao việc V3 dùng `StageTaskStatus`: `Unassigned`, `Assigned`, `InProgress`, `Submitted`, `UnderReview`, `Approved`, `ReworkRequired`, `Cancelled` (0–7).
> - Ở V3, nộp ô không phải cổng duyệt thì ô chuyển thẳng sang `Approved`. Nộp ô cổng duyệt thì chuyển sang `Submitted`.
> - Theo Q32, kịch bản không đổi sau Gate 1. Nhánh `Approved → ReworkRequired` do kịch bản đổi trong sơ đồ là nội dung cũ, không áp dụng.

### 3.5. Phân Định Tiến Độ Panel và Duyệt Trang (Quyết định 2026-11-15 (D6))
*Thực thể: `PanelStageProgress` (cấp Khung) & `PageReviewStatus` (cấp Trang)*

- **`PanelStageProgress` (Tiến độ kỹ thuật từng công đoạn của Panel):**
  - Đơn vị: `Panel × Stage` (`Pencil`, `Ink`, `Color`, `Lettering`).
  - Trạng thái: `InProgress` → `Submitted` → `InReview` → `ChangesRequested` / `Approved`.
- **`PageReviewStatus` (Trạng thái duyệt nghiệm thu Trang):**
  - Đơn vị: `Page`.
  - Trạng thái: `Draft` → `Reviewing` → `ChangesRequested` / `Approved`.
  - **Quy tắc suy diễn (Derivation Rule):** Trang đạt `Approved` khi và chỉ khi 100% Panel trên trang đó có `PanelStageProgress` đạt `Approved` ở công đoạn tương ứng. Trạng thái Trang phản ánh tổng thể trên Kanban và là điều kiện tiên quyết nghiệm thu Gate 3 (BR-12).

---

### 3.6. SubmissionStatus & ChangeRequestStatus
*Thực thể: `Submission` & `ChangeRequest` — Module Quality Control*

- **Submission:**
  - `Pending`: Mới nộp, chờ xem xét.
  - `Approved`: Được chấp thuận.
  - `Rejected`: Bị từ chối.
  - `Superseded`: Bị thay thế khi nghệ sĩ nộp lại bản vẽ mới sau chỉnh sửa.
- **ChangeRequest:**
  - `Open`: Editor phát hành yêu cầu sửa kèm vùng khoanh.
  - `Resolved`: Nghệ sĩ đã sửa xong và đánh dấu giải quyết.
  - `Verified`: Editor kiểm tra lại và xác nhận đã sửa đạt.
  - `Rejected`: Producer/Editor bác bỏ yêu cầu sửa sau khi trao đổi.

---

> **Hiện trạng code lưới V3 (BE `120b359d`, 2026-11-29):**
> - Lệnh duyệt bị chặn khi còn phiếu `Open`. Phiếu `Resolved` không chặn và được chuyển sang `Verified` trong lệnh duyệt (BR-39.4). Xác nhận phiếu riêng lẻ không duyệt ô.
> - Cờ kiểm tra bóng thoại chặn duyệt mọi ô cấp trang, nhưng lúc nộp chỉ được kiểm tra ở ô Lettering. Ô Color vẫn nộp được khi còn cờ (TASK-9).

### 3.7. AI Workflow, Image Draft & Suggestion Status
*Thực thể: `AiWorkflowRun`, `AiSuggestion` & `AiImageDraft` — Module AI / Editor AI Studio (Q45)*

- **AiRunStatus:** `Queued` $\rightarrow$ `Running` $\rightarrow$ `WaitingForHuman` (chờ người) / `Completed` (hoàn tất) / `Failed` (thất bại) / `Interrupted` (bị gián đoạn).
- **AiSuggestionStatus:** `Pending` $\rightarrow$ `Accepted` (chấp nhận, tạo revision) / `Rejected` (từ chối, không đổi gì) / `ChangesRequested` (yêu cầu sửa).
- **AiImageDraftStatus (Editor AI Studio, Q45):** `Queued` (trong hàng đợi) $\rightarrow$ `Running` (đang gọi provider ảnh) $\rightarrow$ `Ready` (sẵn sàng để Editor đối chiếu/chỉnh prompt sửa lại) / `Failed` (thất bại); từ `Ready` $\rightarrow$ `Used` (Editor chọn chốt vào panel, gửi Producer duyệt theo BR-06) / `Discarded` (loại bỏ).

---

## 4. MA TRẬN ĐỐI CHIẾU ĐIỂM LỆCH (DISCREPANCY MATRIX) & GIẢI PHÁP KHẮC PHỤC

| Mục so sánh | Trong Code hiện tại | Trong Commitment BM04 | Trong Report 3 (SRS) / Report 4 (SDD) | Điểm lệch & Nguy cơ | Giải pháp chuẩn hóa thống nhất |
|---|---|---|---|---|---|
| **1. Vòng đời Chapter** | `InProduction, Approved, Locked, Published` | `InProduction → Approved → Published` | Nhiều chỗ còn ghi `Locked` | Code và báo cáo còn tồn tại chữ `Locked` trong khi BM04 đã bỏ. | • Giữ BM04 theo chuẩn mới bỏ `Locked`.<br>• Cập nhật task **RF-16** xóa `Locked` khỏi code trước 20/11.<br>• Tìm và thay thế `Locked` $\rightarrow$ `Approved` trong SRS/SDD. |
| **2. Kịch bản vs Chapter** | `Chapter.ScriptStatus` (`Draft / InReview / Frozen`); code còn `ScriptReopenStatus` (sẽ gỡ, SCR-09) | Ghi gộp: `Chapter: InProduction → Frozen → ReopenRequested...` | Một số sơ đồ vẽ lẫn vào Chapter | Nhầm thực thể cha (`Chapter`) với trạng thái kịch bản và tác vụ (`Assignment`). | • Viết tách: `Script: Draft ↔ InReview → Frozen` (Q32: không mở lại); `Chapter: PreProduction → InProduction → ChapterApproved`; `Assignment: Approved → ReworkRequired → InProgress`. |
| **3. Trạng thái duyệt việc** | `AssignmentStatus.UnderReview` | `Assignment: ... → Reviewing → ...` | SDD §4 ghi `UnderReview`, BM04 ghi `Reviewing` | Lệch danh từ giữa code (`UnderReview`) và BM04 (`Reviewing`). | • Chấp nhận `UnderReview` là mã nội bộ (Code enum), `Reviewing` là nhãn hiển thị nghiệp vụ (Display Label). Bổ sung chú thích này vào SDD. |
| **4. Cờ hủy Assignment** | Chưa có enum `Cancelled` | BM04 ghi có `Cancelled` | State machine §6.4 có vẽ `Cancelled` | Code chưa định nghĩa giá trị enum `Cancelled = 8`. | • Nằm trong task **RF-17** (hạn 20/11) do Tâm phụ trách. Thêm `Cancelled = 8` vào `AssignmentStatus.cs`. |
| **5. Tài khoản Reader** | `Catalog API` public; Reader là `User` có Ví VNĐ và quyền đọc theo ấn bản | Ghi: `Publisher and Reader have accounts (BR-07, BR-24)` | SRS phân định Web Reader và Mobile Reader | Dễ hiểu lầm phải đăng ký mới đọc được ấn bản Free. | • Theo BR-33: ấn bản Free đọc không cần mở khoá; ấn bản Trả phí cần tài khoản + Ví VNĐ để mở khoá đúng ấn bản ngôn ngữ đó. |

---

## 5. TỔ CHỨC CẤU TRÚC THƯ MỤC CHUẨN ĐỒ ÁN (FOLDER STRUCTURE REFACTORING)

Toàn bộ thư mục `Report` đã được tái cấu trúc thành 6 nhóm chức năng rõ ràng, không còn file rác hay file lộn xộn ở thư mục gốc:

```
D:\FPT-STUDY\10_FALL-2026\SEP490\Report\
│
├── 00_Huong_Dan_Templates/         # Toàn bộ hướng dẫn của Trường & Giảng viên
│   ├── Capstone_Huong-dan-chuan-bi-Review-va-Hoi-dong_v1.3.pdf
│   ├── Casptone Project Excel Template.xlsx
│   ├── Mo-hinh-hoa-hanh-vi-Activity-Sequence-State-Machine.pdf
│   └── Workflow_La_Gi_Dinh_Nghia_Va_Dac_Ta.pdf      # [ĐÃ CHUYỂN VÀO] Slide quy chuẩn Workflow
│
├── 01_Phieu_De_Tai_BM01/           # Phiếu đăng ký đề tài & Hồ sơ thay đổi (BM01, BM03)
│   ├── GFA26SE140_Phieu_FA26SE251_JapanComicWorkflow_V1.3.docx
│   └── _Old_Versions/
│
├── 02_Reports/                     # Các tập báo cáo chuyên môn (Report 1 -> Report 6)
│   ├── PanelForge_Ubiquitous_Language_and_State_Glossary.md  # [FILE NÀY] Từ vựng & Trạng thái chuẩn
│   ├── PanelForge_State_Machine_Naming_Standards.md          # [MỚI] Quy chuẩn đặt tên State Machine & XState v5
│   ├── Report1_Introduction/
│   ├── Report2_Management_Plan/
│   ├── Report3_SRS/                # Đặc tả yêu cầu phần mềm
│   │   ├── PanelForge_57_Use_Cases.docx             # [ĐÃ CHUYỂN VÀO] Danh sách 57 Use Cases
│   │   ├── PanelForge_UseCase_Diagram.mmd           # [ĐÃ CHUYỂN VÀO] Sơ đồ Use Case Mermaid
│   │   ├── PanelForge_UseCase_Diagram.puml          # [ĐÃ CHUYỂN VÀO] Sơ đồ Use Case PlantUML
│   │   └── Report3_Software Requirement Specification.docx
│   ├── Report4_SDD/                # Thiết kế kiến trúc & Dữ liệu
│   │   ├── PanelForge_Production_Workflow_Optimization.md # [ĐÃ CHUYỂN VÀO] Báo cáo tối ưu hóa quy trình
│   │   ├── Report4_PanelForge_Architecture_and_Diagrams.docx # [ĐÃ ĐƯA TỪ PENDING VÀO]
│   │   └── Report4_Software Design Document.docx
│   ├── Report5_Testing/            # Kế hoạch & Kết quả kiểm thử
│   └── Report6_UserGuides/         # Hướng dẫn sử dụng
│
├── 03_Defense_Review/              # Tài liệu các đợt Review và Bảo vệ Hội đồng
│   ├── Review2/                    # [MỚI] Tài liệu đợt Review 2
│   │   ├── SEP490_FA26SE251_R2_Commitment.docx       # Cam kết BM04
│   │   └── phu-luc-A-defense-1.1.md                 # Đề xuất khối lượng công việc
│   └── Defense1.1/                 # [MỚI] Chuẩn bị hồ sơ cho Defense 1.1
│
├── 04_Final_Report/                # Bộ báo cáo tổng hợp cuối kỳ (gộp tất cả các report)
│
├── 05_Visualizers_Prototypes/      # [MỚI] Bộ công cụ HTML trực quan hóa tương tác
│   ├── PanelForge_Editor_Workspace.html
│   ├── PanelForge_Sequential_Workflow.html
│   ├── PanelForge_Workflows_Swimlane.html
│   └── PanelForge_Workflows_Visualizer.html
│
└── _Archive_Dumps/                 # [MỚI] Lưu trữ các file trích xuất tạm (*_dump.txt)
    ├── bm01_v1.3_dump.txt
    ├── report1_dump.txt
    └── report2_dump.txt
```
