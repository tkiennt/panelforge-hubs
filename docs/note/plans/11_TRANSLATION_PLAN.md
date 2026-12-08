# Dịch và phát hành ấn bản ngôn ngữ (TRN)

## Quy tắc hiện hành

- Producer có thể mở ấn bản và phân công từ đầu. Letterer được giao chỉ bắt đầu từng trang khi Editor đã duyệt Pencil và Letterer Original đã nộp trang. Không chờ Editor duyệt trang Original. Dữ liệu đã duyệt/phát hành trước TaskGrid V3 giữ đường tương thích hiện có.
- Mỗi ngôn ngữ có lớp bóng riêng. Người dịch có thể dùng bóng gốc làm nền hoặc tạo bóng mới. Duyệt trang gắn với nội dung lớp dịch. Thay đổi nguồn thông thường chỉ cảnh báo; sửa chính bản dịch đã duyệt đưa phiên bản mới trở lại luồng duyệt.
- Mỗi bóng dịch có cách xử lý: chờ dịch, đã dịch, giữ nguyên gốc hoặc không cần dịch. Hai lựa chọn cuối yêu cầu lý do. Bóng không cần dịch không xuất hiện trong ảnh đọc hoặc xuất file. Event cũ được suy ra là đã dịch khi có chữ, chờ dịch khi chưa có chữ.
- Ngôn ngữ nội dung là `vi`, `en`, `ja` (Q49, TASK-56). Gốc luôn là `vi`; `en`, `ja` là ngôn ngữ dịch. Producer mở nhiều ngôn ngữ của một chương trong một lần qua `POST /api/chapters/{chapterId}/editions/open` với `{ editions: [{ languageCode, assigneeUserId, dueDate }] }`. Tất cả hoặc không: ngôn ngữ lỗi trả trong `errors[]` (`400` khi có lỗi dữ liệu, `409` khi chỉ có xung đột trạng thái). Một người có thể nhận nhiều ngôn ngữ, mỗi ngôn ngữ một ấn bản và một thông báo. `POST /editions/{lang}/open` giữ nguyên cho một ngôn ngữ.
- Bỏ một ngôn ngữ khỏi `release_languages` khi ấn bản ngôn ngữ đó đã mở hoặc đã phát hành trả `409`. Ấn bản `ja` cũ mà migration `DropJapaneseReleaseLanguage` đã ẩn chỉ hiện lại ở danh sách Publisher khi Producer chọn `ja` lần nữa.
- Editor duyệt từng trang dịch. Producer nghiệm thu khi đủ trang được duyệt và chương Original đã `ChapterApproved`. Bàn giao, trả lại, đặt giá VNĐ và phát hành theo ấn bản là luồng đích. Publisher có quyền ở Studio được cấp quyền.

## Thay đổi đích theo Q50 (plan 24 `AIP`, TASK-61)

Kiên chốt 2026-12-08. Làm ở AIP-05 (BE) và AIP-07/08 (FE). Tới khi xong, các mục TRN-B/C/D bên dưới vẫn mô tả mã hiện tại; chỗ bị thay có ghi "→ Q50".

**Đã làm 2026-12-08** (merge cục bộ `trungkien`, chưa push): BE AIP-05 `3b323048` (dịch đọc tuyến `Translation`, gỡ Azure, `Machine` đọc như `Ai`), FE AIP-07/08 `f72a3f0f` (bỏ màn nhà cung cấp dịch của Admin; panel dịch Series còn chiến lược `Manual`/`Ai`, dùng Bible, ép vừa bóng; bỏ nút thử provider ở Producer). Các dòng "→ Q50" bên dưới là trạng thái hiện tại của mã.

- **Bỏ Azure.** Dịch chỉ chạy qua API chữ Gemini hoặc OpenAI. Gỡ `AzureTranslationProvider` và cấu hình `TranslationProviders__*` ở máy chủ. Key chỉ khai báo ở bảng API của Admin (`ai_provider_credentials`).
- **Tuyến Dịch thay cấu hình provider của Series.** Admin đặt một API chính và tối đa một API dự phòng ở tuyến `Translation`. Orchestrator đọc tuyến, không đọc `PrimaryProvider`, `FallbackProvider`, `AutoFallback`, `TimeoutSeconds`, `Retries` của Series nữa.
- **Producer còn 3 ô:** chiến lược (*Thủ công* / *AI*), dùng Bible, ép vừa bóng. Series đang `Machine` đọc như `Ai`.
- **Chuyển dự phòng** theo plan 24 §4: timeout, 408, 429, 5xx, circuit mở, 401/403. Không chuyển khi lỗi nội dung hoặc Studio hết quota. Cặp ngôn ngữ không hỗ trợ vẫn bị bỏ qua trước khi giữ quota (Q49).
- **Đơn vị đo:** chỉ còn `TranslationTokens`. `TranslationCharacters` thôi cấp mới, dòng sổ cũ giữ để đọc. OpenAI dùng token, đóng phần "đơn vị đo OpenAI chờ TASK-10.4".
- **Gỡ API:** `GET|PUT /api/admin/translation-providers` và `.../test` thay bằng `ai-routes` và thử key ở bảng API. `translation-config/test` của Producer bỏ trường `provider`, thử API đang ở tuyến.
- **Đo DB dev 2026-12-08:** 1 Series có cấu hình dịch (`Machine`, chính OpenAI, không dự phòng); 0 dòng sổ Azure; 27 dòng sổ OpenAI theo token; `translation_provider_flags` trống.

## Thứ tự triển khai

| Phạm vi | Backlog | Điều kiện nghiệm thu |
|---|---|---|
| Quota, sổ sử dụng và cấu hình Series | TASK-10.3 | Dùng Resource Governance hiện có; kiểm thử quota theo tháng lịch, giảm hạn mức và giữ chỗ đồng thời. Không lưu thoại trong log. |
| Provider và fallback | TASK-10.4 | ~~Azure dùng ký tự,~~ Gemini dùng token, model và cách đo OpenAI cần chốt riêng. LibreTranslate đã loại khỏi phạm vi. → Q50: bỏ Azure, OpenAI dùng token, provider và dự phòng theo tuyến Dịch (TASK-61). |
| API gợi ý và quản trị | TASK-10.5 | Chỉ Letterer được giao gọi dịch. Gợi ý chỉ ghi vào lớp dịch khi Letterer chấp nhận. Producer chỉ dùng mẫu thử giới hạn; Admin cấu hình provider/quota. |
| Duyệt cuốn chiếu và UI | TASK-10.6–10.10, TASK-16.8.1 | Giữ Bàn Letterer đã gộp Đặt chữ/Dịch. Hiện các ấn bản đã mở, khóa sửa theo từng trang. Editor duyệt trong E12. |
| Bàn giao, phát hành và QA | TASK-10.11–10.14, TASK-16.9 | Bảo vệ đúng ấn bản và phiên bản, mức giá/xem thử theo ngôn ngữ; kiểm thử lỗi provider, retry, quota, quyền và hồi quy Reader. |

Chi tiết nghiệp vụ: [Target Workflow](../../audit/workflow-2026-12/TARGET_WORKFLOW.md) và [nhật ký Master Spec](../../V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md).

## Hợp đồng backend TRN-B

- Admin dùng `PUT /api/admin/workspaces/{id}/resources` với `monthlyTranslationCharacterQuota` và `monthlyTranslationTokenQuota`. Bỏ trống giữ nguyên; chưa từng cấp thì chặn giữ chỗ; cấp 0 là không giới hạn theo quy ước API tài nguyên. `GET /api/admin/resources` trả `translationCharacters`, `translationTokens` và `translationNextResetAt` theo giờ Việt Nam. Mỗi meter có số đã dùng, số đang giữ, hạn mức, số còn lại và cờ hết hạn mức.
- API tài nguyên và chi tiết Studio trả thêm `translationProviderUsage` theo cặp nhà cung cấp và đơn vị, gồm số đã dùng và số đang giữ trong kỳ hiện tại. Admin xem mức dùng từng nhà cung cấp tại **Tài nguyên → Chi tiết Studio → Quota dịch**. Hạn mức và số dư hiển thị một lần cho mỗi đơn vị dùng chung của Studio. Azure dùng ký tự, Gemini dùng token. Với OpenAI, giao diện lấy đơn vị từ các dòng sử dụng đã ghi nhận, hoặc hiện chưa xác định nếu sổ chưa có dòng OpenAI.
- Producer đọc/ghi `GET|PUT /api/series/{seriesId}/translation-config`. PUT gửi `{ settings, expectedVersion }`. Dùng version từ GET, hoặc `null` nếu Series chưa có cấu hình. Phiên bản cũ nhận 409. Danh sách ngôn ngữ lấy từ Series, không lưu hai lần.
- Caller phía provider phải giữ chỗ trước khi gọi, với một `requestId` ổn định cho yêu cầu logic và số `attempt` tăng dần khi thử provider khác. Chỉ gọi bên ngoài sau khi giao dịch giữ chỗ đã commit và trả `Acquired`. Giữ đủ cận trên của meter; quyết toán không được vượt số đã giữ. Thành công tính một lần; lỗi hoặc chỉ trả văn bản nguồn ghi kết quả mà không trừ quota. Giữ chỗ tự hết hiệu lực theo lease. Tháng của lượt tính phí là tháng lúc giữ chỗ.
- `translation_usage_ledger` lưu từng lần gọi theo thứ tự, provider, ký tự, token, độ trễ và kết quả. Đọc chuỗi lần gọi theo `requestId` và `attempt`. Sổ lưu số liệu vận hành. Đấu luồng gợi ý vào bàn dịch thuộc TASK-10.5.

## Provider và điều phối TRN-C

- `TranslationOrchestrator.TranslateAsync` đọc cấu hình Series. Mỗi batch nhận tối đa 25 bóng và 5.000 đơn vị UTF-16 nguồn, với ngôn ngữ thuộc `ContentLanguages`. Azure trả theo thứ tự yêu cầu. Gemini và OpenAI trả JSON chứa `elementId`. Orchestrator đối chiếu đủ từng ID và trả theo thứ tự đầu vào. Lô sai ID, có dòng rỗng hoặc chỉ trả nguyên văn toàn bộ bị loại trước khi trả gợi ý. Provider báo không dịch được cặp ngôn ngữ (`IsLanguagePairUnsupported`) bị bỏ qua trước khi giữ quota; không provider nào dịch được cặp đó thì trả `TRANSLATION_LANGUAGE_PAIR_UNSUPPORTED` và không tính quota. Đơn vị đo OpenAI vẫn chờ TASK-10.4. → Q50: đọc tuyến Dịch thay cấu hình Series, bỏ Azure, OpenAI đo bằng token.
- Mỗi lần gọi giữ chỗ trước. Nếu provider tắt, chưa cấu hình hoặc hết quota, chuyển sang provider dự phòng khi Series bật fallback. HTTP 429 chuyển thẳng sang fallback. Timeout, lỗi kết nối hoặc 5xx thử lại trong giới hạn của Series. Khi đã quyết toán thành công, yêu cầu cùng `requestId` gặp xung đột và bảo toàn mức đã tính. Nếu không có lần gọi nào vì mọi provider khả dụng đều hết quota, trả `QUOTA_EXCEEDED`.
- Cấu hình qua nguồn secrets/cấu hình của API. Dùng `TranslationProviders__Azure__Enabled`, `__ApiKey` và `__Region` với Azure theo vùng. Gemini dùng `TranslationProviders__Gemini__Enabled`, `__ApiKey` và `__Model`. OpenAI dùng `TranslationProviders__OpenAI__Enabled`, `__ApiKey`, `__Model` và `__Meter` (`TranslationTokens` hoặc `TranslationCharacters`). Chọn model hỗ trợ JSON Schema. OpenAI yêu cầu khai báo cả model và meter trước khi gọi. Mọi provider mặc định tắt. → Q50: bỏ cấu hình máy chủ và Azure, key chỉ ở bảng API. **User chốt 2026-12-04:** máy chủ chưa khai báo `ApiKey` cho Gemini/OpenAI thì dùng API cùng loại đang bật ở Admin "Cấu hình AI" (`ai_provider_credentials`; API mặc định trước, rồi API sửa gần nhất), lấy model văn bản của API đó và meter `TranslationTokens`. Key máy chủ luôn được ưu tiên; Admin vẫn tắt riêng được ở trang nhà cung cấp dịch. BE `9924ae9f`. **User chốt 2026-12-04:** quota dịch của Studio để trống (`null`) hoặc 0 = không giới hạn; chỉ số dương mới chặn. Màn Producer/Admin hiện "Không giới hạn" thay vì "Chưa cấp". BE `6b68d821`, FE `8ca8ce66`. [Azure Translator](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/reference/v3/translate) · [Gemini generateContent](https://ai.google.dev/api/generate-content) · [OpenAI Chat Completions](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)
- Meter ký tự đếm Unicode scalar của thoại nguồn. Meter token giữ chỗ theo kích thước payload, biên giao thức và trần output. Quyết toán dùng tổng token provider báo và chỉ trả bản dịch nếu số token nằm trong lượt giữ chỗ. Kiểm tra sức khỏe gọi một câu mẫu cố định, ghi provider, trạng thái và độ trễ riêng, không trừ quota Studio.


## API Bàn Letterer TRN-D

- `POST /api/chapters/{chapterId}/editions/{lang}/auto-translate` nhận `{ "pageId": "<id>", "requestId": "<uuid>", "elementIds": ["<bóng gốc>"] }`. Bỏ `elementIds` để lấy bóng gốc có chữ của một trang, trong giới hạn batch. Giữ `requestId` khi thử lại cùng yêu cầu. Server đọc nguồn từ trang và chọn provider/fallback theo cấu hình Series.
- Trả `{ "provider": "Gemini", "isFallbackUsed": true, "elements": [{ "elementId": "<bóng gốc>", "text": "Hello.", "sourceText": "Xin chào.", "acceptanceToken": "<mã>" }] }`. Tạo gợi ý chỉ ghi số liệu quota theo từng lần gọi. Chữ dịch chỉ được ghi sau thao tác chấp nhận.
- Chấp nhận qua `PUT /api/pages/{pageId}/translations/{lang}/elements/{elementId}` với các trường bóng hiện hành, `expectedVersion` và `acceptanceToken`. Dùng ID bóng dịch nếu đã có, hoặc ID bóng gốc cho bóng dịch chưa tạo. Letterer có thể chỉnh `text` trước khi lưu. Event ghi provider, fallback và cờ người dịch đã sửa chữ. Mã chấp nhận được bảo vệ trong 30 phút và gắn với người gọi, ấn bản, trang, bóng nguồn và phiên bản bóng đích.
- Hai thao tác đều kiểm tra Letterer được giao trang, cổng Pencil/Original Letter và khóa nộp trang. Sai quyền trả 403. Nguồn hoặc phiên bản đổi, mã hết hạn hay mã sai trả 409. Hết quota trả 429 với `QUOTA_EXCEEDED`. Provider lỗi hoặc trả kết quả sai trả 503.
- Route gợi ý một bóng cũ chạy qua cùng bộ điều phối và quota. Route dịch máy cũ `POST /api/translations/translate` vẫn trả 503. Bàn Letterer gửi gợi ý từ nút trên từng bóng qua API batch.

## Quota và quản trị provider

- `GET /api/workspaces/{id}/usage` cho Producer trả `translationCharacters`, `translationTokens`, `translationNextResetAt` và `translationProviderUsage` từ cùng sổ với Admin. Cấp hạn mức vẫn qua `PUT /api/admin/workspaces/{id}/resources`.
- `GET /api/admin/translation-providers` trả `provider`, `enabled`, `secretConfigured`, `available`, `meter`. `PUT /api/admin/translation-providers/{provider}` nhận `{ "enabled": true }`. Thuộc tính bật/tắt đã lưu ghi đè mặc định của máy chủ. Khóa API, model và cấu hình OpenAI khai báo ở máy chủ, hoặc lấy từ API của "Cấu hình AI" như trên. → Q50: thay bằng tuyến `Translation` ở `ai-routes`.
- `POST /api/admin/translation-providers/{provider}/test` và `POST /api/series/{seriesId}/translation-config/test` dùng câu mẫu cố định. Producer gửi `{ "provider": "Gemini" }` (→ Q50: bỏ trường này, thử API đang ở tuyến) và chỉ kiểm tra nhà cung cấp đang khả dụng. API kiểm tra có giới hạn tần suất và trả trạng thái, độ trễ. Quota dịch Studio dùng cho các yêu cầu dịch nội dung.
- `GET/PUT /api/series/{seriesId}/translation-config` trả `availableProviders` để màn Producer chỉ đưa ra lựa chọn đang khả dụng.
