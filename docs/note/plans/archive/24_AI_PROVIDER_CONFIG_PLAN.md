# 24 · TINH GỌN CẤU HÌNH PROVIDER AI VÀ DỰ PHÒNG (`AIP`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Nguồn:** Master Spec V2.6 BR-07 (Admin vận hành nền tảng), Q45 (AI sinh ảnh), Q49 (dịch đa ngôn ngữ, chỉ gọi provider dịch được cặp ngôn ngữ).
> **Liên quan:**
> - [10](../10_PLATFORM_OPS_PLAN.md) (`OPS`): hạn mức token, lượt gọi AI, System Health.
> - [11](../11_TRANSLATION_PLAN.md) (`TRN`): provider dịch, quota dịch, điều phối TRN-C.
> - [19](19_EDITOR_AI_IMAGE_STUDIO_PLAN.md) (`AIIMG`): model ảnh ghim theo Series.
> **Giao diện:** `docs/spec/DESIGN_RULES.md`, badge theo §4.11. Chuỗi hiển thị song ngữ vi/en.
>
> **Lập ngày:** 2026-12-08.
> **Đo trên:** BE `PanelForge_FA26SE251` `trungkien` `a6e6c2e1` · FE `panelforge-fe` `trungkien` `eef909e8`. DB đo ở AIP-00 trên Postgres dev cục bộ (`panelforge`, chỉ đọc), §2.3. Chưa đo DB trên máy deploy.
> **Trạng thái:** Q1–Q9 (§8) Kiên chốt 2026-12-08: Q7 bỏ Azure, còn lại theo đề xuất. AIP-00..08 xong, merge cục bộ vào `trungkien` (BE `c9e96ef4`, FE `01df16d0`), chưa push. AIP-09 phần BE xong (test module ai/translation xanh); còn chạy migration AIP-01 trên DB deploy.
> **Ngoài phạm vi:** Bảng giá gói Studio và gói mua thêm. Chỉ ghi định hướng ở §7.

---

## 1. Vì sao

Cấu hình AI hiện có **hai hệ provider tách rời** và **ba kiểu dự phòng khác nhau**:
- Chữ và ảnh: bảng API của Admin, chọn theo Studio hoặc API mặc định.
- Dịch: cấu hình máy chủ, cờ bật/tắt, mượn key từ bảng API, và 8 ô cấu hình trên từng Series.

Kết quả:
- Admin phải hiểu hai màn và một màn của Producer mới biết lượt gọi đi đâu.
- Chữ không có dự phòng. API chính hỏng là mọi tính năng AI chữ dừng.
- Producer phải chọn provider chính, dự phòng, timeout, retries cho dịch. Đây là việc vận hành, không phải việc sản xuất.

Mục tiêu: **một nơi khai báo API, một tuyến chính + dự phòng cho mỗi chức năng**, đủ dự phòng cho chữ, ảnh và dịch.

## 2. Hiện trạng

### 2.1. Đã có (đọc mã)

| Phần | Hiện trạng | Vị trí |
|---|---|---|
| Bảng API | `ai_provider_credentials`: loại `Gemini` \| `Cloudflare` \| `OpenAI`, key mã hoá, `TextModel`, `ImageModel`, `ImageFallbackModel`, bật/tắt, cờ `IsDefaultText`, `IsDefaultImage` (mỗi cờ tối đa một API), khai báo dữ liệu (`DataUse`, `LogRetentionDays`) | `Domain/Entities/Ai/AiProviderCredential.cs` |
| Chọn API chữ | API riêng của Studio (`WorkspaceAiConfig.ProviderCredentialId`) → API mặc định → **không có key**. Không có API thì vẫn tạo job Gemini với key rỗng, AI service ném lỗi "thiếu API key" | `AiConfig/Common/AiCredentials.cs` (156 dòng) |
| Chọn API ảnh | API ảnh riêng của Studio → API ảnh mặc định → API chữ. API đã chọn bị tắt thì chặn, không tự rơi sang API khác | `AiCredentials.ResolveImageAsync` |
| Dự phòng chữ | **Không có.** Chỉ retry cùng key (Polly: 408, 429, 5xx) và circuit breaker theo từng key | `PanelForge.AI/Gateway/LlmGateway.cs` |
| Dự phòng ảnh | Model dự phòng **cùng API** (`ImageFallbackModel`), thử khi lỗi `PROVIDER_ERROR`, `NO_IMAGE`, `INVALID_OUTPUT`. Không thử khi bị chặn an toàn. Series ghim model đã dùng | `ProcessNextAiImageDraftCommand.cs`, `AiImageModels.ShouldFallBack`, `Series.PinAiImageModel` |
| Provider dịch | 3 provider đăng ký cứng: Azure, Gemini, OpenAI. Key lấy từ cấu hình máy chủ; thiếu thì mượn key API cùng loại ở bảng API. Admin bật/tắt qua `translation_provider_flags` | `Infrastructure/ExternalServices/Translation/` (4 file, 385 dòng), `TranslationProviderAvailability.cs` |
| Dự phòng dịch | Theo Series: `PrimaryProvider`, `FallbackProvider`, `AutoFallback`. Giữ quota trước mỗi lần thử, đánh dấu `IsFallbackUsed` | `TranslationOrchestrator.cs` (260 dòng), `SeriesTranslationConfig.cs` |
| Cấu hình dịch theo Series | 8 ô: `Strategy` (Manual/Machine/Ai), chính, dự phòng, tự dự phòng, `TimeoutSeconds`, `Retries`, `UseBibleContext`, `EnforceBalloonFit`. Producer sửa | `SeriesTranslationSettingsPanel.tsx` (286 dòng) |
| Trường cũ | `WorkspaceAiConfig.Provider` (mặc định "Google Gemini"), `ApiKeyEncrypted`, `AllowedModelsJson` vẫn được 5 file Application đọc dù TASK-350 đã bỏ key theo Studio | `RunWorkflowCommand.cs`, `CopilotGate.cs`, `UpdateWorkspaceAiConfigCommand.cs`, `AiConfigDtos.cs`, `GetWorkspaceAiConfigQuery.cs` |
| Màn Admin | `AIConfigurationView.tsx` **2.276 dòng**, 2 tab con (API, Báo cáo) và nhúng `AdminTranslationProviders.tsx` (91 dòng) | `roles/admin/views/modules/` |

### 2.2. Số đo

| Mục | Số |
|---|---|
| Endpoint Admin về provider AI | 11 (`ai-providers` 7, `workspaces/{id}/ai-config` 2, `ai-provider` 1, `ai-image-provider` 1) |
| Endpoint Admin provider dịch | 3 (`AdminTranslationProvidersController`) |
| Endpoint Producer | 5 (`workspaces/{id}/ai-config` 2, `series/{id}/translation-config` 3) |
| Nơi khai báo key | 2 (bảng API, cấu hình máy chủ cho dịch) |
| Kiểu dự phòng | 3 (không có cho chữ, model cùng API cho ảnh, provider theo Series cho dịch) |
| Ô cấu hình dịch trên mỗi Series | 8 |
| Dòng FE màn Cấu hình AI | 2.276 + 91 |

### 2.3. Số đo DB (AIP-00, dev cục bộ, 2026-12-08)

| Mục | Số |
|---|---|
| Studio chưa xoá | 3 |
| Studio chọn API chữ riêng | 2 (cùng một API OpenAI) |
| Studio chọn API ảnh riêng | 0 |
| Studio không chọn, dựa vào API mặc định | 1, nhưng **chưa có API mặc định** → Studio này hiện không gọi được AI chữ |
| API trong bảng | 1 (OpenAI, bật, không model ảnh, không phải mặc định chữ/ảnh) |
| Series có cấu hình dịch | 1/9 (`Machine`, chính OpenAI, không dự phòng, timeout 30, retries 1) |
| Dòng sổ dịch | 27, đều OpenAI theo token (04–06/12). Azure: 0 |
| `translation_provider_flags` | 0 dòng |

Kết luận cho migration: bỏ chọn API theo Studio (Q1) không làm Studio nào đổi API, vì 2 Studio chọn riêng cùng dùng API duy nhất. Bỏ Azure (Q7) không chạm dữ liệu dùng thật.

## 3. Mô hình đề xuất

### 3.1. Một tuyến cho mỗi chức năng

Admin khai báo API ở **một bảng** (`ai_provider_credentials`: chỉ Gemini và OpenAI; Cloudflare gỡ 2026-12-08, dòng cũ còn trong bảng bị bỏ qua khi chọn tuyến). Bỏ Azure (Q7), dịch chỉ chạy qua LLM. Rồi đặt **tuyến** cho từng chức năng:

| Chức năng | Chính | Dự phòng | Ghi chú |
|---|---|---|---|
| `Text` (Writer, Copilot, kiểm nhất quán, Vision) | 1 API | 0–1 API | Dự phòng được khác provider |
| `Image` (Bible, ảnh chương AI) | 1 API | 0–1 API | Model dự phòng cùng API giữ như cũ. Đổi provider theo Q3 |
| `Translation` (dịch AI, gợi ý SFX) | 1 API | 0–1 API | Chỉ API chữ Gemini hoặc OpenAI. Provider phải dịch được cặp ngôn ngữ (Q49) |

Dữ liệu:
- Bảng mới `ai_routes`: `capability` (`Text` \| `Image` \| `Translation`, unique), `primary_credential_id`, `fallback_credential_id null`, `changed_by_user_id`, `xmin`. Tối đa 3 dòng.
- Migration điền từ `IsDefaultText`, `IsDefaultImage` và provider dịch đang bật. Giữ hai cờ cũ tới AIP-05 rồi bỏ đọc.
- `ai_usage_records` và `translation_usage_ledger` thêm `credential_id`, `is_fallback`.
- Studio: bỏ chọn API riêng theo Q1. Cột `provider_credential_id`, `image_provider_credential_id` giữ, không đọc nữa.
- Series dịch: giữ `Strategy`, `UseBibleContext`, `EnforceBalloonFit`. Bỏ đọc chính, dự phòng, tự dự phòng, timeout, retries (Q6).
- Bỏ Azure (Q7): gỡ `AzureTranslationProvider`, giá trị `TranslationProvider.Azure` không còn được chọn. Chiến lược còn **Thủ công** và **AI**; Series đang `Machine` đọc như `Ai` (hiện hai giá trị này đi cùng một luồng, chỉ `Manual` khác). Đơn vị `TranslationCharacters` (chỉ Azure dùng, 15 chỗ trong mã) thôi cấp mới; dòng sổ cũ giữ để đọc lịch sử.

### 3.2. API

| Endpoint | Ai gọi | Body / kết quả |
|---|---|---|
| `GET /api/admin/ai-providers` | Admin | Như cũ, thêm `routes` đang dùng mỗi API |
| `GET /api/admin/ai-routes` | Admin | `AiRouteDto[] { capability, primary { id, name, providerType, model }, fallback \| null, lastFallbackAt, fallbackCount24h }` |
| `PUT /api/admin/ai-routes/{capability}/enabled` | Admin | `{ isEnabled, version? }`. Tắt loại việc cho mọi Studio, giữ API đã chọn; gọi AI loại đó trả 403 `AI_DISABLED`. 400 khi tuyến chưa có API chính, 409 khi `xmin` lệch. Audit `AI_ROUTE_ENABLED` / `AI_ROUTE_DISABLED`. Màn Admin chỉ hiện công tắc ở tuyến Ảnh |
| `PUT /api/admin/ai-routes/{capability}` | Admin | `{ primaryCredentialId, fallbackCredentialId? }`. 400: API tắt, thiếu model cho chức năng, chính trùng dự phòng, API dịch không có loại dịch được. 409 nếu `xmin` lệch. Audit `AI_ROUTE_CHANGED` (trước → sau) |
| `GET /api/workspaces/{id}/ai-config` | Producer | Chỉ đọc: tuyến đang dùng (tên API, không lộ key), hạn mức. Bỏ `PUT` cho Producer nếu còn |
| `GET/PUT /api/series/{id}/translation-config` | Producer | Chỉ còn `{ strategy, useBibleContext, enforceBalloonFit }` |
| Gỡ | — | `PUT /api/admin/workspaces/{id}/ai-provider`, `PUT /api/admin/workspaces/{id}/ai-image-provider`, `PUT /api/admin/ai-providers/default` (thay bằng `ai-routes`), `translation-providers` bật/tắt (thay bằng bật/tắt API) |

Lỗi mới:
- `AI_NOT_CONFIGURED` (503): chức năng chưa có tuyến. Thay cho việc gọi Gemini với key rỗng.
- `AI_PROVIDERS_UNAVAILABLE` (503): chính và dự phòng đều lỗi. Trả kèm lý do từng API.

## 4. Quy tắc dự phòng

1. Thứ tự cố định: chính rồi dự phòng. Không quay vòng, không thử lại chính sau khi đã sang dự phòng trong cùng lượt.
2. **Chuyển dự phòng khi** (Q4): timeout, HTTP 408, 429, 5xx, circuit breaker của API chính đang mở, 401/403 (key hỏng).
3. **Không chuyển khi:** bị chặn an toàn, lỗi đầu vào (400 do nội dung), Studio hết hạn mức của PanelForge, provider không dịch được cặp ngôn ngữ (bỏ qua provider đó trước khi giữ quota, như hiện tại).
4. Tuyến có dự phòng: API chính **không retry**, lỗi tạm thời đầu tiên chuyển ngay sang dự phòng (trước đây Polly retry API chính tới khoảng 4,5 phút mới chuyển). API chính đang nghỉ sau 429 thì lượt sau bỏ qua nó ngay. Tuyến không có dự phòng và chính API dự phòng vẫn retry như cũ. Dịch: lỗi tạm thời ở API chính sang dự phòng ngay, cùng `requestId`.
5. Hạn mức (Q5): một lượt người dùng tính **một lượt**. Token tính theo API đã trả lời. Lần thử lỗi không trừ token. Dịch giữ cách giữ chỗ theo `requestId` + `attempt` của TRN.
6. Ảnh: thử model dự phòng cùng API trước. Đổi sang API dự phòng chỉ theo Q3. Series đã ghim model thì ghi lại model mới khi đổi.
7. Mỗi lượt ghi API đã dùng và `is_fallback`. `is_fallback` theo vai của API trong tuyến (`IsRouteFallback`), kể cả khi API chính không dùng được và API dự phòng được đẩy lên trả lời ngay từ đầu. Kết quả trả về client có `isFallbackUsed` để giao diện hiện một dòng chữ phụ, không badge.
8. Admin được báo (Q8): API chính lỗi 401/403 thì gửi thông báo cho mọi Admin, tối đa một lần mỗi giờ mỗi API. System Health thêm tín hiệu "Dùng dự phòng 24 giờ" theo chức năng.
9. Không có tuyến → `AI_NOT_CONFIGURED`. Không tự lấy API bất kỳ đang bật.
10. API đang nằm trong tuyến không tắt hay xoá được. Admin đổi tuyến trước. 409 kèm tên tuyến.
11. Dữ liệu gửi đi: màn Producer hiện khai báo dữ liệu (`DataUse`, số ngày lưu log) của **cả** API chính và dự phòng, vì lượt gọi có thể đi qua API dự phòng.

## 5. Các đợt

| ID | Repo | Việc | Phụ thuộc |
|---|---|---|---|
| AIP-00 ✅ | Docs + DB đọc | Đo DB dev (§2.3). Ghi spec Q50. Plan 11 thêm mục "Thay đổi đích theo Q50" và đánh dấu các dòng bị thay | Q1–Q9 chốt |
| AIP-01 ✅ | DB | Migration `AddAiRoutes`: bảng `ai_routes`, cột `credential_id`, `is_fallback` ở hai sổ dùng AI. Điền tuyến từ dữ liệu cũ: `Text` = API mặc định chữ, không có thì API được nhiều Studio chọn nhất; `Image` = API mặc định ảnh, không có thì để trống; `Translation` = API của Series cấu hình dịch, không có thì bằng `Text` nếu là Gemini/OpenAI. Chạy lại trên DB deploy trước khi áp. Chỉ thêm, không xoá cột | AIP-00 |
| AIP-02 ✅ | BE | `AiRoutes.ResolveAsync(capability)` trả danh sách chính → dự phòng. Lệnh Admin đặt tuyến, chặn tắt/xoá API đang trong tuyến. `AI_NOT_CONFIGURED`. Ghi Hợp đồng API vào task | AIP-01 |
| AIP-03 ✅ | BE | Chữ: job gửi AI service tối đa 2 API theo thứ tự. `LlmGateway` chuyển dự phòng theo quy tắc 2–4. Ghi `is_fallback`, trả `isFallbackUsed` | AIP-02 |
| AIP-04 ✅ | BE | Ảnh: dùng tuyến `Image`, giữ model dự phòng cùng API, đổi API theo Q3 | AIP-02 |
| AIP-05 ✅ | BE | Dịch: `TranslationOrchestrator` đọc tuyến `Translation` thay cho chính/dự phòng của Series. Gỡ Azure (Q7): `AzureTranslationProvider`, cấu hình máy chủ cho dịch, mượn key ở `AdminAiTranslationKeys`; Gemini/OpenAI dịch bằng API trong tuyến. `Machine` đọc như `Ai`. Bỏ `translation_provider_flags` khỏi luồng gọi | AIP-02 |
| AIP-06 ✅ | BE | Gỡ đọc trường cũ: `WorkspaceAiConfig.Provider`, `ApiKeyEncrypted`, `AllowedModelsJson` (5 file), API riêng theo Studio (Q1), cờ `IsDefaultText/Image`. Gỡ 4 endpoint ở §3.2. System Health và thông báo theo quy tắc 8 | AIP-03..05 |
| AIP-07 ✅ | FE | Admin: tách `AIConfigurationView` (2.276 dòng) thành 3 phần: **API** (danh sách, thêm/sửa/thử key), **Tuyến & dự phòng** (3 hàng Chữ, Ảnh, Dịch; mỗi hàng chọn chính và dự phòng, chữ phụ lần dùng dự phòng gần nhất), **Báo cáo** (giữ). Bỏ `AdminTranslationProviders` và chọn API theo Studio | AIP-02 |
| AIP-08 ✅ | FE | Producer: `SeriesTranslationSettingsPanel` còn 3 ô (chiến lược, dùng Bible, ép vừa bóng). Màn AI của Studio chỉ đọc tuyến và khai báo dữ liệu của cả hai API. Câu lỗi vi/en cho `AI_NOT_CONFIGURED`, `AI_PROVIDERS_UNAVAILABLE`. Chữ phụ "Đã dùng API dự phòng" ở kết quả AI | AIP-03, AIP-05 |
| AIP-09 🟡 | QA | BE: chuyển dự phòng đúng mã lỗi (429, 5xx, 401, timeout), không chuyển khi chặn an toàn và hết hạn mức, một lượt tính một lần, chặn tắt API trong tuyến, tuyến trống → 503. Dịch: cặp ngôn ngữ không hỗ trợ bỏ qua trước khi giữ quota. FE: màn Tuyến, panel dịch 3 ô. Chạy `run_module_tests.ps1` theo module, không chạy toàn bộ | AIP-03..08 |

### 5.1. Thứ tự

```text
Q1–Q9 ✅ ─► AIP-00 ─► AIP-01 ─► AIP-02 ─┬─► AIP-03 ─┐
                                     ├─► AIP-04 ─┼─► AIP-06
                                     ├─► AIP-05 ─┘
                                     └─► AIP-07
AIP-03 + AIP-05 ─► AIP-08
AIP-03..08 ─► AIP-09
```

AIP-03, AIP-04, AIP-05 chạm ba luồng khác nhau, làm song song được. AIP-07 bắt đầu được sau AIP-02.

## 6. Rủi ro

| Rủi ro | Cách giảm |
|---|---|
| Studio đang dùng API riêng mất cấu hình khi bỏ Q1 | DB dev: 2 Studio chọn riêng cùng một API, migration đưa API đó vào tuyến `Text` nên không đổi. Đo lại DB deploy trước AIP-01; có Studio dùng API khác nhau thì báo Kiên |
| Dự phòng khác provider cho ra văn bản khác giọng | Chỉ chuyển khi chính lỗi, giao diện ghi rõ đã dùng dự phòng |
| Ảnh đổi provider làm lệch nét vẽ Series | Q3: Series đã ghim model không đổi provider |
| Dữ liệu đi qua API có chính sách lưu log khác | Quy tắc 11: hiện khai báo của cả hai API cho Producer |
| Hai Admin sửa tuyến cùng lúc | `xmin` trên `ai_routes`, 409 |
| Bỏ Azure làm mất dịch máy rẻ tính theo ký tự, Series đang dùng Azure dừng dịch | AIP-00 đo số Series dùng Azure. Admin đặt tuyến Dịch (Gemini/OpenAI) trước khi gỡ. Quota dịch chuyển sang token |
| Màn Admin 2.276 dòng, tách dễ vỡ test | Tách theo 3 phần, giữ test cũ của phần API và Báo cáo, viết test mới cho Tuyến |
| FE đang có thay đổi chưa commit của phiên VHC | AIP-07/08 chỉ bắt đầu khi VHC đã commit file trong `roles/admin` và `roles/producer` liên quan |

## 7. Ngoài phạm vi: Bảng giá gói Studio và gói mua thêm

Đã làm ở plan 10 **OPS-43** (TASK-64, spec Q51, 2026-12-08), không lập đợt trong plan này.

- Admin cấu hình hai loại gói: gói mở Studio (Miễn phí 0đ / 50.000đ / 100.000đ, kèm số Studio 1 / 3 / 5) và gói mua thêm (token AI + dung lượng). Mọi con số do Admin đặt; seed chỉ chèn danh mục mặc định còn thiếu.
- **Sửa 2026-12-11 (plan 28, spec Q60):** token trong gói dùng cho mọi tác vụ của tuyến AI (`Text`), kể cả dịch và gợi ý SFX; tuyến Dịch và hạn mức dịch riêng đã bỏ. AI ảnh ngoài phạm vi, không định giá, không gộp vào gói. ~~Token trong gói dành cho AI kịch bản (tuyến Chữ); AI dịch không định giá.~~
- **Liên quan plan này:** gói tính theo token, không theo lượt gọi AI. Token tính theo API đã trả lời (quy tắc 5, Q5) nên dùng dự phòng Gemini ↔ OpenAI không làm sai hạn mức. Lượt gọi AI/tháng (OPS-24) vẫn là giới hạn chống lạm dụng chung.
- D12, D13 và quyết định mới đã ghi vào Nhật ký quyết định của spec (D12, D13, Q51).

## 8. Câu hỏi đã chốt

Kiên chốt 2026-12-08: Q7 **bỏ Azure**, Q1–Q6, Q8, Q9 theo đề xuất. Ghi ở Nhật ký quyết định của spec, dòng Q50.

| # | Câu hỏi | Kết luận |
|---|---|---|
| Q1 | Bỏ chọn API riêng theo từng Studio? | ✅ **Bỏ.** Mọi Studio đi theo tuyến nền tảng. Phân biệt Studio bằng hạn mức, không bằng API. Đo số Studio đang dùng riêng ở AIP-00 trước khi gỡ |
| Q2 | Mỗi chức năng có mấy API? | ✅ **Chính + 1 dự phòng.** Đủ cho một sự cố, không thành danh sách dài phải quản |
| Q3 | Ảnh có đổi sang API khác khi lỗi? | ✅ **Có, trừ Series đã ghim model.** Series đã ghim chỉ thử model dự phòng cùng API rồi báo lỗi |
| Q4 | Lỗi nào thì chuyển dự phòng? | ✅ Timeout, 408, 429, 5xx, circuit mở, 401/403. **Không** chuyển khi chặn an toàn, lỗi nội dung, Studio hết hạn mức |
| Q5 | Dùng dự phòng tính hạn mức thế nào? | ✅ **Một lượt.** Token theo API đã trả lời. Lần thử lỗi không tính |
| Q6 | Producer còn chỉnh gì ở cấu hình dịch của Series? | ✅ **Chiến lược (Thủ công / AI), dùng Bible.** Chính, dự phòng, timeout, retries do Admin đặt ở tuyến Dịch. Sửa 2026-12-09: bỏ "ép vừa bóng" (cột `enforce_balloon_fit` giữ, không đọc); lựa chọn AI khoá khi tuyến Dịch chưa đặt API hoặc đang tắt |
| Q7 | Key Azure dịch máy để ở đâu? | ✅ **Bỏ Azure** (Kiên chốt, khác đề xuất). Dịch chỉ qua Gemini/OpenAI trong tuyến Dịch. Không còn key dịch ở cấu hình máy chủ |
| Q8 | Báo Admin khi dùng dự phòng thế nào? | ✅ Thông báo khi API chính lỗi 401/403 (tối đa 1 lần/giờ/API). System Health thêm tín hiệu "Dùng dự phòng 24 giờ" |
| Q9 | Ai làm? | ✅ Claude làm AIP-00..06 và AIP-09 phần BE. agy làm AIP-08 theo brief hẹp, Claude duyệt. AIP-07 do Claude làm vì tách màn 2.276 dòng. Chưa mở phiên làm |

## 9. Changelog

| Ngày | Thay đổi |
|---|---|
| 2026-12-11 | §7 sửa theo plan 28 Mức 3 (spec Q60, sửa Q51(5)): token gói dùng cho cả dịch; tuyến Dịch và hạn mức dịch riêng đã bỏ |
| 2026-12-08 | Lập plan. Bản nháp đầu là Bảng giá gói Studio; Kiên đổi hướng cùng ngày: tinh gọn provider/AI, đủ dự phòng, Bảng giá ghi chung ở §7 vì ngoài phạm vi. Đo 2 hệ provider, 3 kiểu dự phòng, 19 endpoint; đề xuất tuyến chính + dự phòng cho Chữ, Ảnh, Dịch; 10 đợt AIP-00..09; Q1–Q9 chờ chốt |
| 2026-12-08 | Kiên chốt Q1–Q9: Q7 bỏ Azure (dịch chỉ qua Gemini/OpenAI, `Machine` gộp vào `Ai`, ngưng đơn vị ký tự), còn lại theo đề xuất. Ghi spec Q50. AIP-00 phần ghi quyết định xong, còn đo DB và cập nhật plan 11 |
| 2026-12-08 | AIP-00 xong: đo DB dev (3 Studio, 2 chọn cùng một API OpenAI, 1 thiếu API mặc định; 1 Series dịch `Machine`/OpenAI; 0 dòng Azure). Thêm quy tắc điền tuyến cho AIP-01. Plan 11 thêm mục Q50 |
| 2026-12-08 | §7 cập nhật: Bảng giá gói Studio làm ở plan 10 OPS-43 (TASK-64), ghi spec D12, D13, Q51 |
| 2026-12-08 | AIP-01..06 BE (`3b323048`). Sửa test AIP còn đỏ và lỗi ghim model ảnh (pin cặp model chính/dự phòng của API, Q3) `faabd83d`: lọc ai/translation/admin 1026/1026 xanh; 3 test Postgres tích hợp chỉ lỗi xác thực DB cục bộ. AIP-07/08 FE `f72a3f0f`, `60a4ebc8`: `AIConfigurationView` còn vỏ 3 tab, phần thân tách vào `modules/ai-config/` (`AiProvidersPanel`, `StudioAiPanel`, `AiRoutesPanel`, `AiUsageReportsPanel`); tuyến lưu kèm `version`, 409 tải lại; bỏ `AdminTranslationProviders`, API mặc định, API theo Studio; panel dịch Series còn 3 ô; Producer xem khai báo dữ liệu từng tuyến (`StudioAiRoutesDisclosure`); câu lỗi `AI_NOT_CONFIGURED`, `AI_PROVIDERS_UNAVAILABLE`; chữ phụ "Đã dùng API dự phòng" dưới đề xuất AI. Merge cục bộ `trungkien` (BE `c9e96ef4`, FE `01df16d0`), chưa push |
| 2026-12-08 | Gỡ Cloudflare, chỉ còn Gemini và OpenAI (Kiên: Gemini chính, OpenAI phụ). Thêm sinh ảnh OpenAI (`OpenAiImageGenerator`: `images/generations` khi không có ảnh tham chiếu, `images/edits` multipart khi có; model mẫu `gpt-image-2`) để OpenAI làm dự phòng tuyến Ảnh. Bỏ endpoint Admin lấy danh sách model Cloudflare (`GetAiProviderModels`), seed ảnh, trường Account ID trên màn API. Sửa dự phòng chậm: API chính có dự phòng không retry. Sửa ghi sổ: API dự phòng được đẩy lên vẫn ghi `is_fallback`. BE `6976d5e9`, FE `12a2eb69`; merge cục bộ `trungkien`, chưa push. Test lọc AI/AiConfig/Translation/AiImage/Copilot 573/573, Consistency/Series/Thumbnail/Bible 286/286; FE AI config 16/16. Còn: Admin đặt tuyến deploy Gemini chính + OpenAI dự phòng; cột `account_id`, `seed` giữ, không đọc |
| 2026-12-08 | Admin tắt được sinh ảnh AI (Kiên yêu cầu): cột `ai_routes.is_enabled` (migration `AddAiRouteIsEnabled`, mặc định bật), `PUT /api/admin/ai-routes/{capability}/enabled`. Tuyến tắt thì `AiRoutes.ResolveAsync` trả 403 `AI_DISABLED`: tạo nháp panel, nháp Model Sheet Bible và nháp đang chờ đều dừng, API đã chọn giữ nguyên. `SeriesDetailDto.AiImageDisabledByAdmin` để web khoá công tắc AI ảnh của Series (Producer), màn AI Studio của Editor về trạng thái tắt, màn Ảnh AI của Producer hiện thông báo. Màn Admin: ô "Cho phép sinh ảnh AI" ở tuyến Ảnh. BE `64c5b69e` (merge `72ab6bc4`), FE `85017449` (merge `bcb63652`), chưa push. Test AiConfig/AiImage/Series 311/311 + AiImageDraft 44/44; FE AI config, Editor AI Studio xanh. Còn: chạy migration trên DB deploy |
| 2026-12-09 | Kiểm tra luồng cấu hình AI (lỗi "Chưa lấy được gợi ý dịch AI, Administrator chưa đặt API cho loại việc AI này", 503 `AI_NOT_CONFIGURED`). Nguyên nhân: migration `AddAiRoutes` không điền `ai_routes`, bảng rỗng. Kiên chốt: (1) bỏ công tắc AI theo Studio (`workspace_ai_configs.is_enabled` giữ, không đọc); (2) Producer không chia token cho Studio nữa, mọi Studio của một chủ dùng chung token của kho, chỉ chia dung lượng (sửa D12); (3) bỏ "ép vừa bóng"; (4) cài đặt AI của Producer gom về mục "AI và dịch" ở Cài đặt Series, hiện trạng thái tuyến Dịch; (5) câu lỗi song ngữ, dùng "Admin"; (6) tách sinh ảnh AI sang nhánh `feature/ai-image` (cách A): `trungkien` gỡ lối vào (route, nav, công tắc, chọn công cụ AI ở bước pipeline, từ cấm), nhánh giữ bản khôi phục. Migration `SplitAiImageAndShareTokenPool`: thêm `studio_resource_pools.used_tokens`, sao lưu mức AI ảnh vào `series_ai_image_backup` rồi đưa mọi Series về `Off`, dồn token đã dùng về kho, Studio trong kho chuyển trả trước quota 0, điền `ai_routes` Chữ/Ảnh/Dịch từ cấu hình cũ (`ON CONFLICT DO NOTHING`). Nhánh `feature/ai-image` có migration `RestoreSeriesAiImageLevels` khôi phục từ bảng sao lưu. FE: map `AI_NOT_CONFIGURED`/`AI_PROVIDERS_UNAVAILABLE` ở dịch sang câu i18n "vẫn dịch tay được". BE `fbc03f23`, `43c7b268` (merge `abd5ffe3`); FE `0343ce26`, `6efb8605` (merge `31c569ca`); `feature/ai-image` BE `a464dfcc`, FE `fcb051ab` chưa merge. Chưa push. Còn: deploy cần credential mặc định Chữ/Dịch để migration điền tuyến, nếu không Admin đặt tay ở tab Tuyến |
