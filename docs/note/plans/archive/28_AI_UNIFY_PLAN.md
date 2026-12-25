# 28 · GỘP "AI CHỮ" VÀ "AI DỊCH" THÀNH MỘT "AI" (`AIU`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Nguồn:** Kiên yêu cầu 2026-12-11: người dùng và Admin chỉ thấy một khái niệm "AI". Khác biệt giữa viết lời, rút gọn thoại, dịch, gợi ý SFX là khác biệt về **tác vụ** (prompt, đầu vào, đầu ra), không phải về **loại AI**.
> **Liên quan:** [24](24_AI_PROVIDER_CONFIG_PLAN.md) (`AIP`, tuyến chính + dự phòng), [11](../11_TRANSLATION_PLAN.md) (`TRN`, dịch và sổ giữ chỗ), [10](../10_PLATFORM_OPS_PLAN.md) (`OPS`, hạn mức token, lượt gọi, kho token D12).
> **Đo trên:** BE `PanelForge_FA26SE251` `trungkien` `80a78f1c` · FE `panelforge-fe` `trungkien` `4bfb26e6`. Chỉ đọc mã, chưa đo DB (MCP postgres không kết nối được).
> **Trạng thái:** Kiên chốt 2026-12-11 (§6). AIU-01..10 đã merge `trungkien` 2026-12-11. AIU-05b, AIU-11 (BE + phần service/lỗi FE), AIU-12, AIU-13 xong trên nhánh worktree, chờ Orchestrator duyệt merge. Công tắc AI của Series nằm ở modal Sửa Series (Orchestrator chốt; trang Cài đặt Series đã gỡ 2026-12-10).
> **Bản chính:** file này. [28_AI_UNIFIED_PLAN.md](28_AI_UNIFIED_PLAN.md) (phiên ai-merge-audit) là phụ lục đo cùng hiện trạng và thêm lỗi E1–E7, không cập nhật nữa. Kiên chốt ở plan này; E1–E3, E5, E7 được giải quyết bởi các đợt dưới, E4 hết ý nghĩa khi dịch dùng kho token chung, E6 nằm trong AIU-05.

---

## 1. Hiện trạng: hai loại AI tách nhau ở 6 tầng

"AI chữ" trong mã là `AiCapability.Text`: mọi agent chữ (Writer, Continuity, Storyboard, Editor, Letterer rút gọn thoại, Producer, Publisher, Copilot, kiểm tra nhất quán). "AI dịch" là `AiCapability.Translation`: dịch lô thoại ở ấn bản ngôn ngữ và gợi ý SFX. Ảnh (`AiCapability.Image`) là loại thứ ba, giao diện đang ẩn (`AI_IMAGE_UI_ENABLED`, nhánh `feature/ai-image`), ngoài phạm vi plan này.

| Tầng | AI chữ (`Text`) | AI dịch (`Translation`) | Dùng chung? |
|---|---|---|---|
| **Tên / enum** | `AiCapability.Text = 1` | `AiCapability.Translation = 3` (`Domain/Enums/AiCapability.cs`) | Khác giá trị, cùng enum |
| **Tuyến API** | Dòng `ai_routes` capability `Text` | Dòng `ai_routes` capability `Translation` | Cùng bảng, cùng bảng API `ai_provider_credentials`, cùng điều kiện (Gemini/OpenAI, có `TextModel`). Hai dòng có thể trỏ hai API khác nhau |
| **Công tắc Admin** | `ai_routes.is_enabled` dòng Text → "Admin đã tắt AI chữ." | Dòng Translation → "Admin đã tắt dịch AI." (`AiRoutes.DisabledMessage`) | Hai công tắc riêng |
| **Đường gọi model** | BE → service `PanelForge.AI` (Gateway, Agents, Prompts) qua `RunWorkflowCommand`, `CopilotGate`; AI service tự chuyển dự phòng | BE gọi thẳng HTTP Gemini/OpenAI trong `Infrastructure/ExternalServices/Translation/StructuredTranslationProviders.cs` (253 dòng), chuyển dự phòng ở `TranslationOrchestrator` | Khác hẳn. Hai bộ prompt, hai bộ retry/timeout |
| **Hạn mức** | Kho token của chủ Studio (`StudioResourcePool`, D12) + `monthly_request_quota`, `requests_per_minute_limit` ở `workspace_ai_configs`; giữ chỗ `TryStartRequest` | `workspace_ai_configs.monthly_translation_token_quota` / `monthly_translation_character_quota` (null/0 = không giới hạn); giữ chỗ theo `requestId + attempt` ở `TranslationUsageLedger` | Khác hẳn. Gói token bán cho người dùng ghi rõ "AI dịch không tính vào gói" (`admin.json` 1071) |
| **Sổ dùng / báo cáo** | `ai_usage_records` (Feature, token, `capability`, `is_fallback`) → `GetAiUsageReport`, tab Báo cáo | `translation_usage_entries` (provider, meter, ký tự, token, `is_fallback`) → `GetSystemStats`, `OperationsInsights` ("Ký tự dịch tính phí", "Token dịch tính phí") | Khác bảng. Tab Báo cáo AI không có số dịch |
| **Cảnh báo key** | `AiAlerts.PrimaryRejectedAsync(Text)` | `AiAlerts.PrimaryRejectedAsync(Translation)` | Cùng hàm, khác tuyến → có thể báo 2 lần cho cùng 1 API |
| **Bật theo Series** | Không có (AI chữ luôn dùng được nếu tuyến bật) | `TranslationSettings.Strategy` Manual/Ai + `UseBibleContext` ở Cài đặt Series | Chỉ dịch có |
| **Nhãn UI** | Admin: hàng "Chữ" / "Text" ở tab Tuyến; Studio: "Chữ" (`workspace.json` 2156); gói: "token AI kịch bản" | Admin: hàng "Dịch"; Producer: "tuyến Dịch", "AI dịch", hạn mức "ký tự dịch", "token dịch"; Letterer: "Gợi ý dịch AI", "Dịch AI chưa sẵn sàng" | Hai bộ nhãn |

Số chỗ chạm (đọc mã): BE 20 file nguồn + 9 file test nhắc `AiCapability.Translation` / `TranslationTokens` / `TranslationCharacters` / `TranslationUsageEntry`. FE 15 file nguồn + 4 file test nhắc capability `'Translation'` hoặc đồng hồ dịch. Locale: `admin.json` (`aiConfig.routes.capability.*`, `resources.characterQuota|tokenQuota`, gói), `production.json` (`producerTranslation.*`, lỗi dịch ở bàn chữ), `workspace.json` (Studio AI, chip dùng), `shared.json`.

### 1.1. Đã chung sẵn

- Một bảng API, một màn API, một quy tắc chọn API (`AiRoutes.Supports`): Text và Translation đều chỉ cần Gemini/OpenAI có model chữ.
- Một mã lỗi: `AI_NOT_CONFIGURED`, `AI_DISABLED`, `AI_PROVIDERS_UNAVAILABLE`.
- Một quy tắc dự phòng (plan 24 §4): API chính có dự phòng thì không retry, sang dự phòng ngay.

---

## 2. Thiết kế đích

**Một "AI" = một tuyến chữ, một công tắc, một hạn mức, một sổ báo cáo.** Tác vụ (viết, rút gọn thoại, dịch, gợi ý SFX, metadata...) chỉ là nhãn `Feature` trên sổ và là prompt riêng.

| Tầng | Đích |
|---|---|
| Tuyến | Một dòng `Text` (đổi nhãn hiển thị thành "AI"). `TranslationOrchestrator` đọc tuyến `Text`. Dòng `Translation` thôi đọc. Ảnh giữ tuyến riêng vì cần model ảnh, chỉ hiện khi bật giao diện ảnh, gọi là "AI · ảnh" (xem Q4) |
| Công tắc | Một công tắc "AI" của Admin. Tắt là mọi tác vụ chữ và dịch trả `AI_DISABLED` cùng câu "Admin đã tắt AI." |
| Hạn mức | Dịch tiêu token từ cùng kho token và cùng giới hạn lượt/tháng, lượt/phút như mọi tác vụ AI. Bỏ hạn mức token dịch và ký tự dịch riêng |
| Sổ | Mỗi lượt dịch/SFX ghi thêm một dòng `ai_usage_records` (`Feature = "translation"` / `"sfx-hint"`, `capability = Text`). `translation_usage_entries` giữ vai trò sổ giữ chỗ chống trùng `requestId + attempt` (không phải sổ báo cáo) |
| Báo cáo | Tab Báo cáo AI có thêm dòng tác vụ Dịch, SFX. Bỏ hai thẻ "Ký tự / Token dịch tính phí" riêng ở `OperationsInsights` (gộp vào token AI) |
| Bật theo Series | Giữ lựa chọn Thủ công / AI ở Cài đặt Series nhưng là **tác vụ**: "Dùng AI gợi ý bản dịch". Khoá khi AI tắt hoặc chưa đặt tuyến |
| Đường gọi | Giữ nguyên ở đợt này: dịch vẫn gọi thẳng HTTP, chỉ đổi nguồn tuyến, hạn mức, sổ. Chuyển dịch vào `PanelForge.AI` là đợt tuỳ chọn (Q3) |
| Nhãn UI | Không còn chữ "AI chữ", "AI dịch", "tuyến Chữ", "tuyến Dịch", "token dịch", "token AI kịch bản". Dùng "AI", "token AI"; tác vụ ghi rõ ở nút: "Gợi ý bản dịch", "Rút gọn thoại" |

---

## 3. Ảnh hưởng

| Mục | Ảnh hưởng |
|---|---|
| **Dữ liệu DB** | Không đổi schema bắt buộc. `ai_routes` dòng `Translation` thôi đọc; `workspace_ai_configs.monthly_translation_*_quota` thôi đọc (giữ cột, như cách plan 24 giữ cột cũ). `translation_usage_entries` giữ. Enum giữ số cũ (`AiCapability.Translation = 3`, `QuotaResourceType.TranslationCharacters = 5`, `TranslationTokens = 6`) để đọc lịch sử và yêu cầu tăng hạn mức cũ |
| **Migration** | Một migration dữ liệu nhỏ, chỉ khi Kiên chọn (Q1): nếu dòng `Translation` trỏ API khác `Text` thì ghi audit và để Admin xem; nếu tuyến `Text` trống mà `Translation` có thì chép sang `Text`. Không xoá dòng. Yêu cầu tăng hạn mức dịch đang chờ (`QuotaIncreaseRequestStatus.Pending`, loại 5/6) chuyển `Rejected` kèm lý do hay để nguyên (Q2) |
| **API contract** | `GET/PUT admin/ai-routes`: trả 1 dòng `Text` (+ `Image` khi bật). `PUT` capability `Translation` → 400. DTO hạn mức (`QuotaDtos.TranslationCharacters/TranslationTokens`, `MonthlyTranslation*Quota`, `AdminDetailDtos.*TranslationCharacters`) bỏ khỏi phản hồi (FE và BE cùng merge, không có client ngoài) |
| **Màn Admin** | Tab Tuyến còn 1 hàng "AI" (+ "Ảnh" khi bật). Tóm tắt "Đã đặt tuyến: x / 2" thành 1 trạng thái. Màn Tài nguyên bỏ 2 ô hạn mức dịch. Tab Báo cáo có dòng Dịch/SFX. Mô tả gói bỏ câu "AI dịch không tính vào gói" |
| **Màn Producer / Studio** | `ProducerTranslationQuota`, chip "Dịch" ở `StudioUsageChips` bỏ; lượt dịch hiện trong chip token AI chung. Cài đặt Series: chữ "tuyến Dịch" → "AI" |
| **Bàn chữ / chế độ dịch** | Chỉ đổi câu lỗi: "Admin chưa đặt API cho AI", "Studio đã hết token AI tháng này" (dịch giờ có thể hết token chung, trước đây không) |
| **Hành vi người dùng** | Dịch tiêu token của kho chung → Studio dịch nhiều có thể làm cạn token cho Writer. Đây là đổi ý nghĩa sản phẩm, cần Kiên chốt (Q2) |

---

## 4. Các đợt

| ID | Repo | Việc | Phụ thuộc |
|---|---|---|---|
| AIU-01 | BE | `TranslationOrchestrator` và `AiAlerts` dùng tuyến `Text`. `AiRoutes.DisabledMessage` một câu "Admin đã tắt AI." `Describe` bỏ "Dịch". `GetAiRoutes` chỉ trả `Text` (+ `Image`), thống kê dự phòng gộp cả `translation_usage_entries`. `UpdateAiRoute`/`SetAiRouteEnabled` từ chối `Translation` | — |
| AIU-02 | BE | Hạn mức: `TranslationUsageLedger.ReserveAsync` giữ chỗ token qua cùng kho token và cùng giới hạn lượt (`TryStartRequest` / kho `StudioResourcePool`), bỏ đọc `MonthlyTranslation*Quota`. Hết token → mã hạn mức chung của AI. Quyết toán trả lại phần giữ thừa như `SettleReservedTokens` | AIU-01 |
| AIU-03 | BE | Sổ: lượt dịch/SFX đã quyết toán ghi `AiUsageRecord` (`Feature` "translation"/"sfx-hint", `Capability.Text`, `CredentialId`, `IsFallback`). `GetAiUsageReport` tự có dòng dịch. `GetSystemStats`, `GetAdminResources`, `GetAdminUserDetail`, `UpdateWorkspaceResources`, `ApproveQuotaIncreaseRequest`, `QuotaLabels` bỏ hai đơn vị dịch | AIU-02 |
| ~~AIU-04~~ | DB | **Bỏ theo Q1.** (Nếu Q1 chọn) migration dữ liệu: chép `Translation` → `Text` khi `Text` trống, ghi audit khi hai tuyến khác API; xử lý yêu cầu tăng hạn mức dịch đang chờ theo Q2. Không xoá cột, không xoá dòng. **Hỏi Kiên trước khi chạy** | AIU-01 |
| AIU-05 | FE | Admin: `AiRoutesPanel`, `AIConfigurationView` bỏ `'Translation'` khỏi danh sách tuyến; type `AiCapability` còn `'Text' | 'Image'`. Màn Tài nguyên, `OperationsInsights`, mô tả gói bỏ phần dịch riêng | AIU-01, AIU-03 |
| AIU-06 | FE | Producer/Studio: bỏ `ProducerTranslationQuota`, chip dịch ở `StudioUsageChips`, đồng hồ dịch trong `quota.service.ts`/`workspace.service.ts`. Cài đặt Series và chế độ dịch (`LettererTranslationMode`, `TranslationDeskView`, `LetteringScriptPanel`) đổi câu lỗi/nhãn | AIU-02 |
| AIU-07 | FE | Locale vi/en: thay mọi "AI chữ", "AI dịch", "tuyến Chữ/Dịch", "token dịch", "ký tự dịch", "token AI kịch bản" bằng "AI", "token AI"; nhãn tác vụ ở nút. `npm run i18n:check` | AIU-05, AIU-06 |
| AIU-08 | QA | BE: `run_module_tests.ps1 -Module ai` (gồm translation, AiConfig). FE: test của `ai-config/`, `studio-overview/`, `producer/components/`, `language-edition/`, `letterer/`. Typecheck | AIU-01..07 |
| AIU-10 | BE + FE | Xoá cài đặt dịch theo Series (Q6): `TranslationSettings.Strategy`/`UseBibleContext` thôi đọc (luôn AI, luôn dùng Bible), bỏ endpoint/DTO cài đặt dịch Series, FE bỏ mục "AI và dịch" ở Cài đặt Series và các khoá `strategyAiLocked`, `routeLockedCurrentAi` | AIU-01 |
| AIU-09 | BE (bắt buộc theo Q3) | Chuyển dịch và SFX vào `PanelForge.AI` thành tác vụ `Translate`, `SfxHint` (prompt ở `Prompts/`), bỏ `StructuredTranslationProviders`. Một đường gọi model, một cơ chế dự phòng | AIU-08 |
| AIU-05b | FE | Modal "Thêm API AI" (`AiProvidersPanel.tsx`): bọc "Model ảnh dự phòng" (`aip-image-fallback-model`) trong `AI_IMAGE_UI_ENABLED` như ô `imageModel` (giữ state/payload/API); nhãn "Model văn bản" thành "Model" khi cờ ảnh tắt; nhãn + gợi ý của "Loại gói dữ liệu (NDA)", "Số ngày lưu log" chuyển sang i18n vi/en, gợi ý NDA ghi "ở Cài đặt Studio". `StudioAiRoutesDisclosure` bỏ `'Translation'` khỏi `ORDER`, nhãn `Text` = "AI". Kiểm: `AIConfigurationView.test.tsx`, test StudioSettings, typecheck, i18n:check (Main giao 2026-12-11) | AIU-05 |
| AIU-11 | BE + FE + DB | Q8: công tắc AI theo từng Series do Producer bật/tắt. Cột mới trên `series` (migration), command Producer, `CopilotGate` từ chối `AI_DISABLED` khi Series tắt (áp cho cả viết lẫn dịch). FE: công tắc ở Cài đặt Series | AIU-09 |
| AIU-12 | DB | Q5: migration xoá dòng `ai_routes` capability `Translation`, cột `workspace_ai_configs.monthly_translation_*`, bảng `translation_usage_entries`; bỏ giá trị enum `AiCapability.Translation` và các `QuotaResourceType` dịch sau khi xoá. **Báo Kiên một câu trước khi chạy vào DB dùng chung** | AIU-09 |
| AIU-13 | BE | Q9: kỳ tháng của mọi đồng hồ AI tính theo giờ VN (UTC+7) | AIU-09 |

Thứ tự: AIU-01 → 02 → 03 (BE một nhánh) song song với AIU-05/06/07 sau khi chốt DTO; AIU-04 chỉ chạy khi được duyệt; AIU-08 trước merge. AIU-05..07 đơn giản, giao agy theo `scripts/agy/Start-AgyTask.ps1`; AIU-01..03 Claude làm.

---

## 5. Rủi ro

| Rủi ro | Giảm |
|---|---|
| Deploy đang đặt tuyến Dịch khác API tuyến Chữ → sau gộp dịch đổi API | AIU-04 ghi audit; kiểm DB deploy trước merge |
| Dịch ăn token kho chung, Writer hết token giữa tháng | Q2: có thể giữ giới hạn token riêng cho tác vụ dịch như "trần tác vụ" (không phải loại AI riêng) |
| Ước token giữ chỗ dịch hiện tính theo provider (`ReserveUnits`), khác ước của AI service | Dùng chung một hàm ước; trả thừa khi quyết toán |
| Báo cáo tháng hiện tại lẫn số cũ (dịch tháng này trước gộp nằm ở `translation_usage_entries`) | Báo cáo tháng gộp đọc thêm sổ dịch cho các dòng trước ngày gộp, hoặc chấp nhận lệch 1 tháng (Q5) |

---

## 6. Quyết định (Kiên chốt 2026-12-11)

| # | Câu hỏi | Chốt |
|---|---|---|
| Q1 | Tuyến Dịch cũ, hạn mức dịch cũ | **Làm logic mới, không quan tâm logic cũ.** Không migration dữ liệu, không chép tuyến, không đọc sổ dịch cũ. AIU-04 bỏ |
| Q2 | Dịch dùng hạn mức nào | **Kho token chung** và cùng giới hạn lượt gọi. Bỏ hạn mức token/ký tự dịch riêng |
| Q3 | Đường gọi model của dịch | **Chuyển vào AI service `PanelForge.AI` ngay đợt này** (AIU-09 thành bắt buộc). Bỏ `StructuredTranslationProviders` |
| Q4 | AI sinh ảnh | **Ngoài phạm vi.** Không đụng tuyến Ảnh |
| Q5 | Báo cáo tháng chuyển tiếp | Theo Q1: chỉ đọc `ai_usage_records` |
| Q6 | Cài đặt Series "Thủ công / AI" cho dịch | **Xoá cài đặt này.** Gợi ý AI luôn có sẵn ở bàn dịch, Letterer chỉ cần bấm nút dịch. Chỉ chặn khi Admin tắt AI hoặc chưa đặt tuyến, hoặc hết token |

## 7. Changelog

| Ngày | Việc |
|---|---|
| 2026-12-11 | Làm tiếp sau khi tạm dừng (phiên aiu, worktree `panelforge-agent-aiu`, chưa merge). BE `feature/aiu-be` `9869692a`: AIU-12 bỏ `AiCapability.Translation`, `QuotaResourceType` dịch, cột `monthly_translation_*`, sổ `TranslationUsageEntry`; migration `20261211060340_RemoveTranslationRouteAndQuota` (xoá dòng tuyến Translation và yêu cầu tăng hạn mức dịch, đổi `ai_usage_records.capability` Translation → Text, bỏ bảng `translation_usage_ledger` và 2 cột; **chỉ tạo, chưa chạy vào DB nào**). AIU-13 `AiMonth` (UTC+7) cho đặt lại tháng, `IsCountedThisMonth`, ngày đặt lại ở màn Tài nguyên, kỳ mặc định báo cáo AI/ảnh/chi tiết user. System Health hết đếm tuyến Translation là "thiếu". Test lọc AI/quota/dịch/Admin/Series 850/855, 5 lỗi có sẵn. FE `feature/aiu-fe` `76144db2`: `aiEnabled` ở `SeriesDto`/`UpdateSeriesRequest`; câu `AI_DISABLED` vi/en ở bàn dịch và trợ lý AI bàn viết. Spec Q51(5) sửa, thêm Q60; plan 24 §7 sửa; `28_AI_UNIFIED_PLAN.md` ghi là phụ lục. Công tắc Producer: modal Sửa Series (`SeriesModals.tsx`, chỉ Producer thấy), FE `8c035592`, test modal + StudioOverviewView xanh. Còn: chạy 2 migration khi Kiên đồng ý |
| 2026-12-11 | Merge vào `trungkien` (không push). BE merge `feature/aiu-be` (17b3cafa, c1ba706b), build xanh. FE merge `feature/aiu-fe` (agy 91cc28a9 + 3904144f sửa prettier, test nhãn token), merge 5c690580: typecheck, i18n:check xanh, vitest admin/letterer/StudioSettings/StudioOverview/TopUp 154/154. Lỗi có sẵn không do đợt này: `ResourcesView.test.tsx` (6 test hỏng cả trên trungkien), BE `UnpublishedTranslationEdition_...`. Còn lại: AIU-05b, 11, 12, 13, sửa spec Q51(5) + plan 24 §7, TASK-81 |
| 2026-12-11 | Kiên chốt thêm (qua phiên ai-merge-audit): Q4 một công tắc AI chung; Q5 cho phép bỏ dữ liệu dịch cũ bằng migration (AIU-12, báo trước khi chạy); Q6 gỡ `letterer.translate` (đã làm trong `17b3cafa`); Q7 hạn mức chỉ còn "AI"; Q8 Producer bật/tắt AI cho từng Series (AIU-11, thay việc chỉ xoá cài đặt dịch ở AIU-10); Q9 kỳ tháng theo giờ VN (AIU-13). Mức 3: token gói dùng cho cả dịch, bỏ Q51(5) — cần sửa spec Q51(5) và plan 24 §7. Main giao AIU-05b |
| 2026-12-11 | BE xong AIU-01..03, 09, 10 trên `feature/aiu-be` (`17b3cafa`, `c1ba706b`): dịch/SFX là tác vụ `translation.batch`/`translation.sfx` của `PanelForge.AI`, đi qua `CopilotGate` (E1–E3 hết). Test lọc AI/quota/dịch 613/614; lỗi còn lại `UnpublishedTranslationEdition_...` hỏng ở `CreateTopup`, nghi có sẵn. FE AIU-05..07 đang giao agy. Chưa merge |
| 2026-12-11 | Kiên chốt Q1–Q6 (§6): logic mới không giữ dữ liệu cũ, kho token chung, dịch vào AI service ngay, ảnh ngoài phạm vi, xoá cài đặt dịch theo Series. Thêm đợt AIU-10 |
| 2026-12-11 | Lập plan sau khi đọc mã BE/FE: AI chữ và AI dịch tách ở tuyến, công tắc, đường gọi model, hạn mức, sổ, nhãn. Đề xuất 9 đợt AIU-01..09, Q1–Q6 chờ chốt |
