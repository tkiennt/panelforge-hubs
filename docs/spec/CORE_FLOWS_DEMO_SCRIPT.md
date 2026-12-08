# Kịch bản demo Core Flows PanelForge (toàn hệ thống)

| Mục | Nội dung |
|---|---|
| Dùng cho | Cả nhóm FA26SE251 khi demo với hội đồng / mentor |
| Đối chiếu với | Code nhánh `trungkien` ngày 2026-12-08 (BE `PanelForge_FA26SE251`, FE `panelforge-fe`, Mobile `panelforge-mobile`) |
| Spec gốc | [Master Spec V2.6](../V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md), [sơ đồ tuần tự CF1–CF5](../architecture/core-flows-sequence-diagrams.md), [luồng hiện tại theo code](../audit/workflow-2026-12/CURRENT_WORKFLOW.md) |

Bản trực quan: [CORE_FLOWS_DEMO.html](CORE_FLOWS_DEMO.html). Một chương đi qua ba giai đoạn **Pre-production** (CF1), **In-production** (CF2, CF3, cửa vào CF6) và **Post-production** (CF5); CF4 chạy ngầm suốt cả ba.

Tài liệu này chỉ ghi **những gì code đang làm được**. Mỗi luồng có: ai làm, bấm gì, hệ thống kiểm tra gì, nên nói gì, và chỗ nào **không** được nói là đã làm. Khi spec và code lệch nhau, đi theo code và nói đúng như mục "Giới hạn".

---

## 0. Chuẩn bị trước buổi demo

### 0.1 Môi trường

- BE chạy ở `Development` (hoặc bật `Seed:Demo=true`). Khi khởi động, `Program.cs` tự chạy `MasterDataSeeder`, `DevUserSeeder`, `PaymentDemoSeeder`, `DemoPipelineSeeder`.
- FE `npm run dev`, Mobile chạy bản build cho Reader.
- Bật SignalR (thông báo realtime) — mở 2 trình duyệt / 2 cửa sổ ẩn danh để người xem thấy thông báo nhảy sang vai khác.

### 0.2 Tài khoản demo (seed sẵn)

Mật khẩu chung là hằng `DefaultPassword` trong `src/PanelForge.Infrastructure/Persistence/Seeders/DevUserSeeder.cs`.

| Vai | Email | Dùng ở luồng |
|---|---|---|
| Producer | `producer@panelforge.com` | CF1 (chuyển Pre → In), CF2 (giao trang), CF5 (duyệt chương In → Post, bàn giao) |
| Writer | `writer@panelforge.com` | CF1 (kịch bản) |
| Artist | `artist@panelforge.com` | CF1 (concept Bible), CF2 (Pencil/Ink), CF3 (sửa theo yêu cầu) |
| Letterer | `letterer@panelforge.com` | CF2 (đặt chữ), CF5 (dịch ấn bản) |
| Editor | `editor@panelforge.com` | CF1 (khoá Canon), CF3 (duyệt trang) |
| Publisher | `publisher@panelforge.com` | CF5 (giá, phát hành, doanh thu) |
| Reader | `reader@panelforge.com` | CF5 trên mobile — ví đã có sẵn 50.000 VNĐ |
| Admin | `admin@panelforge.com` | Nhật ký audit (CF4) |

`PaymentDemoSeeder` tạo sẵn studio **KomaForge Studio**, bộ "Mặc Kiếm Lục: Trảm Long Nhai" với 2 chương đã phát hành và lịch sử giao dịch VietQR mẫu (1 giao dịch đang chờ).

### 0.3 Dữ liệu nên dựng trước (tránh mất thời gian trên sân khấu)

1. Một series mới có đủ thành viên các vai, **chương A** ở trạng thái PreProduction để demo CF1 từ đầu.
2. **Chương B** đã sang In-production, Pencil đã nộp vài trang — để demo CF2/CF3 không phải vẽ lại từ đầu.
3. **Chương C** đã duyệt toàn bộ ô việc — để demo CF5 (Post-production).
4. Ảnh tranh mẫu cho từng trang (PNG) để upload nhanh.

### 0.4 Kiểm tra 15 phút trước giờ demo

- [ ] Đăng nhập được cả 8 tài khoản.
- [ ] Thông báo realtime đến được vai kia (thử 1 lần nộp → duyệt).
- [ ] Ảnh upload hiển thị (R2 / storage cục bộ hoạt động).
- [ ] Mobile vào được catalog, thấy 2 chương của "Mặc Kiếm Lục".
- [ ] Không có thay đổi chưa commit làm lệch bản đang chạy.

---

## 1. Toàn cảnh 6 luồng

```mermaid
flowchart LR
    CF1["CF1 · Kịch bản + Bible<br/>Pre → In"] --> CF2["CF2 · Sản xuất chương<br/>Pencil → Ink ∥ Letter"]
    CF2 --> CF3["CF3 · Duyệt trang<br/>yêu cầu sửa theo panel"]
    CF3 -->|sửa lại| CF2
    CF3 --> CF5["CF5 · Duyệt chương In → Post → bàn giao<br/>→ ấn bản → phát hành → độc giả trả tiền"]
    CF4["CF4 · Phiên bản & truy vết<br/>(chạy ngầm suốt các luồng)"] -.-> CF1
    CF4 -.-> CF2
    CF4 -.-> CF5
    CF6["CF6 · My Work Hub<br/>cửa vào việc của mọi vai"] -.-> CF2
    CF6 -.-> CF3
```

| Luồng | Thời lượng gợi ý | Mức sẵn sàng |
|---|---|---|
| CF1 Kịch bản, Bible (Pre) | 5–6 phút | Rất chắc — demo cả nhánh lỗi 409 |
| CF6 My Work Hub | 1–2 phút | Chắc — dùng làm cầu nối giữa các vai |
| CF2 Sản xuất chương | 5–6 phút | Chắc ở bàn vẽ/đặt chữ và lưới việc |
| CF3 Duyệt trang | 4–5 phút | Rất chắc — luật 4 mắt, yêu cầu sửa theo panel |
| CF4 Phiên bản & truy vết | 2–3 phút | Chắc ở chống sửa lịch sử, SHA-256, khôi phục n+1 |
| CF5 Duyệt chương → phát hành → độc giả (Post) | 6–7 phút | Chắc ở duyệt chương, ấn bản, giá, mở khoá chương |

Gợi ý thứ tự trình bày: **CF1 → CF6 → CF2 → CF3 → CF4 → CF5**. CF6 đặt sau CF1 vì lúc đó chương vừa sang In-production và lưới việc vừa sinh việc cho Artist/Letterer, mở My Work Hub sẽ thấy việc mới xuất hiện.

---

## 2. CF1 — Pre-production: kịch bản, Series Bible và chuyển sang In-production

**Mục tiêu:** chứng minh không thể bắt đầu vẽ khi kịch bản và nhân vật chưa được chốt.

| # | Vai | Thao tác trên màn hình | Hệ thống làm gì (code) |
|---|---|---|---|
| 1 | Producer | Mời thành viên, tạo series, gán vai theo series (`Studio members`, `Series crew`) | `AddMember`, `AcceptInvitation`, `CreateSeries`, `AddSeriesMember` |
| 2 | Writer | Mở **Script Editor** (`/workspaces/:ws/series/:s/script/editor?chapterId=`), viết kịch bản Trang → Panel → lời thoại, gõ tên nhân vật | `SaveChapterScriptCommand` + `ChapterScriptSaver`: chuẩn hoá tên, **tự tạo mục Bible nháp** cho tên mới, lưu `ScriptVersion` mới |
| 3 | Artist | Mở **Series Bible**, nộp concept cho nhân vật vừa tạo | `SubmitBibleConcept` → `ConceptSubmitted` |
| 4 | Editor | Trong Bible: yêu cầu làm lại 1 lần, rồi **khoá Canon** | `ReviewBibleEntryRevision` (ReworkRequired, đếm vòng) → `ConfirmBibleEntryRevision` (CanonLocked, BR-06 người duyệt ≠ người nộp) |
| 5 | Writer | **Nộp kịch bản** để duyệt | `SubmitChapterScriptCommand` lưu `SubmittedScriptManifest`, thông báo Editor |
| 6 | Producer | Tab **Tiền sản xuất** của chương (`.../production?chapter=&tab=pre`) → **Bắt đầu sản xuất** | `StartChapterProductionCommand` (chuyển Pre → In) |

**Điều kiện chuyển Pre → In (kiểm tra trong 1 transaction có khoá chương):**
- Kịch bản đang `InReview` và đúng bản đã nộp — nếu Writer sửa sau khi nộp → **409 `SCRIPT_VERSION_OUTDATED`**.
- Bible không đổi kể từ lúc nộp — nếu đổi → **409 `ScriptManifestOutdated`** kèm diff.
- Mọi nhân vật có hình (không phải "đám đông") phải đã khoá Canon (`ChapterCastGate`) — thiếu → 409 kèm danh sách chặn.
- Đủ điều kiện: **khoá vĩnh viễn kịch bản**, chương sang `InProduction`, **sinh lưới việc** (trang × công đoạn) và giao trang.

**Nên demo nhánh lỗi:** bấm Bắt đầu sản xuất khi còn 1 nhân vật chưa khoá Canon → màn hình hiện lý do chặn → Editor khoá → bấm lại thành công. Đây là điểm mạnh nhất của CF1.

**Nói thêm (có test):** `StartChapterProductionTests` 23, `ChapterCastGateTests` 13, `ScriptLifecycleTests` 12, ~28 file test Bible.

**Không nói:** "nộp kịch bản bị chặn khi còn mục Bible nháp" — hiện chỉ cảnh báo lúc nộp, chặn cứng nằm ở bước chuyển sang In-production.

---

## 3. CF6 — My Work Hub (cửa vào việc của mọi vai)

| # | Vai | Thao tác | Hệ thống |
|---|---|---|---|
| 1 | Artist | Mở `/my-work` | `GET /api/me/work` (`GetMyWorkQuery`) gom việc của **mọi studio** người đó tham gia: lô việc, hàng chờ duyệt, kịch bản, ô Bible |
| 2 | Artist | Bấm thẻ "Pencil trang 1–4" | FE dựng link đúng bàn làm việc (`shared/lib/myTodos.ts`) và mở **Artist Desk** |
| 3 | — | Bàn làm việc mở ra | Ô việc tự chuyển `Assigned → InProgress` (`StartStageTaskCommand`, kiểm tra công đoạn trước đã xong — BR-19) |

**Nói:** một người có thể là Artist ở studio này và Editor ở studio khác; hub gộp tất cả.

**Không nói:** Writer cũng tự chuyển trạng thái — kịch bản không phải ô việc nên không có bước này.

---

## 4. CF2 — Sản xuất chương

| # | Vai | Thao tác | Hệ thống |
|---|---|---|---|
| 1 | Producer | Tab **Lưới việc** (`tab=grid`): xem trang × công đoạn, giao lô trang cho Artist/Letterer | `AssignStageTaskLots` |
| 2 | Artist | Artist Desk: áp **khung mẫu** hoặc **tự nhận diện panel** từ ảnh | `ApplyFrameTemplate` sắp **thứ tự đọc** theo hướng series (RTL/LTR); FE `panelDetection.ts` (XY-cut) |
| 3 | Artist | Upload Pencil, **nộp** | `SubmitStageTasksCommand` chụp snapshot mỗi lần nộp (BR-01). Khung panel bị khoá sau công đoạn vẽ đầu (`WorkScopeGuard`) |
| 4 | Editor | Duyệt Pencil (xem CF3) | Duyệt xong mở **hai nhánh song song**: Ink (tranh) và Letter (chữ) |
| 5 | Artist | Ink trang đã duyệt; thử **quay về Pencil** | `RollbackToPencilCommand` (BR-27.1) |
| 6 | Letterer | **Letterer Desk** (`.../letterer/desk?chapter=`): đặt bong bóng thoại theo kịch bản đã khoá | Phần tử chữ lưu theo event stream Marten của từng trang; `LetteringWarningRules` cảnh báo tràn chữ, sai thứ tự đọc; nộp bị chặn nếu vi phạm BR-20 |
| 7 | Editor | Duyệt Letter | Letter chỉ duyệt được khi nhánh Ink cùng trang đã nộp (`TaskGridRules.AwaitingSiblingBranch`) |

**Nói:** hai nhánh Ink và Letter chạy song song nhưng hội tụ ở bước duyệt; trang ghép (tranh + chữ) dựng bằng `PageImageBuilder`.

**Không nói:**
- "Ảnh ghép tự lưu lên R2 khi hai nhánh xong" — hiện dựng khi cần (đọc, xem thử, xuất file).
- "Letterer dịch đa ngôn ngữ ngay trong CF2" — dịch đã tách sang ấn bản ngôn ngữ ở CF5.

---

## 5. CF3 — Duyệt trang và yêu cầu sửa theo panel

| # | Vai | Thao tác | Hệ thống |
|---|---|---|---|
| 1 | Editor | Mở hàng chờ duyệt (`/workspaces/:ws/review-queue`) → trang chờ duyệt | `ReviewView` / tab Duyệt trang; chế độ xem **toàn trang / chỉ tranh / so với bản phác** |
| 2 | Editor | Chọn panel, chọn lớp (tranh hoặc chữ), khoanh vùng, ghi nhận xét → **Yêu cầu sửa** | `RequestStageTaskChangesCommand`: bắt buộc có panel + lớp + nhận xét, vùng khoanh chuẩn hoá 0..1, **mỗi panel một ChangeRequest**; lỗi tranh về ô Artist, lỗi chữ về ô Letterer |
| 3 | Artist | Thấy thông báo realtime, mở bàn vẽ: vùng lỗi hiện đè lên đúng panel | `ChangeRequestRegionOverlay`; sửa và nộp lại (bản cũ thành Superseded — BR-27) |
| 4 | Editor | Duyệt lại → **Duyệt** | `ApproveStageTaskCommand` chặn khi còn yêu cầu sửa mở, chữ chưa vừa bong bóng, nhánh song song chưa nộp; tự xác nhận các yêu cầu đã giải quyết |

**Nhánh lỗi nên demo (luật 4 mắt BR-06):** dựng trước 1 tài khoản vừa là người nộp vừa có quyền duyệt (vd. Producer tự nộp 1 ô) → tự duyệt bài của mình thì nút Duyệt bị khoá; gọi API trực tiếp cũng bị từ chối — server kiểm, không chỉ ẩn nút.

**Nói thêm (có test):** `TaskGridHandlerTests` (87 test), FE `pageReviewRules` 34, `ReviewView` 19, `useStageTaskPageReview` 19.

**Không nói:**
- Thuật toán chồng lấn ≥ 15% — **spec đã bỏ (Q35)**, Editor chọn panel trực tiếp.
- Chế độ slider / onion-skin / pixel diff trong màn duyệt — chưa có ở đây.
- "Trang tự chuyển Approved khi yêu cầu sửa cuối cùng được xác nhận" — Editor vẫn bấm Duyệt.

---

## 6. CF4 — Phiên bản và truy vết (xương sống)

CF4 không có màn riêng; demo bằng cách chỉ ra dấu vết của các luồng vừa chạy.

| Điểm demo | Cách cho xem | Code |
|---|---|---|
| Lịch sử chỉ-thêm | Mở **lịch sử chương** / **nguồn gốc chương** (`ChapterHistoryDrawer`, `ChapterProvenanceModal`) | `PanelForgeDbContext.EnforceAppendOnly()` từ chối sửa/xoá `ScriptVersion`, `ChapterSnapshot`, `AuditLog`, `AssetReference`, `BibleRevisionEvent` — `AppendOnlyHistoryGuardTests` 10 |
| Tranh định danh SHA-256 | Upload lại cùng 1 ảnh → không tạo file mới | `Asset` khoá theo (workspace, sha256); server tự tính lại hash, lệch với client là từ chối (BR-04) — `ArtworkUploadTests` 48 |
| Khôi phục phiên bản = bản n+1 | Thanh phiên bản tranh / ngăn phiên bản kịch bản → Khôi phục | `RestoreArtworkVersion`, `RestoreScriptVersion` |
| Kịch bản khoá vĩnh viễn khi chương sang In-production | Writer thử sửa kịch bản chương đã sản xuất → bị chặn | `ScriptLineRules` trả 409 khi Frozen (Q32) |
| Mở lại ô đã duyệt + cờ ảnh hưởng | Producer mở lại ô Pencil đã duyệt → các ô phía sau được đánh dấu đầu vào lỗi thời | `ReopenStageTask`, `ResolveStageTaskImpact` |
| Nhật ký audit | Admin mở **Audit log** | `AdminAuditLogView` |

**Không nói:** "Marten Event Store cho toàn hệ thống" hay "chuỗi EventHash cho mọi sự kiện" — Marten chỉ dùng cho phần tử canvas của trang; hash sự kiện chỉ có ở revision Bible, còn `ChapterSnapshot` có `ManifestHash`.

---

## 7. CF5 — Post-production: duyệt chương, ấn bản, phát hành và độc giả trả tiền

| # | Vai | Thao tác | Hệ thống |
|---|---|---|---|
| 1 | Producer | Tab **Hậu kỳ** (`tab=postproduction`) → **Kiểm tra trước** → **Duyệt chương** | `ApproveChapterCommand` chạy kiểm tra nhất quán rồi `ChapterLockGate`: không còn ô chưa duyệt, yêu cầu sửa mở, lỗi chặn, cờ ảnh hưởng. Chạy dưới khoá. Tạo `ChapterSnapshot` có `ManifestHash`; ấn bản ngôn ngữ gốc tự Approved |
| 2 | Producer | Tạo **link xem thử** gửi đối tác | `PreviewLinks/*`, trang `/preview/:token` hiện watermark |
| 3 | Producer | **Bàn giao Publisher** | `HandOffChapterCommand`, thông báo Publisher; bấm lần 2 → 409 |
| 4 | Producer → Letterer → Editor → Producer | Mở ấn bản tiếng Anh, chia trang cho Letterer dịch, Editor duyệt từng trang, Producer duyệt ấn bản | `SubmitPageTranslation`, `ReviewEdition`, `ApproveEdition` (snapshot theo ngôn ngữ) |
| 5 | Publisher | **Ấn bản & giá** (`.../chapters/:c/publishing`): đặt giá VNĐ, số trang xem miễn phí → **Phát hành ngay** hoặc hẹn giờ | `SetEditionMonetizationCommand` (1.000–1.000.000 VNĐ), `PublishEditionCommand` |
| 6 | Reader (mobile) | Mở chương → đọc trang miễn phí → gặp paywall | `ChapterReadAccess`: trang khoá trả **403** từ server, không chỉ che trên app |
| 7 | Reader (mobile) | **Mở khoá chương** bằng ví (đã có 50.000 VNĐ) | `UnlockChapterCommand`: lấy giá từ server, chống mở trùng, báo `PRICE_CHANGED` nếu giá vừa đổi |
| 8 | Reader (mobile) | **Nạp ví** → hiện mã VietQR | `CreateTopup` tạo giao dịch chờ; hoàn tất khi webhook SePay gọi về (`ProcessSePayWebhook`, chống gửi lặp) |
| 9 | Publisher | **Doanh thu** / **Độc giả** (`/workspaces/:ws/revenue`) | `GetReadershipDashboardQuery`, heartbeat đọc từ mobile |

**Lưu ý bước 8:** webhook cần `SePay:WebhookApiKey` và một lần chuyển khoản thật (hoặc gọi webhook thử theo payload trong `SePayWebhookTests`). Nếu không chuẩn bị được, chỉ cho xem mã QR + giao dịch "đang chờ" đã seed, rồi dùng số dư sẵn có để mở khoá.

**Nhánh lỗi nên demo:** Producer bấm Duyệt chương khi còn 1 yêu cầu sửa mở → danh sách lý do chặn hiện ra.

**Nói thêm (có test):** `ChapterPublishFlowTests` 38, `PageTranslationReviewTests` 40, `VietQrPaymentFlowTests` 16, `SePayWebhookTests` 15, `PreviewPageAccessTests` 16, mobile `monetization` 11.

**Không nói:**
- "Watermark in vào ảnh" — hiện là lớp phủ trên trình duyệt, ảnh gốc không có watermark.
- "Bàn giao tự đóng gói PDF/CBZ" — xuất file là chức năng riêng (Producer → Xuất bản).
- "Duyệt ấn bản dịch tự dựng ảnh trang tiếng Anh" — chưa có.
- "Ví là sổ cái chỉ-thêm" — số dư được cập nhật trực tiếp, lịch sử nằm ở các giao dịch.

---

## 8. Bảng giới hạn đã biết (để trả lời câu hỏi hội đồng)

| Spec / sơ đồ ghi | Code hiện tại | Trả lời gợi ý |
|---|---|---|
| `ApproveGate1Command`, `ScriptsController`, `VersionsController` | `StartChapterProductionCommand`, `ScriptLines*`, lịch sử nằm trong từng feature | Tên trong sơ đồ là tên khái niệm; code gộp bước Pre → In vào lệnh bắt đầu sản xuất |
| Overlap ≥ 15% để cô lập lỗi | Editor chọn panel trực tiếp (Q35) | Đổi vì chọn panel chính xác hơn tính hình học |
| `PageReviewStatus = Reviewing` | Hàng chờ duyệt lấy từ trạng thái ô việc | Trạng thái trang được suy ra từ các ô việc |
| Ảnh ghép lưu R2 khi xong hai nhánh | Dựng khi cần | Tiết kiệm lưu trữ; có thể cache sau |
| Watermark trên ảnh | Lớp phủ CSS | Hạn chế đã biết, ưu tiên sau |
| Marten cho toàn hệ thống | Marten cho canvas; EF + chặn sửa ở `SaveChanges` cho phần còn lại | Append-only được ép ở tầng lưu trữ, có test |
| Ví sổ cái chỉ-thêm | Số dư + bảng giao dịch | Giao dịch không sửa được; số dư là giá trị tổng hợp |

---

## 9. Phân công trình bày

Nhóm tự điền. Gợi ý: mỗi người trình bày luồng mình nắm code nhiều nhất, người còn lại đóng vai thứ hai trên cửa sổ bên cạnh để thông báo realtime hiện ra trước mặt hội đồng.

| Luồng | Người trình bày | Người đóng vai phụ |
|---|---|---|
| CF1 |  |  |
| CF6 + CF2 |  |  |
| CF3 |  |  |
| CF4 |  |  |
| CF5 (web) |  |  |
| CF5 (mobile Reader) |  |  |
