# ERR · Báo cáo kiểm tra timeout, thông báo và câu lỗi chung (2026-12-25)

> **Task:** TASK-92, 92.1 đến 92.7. Đợt này chỉ kiểm tra, không sửa mã.
> **Mã đã đọc (nhánh `trungkien`):** `panelforge-fe` `f88a1d10`, `PanelForge_FA26SE251` `8efd29c1`, `panelforge-mobile` `3043947`. Trong lúc đo, FE có thêm `a50f8c04`: chỉ đổi câu chữ và test, số dòng mã trong báo cáo vẫn đúng.
> **Danh sách vị trí đầy đủ:** [APPENDIX.md](APPENDIX.md)

**Phần lớn kết luận ở đây đến từ đọc mã.** Riêng bốn điểm R1/R2, R3, R4 và R7 đã chạy thử ở local ngày 2026-12-25, cả bốn đều xảy ra; cách thử và giới hạn ở §8.1. Chỗ suy luận từ cách thư viện hoạt động được ghi "suy luận". Phần chưa chạy nằm ở §8.2.

Viết tắt đường dẫn: **FE** = `panelforge-fe/src/`, **BE** = `PanelForge_FA26SE251/src/`, **MO** = `panelforge-mobile/lib/`.

---

## 1. Kết luận chính

| # | Mức | Phát hiện | Người dùng thấy gì |
|---|---|---|---|
| R1 | Cao, **đã thử** | Mobile coi mọi lỗi khi làm mới phiên là hết phiên (§6, M1) | Mạng chập chờn đúng lúc token hết hạn thì bị văng ra đăng nhập, mất lịch sử đọc và danh sách theo dõi lưu trên máy |
| R2 | Cao, **đã thử** | Mobile treo hẳn hàng đợi lỗi khi lần gửi lại sau refresh cũng lỗi (M2) | Spinner không dừng; mọi request lỗi sau đó cũng treo tới khi tắt app |
| R3 | Cao, **đã thử** | Web: `/Auth/refresh` trả 429 cũng bị coi là hết phiên (F2) | Nhóm dùng chung một IP có thể bị đăng xuất hàng loạt |
| R4 | **Nặng nhất, đã thử** | Màn soạn kịch bản biến lỗi tải thành danh sách rỗng (N1) | Writer thấy kịch bản bị dồn hoặc trống lời, không có báo lỗi; bấm lưu là gửi bản thiếu lên server |
| R5 | Cao | Màn duyệt biến lỗi tải thành "0 yêu cầu sửa, 0 cảnh báo" (N2) | Editor có thể duyệt chương khi chưa thấy yêu cầu sửa còn mở |
| R6 | Cao | 19 trong 21 hàm rút lỗi ở `services/` bỏ nguyên nhân khi phản hồi không có body (F1) | Mất mạng, 500, 429 đều thành "Không thể lưu kịch bản.", không biết phải làm gì |
| R7 | Cao, **đã thử trên app mô phỏng** | BE không có exception handler; lỗi 500 ngoài Development mất header CORS (B2) | Mọi lỗi 500 hiện thành "Kiểm tra mạng" dù mạng bình thường |
| R8 | Cao | FE không có timeout mặc định (T1) | BE treo thì spinner quay và nút khoá không có hạn |
| R9 | Trung bình | Job xuất file đang chạy lúc API tắt sẽ kẹt mãi (T5) | Producer thấy "Đang xử lý" vô hạn, không huỷ được |

---

## 2. Timeout theo tầng (92.1, 92.2)

### 2.1. Bảng hiện trạng

| Tầng | Nhóm | Giá trị | Nơi đặt | Nguồn |
|---|---|---|---|---|
| FE | Request thường, upload, tải file, copilot, dịch | **không có** (axios chờ mãi) | FE `api/axiosClient.ts:22` | |
| FE | Làm mới phiên | không có | FE `api/axiosClient.ts:98` | |
| FE | Link xem thử công khai | không có | FE `services/previewLink.service.ts:118` | |
| FE | `fetch()` đọc ảnh khi cắt khung | không có | FE `roles/artist/views/artistDeskSplit.ts:222`, `ArtistDeskView.tsx:2863` | |
| FE | Sinh thumbnail AI | 120 s | FE `services/aiAgents.service.ts:741-745` | ghi cứng |
| FE | Giữ phiên | refresh mỗi 10 phút khi có hoạt động | FE `api/sessionKeepAlive.ts` | ghi cứng |
| FE | SignalR | nối lại sau 0/2/5/10/30 s | FE `services/cookieHubConnection.ts:10` | ghi cứng |
| Proxy | Caddy | không đặt | `deploy/staging/Caddyfile` | |
| BE | Request API | **không có** (không dùng `AddRequestTimeouts`, không cấu hình Kestrel) | BE `PanelForge.API/Program.cs` | |
| BE | Truy vấn DB | mặc định Npgsql 30 s, thử lại tối đa 5 lần | BE `PanelForge.Infrastructure/DependencyInjection.cs:45-47` | mặc định thư viện |
| BE → AI | Gọi AI service | 10 s mỗi lần, tổng 22 s, thử lại 1, ngắt mạch sau 3 lỗi/20 s | cùng file `:187-196` | cấu hình `ServiceTimeoutSeconds` |
| BE → AI | Copilot | 30 s, kẹp 2–60 | cùng file `:203` | cấu hình |
| BE → AI | Sinh ảnh | 100 s, kẹp 15–200 | cùng file `:209` | cấu hình |
| BE → AI | Health AI | 4 s | cùng file `:216` | |
| BE → ngoài | Google Play | 15 s | cùng file `:112` | |
| BE → ngoài | Kiểm nhà cung cấp AI | 10 s | cùng file `:160` | |
| BE → ngoài | Email | 30 s | BE `EmailService.cs:18` | ghi cứng |
| BE | Health probe | 5 s | BE `SystemHealthProbe.cs:28` | ghi cứng |
| BE | Báo thay đổi chương | 5 s | BE `ChapterChangePublisher:17` | ghi cứng |
| AI | Gọi model | 30 s, thử lại 3, chờ gốc 4 s tăng gấp đôi | BE `PanelForge.AI/Gateway/ProviderOptions.cs:12` | cấu hình |
| AI | Sinh ảnh | 90 s, kẹp 10–180 | BE `PanelForge.AI/Gateway/ImageGenerators.cs:20` | cấu hình |
| AI | Gọi ngược về Backend | 15 s mỗi lần, tổng 40 s | BE `PanelForge.AI/Program.cs:43-44` | |
| AI | Một lượt chạy | 300 s | BE `PanelForge.AI/Workflows/RunQueue.cs:14` | cấu hình |
| Job | Quét lượt AI kẹt | 300 s (`RunStaleAfterSeconds`) | BE `AiRunSweeper` | cấu hình |
| Job | Xuất file | **không có** | BE `ProcessNextExportJobCommand.cs` | |
| MO | Mọi request | nối 15 s, nhận 15 s, không có timeout gửi | MO `services/api_client.dart:262-263, 388-389` | ghi cứng |
| MO | Link xem thử | 15 s / 30 s | MO `services/preview_service.dart:50-51` | ghi cứng |

### 2.2. Chỗ lệch và hậu quả

| Mã | Mức | Vấn đề | Hậu quả | Sửa ngắn |
|---|---|---|---|---|
| T1 | Cao | FE không có timeout ở `api/axiosClient.ts:22` | BE treo thì spinner quay mãi, nút lưu khoá mãi; chỉ còn cách tải lại trang | Đặt timeout mặc định, ghi đè theo nhóm (§2.3) |
| T2 | Cao | MO nhận 15 s, thấp hơn một truy vấn DB 30 s ở BE | App báo hết giờ khi BE còn chạy. Với thao tác ghi, việc có thể đã thành công, bấm lại dễ gửi hai lần | Nâng thời gian nhận, thêm timeout gửi, câu riêng cho thao tác ghi |
| T3 | Trung bình | Truy vấn DB hết giờ có thể được thử lại tới 5 lần (suy luận từ `EnableRetryOnFailure`) | Một request có thể kéo vài phút, giữ kết nối DB khi hệ thống đang chậm | Đặt `CommandTimeout` rõ ràng và timeout tổng cho request |
| T4 | Trung bình | Copilot: BE chờ 30 s, đúng bằng **một** lần gọi model, trong khi AI còn thử lại 3 lần | Lần thử lại không bao giờ kịp có ích; người dùng luôn nhận câu "AI chưa sẵn sàng" chung | Đặt tổng thời gian copilot ở AI thấp hơn BE (25 s so với 30 s), bớt thử lại |
| T5 | Trung bình | Job xuất đang chạy khi API tắt: `OperationCanceledException` không được bắt, hàng đợi chỉ lấy job `Queued`, không thấy bước thu hồi | Producer thấy "Đang xử lý" mãi; `ChapterExportPanel.tsx` chỉ cho huỷ job `Queued`. Admin thấy cảnh báo sau 30 phút (`GetSystemHealthQuery.cs:24`) nhưng không có nút xử lý | Khi khởi động, đưa job `Processing` quá hạn về `Failed` kèm lý do; thêm giới hạn thời gian |
| T6 | Thấp | Ngưỡng "AI kẹt" 300 s bằng đúng giới hạn một lượt chạy 300 s | Lượt sắp xong có thể bị đánh dấu kẹt | Ngưỡng quét cao hơn giới hạn chạy ít nhất 60 s |
| T7 | Thấp | Chú thích FE ghi access token 30 phút, compose đặt 60 phút | Không ảnh hưởng người dùng, dễ gây hiểu nhầm khi chỉnh | Sửa chú thích |

Chuỗi sinh ảnh đã xếp đúng thứ tự: FE 120 s > BE 100 s > AI 90 s. Các nhóm khác nên theo cùng nguyên tắc: tầng ngoài chờ lâu hơn tầng trong.

**SignalR khi mất mạng (92.1 #3, đọc mã):** hub sản xuất thử lại không giới hạn, nghe sự kiện `online`, và tải lại dữ liệu khi nối được. Hub thông báo dừng sau 5 lần rồi chuyển sang hỏi lại mỗi 30 s. Trong phần đã đọc không thấy chỗ nào báo cho người dùng biết màn hình đang không cập nhật trực tiếp.

**Truy vấn hoặc handler có thể quá 30 s (92.2 #2):** xuất CBZ/PDF chạy nền, không giữ request. Trong request, ứng viên là xuất CSV của Admin (`services/admin.service.ts:680`, `:1154`), trang tổng quan nhiều truy vấn, và mọi luồng ghi gặp tranh khoá. Đây là danh sách cần đo, chưa có số thời gian thật.

### 2.3. Mức đề xuất

| Nhóm | DB / AI | BE (tổng request) | Web và mobile | Khi hết giờ |
|---|---|---|---|---|
| Đọc | DB 15 s | 30 s | 40 s | Báo tại chỗ, nút **Thử lại** |
| Lưu, duyệt, thanh toán | DB 15 s | 30 s | 40 s | "Chưa rõ đã lưu hay chưa. Tải lại để kiểm tra trước khi gửi lại." Không tự gửi lại |
| Upload, tải file | | theo giới hạn dung lượng | không đặt tổng; huỷ sau 60 s không có tiến độ | Giữ file đã chọn, nút **Thử lại** |
| Copilot chữ | AI tổng 25 s | 30 s | 40 s | Giữ nguyên chữ đang có, nút **Thử lại** |
| Sinh ảnh | AI 90 s | 100 s | 120 s (giữ) | Nút **Thử lại**, nói rõ có trừ lượt hay không |
| Làm mới phiên | DB 15 s | 30 s | 15 s | Giữ phiên, không đăng xuất |

### 2.4. Client nhận gì khi dịch vụ ngoài hết giờ (92.2 #3)

| Dịch vụ | HTTP | `code` | Ghi chú |
|---|---|---|---|
| AI hết giờ, lỗi hoặc ngắt mạch | 503 | `AI_UNAVAILABLE` | `AiClient.cs`; `CopilotGate.cs:135-137` gộp cả `PROVIDER_*` và `RUN_TIMEOUT` vào mã này, nên không phân biệt được "đợi rồi thử lại" với "Admin phải sửa khoá" |
| Nháp ảnh AI | trạng thái job | `AI_TIMEOUT` | `ProcessNextAiImageDraftCommand.cs:93` |
| Email | 503 | `EMAIL_DELIVERY_FAILED` | Đăng ký không tạo tài khoản khi gửi mail lỗi, nên người dùng đăng ký lại được ngay |
| Google Play | 503 | `PAYMENT_PROVIDER_UNAVAILABLE` | Mobile giữ giao dịch và tự thử lại khi mở app |

Hai mã `EMAIL_DELIVERY_FAILED` và `PAYMENT_PROVIDER_UNAVAILABLE` chưa có câu ở FE (§3.4).

---

## 3. Khuôn lỗi của API (92.3)

### 3.1. Body theo controller

Đếm lời gọi trả lỗi trong từng controller. "rỗng" là không có body.

| Controller | 400 | 401 | 403 | 404 | 409 | 413 | 429 | 503 |
|---|---|---|---|---|---|---|---|---|
| Chapters | `{error}` 3, `{error,code}` 1, `{error,code,details}` 1 | | `{error,code}` | `{error}` 8, `{error,code}` 1 | `{error,code,blockers}` 1, `{error,code,details}` 1 | `{error,code}` | `{error,code}` | `{error,code}` |
| ChapterEditions | `{error,code}` | | `{error,code}` | `{error}` | `{error,code}` | | `{error,code}` | `{error,code}` |
| ChapterScript | `{error,code,details}` | | `{error,code}` | `{error,code}` | `{error,code,details}` | | `{error,code}` | `{error,code}` |
| Pages | `{error}` 6, `{error,code}` 5 | | `{error}` | `{error}` 12, `{error,code}` 1 | | `{error,code}` | | `{error,code}` |
| Assignments | `{error}` | | `{error,code}` | `{error}` | `{error,code}` | | | |
| TaskGrid | `{error}` | | `{error,code}` | `{error}` | `{error,code}`, `{error,code,details}` | | | |
| Bible | `{error}` 20, `{error,code}` 1 | | `{error}` 13 | `{error}` 28 | `{error,code}` 14, `{error}` 1 | `{error,code}` | | |
| Catalog | `{error}` 3, `{error,code}` 2 | | `{error,code}` | `{error}` 4, `{error,code}` 1 | | | | |
| Wallet | `{message}` | `{message}` | có body chung | `{message,code}` 2, `{message}` 1 | `{message,code}` 2, `{message}` 1 | | | `{message}` |
| Admin | `{message}` 15, `{message,code}` 1 | `{message}` 10, rỗng 6 | | `{message}` 6 | `{message}` 2, `{message,code}` 1 | | | `{message,code}` |
| Auth | `{message}` | `{message}` | | `{message}` | | | | `{message,code}` |

**422:** các controller trên không dùng; cả API có một chỗ. **500:** xem §3.2, không controller nào tự dựng.

Ngoài controller:

| Nguồn | Body |
|---|---|
| Rate limiter 429 (`Program.cs` khoảng 231–260) | rỗng, không thấy `Retry-After`; khác với 429 hết lượt AI là `{error,code}` |
| Model binding 400 | ProblemDetails mặc định `{title, errors}`, không có `code` |
| JWT 401, `[Authorize(Roles)]` 403 | rỗng |
| `ConcurrencyConflictFilter` 409 | `{error, code: CONFLICT}` |

### 3.2. Lỗi chưa bắt

| Mã | Mức | Vấn đề | Hậu quả | Sửa ngắn |
|---|---|---|---|---|
| B1 | Cao | Không có `UseExceptionHandler` hay `AddProblemDetails` trong `Program.cs` | 500 trên Staging và Production có body rỗng, không mã tra cứu; người hỗ trợ không khớp được với log | Exception handler chung trả `{code, error, traceId}` |
| B2 | Cao, đã thử trên app mô phỏng | FE và API khác domain. Khi exception thoát tới Kestrel, header CORS không được ghi | Trình duyệt chặn phản hồi, axios thấy lỗi mạng, FE hiện "Không kết nối được máy chủ. Kiểm tra mạng" cho lỗi do server. Ở máy dev không lộ vì có trang lỗi của Development | B1 xử lý luôn (đã thử: thêm exception handler thì header có lại) |
| B3 | Thấp | Ở Development, 500 trả trang lỗi có stack trace. `user.service.ts:27`, `workspace.service.ts:224`, `assignment.service.ts:100` hiện thẳng body dạng chuỗi | Chỉ máy dev thấy stack trong thông báo. Staging và Production không lộ stack | Hết khi có B1 |

### 3.3. Vấn đề khác của khuôn lỗi

| Mã | Mức | Vấn đề | Hậu quả | Sửa ngắn |
|---|---|---|---|---|
| B4 | Trung bình | Hai tên trường `error` và `message`, phần lớn 400 và 404 không có `code` | FE không dịch được: người dùng tiếng Anh thấy câu tiếng Việt | Một hàm đổi `Result` sang HTTP dùng chung |
| B5 | Trung bình | 12 chỗ chọn 404 bằng cách dò chữ "không tồn tại" trong câu lỗi: `BibleController.cs:141`, `ChaptersController.cs:86,224`, `PagesController.cs:76,171,206`, `PanelsController.cs:66,160,186,207`, `SeriesController.cs:76,171` | Sửa câu chữ là đổi mã HTTP mà không ai biết | Dùng `ResultErrorCodes.NotFound` |
| B6 | Trung bình | Rate limiter `auth` 10 lần/phút/IP, áp cho cả `/Auth/refresh` (`AuthController.cs:105`) | Nhóm chung mạng dùng chung hạn mức; kết hợp với F2 thì bị đăng xuất | Tách hạn mức cho refresh, trả `code` và `Retry-After` |
| B7 | Trung bình | 400 của model binding không có tên ô ở dạng FE đọc được | FE hiện câu chung "Còn trường bắt buộc bị trống", không chỉ ra ô nào; mobile hiện tiêu đề tiếng Anh của ProblemDetails | `InvalidModelStateResponseFactory` trả `code` và `details` theo ô |
| B8 | Thấp | `UsersController.cs` trả `ex.Message` ở dòng 94, 98, 229, 233, 267, 271, 302, 306, 337, 341 | Câu của exception .NET có thể lộ ra màn hình | Dùng `Result` |
| B9 | Thấp | Một số câu ở `Features/Story` viết bằng tiếng Anh: `SaveChapterSummaryCommand.cs:25,27`, `RevertStoryRevision.cs:31,61` | Người dùng tiếng Việt thấy "The chapter requires a Frozen script version." | Đổi sang tiếng Việt, kèm mã riêng |

### 3.4. Mã lỗi BE chưa có câu ở FE

Thiếu `errors.*` ở cả vi lẫn en và **không nơi nào ở FE nhắc tới**:

| Nhóm | Mã |
|---|---|
| Kịch bản, trang | `HASH_MISMATCH`, `BIBLE_GATE_BLOCKED`, `ACTIVE_ARTWORK_ON_REMOVED_PAGE`, `ELEMENT_NOT_FOUND`, `ELEMENT_DUPLICATE_BINDING` |
| Thanh toán, email | `ALREADY_OWNED`, `PAYMENT_PROVIDER_UNAVAILABLE`, `EMAIL_DELIVERY_FAILED` |
| AI, dịch | `AI_CHAPTER_SUBMITTED`, `AI_CHAPTER_NOT_SUBMITTED`, `AI_CHAPTER_NOT_STARTED`, `AI_DRAFT_LIMIT`, `AI_PROMPT_BLOCKED`, `TRANSLATION_PROVIDER_UNAVAILABLE`, `TRANSLATION_INVALID_OUTPUT`, `TRANSLATION_SOURCE_UNAVAILABLE` |
| Khác | `INVALID_PROFILE_COVER_PRESET`, `INVALID_SERIES_IMAGE_PRESET`, `BAD_REQUEST` |

Thiếu `errors.*` nhưng **có màn xử lý riêng**: `EDITION_NOT_PUBLISHED`, `SUBMISSION_CANVAS_CHANGED`, `PRICE_CHANGED`, `SCRIPT_VERSION_OUTDATED`, `SCRIPT_MANIFEST_OUTDATED`, `CANNOT_DELETE_ACTIVE_PRODUCTION_PAGE`, `CHAPTER_PAGE_LIMIT`, `AI_NOT_CONFIGURED`, `AI_PROVIDERS_UNAVAILABLE`, `AI_INVALID_OUTPUT`, `AI_TRIES_EXHAUSTED`, `AI_BLOCKED_TERMS`, `AI_SHEET_MISSING`, `AI_SHEET_LIMIT`, `AI_DRAFT_OUTDATED`, `PATCH_BASE_REQUIRED`, `PATCH_CHANGE_REQUEST_CLOSED`, `INSUFFICIENT_STUDIO_RESOURCES`, `STUDIO_LIMIT_REACHED`, `PERSONAL_WORKSPACE_EXISTS`, `ELEMENT_VERSION_CONFLICT`, `CREW_MISSING_ARTIST_OR_LETTERER`, `PAGE_ASPECT_UNSUPPORTED`.

**Hậu quả chung (trung bình):** giao diện tiếng Anh hiện câu tiếng Việt của BE.

Đã có câu cả hai tiếng: `NOT_FOUND`, `CONFLICT`, `PAGE_AWAITING_REVIEW`, `PAGE_APPROVED`, `SCRIPT_FROZEN`, `UNSAVED_SCRIPT_DRAFT`, `CHAPTER_READ_ONLY`, `UNAUTHORIZED`, `FORBIDDEN`, `VALIDATION_FAILED`, `AI_UNAVAILABLE`, `AI_DISABLED`, `AI_QUOTA_EXCEEDED`, `FILE_TOO_LARGE`.

Chưa xác minh có ra tới client: `MODEL_UNAVAILABLE`, `PROVIDER_AUTH_FAILED`, `RUN_TIMEOUT`, `AI_PAGES_NOT_APPROVED`.

### 3.5. Khuôn chung đề xuất

```json
{
  "code": "CHAPTER_READ_ONLY",
  "error": "Chương đã khoá. Nhờ Producer mở lại trước khi sửa.",
  "message": "Chương đã khoá. Nhờ Producer mở lại trước khi sửa.",
  "details": { "fields": { "title": ["Nhập tên chương."] } },
  "traceId": "00-..."
}
```

- Theo ProblemDetails (`application/problem+json`, có `status`, `title`) và thêm các trường trên. `code` luôn có.
- Giữ cả `error` và `message` cùng nội dung: FE đọc `error` trước ở đa số service, mobile đọc `message` trước. Bản FE và mobile cũ vẫn chạy.
- `details` đang có nhiều dạng (danh sách, `changedPages`). Giữ nguyên dạng cũ, chỉ thêm `fields` cho lỗi nhập liệu.
- `blockers` của Chapters giữ nguyên, vì có màn đang đọc.

---

## 4. Câu lỗi trên FE (92.4)

### 4.1. Khác gì hiện trạng ghi ngày 14/12

| Ghi trong TASK-92 | Hiện nay |
|---|---|
| `err.message` có thể là câu tiếng Anh của axios | `axiosClient.ts` (khoảng dòng 196) đã ghi đè `error.message` bằng câu dịch. 362 chỗ đọc `err.message` không còn hiện "Request failed with status code…" với lỗi axios |
| `getApiErrorMessage` dùng ở 11 file | 12 file, cộng interceptor |
| 31 chỗ `window.confirm` | 1 chỗ dự phòng trong `ConfirmContext.tsx:85` |
| 38 catch chỉ ghi console | 25 |

### 4.2. `getApiErrorMessage` có câu riêng chưa (92.4 #4)

| Tình huống | Có câu riêng | Ghi chú |
|---|---|---|
| Mất mạng | Có, `NETWORK_UNREACHABLE` | |
| 5xx | Có, `INTERNAL_SERVER_ERROR` | |
| Hết giờ | **Không** | Rơi vào câu mất mạng. Sinh thumbnail quá 120 s cũng báo "Kiểm tra mạng" |
| 429 | Có, `RATE_LIMIT_EXCEEDED` | |

### 4.3. Báo sai hoặc mất nguyên nhân

| Mã | Mức | Vấn đề | Hậu quả | Sửa ngắn |
|---|---|---|---|---|
| F1 | Cao | 19 trong 21 hàm rút lỗi ở `services/` chỉ đọc `response.data`, không có thì lấy câu mặc định, bỏ câu interceptor đã dịch. Ví dụ `chapter.service.ts:514`, `scriptLine.service.ts:52`, `bible.service.ts:237`, `series.service.ts:291`, `element.service.ts:187`, `admin.service.ts:341`. Chỉ `assignment.service.ts:100` và `chapter-edition.service.ts:317` giữ được | Mất mạng, 500 rỗng, 429 rỗng đều hiện "Không thể lưu kịch bản." Người dùng không biết nên kiểm tra mạng, đợi hay báo Admin | Cho mọi hàm này gọi `getApiErrorMessage` khi không có body; gộp thành một hàm |
| F2 | Cao | `axiosClient.ts:113`: refresh lỗi với mã dưới 500 thì xoá phiên, kể cả 429 | Bị đăng xuất dù phiên còn hạn (xem B6) | Chỉ xoá phiên khi 401 hoặc 403 |
| F3 | Trung bình | `getApiErrorMessage` tra `code` trước câu của BE, nên mã chung che câu cụ thể | Đã đối chiếu một ca: Admin xác thực email cho tài khoản đã xác thực, BE nói "Tài khoản này đã xác thực email." (`ConfirmUserEmailByAdminCommand.cs:34`), màn hình hiện "Dữ liệu vừa được người khác cập nhật" vì `adminDetail.service.ts:173` dùng hàm chung. Màn dùng hàm rút lỗi riêng thì hiện đúng câu BE, nên cùng một lỗi có hai câu | Với `CONFLICT`, `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_FAILED`: ưu tiên câu BE ở tiếng Việt, và BE dần trả mã cụ thể |
| F4 | Trung bình | Request `responseType: 'blob'` nhận lỗi dạng Blob, không đọc được `code`: `admin.service.ts:680,1154`, `export.service.ts:72`, `aiImageDrafts.service.ts:342,508,559`, `chapter-edition.service.ts:485,497` | Tải file bị từ chối quyền hay hết hạn đều chỉ hiện "không tải được" | Interceptor đọc Blob JSON trước khi dịch |
| F5 | Trung bình | `useScriptWorkingCopy.ts:261,285,286,384,609,635,636` nhận diện lỗi bằng chuỗi (`startsWith('Không thể xoá')`, `includes('409')`, `includes('phiên bản khác')`) | Đổi câu chữ theo plan 36 thì nhánh xử lý xung đột không chạy | So `code` và `status` |
| F6 | Trung bình | 47 chỗ gọi toast không ghi loại; `ToastContext.tsx` đoán bằng chữ ("lỗi", "thất bại", "không thể") | Câu kiểu "Không lưu được" không khớp: toast lỗi thành trung tính và tự tắt sau 5 s | Bắt buộc truyền `tone` |
| F7 | Thấp | Hai bộ khoá `errors.CODE` và `errors.ERR_CODE` trùng nhau, bộ sau hầu như không dùng | Sửa nhầm bộ thì màn hình không đổi | Xoá bộ `ERR_` sau khi kiểm tra |

### 4.4. Lỗi bị nuốt (đã đọc mã)

Quét được 105 catch rỗng (đa số localStorage, clipboard, bỏ qua được), 25 catch chỉ ghi console và 120 `.catch(() => null/[]/{})`. Bảng dưới là những chỗ đã đọc và coi là lỗi.

| Mã | Mức | Vị trí (FE) | Hậu quả | Sửa ngắn |
|---|---|---|---|---|
| N1 | Cao | `roles/writer/views/script-editor/useScriptReload.ts:259-285`, `useScriptPages.ts:14-45` | Tải trang, khung hoặc lời thoại lỗi thì thành `[]`, editor vẫn mở và coi như không có gì chưa lưu. Writer thấy kịch bản thiếu; lưu lúc đó gửi bản thiếu lên server (đã thử, §8.1). Chốt `ensureRevisionKnown` chỉ kiểm danh sách phiên bản, không kiểm trang và khung. Theo mã BE (`ChapterScriptSaver.cs:149,305-427`), dòng và khung không còn trong bản gửi bị xoá; chỉ khung đã có tranh hoặc đang sản xuất được giữ | Tải lỗi thì báo lỗi, khoá soạn và lưu tới khi tải lại được |
| N2 | Cao | `roles/editor/views/ChapterReviewView.tsx:302-351,429,531`, `ReviewView.tsx:211,213,286,300` | Yêu cầu sửa, cảnh báo và khung lỗi tải hiện như không có mục nào. Editor có thể duyệt nhầm | Báo phần nào không tải được, khoá nút duyệt tới khi tải lại |
| N3 | Cao | `shared/views/UserProfileView.tsx:559` | Đăng xuất Google lỗi thì vẫn còn đăng nhập mà không báo; rủi ro trên máy dùng chung | Vẫn gọi đăng xuất của PanelForge, báo khi lỗi |
| N4 | Trung bình | `shared/modals/StartProductionModal.tsx:144-147` | Góp ý chưa xử lý và danh sách nhân vật tải lỗi thành 0 và rỗng, ngay trước thao tác khoá kịch bản | Báo lỗi trong hộp, khoá nút xác nhận |
| N5 | Trung bình | `shared/features/chapter-reader/ChapterReaderView.tsx:78-101` | Khung báo lỗi có sẵn gần như không bao giờ hiện; người đọc thấy chương trống | Để lời gọi chính ném lỗi |
| N6 | Trung bình | `shared/features/lettering/useLetteringBalloons.ts:178,191-203` | Bóng thoại không tải được mà không báo; kiểm tra đủ chữ trước khi nộp có thể sai | Báo lỗi kèm Thử lại, chặn nộp |
| N7 | Trung bình | `roles/artist/views/ArtistDeskView.tsx:618-655,3587` | Lưới việc lỗi thì như chưa được giao; cắt khung lỗi thì im lặng | Phân biệt "không có việc" với "không tải được" |
| N8 | Trung bình | `App.tsx:580` | Mất mạng lúc kiểm Studio thì mất vai, màn hình như bị gỡ quyền | Giữ vai cũ khi lỗi không phải 403 hoặc 404 |
| N9 | Trung bình | `shared/views/NotificationCenterView.tsx:290,338` | Danh sách thông báo rỗng, "Đọc tất cả" không phản hồi | Dùng khung lỗi có Thử lại |
| N10 | Trung bình | `roles/admin/views/AdminDashboardView.tsx:98-102`, `shared/views/StudioOverviewView.tsx:338,341` | Số liệu AI hiện 0 lượt, 0 USD; Studio như không có thành viên hay series | Hiện "Không tải được" thay cho số 0 |
| N11 | Trung bình | `roles/publisher/views/PublisherDeskView.tsx:96,104,153`, `PublisherSeriesDetailView.tsx:130,156`, `modals/PublishScheduleModal.tsx:86` | Bộ lọc và lịch phát hành rỗng không rõ lý do | Như N10 |
| N12 | Thấp | `useScriptCast.ts:320`, `SeriesBibleView.tsx:379,797,947`, `MyWorkView.tsx:201-202,292` | Bấm không thấy gì xảy ra, hoặc thiếu mục | Toast lỗi |
| N13 | Thấp | `services/offlineQueue.service.ts` | Không file nào gọi `enqueue`; `App.tsx:876` chỉ gọi `clearQueue`. Là mã chết, và nếu dùng lại thì có lỗi bỏ thao tác sau 3 lần 5xx mà không báo | Xoá |

### 4.5. Câu không nói bước tiếp theo

Plan 36 §4.5 đã đếm 297/361 chuỗi `errors` thiếu bước tiếp theo và có bảng câu đề xuất; MIC-06 chưa xong. Phép đếm riêng của đợt này ra 306/361, khác do cách nhận biết. Không lặp lại bảng đó ở đây. Các mã nên thêm vào MIC-06:

| Mã | Thiếu gì |
|---|---|
| `UNAUTHORIZED` | Không bảo đăng nhập lại |
| `NOT_FOUND`, `SERIES_NOT_FOUND` | Không chỉ đường quay lại danh sách |
| `AI_UNAVAILABLE`, `AI_DISABLED` | Không nói đợi, hay nhờ ai bật |
| `NOT_MEMBER`, `ROLE_NOT_ALLOWED` | Không nói hỏi ai |
| `NO_BIBLE`, `NO_SCRIPT`, `NO_LAYOUT`, `NO_PANELS`, `NO_DIALOGUE` | Không nói phải tạo cái gì, ở đâu |
| `SCRIPT_LINES_LINKED` | Không nói gỡ liên kết trước |

Làm F1 trước MIC-06: khi chưa sửa F1, câu mất mạng và câu 5xx viết tốt đến đâu cũng không tới được phần lớn màn hình.

### 4.6. Danh sách theo vai và màn

362 chỗ đọc `err.message`: Admin 51, Writer 46, Series Bible 34, màn dùng chung 25, đặt chữ 23, Producer 17, Artist 15, Reader 15, Letterer 12, Editor 9, khách 9, Publisher 3, còn lại rải ở `shared`. Từng file và dòng ở [APPENDIX.md](APPENDIX.md) mục A.

---

## 5. Alert, toast, hộp xác nhận, ErrorBoundary (92.5)

Nơi dùng từng kiểu, theo file và dòng: [APPENDIX.md](APPENDIX.md) mục E.

| Kiểu | Hiện trạng | Vấn đề |
|---|---|---|
| `Alert` | Loại `danger` và `warning` có `role=alert` | Cảnh báo tĩnh có sẵn trên trang cũng dùng `role=alert`, nên trình đọc màn hình đọc chen ngang. Mức thấp |
| Toast | Tự tắt sau 5 s, riêng `danger` không tự tắt; dừng khi rê chuột hoặc focus; tối đa 3; chống trùng trong 2,5 s; `role` alert/status, `aria-atomic` | Toast thứ tư đẩy lỗi cũ chưa đọc ra ngoài (trung bình). Mô tả cắt ở 3 dòng nên câu lỗi dài mất phần cuối, thường là bước tiếp theo (thấp) |
| Hộp xác nhận | `ConfirmDialog` và `confirm({...})` qua `ConfirmContext` | Không còn `window.alert`; một `window.confirm` dự phòng |
| `ErrorBoundary` | Bọc ở App, AppShell, FocusWorkspaceLayout; có nút tải lại; tự đặt lại khi đổi trang | Hiện `error.message` thô bằng tiếng Anh; nút tải lại trang làm mất nội dung chưa lưu trong bộ nhớ; không có `role=alert` (trung bình) |
| `DashboardErrorState` | Tự thử lại sau 5 s, tăng gấp đôi, tối đa 3, có nút | Dùng tốt, nên làm mẫu cho lỗi tải |

**Trùng thông báo (thấp):** cùng một lỗi vừa hiện trong trang vừa hiện toast. Script tìm được các ứng viên sau, đã đọc mã một phần:

- `roles/editor/views/ChapterReviewView.tsx:995,1025,1049,1146,1226,1254`: đã đọc 1025, 1226, 1254, cùng một biến `msg` ra cả hai nơi.
- `shared/features/payments/PaymentLedger.tsx:135,155`: đã đọc, trùng.
- `shared/views/StudioOverviewView.tsx:667,748`: dòng 667 cố ý, chỉ toast khi hộp nhật ký đang mở.
- Chưa đọc từng chỗ: `useStageTaskPageReview.ts:905,1048,1175,1363`, `ReviewView.tsx:798`, `TranslationsTab.tsx:517`, `useScriptCopilot.ts:91,141,212`, `useScriptWorkingCopy.ts:257`, `AssignTranslationButton.tsx:114`, `BibleEntityDetailModal.tsx:179`, `BibleGlossaryPanel.tsx:158,194`, `BibleModelSheetStudio.tsx:153`, `SeriesReaderView.tsx:721`, `ArtistDeskView.tsx:3523,3747,3832`.

### Quy tắc hiển thị đề xuất

| Lỗi | Hiện ở đâu |
|---|---|
| Tải trang hoặc một khối dữ liệu | Khung lỗi tại đúng khối đó, có **Thử lại**. Không thay bằng số 0 hay danh sách rỗng |
| Ô nhập sai | Dưới ô, focus vào ô sai đầu tiên |
| Lưu, nộp, duyệt trong form hoặc hộp thoại đang mở | `Alert` trong form, giữ nguyên dữ liệu; không kèm toast |
| Thao tác nhanh trên danh sách, không có chỗ hiện tại chỗ | Toast `danger` |
| Xung đột 409 do người khác sửa | `Alert` có nút tải bản mới, giữ chữ đang gõ |
| Hết phiên 401 | Chuyển tới đăng nhập, nhớ đường dẫn quay lại |
| Không có quyền vào trang 403, không có trang 404 | Trang riêng, có đường quay lại |
| Mất kết nối trực tiếp quá 30 s | Một dòng trạng thái trên thanh đầu, không toast |
| Trước thao tác không hoàn tác được | `ConfirmDialog` |

---

## 6. Mobile

| Mã | Mức | Vị trí (MO) | Vấn đề và hậu quả | Sửa ngắn |
|---|---|---|---|---|
| M1 | Cao | `services/api_client.dart` `_performRefresh`, `services/auth_service.dart` khoảng 738, `services/preferences_service.dart:721` | Mọi lỗi refresh (mất mạng, 5xx, 429) đều trả `false`, dẫn tới xoá phiên. `clearUserScopedData()` xoá cả dấu trang, lịch sử đọc, theo dõi, danh sách chương tải về | Chỉ kết thúc phiên khi server trả 401 hoặc 403; lỗi khác thì giữ phiên và báo mất mạng |
| M2 | Cao, đã thử | `services/api_client.dart` `onError` | Gửi lại request trên cùng `dio` ngay trong `QueuedInterceptor`. Nếu lần gửi lại lỗi, lỗi đó xếp hàng sau chính handler đang chờ nó. Đã tái hiện bằng `AuthInterceptor` thật (§8.1). Test hiện có (`test/session_expiry_test.dart`) chỉ thử trường hợp gửi lại thành công | Gửi lại bằng một `Dio` riêng không gắn interceptor này |
| M3 | Trung bình | `services/api_client.dart` `_handleError` | Không dùng `code`; 429 luôn báo "đợi 1 phút" kể cả hết lượt AI; không có nhánh hết giờ khi gửi; ProblemDetails hiện tiếng Anh | Tra câu theo `code`, sau đó theo mã HTTP |
| M4 | Trung bình | `screens/explore/series_detail_page.dart:125`, `screens/reader/comic_reader_page.dart:507` | Mọi lỗi (404, 403, 500) đều báo kiểm tra mạng hoặc coi như mất kết nối server | Phân biệt theo `statusCode` |
| M5 | Thấp | `widgets/wallet_topup_dialog.dart:206` | Nối exception thô vào câu: "Không thể khởi tạo thanh toán Google Play: PlatformException…" | Câu cố định, ghi chi tiết vào log |
| M6 | Thấp | `providers/notification_providers.dart:153,162` | Lưu tuỳ chọn thông báo lỗi mà không báo; người dùng tưởng đã lưu | Trả công tắc về trạng thái cũ, báo lỗi |
| M7 | Thấp | nhiều file | Câu lỗi viết cứng tiếng Việt, không có file ngôn ngữ | Gom khi làm đa ngôn ngữ cho mobile |

Phần đã ổn: danh mục truyện dùng bản lưu khi mất mạng, gói đọc offline, Google Play giữ giao dịch để thử lại, VietQR hiện trạng thái mất kết nối.

---

## 7. Ma trận tình huống (92.6)

**Kết quả trong bảng là dự đoán từ mã,** trừ các ô đã thử ghi ở §8.1. Mỗi màn đi qua một trong bốn đường lỗi:

- **A**: service có hàm rút lỗi riêng, bỏ nguyên nhân khi không có body (F1).
- **B**: hiện câu của interceptor.
- **C**: nuốt lỗi, hiện như rỗng.
- **M**: mobile.

### 7.1. Theo tình huống

| Tình huống | Đường A | Đường B | Đường C | Mobile |
|---|---|---|---|---|
| BE tắt, mất mạng | Câu mặc định, không nhắc mạng | "Kiểm tra mạng rồi thử lại" | Rỗng hoặc 0 | "Kiểm tra kết nối"; có thể văng phiên (M1) |
| BE chậm | Spinner không dừng (T1) | như A | như A | Báo hết giờ sau 15 s |
| 401, refresh được | Tự gửi lại | như A | như A | Tự gửi lại; treo nếu gửi lại lỗi (M2, đã thử) |
| 401, hết phiên | Toast và về đăng nhập, mất chữ chưa lưu | như A | như A | Về đăng nhập |
| 403 | Câu BE | Câu chung `FORBIDDEN` | Rỗng | Câu BE |
| 404 | Câu BE | Câu BE; câu chung nếu có `code` | Rỗng | Câu BE; trang truyện báo mất mạng (M4) |
| 409 | Câu BE | Câu chung "người khác cập nhật" nếu mã là `CONFLICT` (F3) | Rỗng | Câu BE |
| 413 | Câu `FILE_TOO_LARGE` ở cả ba đường, do interceptor đổi nội dung | | | Câu BE |
| 429 rate limiter | Câu mặc định, không nhắc đợi | "Đợi rồi thử lại" | Rỗng | "Đợi 1 phút" |
| 500 | Câu mặc định | Câu 5xx; trên bản deploy thành "Kiểm tra mạng" (B2) | Rỗng | Câu chung "lỗi kết nối tới máy chủ" |

### 7.2. Màn thử cho từng vai

| Vai | Màn đọc (đường) | Thao tác lưu (đường) | Dữ liệu có thể mất |
|---|---|---|---|
| Producer | Tổng quan Studio (C, N10) | Bắt đầu sản xuất (A, kèm N4) | Không |
| Writer | Soạn kịch bản (C, N1) | Lưu kịch bản (A) | **Có**, cần thử trước tiên |
| Artist | Bàn vẽ (C, N7) | Tải tranh lên (B) | File phải chọn lại |
| Letterer | Đặt chữ (C, N6) | Lưu bóng thoại (A) | Vị trí vừa kéo |
| Editor | Duyệt chương (C, N2) | Duyệt ô (B) | Không, nhưng dễ duyệt nhầm |
| Publisher | Bàn phát hành (C, N11) | Lên lịch (B) | Không |
| Admin | Bảng điều khiển (C, N10) | Lưu cấu hình (A) | Nội dung form |
| Reader | Danh mục (A hoặc B) | Mở khoá chương (A) | Không; cần kiểm trừ tiền hai lần |
| Mobile | Trang truyện, đọc truyện (M) | Đánh giá, nạp Ví (M) | **Có**, dữ liệu cục bộ (M1) |

### 7.3. Cách tạo lại

Chạy ở local hoặc VM test cổng 8443, không chạy trên production. Playwright chặn ở trình duyệt nên không cần tắt server:

```ts
const API = '**/api/**/script*';
await page.route(API, r => r.abort('connectionrefused'));                      // BE tắt
await page.route(API, async r => { await new Promise(f => setTimeout(f, 60_000)); await r.continue(); }); // BE chậm
await context.setOffline(true);                                                // mất mạng giữa chừng
await page.route(API, r => r.fulfill({ status: 500, body: '' }));              // 500 rỗng
await page.route(API, r => r.fulfill({ status: 429, body: '' }));              // rate limiter
await page.route(API, r => r.fulfill({ status: 409, json: { error: 'Câu của BE', code: 'CONFLICT' } }));
await page.route('**/api/Auth/refresh', r => r.fulfill({ status: 429, body: '' })); // F2, kèm một request trả 401
```

- 403, 404, 413: như 409, đổi `status` và `code`.
- FE và API khác domain thì phản hồi giả phải có header CORS, nếu không mọi mã đều thành lỗi mạng. Đây cũng là cách mô phỏng B2.
- B2 thật: gọi một endpoint ném exception trên bản chạy `ASPNETCORE_ENVIRONMENT=Staging`, xem phản hồi có `Access-Control-Allow-Origin` không.
- Mobile: test Dart với `HttpClientAdapter` giả trả 401, refresh thành công, rồi 500 cho lần gửi lại (M2); hoặc refresh ném lỗi kết nối (M1).
- ErrorBoundary: làm sập một component trong bản dev khi đang có chữ chưa lưu.

---

## 8. Kết quả chạy thử

### 8.1. Đã chạy (2026-12-25, chỉ ở local)

Web chạy trên `localhost:3000` và API `localhost:5044` có sẵn, tài khoản Writer mẫu, chương demo "Sương mù trên hồ" (5 trang, 15 khung, 25 dòng lời). Lỗi được giả bằng Playwright ở trình duyệt; mọi lệnh ghi bị chặn trước khi tới server nên dữ liệu không đổi.

> **Cập nhật 2026-12-25:** đã sửa ở TASK-98.7 (FE `c5bca0e4`, đã gộp vào `trungkien`, chưa push). Chạy lại phép thử dưới đây: cả ba lỗi đều hiện "Chưa tải được kịch bản", không có lệnh ghi nào; bấm Thử lại rồi lưu thì gửi đủ 5 trang, 15 khung có id, 25 lời. Số liệu bên dưới là trước khi sửa.

**N1, soạn kịch bản khi tải lỗi.** Gõ một chữ rồi Ctrl+S, đọc nội dung FE định gửi ở `PUT /chapters/{id}/script`:

| Lời gọi bị lỗi 500 | Trang gửi đi | Khung | Khung còn id | Dòng lời | Báo lỗi tải |
|---|---|---|---|---|---|
| Không (mốc) | 5 | 15 | 15 | 25 | |
| Khung | 5 | **5** | **0** | 25 | Không |
| Trang | **1** | **1** | **0** | 25 | Không |
| Lời thoại | 5 | 15 | 15 | **0** | Không |

- Cả ba lần FE đều gửi kèm mã phiên bản hiện hành, nên chốt xung đột của BE không cản được.
- Khi khung lỗi, FE còn **tự lưu bản nháp thiếu lên server dù Writer chưa gõ gì**. Mốc bình thường không có lần tự lưu này.
- Khi trang lỗi, màn hình vẫn ghi "Đã lưu": [ảnh](shots/n1-tai-trang-loi.png), so với [tải bình thường](shots/n1-tai-binh-thuong.png).
- Lưu bị trả 503 rỗng chỉ hiện "Không thể lưu kịch bản.", đúng như F1: [ảnh](shots/n1-tai-khung-loi-sau-luu.png).
- Giới hạn: chưa cho bản thiếu ghi thật vào DB. Việc BE xoá khung và lời là đọc từ mã.

**F2, 429 khi làm mới phiên trên web.** Mọi GET trả 401, refresh trả mã giả:

| Refresh trả | Kết quả |
|---|---|
| 429 | Về `/login`, xoá thông tin phiên, báo "Phiên đăng nhập đã hết hạn" ([ảnh](shots/f2-refresh-429.png)) |
| 503 | Ở lại màn, giữ phiên |

Lỗi thấy thêm trong ảnh (**F8, trung bình**): toast "Phiên đăng nhập đã hết hạn" nằm sau lớp mờ của hộp đăng nhập, gần như không đọc được, nên người dùng không biết vì sao bị đưa ra ngoài. Sửa: hiện câu này ngay trong hộp đăng nhập.

**B2, CORS khi 500.** App ASP.NET Core 9 nhỏ, cùng thứ tự middleware CORS, xác thực, controller như `Program.cs`; không phải API thật:

| Môi trường | Endpoint ném exception | Header CORS | Body |
|---|---|---|---|
| Development | 500 | có | có chi tiết lỗi |
| Staging, Production | 500 | **không** | rỗng |
| Staging, thêm `UseExceptionHandler` | 500 | có | JSON |

**M1, M2, mobile.** Chạy `AuthInterceptor` thật với server giả, bằng một file test tạm đã xoá:

| Tình huống | Kết quả |
|---|---|
| Refresh lỗi do mất mạng, 429, 503 | Cả ba đều gọi kết thúc phiên, giống hệt 401 |
| Refresh được, gửi lại trả 200 | Bình thường |
| Refresh được, gửi lại trả 500 hoặc 404 | Request treo (dừng đo sau 6 s); request lỗi tiếp theo cũng treo |

Việc xoá dữ liệu trên máy sau khi kết thúc phiên là đọc từ mã, chưa thử trên điện thoại.

### 8.2. Chưa chạy

| Tiêu chí | Còn thiếu |
|---|---|
| 92.1 #2 | Thử BE chậm và BE tắt trên năm thao tác |
| 92.1 #3 | Thử ngắt rồi nối lại mạng; mới đọc mã |
| 92.2 #2 | Đo thời gian thật của truy vấn nặng |
| 92.4 #3 | Ảnh câu lỗi vi và en trên màn chính của mỗi vai; mới có vài ảnh màn Writer, tiếng Việt |
| 92.5 #4 | Làm sập component |
| 92.6 #2, #3 | Chạy ma trận và chụp ảnh |


---

## 9. Đối chiếu RDS

Đợt RDS hiện tại không đổi hình ([plan 33](../../note/plans/33_V3_UI_REDESIGN_PLAN.md)). Các đề xuất trên không cần component mới: dùng `Alert`, Toast, `ConfirmDialog`, `Field` có sẵn trong `shared/ui` và khung lỗi `DashboardErrorState`.

| Loại | Mục |
|---|---|
| Không đổi hình | Mọi mục BE, T1, F1 đến F7, M1 đến M3 |
| Thêm khung lỗi có sẵn ở chỗ trước đây trống | N1, N2, N4 đến N11 |
| Có phần tử mới trên màn, cần duyệt hình | Dòng trạng thái mất kết nối trực tiếp |

---

## 10. Task sửa, đã duyệt 2026-12-25

Đã tạo trong backlog dưới TASK-98. Tiêu chí nghiệm thu nằm ở từng task.

### Backend

| Mã | Ưu tiên | Việc | Gồm | Phụ thuộc |
|---|---|---|---|---|
| FIX-BE1<br>TASK-98.1 | Cao | Exception handler chung và khuôn lỗi có `code`, `traceId`; model binding và rate limiter cùng khuôn | B1, B2, B3, B7 | |
| FIX-BE2<br>TASK-98.2 | Cao | Tách hạn mức refresh khỏi hạn mức đăng nhập, trả `Retry-After` | B6 | |
| FIX-BE3<br>TASK-98.3 | Trung bình | Một hàm đổi `Result` sang HTTP; bỏ dò chữ "không tồn tại" và `ex.Message`; câu tiếng Anh ở Story | B4, B5, B8, B9 | FIX-BE1 |
| FIX-BE4<br>TASK-98.4 | Trung bình | Timeout request, `CommandTimeout`, chỉnh chuỗi copilot và ngưỡng quét AI | T3, T4, T6 | FIX-BE1 |
| FIX-BE5<br>TASK-98.5 | Trung bình | Thu hồi job xuất kẹt, giới hạn thời gian | T5 | |

### Frontend

| Mã | Ưu tiên | Việc | Gồm | Phụ thuộc |
|---|---|---|---|---|
| FIX-FE1<br>TASK-98.6 | Cao | Refresh chỉ kết thúc phiên khi 401 hoặc 403; báo hết phiên ngay trong hộp đăng nhập | F2, F8 | |
| FIX-FE2<br>TASK-98.7 | **Đã sửa 2026-12-25** (FE `c5bca0e4`) | Màn soạn kịch bản: tải lỗi thì báo lỗi, khoá soạn, khoá lưu và tự lưu | N1 | |
| FIX-FE3<br>TASK-98.8 | Cao | Màn duyệt và hộp bắt đầu sản xuất: tải lỗi thì khoá nút quyết định | N2, N4 | |
| FIX-FE4<br>TASK-98.9 | Cao | Một hàm rút lỗi cho mọi service, đọc lỗi Blob, thứ tự ưu tiên câu | F1, F3, F4 | |
| FIX-FE5<br>TASK-98.10 | Cao | Timeout theo nhóm và câu riêng khi hết giờ | T1, T7 | FIX-FE4; mức số theo FIX-BE4 |
| FIX-FE6<br>TASK-98.11 | Cao | Đăng xuất Google lỗi vẫn kết thúc phiên | N3 | |
| FIX-FE7<br>TASK-98.12 | Trung bình | Các màn còn lại: phân biệt rỗng với không tải được | N5 đến N12 | FIX-FE4 |
| FIX-FE8<br>TASK-98.13 | Trung bình | Bổ sung câu cho mã ở §3.4, phối hợp với MIC-06 (TASK-97.7) | §3.4, §4.5, F7 | FIX-FE4, plan 36 |
| FIX-FE9<br>TASK-98.14 | Trung bình | Toast bắt buộc `tone`, giữ lỗi chưa đọc; bỏ thông báo trùng; so lỗi bằng `code`; ErrorBoundary | F5, F6, §5 | trước khi plan 36 đổi câu "Không thể…" |
| FIX-FE10<br>TASK-98.15 | Thấp | Xoá `offlineQueue.service.ts` | N13 | |

### Mobile

| Mã | Ưu tiên | Việc | Gồm | Phụ thuộc |
|---|---|---|---|---|
| FIX-MO1<br>TASK-98.16 | Cao | Refresh: chỉ kết thúc phiên khi server từ chối; gửi lại bằng `Dio` riêng; kèm test cho cả hai | M1, M2 | |
| FIX-MO2<br>TASK-98.17 | Trung bình | Nâng timeout nhận, thêm timeout gửi, câu riêng cho thao tác ghi | T2 | FIX-BE4 |
| FIX-MO3<br>TASK-98.18 | Trung bình | Dịch lỗi theo `code` và mã HTTP; bỏ exception thô; báo khi lưu tuỳ chọn lỗi | M3 đến M6 | FIX-BE1 |

### Kiểm thử

| Mã | Ưu tiên | Việc | Phụ thuộc |
|---|---|---|---|
| FIX-QA1<br>TASK-98.19 | Trung bình | Chạy phần còn lại của ma trận §7, chụp ảnh vi và en (bốn điểm nặng đã thử, §8.1) | |
| FIX-QA2<br>TASK-98.20 | Trung bình | Chạy lại sau khi sửa để so sánh | các task trên |

**Thứ tự đề xuất:** FIX-FE2 (mất kịch bản), rồi FIX-MO1, FIX-FE1 và FIX-BE2 (văng phiên, treo app), FIX-FE3 (duyệt nhầm), FIX-BE1 và FIX-FE4 (câu lỗi đúng), sau đó tới phần còn lại.
