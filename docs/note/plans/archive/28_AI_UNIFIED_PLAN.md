# 28 · GỘP "AI CHỮ" VÀ "AI DỊCH" THÀNH MỘT KHÁI NIỆM "AI" (`AIU`)

> **Đã lưu trữ 2026-12-25.** Phụ lục đo hiện trạng của 28_AI_UNIFY_PLAN. AI chữ và AI dịch đã gộp.

> **Bản phụ, không cập nhật nữa (2026-12-11).** Bản chính là [28_AI_UNIFY_PLAN.md](28_AI_UNIFY_PLAN.md): quyết định Q1–Q9, các đợt AIU-01..13 và changelog ghi ở đó. File này giữ làm phụ lục đo hiện trạng (bảng tách đôi §2, lỗi E1–E7 §3, ba mức gộp §4). Kiên đã chọn **Mức 3** (spec Q60); câu hỏi §5 ở đây đã được trả lời ở bản chính §6.
> **Trạng thái gốc:** Đề xuất, chờ Kiên chốt §5. Chưa sửa code.
> **Liên quan:** spec Q50 (tuyến AI), Q51(5) (token gói chỉ cho AI chữ), plan 11 (`TRN`), plan 24 (`AIP`).
> **Lập:** 2026-12-11, đọc mã BE/FE trên nhánh `trungkien`.

---

## 1. Hiện trạng

Hệ thống đang có **ba tuyến AI** (`AiCapability`): `Text` (nhãn "Chữ"), `Image` ("Ảnh") và `Translation` ("Dịch").

- **"AI chữ" không chỉ phục vụ Letterer.** Tuyến `Text` chạy mọi việc AI về chữ: viết lại thoại (`writer.rewrite`), viết dòng tiếp, sinh kịch bản, storyboard, kiểm tra nhất quán, gợi ý metadata, nháp Bible, và rút gọn bóng thoại của Letterer (`letterer.shorten`). Các việc này đi qua dịch vụ `PanelForge.AI`.
- **"AI dịch" là một hệ chạy riêng.** Dịch ấn bản (`AutoTranslate`) và gợi ý SFX (`SuggestSfx`) dùng tuyến `Translation`. BE gọi thẳng Gemini/OpenAI qua `ITranslationProvider` và không đi qua `PanelForge.AI`. Dịch có sổ dùng riêng (`translation_usage_entries`), hạn mức riêng (`monthly_translation_*`) và kỳ tháng riêng.
- Cả hai tuyến đều chỉ nhận API Gemini/OpenAI (`AiRoutes.Supports`) và đều dùng `TextModel` của API. Về kỹ thuật, một API dùng được cho tuyến này thì cũng dùng được cho tuyến kia.

Vì vậy, gộp "AI chữ" và "AI dịch" có nghĩa là **gộp tuyến `Text` với tuyến `Translation`**. Tuyến `Image` vẫn tách riêng; trên `trungkien`, sinh ảnh đã bị gỡ lối vào và chuyển sang nhánh `feature/ai-image`.

---

## 2. (a) Bảng các điểm đang tách đôi

Đường dẫn BE tính từ `PanelForge_FA26SE251/src/`, đường dẫn FE tính từ `panelforge-fe/src/`.

### 2.1. BE: Domain và DB

| # | Tầng | Vị trí | Tách đôi ra sao |
|---|---|---|---|
| B1 | Enum, DB | `PanelForge.Domain/Enums/AiCapability.cs:6-8` | `Text = 1`, `Image = 2`, `Translation = 3`. Giá trị được lưu ở `ai_routes.capability`, `ai_usage_records.capability` và `audit_logs.entity_id` (`AI_ROUTE_CHANGED`) |
| B2 | DB | `PanelForge.Domain/Entities/Ai/AiRoute.cs:7-11` | Mỗi capability có một dòng ở `ai_routes`: API chính và dự phòng riêng, công tắc `is_enabled` riêng |
| B3 | Enum, DB | `PanelForge.Domain/Enums/QuotaResourceType.cs:14-15` | `TranslationCharacters = 5` và `TranslationTokens = 6` đứng tách khỏi `AiTokens = 2` và `AiRequests = 4` |
| B4 | DB | `PanelForge.Domain/Entities/Workspaces/WorkspaceAiConfig.cs:35-47` | Hai cột `monthly_translation_character_quota` và `monthly_translation_token_quota`, tách khỏi `monthly_token_quota` và kho token chung (D12) |
| B5 | DB | `PanelForge.Domain/Entities/Workspaces/TranslationUsageEntry.cs:9-30` | Bảng `translation_usage_entries` là sổ dùng riêng của dịch (giữ chỗ theo `requestId` và `attempt`). AI chữ ghi vào `ai_usage_records` |
| B6 | Domain | `TranslationUsageEntry.cs:61-71` (`TranslationPeriod`) | Kỳ tháng của dịch theo giờ VN (UTC+7). Token AI chữ lại reset theo tháng UTC (`WorkspaceAiConfig.IsCountedThisMonth`, dòng 218-222) |
| B7 | Enum, DB | `PanelForge.Domain/Entities/Content/TranslationSettings.cs:4-5` | `TranslationProvider { Gemini, OpenAI }` lặp lại `AiProviderCredential.ProviderType`. `TranslationStrategy { Manual, Ai }` lưu trên Series |
| B8 | Enum, DB | `PanelForge.Domain/Enums/AiAgentType.cs` (`Letterer = 7`), `AiWorkflowType` (`Letterer = 5`) | Có loại agent và workflow riêng cho Letterer. Workflow `Letterer` đã thay bằng Copilot `letterer.shorten`; enum còn giữ lại để đọc run cũ (`AiWorkflowPolicy.cs:82-87`) |

### 2.2. BE: Application và API

| # | Tầng | Vị trí | Tách đôi ra sao |
|---|---|---|---|
| B9 | API | `PanelForge.Application/Features/AiConfig/Common/AiRoutes.cs:44-49` | Câu tắt có ba nhánh: "Admin đã tắt sinh ảnh AI." / "Admin đã tắt dịch AI." / "Admin đã tắt AI chữ." |
| B10 | API | `AiRoutes.cs:135-139` (`Describe`) | Tên tuyến cứng "Chữ" / "Ảnh" / "Dịch" trong câu lỗi khi không cho tắt hoặc xoá API |
| B11 | API | `AiConfig/Commands/UpdateAiRoute/UpdateAiRouteCommand.cs:36-40` | Câu lỗi riêng cho tuyến Dịch: "tuyến Dịch chỉ nhận Gemini hoặc OpenAI" |
| B12 | API | `AiConfig/Queries/GetAiRoutes/GetAiRoutesQuery.cs:33-44` | Số lần dùng dự phòng trong 24 giờ: tuyến Dịch đọc `TranslationUsageEntries`, hai tuyến kia đọc `AiUsageRecords` |
| B13 | API | `PanelForge.API/Controllers/AdminController.cs:512-545` | `GET/PUT /api/admin/ai-routes/{capability}` nhận cả ba capability; tài liệu ghi "ba tuyến" |
| B14 | API | `Features/Translation/TranslationOrchestrator.cs:117,147,155,180` | Dịch resolve tuyến `Translation`, giữ chỗ theo meter `TranslationTokens`, báo lỗi "hết hạn mức dịch", và cảnh báo key hỏng theo `AiCapability.Translation` |
| B15 | API | `Features/Quotas/Common/TranslationUsageLedger.cs:52-63,122-123` | Hạn mức dịch kiểm riêng; meter hợp lệ chỉ còn `TranslationTokens` |
| B16 | API | `Features/Quotas/Common/WorkspaceQuotas.cs:15-19,44-45` | Admin đặt hạn mức dịch riêng (ký tự và token) |
| B17 | API, DTO | `Features/Workspaces/Queries/GetWorkspaceUsage/GetWorkspaceUsageQuery.cs:32-35,92-110`; `Features/Quotas/Queries/GetAdminResources/GetAdminResourcesQuery.cs:65-96` | DTO mức dùng có bốn trường dịch riêng: `translationCharacters`, `translationTokens`, `translationNextResetAt`, `translationProviderUsage` |
| B18 | API | `Features/Admin/Queries/GetSystemStats/GetSystemStatsQuery.cs:58-83` | Thống kê hệ thống tách riêng lần dịch lỗi, ký tự dịch và token dịch |
| B19 | API | `Features/AiUsage/Queries/GetAiUsageReport/GetAiUsageReportQuery.cs:38` | Báo cáo dùng AI chỉ đọc `ai_usage_records` (tuyến Text), nên không có lượt dịch |
| B20 | Infra | `PanelForge.Infrastructure/ExternalServices/Translation/StructuredTranslationProviders.cs`; `DependencyInjection.cs:106-107` | Dịch gọi thẳng Gemini/OpenAI từ BE. AI chữ gọi qua dịch vụ `PanelForge.AI` |

### 2.3. Dịch vụ PanelForge.AI và hợp đồng

| # | Tầng | Vị trí | Tách đôi ra sao |
|---|---|---|---|
| B21 | API, prompt | `PanelForge.AI.Contracts/Copilot.cs:9-10,17-19,212-218`; `PanelForge.AI/Program.cs:93-95`; `PanelForge.AI/Agents/CopilotAgent.cs:20`; `Prompts/copilot_letterer_translate.md` | Có task `letterer.translate` (dịch một bóng qua tuyến Text) kèm prompt và luật kiểm tra riêng. BE không gọi task này: `RunCopilotCommand.cs:62` chỉ nhận `writer.rewrite` và `letterer.shorten` |
| B22 | API, prompt | `Copilot.cs:9`; `Prompts/copilot_letterer_shorten.md`; `RunCopilotCommand.cs:66,204,223` | `letterer.shorten` ghi agent `Letterer` và suggestion kind `Lettering`. Đây là việc của vai Letterer, không phải một loại AI riêng; giữ nguyên |

### 2.4. FE

| # | Tầng | Vị trí | Tách đôi ra sao |
|---|---|---|---|
| F1 | Type | `services/admin.service.ts:211` | `AiCapability = 'Text' \| 'Image' \| 'Translation'` |
| F2 | UI | `roles/admin/views/modules/ai-config/AiRoutesPanel.tsx:16-27` | Màn Tuyến có ba hàng Chữ / Ảnh / Dịch, mỗi hàng chọn API chính và dự phòng riêng |
| F3 | UI | `roles/admin/views/modules/ai-config/AiProvidersPanel.tsx:26-27,321-327` | Danh sách API ghi API đang được tuyến nào dùng |
| F4 | UI | `roles/producer/components/StudioAiRoutesDisclosure.tsx:6` | Producer xem ba tuyến Studio đang dùng |
| F5 | Type, UI | `services/quota.service.ts:68-110,144-145`; `services/workspace.service.ts:62-65` | Type meter và trường hạn mức dịch riêng |
| F6 | UI | `shared/views/studio-overview/StudioUsageChips.tsx:96-162` | Chip "Dịch" riêng, cạnh chip token AI |
| F7 | UI | `roles/producer/components/ProducerTranslationQuota.tsx` (129 dòng) | Khối hạn mức dịch của Producer |
| F8 | UI | `roles/admin/views/components/OperationsInsights.tsx:64-66,212-237` | Admin đặt hạn mức ký tự dịch và token dịch. Chuỗi viết cứng `vi ? … : …`, không qua i18n |
| F9 | UI | `roles/letterer/views/LettererTranslationMode.tsx`, `shared/features/language-edition/TranslationDeskView.tsx` (tuyến Dịch); `shared/features/lettering/LetteringAiShorten.tsx` (tuyến Chữ) | Trên cùng một bàn chữ, nút gợi ý dịch đi tuyến Dịch còn nút rút gọn thoại đi tuyến Chữ. Admin tắt một tuyến thì chỉ một nút ngừng chạy |

### 2.5. Nhãn i18n (vi/en có cùng key)

| # | Vị trí (`locales/vi`) | Nội dung |
|---|---|---|
| L1 | `admin.json:593` | "tuyến Dịch chỉ nhận Gemini hoặc OpenAI" |
| L2 | `admin.json:613-627` | `routes.capability` / `capabilityHint` / `noEligible`: Chữ, Ảnh, Dịch |
| L3 | `admin.json:3-7` | `translationProviders`: "Hạn mức dịch", "Hạn mức ký tự dịch", "Hạn mức token dịch" |
| L4 | `admin.json:914-919` | Meter `TranslationCharacters`, `TranslationTokens` |
| L5 | `admin.json:1071` | "Token trong gói dùng cho AI kịch bản; AI dịch và AI ảnh không tính vào gói" (đúng theo Q51(5)) |
| L6 | `workspace.json:1903,2156-2159` | "Hạn mức dịch Studio"; tuyến Chữ, Ảnh, Dịch |
| L7 | `production.json:11-28` | "Dịch bằng AI", "AI dịch đi qua tuyến Dịch…", "Admin đang tắt dịch AI…", "Admin chưa đặt API cho tuyến Dịch…" |
| L8 | `production.json:4334,4394,4440,4492-4493` | "Chưa lấy được gợi ý dịch AI", "Gợi ý dịch AI", "Dịch AI chưa sẵn sàng: … tuyến Dịch", "API dịch AI đang lỗi" |

### 2.6. Tài liệu

- Spec Q50(1): "đặt tuyến cho ba chức năng Chữ, Ảnh, Dịch". Q50(5): "dịch chỉ chạy qua API chữ Gemini/OpenAI trong tuyến Dịch".
- Spec Q51(5) và plan 24 §7: **token trong gói chỉ dành cho AI kịch bản (AI chữ); AI dịch và AI ảnh không định giá và không gộp vào gói.** Muốn gộp hạn mức thì phải sửa quyết định này.
- Plan 24 các đợt AIP-05, 07, 08 dựng tuyến Dịch như hiện nay.

---

## 3. (b) Lỗi logic AI tìm thấy

| # | Mức | Lỗi | Vị trí | Hậu quả |
|---|---|---|---|---|
| E1 | Cao | Dịch không đi qua giới hạn lượt gọi AI/tháng và lượt/phút (OPS-24). `AutoTranslate` và `SuggestSfx` không gọi `IAiUsageService.TryStartRequestAsync` | `TranslationOrchestrator.cs:109-195` | Q51(5) gọi giới hạn lượt là "chống lạm dụng chung", nhưng dịch không bị chặn. Một Studio có thể gọi dịch không giới hạn số lượt, chỉ còn hạn mức token dịch (mặc định trống, tức không giới hạn) |
| E2 | Trung bình | Lượt dịch không vào `ai_usage_records` | `TranslationOrchestrator.cs`, `GetAiUsageReportQuery.cs:38` | Báo cáo dùng AI và chi phí của Admin thiếu toàn bộ phần dịch. Trang Báo cáo không khớp với số tiền thật trả cho Gemini/OpenAI |
| E3 | Trung bình | Admin vẫn đặt được hạn mức ký tự dịch nhưng hạn mức này không bao giờ chặn: ledger chỉ nhận meter `TranslationTokens` | `TranslationUsageLedger.cs:122-123`; `WorkspaceQuotas.cs:44-45`; FE `OperationsInsights.tsx:212-237`; chip `StudioUsageChips.tsx:119` | Admin đặt hạn mức ký tự tưởng là đã chặn nhưng thực tế không có tác dụng. Màn hình hiện một đồng hồ luôn ở 0 |
| E4 | Thấp | Hai mốc reset tháng lệch 7 giờ: dịch reset theo giờ VN, token AI reset theo tháng UTC | `TranslationPeriod` (`TranslationUsageEntry.cs:61-71`) và `WorkspaceAiConfig.IsCountedThisMonth` | Từ 00:00 đến 07:00 (giờ VN) ngày 1, hai đồng hồ trên cùng một màn hình đang ở hai kỳ khác nhau |
| E5 | Thấp | Đường `letterer.translate` không còn dùng: prompt, luật kiểm tra và validation vẫn còn trong `PanelForge.AI`, nhưng BE từ chối task này | B21 | Người đọc mã tưởng có hai đường dịch; sửa luật dịch dễ sửa nhầm chỗ |
| E6 | Thấp | Chuỗi giao diện viết cứng, không qua i18n | `OperationsInsights.tsx:64-66,230-237` | Vi phạm i18n parity; `i18n:check` không bắt được |
| E7 | Thấp | Nhánh `_ =>` của `DisabledMessage` và `Describe` dùng làm giá trị mặc định cho "AI chữ" và "Dịch" | `AiRoutes.cs:44-49,135-139` | Thêm capability mới thì câu lỗi sẽ sai mà không ai biết. Gộp xong cần viết lại hai hàm này |

Không thấy lỗi ở quy tắc chuyển sang dự phòng, giữ chỗ token theo `requestId`/`attempt` hay chặn quyền theo vai.

---

## 4. (c) Phương án gộp

Có ba mức. Mức sau gồm cả mức trước.

### Mức 1: chỉ đổi nhãn (không đổi dữ liệu, không cần migration)

- Màn của Producer và contributor nói "AI" thay cho "AI dịch" / "dịch AI" / "tuyến Dịch". Ví dụ: "Admin đang tắt AI. Bạn vẫn dịch tay được.", "Gợi ý của AI", "AI chưa sẵn sàng: Admin chưa đặt API." Riêng lựa chọn chiến lược "Dịch bằng AI" giữ nguyên, vì đó là cách dịch chứ không phải tên loại AI.
- Màn Admin vẫn có hai hàng tuyến, vì dữ liệu còn hai dòng. Nhãn đổi thành "AI" và "AI · dịch ấn bản" (hoặc tương tự) để thấy đây là cùng một khái niệm.
- Câu lỗi BE ở B9, B10, B11 đổi chữ theo (chỉ đổi chuỗi trả về, không đổi mã lỗi).
- Nhược điểm: Admin vẫn phải đặt hai tuyến; tắt "AI" vẫn chỉ tắt một nửa. Mức này chỉ đổi cách gọi.

### Mức 2: một tuyến "AI" (đề xuất)

- Dịch và gợi ý SFX resolve tuyến `Text` thay cho `Translation` (`TranslationOrchestrator.cs:117,180`). Cảnh báo key hỏng và số lần dùng dự phòng (`GetAiRoutesQuery`) quy về `Text`.
- `AiCapability.Translation = 3` giữ trong enum, gắn `[Obsolete]`, để vẫn đọc được `ai_usage_records` và `audit_logs` cũ. API `PUT /admin/ai-routes/Translation` trả 400.
- FE: `AiRoutesPanel` và `StudioAiRoutesDisclosure` chỉ còn một hàng "AI" (và "Ảnh" trên nhánh ảnh). Type `AiCapability` bỏ `'Translation'`. Nhãn như Mức 1.
- **Dữ liệu:** dòng `ai_routes` có `capability = 3` không còn được đọc. Có hai cách xử lý: (i) để nguyên, không cần migration; (ii) xoá bằng migration dữ liệu. Nếu tuyến Dịch đang dùng API khác tuyến Chữ thì Admin cần đặt lại tuyến Chữ trước khi bật bản này. Chỉ đọc DB `ai_routes` sau khi Kiên cho phép.
- Hạn mức dịch, sổ `translation_usage_entries` và kỳ VN vẫn giữ như cũ. Mức này không đụng Q51(5).
- Đồng thời gỡ đường chết `letterer.translate` (E5) và sửa E6, E7.

### Mức 3: gộp luôn hạn mức và sổ dùng

- Mỗi lượt dịch gọi `TryStartRequestAsync` (sửa E1), trừ token vào kho token chung (D12) và ghi một dòng `ai_usage_records` (sửa E2).
- Bỏ hạn mức dịch riêng: hai cột `monthly_translation_*` thôi đọc rồi xoá bằng migration; `QuotaResourceType` 5 và 6 gắn `[Obsolete]`; bỏ bốn trường dịch trong DTO mức dùng (B17); bỏ chip "Dịch" và `ProducerTranslationQuota` (F6, F7, F8). E3 mất theo.
- `translation_usage_entries` chỉ còn giữ khoá chống chạy trùng theo `requestId`/`attempt`, không giữ hạn mức nữa. Có thể thay bằng khoá chống trùng của luồng chung.
- Kỳ tháng thống nhất về một mốc (sửa E4).
- **Phải sửa spec Q51(5)** và plan 24 §7: token trong gói sẽ dùng cho cả dịch. Cần migration cho cột hạn mức và đổi hợp đồng API mức dùng (FE và mobile nếu có đọc).

### Không đề xuất

Chuyển dịch sang đi qua dịch vụ `PanelForge.AI` (dùng `letterer.translate`). Việc này đổi lớn mà không thêm giá trị gì cho mục tiêu gộp khái niệm, trong khi luồng dịch hiện có ledger, khoá chống trùng và tách lô đang chạy ổn.

---

## 5. (d) Câu hỏi Kiên cần chốt

| # | Câu hỏi | Đề xuất |
|---|---|---|
| Q1 | Gộp tới mức nào: 1 (nhãn), 2 (một tuyến) hay 3 (một tuyến và một hạn mức)? | Mức 2 ngay; Mức 3 sau khi chốt Q2 |
| Q2 | Có bỏ Q51(5) không, tức token trong gói dùng cho cả dịch, lượt dịch trừ kho token chung? | Có, nếu chọn Mức 3 |
| Q3 | Dịch có tính vào giới hạn lượt gọi AI/tháng và lượt/phút không (E1)? Việc này sửa được độc lập, ngay cả ở Mức 2 | Có |
| Q4 | Một công tắc "AI" của Admin sẽ tắt cả viết, rút gọn thoại lẫn dịch. Được không? | Được |
| Q5 | Dòng `ai_routes` Dịch cũ: để nguyên (không migration) hay xoá bằng migration? | Để nguyên, không đọc |
| Q6 | Gỡ đường `letterer.translate` không còn dùng trong `PanelForge.AI` (prompt và luật)? | Gỡ |
| Q7 | Hạn mức ký tự dịch (E3): gỡ khỏi màn Admin và Producer ngay, kể cả khi chưa gộp hạn mức? | Gỡ ngay (không đổi DB, chỉ thôi hiện và thôi nhận) |
| Q8 | Tên hiển thị: "AI" cho tuyến chung; lựa chọn chiến lược của Series giữ "Dịch bằng AI" / "Dịch tay"? | Đồng ý như vậy |
| Q9 | Kỳ tháng chung theo giờ VN hay theo UTC (E4)? | Giờ VN (Producer và Admin đều ở VN) |

---

## 6. Các đợt (lập sau khi chốt)

| Đợt | Repo | Việc | Cần chốt |
|---|---|---|---|
| AIU-01 | FE, BE chuỗi | Đổi nhãn theo Mức 1; chuyển chuỗi `OperationsInsights` sang i18n (E6). Chạy `typecheck`, `i18n:check` | Q8 |
| AIU-02 | BE | Dịch và SFX dùng tuyến `Text`; `Translation` gắn `[Obsolete]`; PUT tuyến Dịch trả 400; viết lại `DisabledMessage`/`Describe` (E7) | Q1, Q4, Q5 |
| AIU-03 | FE | Màn Tuyến và màn Producer còn một hàng "AI"; type bỏ `'Translation'` | AIU-02 |
| AIU-04 | BE | Dịch gọi `TryStartRequestAsync` (E1) | Q3 |
| AIU-05 | AI | Gỡ `letterer.translate` (E5) | Q6 |
| AIU-06 | BE, FE | Gỡ hạn mức ký tự dịch khỏi màn và lệnh đặt (E3) | Q7 |
| AIU-07 | BE, FE, DB | Mức 3: token kho chung, `ai_usage_records`, bỏ hạn mức dịch, migration | Q2, Q9 |
| AIU-08 | QA | Test module `ai`, `translation`, `quota` theo `run_module_tests.ps1` | sau mỗi đợt |

---

## 7. Changelog

| Ngày | Nội dung |
|---|---|
| 2026-12-11 | Lập plan. Đọc mã BE/FE/AI trên `trungkien`: 22 điểm tách đôi ở BE, 9 ở FE, 8 nhóm nhãn; 7 lỗi (E1–E7); ba mức gộp; Q1–Q9 chờ Kiên chốt. Chưa sửa code |
