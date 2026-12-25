---
id: TASK-61
title: >-
  [AI] AIP. Tinh gọn cấu hình provider AI: một bảng API, tuyến chính + dự phòng
  cho Chữ, Ảnh, Dịch
status: Done
assignee: []
created_date: '2026-12-08T05:41:42Z'
updated_date: '2026-12-25T07:26:39Z'
labels:
  - be
  - fe
  - ai
  - admin
  - plan-24
dependencies: []
documentation:
  - docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md
  - docs/note/plans/11_TRANSLATION_PLAN.md
  - docs/note/plans/10_PLATFORM_OPS_PLAN.md
modified_files:
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/AiImages/Commands/ProcessNextAiImageDraft/ProcessNextAiImageDraftCommand.cs
  - panelforge-fe/src/roles/admin/views/modules/AIConfigurationView.tsx
  - panelforge-fe/src/roles/admin/views/modules/ai-config/AiRoutesPanel.tsx
  - panelforge-fe/src/roles/admin/views/modules/ai-config/AiProvidersPanel.tsx
  - panelforge-fe/src/roles/admin/views/modules/ai-config/StudioAiPanel.tsx
  - >-
    panelforge-fe/src/roles/admin/views/modules/ai-config/AiUsageReportsPanel.tsx
  - >-
    panelforge-fe/src/roles/producer/components/SeriesTranslationSettingsPanel.tsx
  - panelforge-fe/src/roles/producer/components/StudioAiRoutesDisclosure.tsx
  - panelforge-fe/src/services/admin.service.ts
priority: medium
type: enhancement
ordinal: 419000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cấu hình AI đang có hai hệ provider tách rời (bảng API của Admin cho chữ/ảnh; cấu hình máy chủ + cờ + 8 ô mỗi Series cho dịch) và ba kiểu dự phòng khác nhau. Chữ không có dự phòng: API chính hỏng là mọi tính năng AI chữ dừng; không có API thì vẫn gọi Gemini với key rỗng. Producer phải chỉnh provider, timeout, retries cho dịch dù đó là việc vận hành. Màn Cấu hình AI của Admin dài 2.276 dòng.

Kiên yêu cầu 2026-12-08: tinh gọn phần cấu hình provider và AI, đủ dự phòng. Bảng giá gói Studio và gói mua thêm ngoài phạm vi, chỉ ghi định hướng ở plan 24 §7.

Plan: panelforge-hub/docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md (đợt AIP-00..09). Q1–Q9 đã chốt 2026-12-08 (Q7 bỏ Azure), ghi ở spec Q50.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Q1–Q9 của plan 24 §8 được Kiên chốt và ghi vào Nhật ký quyết định của Master Spec
- [x] #2 Admin khai báo mọi API AI ở một bảng duy nhất; không còn key dịch ở cấu hình máy chủ
- [x] #3 Mỗi chức năng Chữ, Ảnh, Dịch có một API chính và tối đa một API dự phòng do Admin đặt
- [x] #4 Lượt gọi chuyển sang dự phòng khi API chính timeout, 408, 429, 5xx, 401/403; không chuyển khi bị chặn an toàn, lỗi nội dung hoặc Studio hết hạn mức
- [x] #5 Một lượt dùng dự phòng chỉ trừ hạn mức một lần theo API đã trả lời
- [x] #6 Chức năng chưa có tuyến trả lỗi AI_NOT_CONFIGURED, không gọi provider với key rỗng
- [x] #7 Azure bị gỡ khỏi luồng dịch; Series đang đặt Dịch máy chạy như Dịch AI qua tuyến Dịch
- [x] #8 Cấu hình dịch của Series chỉ còn chiến lược (Thủ công / AI), dùng Bible và ép vừa bóng
- [x] #9 Màn Cấu hình AI của Admin tách thành API, Tuyến & dự phòng, Báo cáo; chuỗi hiển thị đủ vi/en
- [x] #10 Test BE cho chuyển dự phòng và tính hạn mức, test FE cho màn Tuyến, chạy theo module
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08: Kiên chốt Q1–Q9 của plan 24. Q7 bỏ Azure (khác đề xuất), còn lại theo đề xuất. Đã ghi spec Q50 và gạch Azure ở khối chốt 2026-12-02. Còn của AIP-00: đo DB (Studio chọn API riêng, Series dùng Azure/Machine) và cập nhật plan 11.

2026-12-08 AIP-00 xong. DB dev cục bộ (chỉ đọc): 3 Studio, 2 chọn API chữ riêng cùng một API OpenAI, 1 dựa vào API mặc định nhưng chưa có API mặc định; 0 Studio chọn API ảnh riêng; 1/9 Series có cấu hình dịch (Machine, OpenAI, không dự phòng); sổ dịch 27 dòng OpenAI theo token, 0 Azure. Plan 24 thêm quy tắc điền tuyến cho AIP-01; plan 11 thêm mục Thay đổi đích theo Q50. Chưa đo DB trên máy deploy: đo lại trước khi áp migration AIP-01.

2026-12-08 AIP-01..06 BE đã code, CHƯA commit, tạm dừng theo yêu cầu Kiên. Kiên chốt: làm theo luồng mới, không cần backfill dữ liệu cũ.

Nơi làm: worktree `panelforge-agent-aip/`, nhánh `feature/aip-be` (BE) và `feature/aip-fe` (FE, mới fast-forward lên trungkien 21a11b92, chưa sửa).

Đã xong ở BE (build 0 lỗi):
- Migration `20261208064358_AddAiRoutes`: thêm bảng `ai_routes`; thêm `capability`, `credential_id`, `is_fallback` vào `ai_usage_records`; thêm `credential_id`, `is_fallback` vào sổ dịch. Không xoá cột cũ: 12 cột cũ được bỏ NOT NULL và thêm comment "không còn dùng".
- Tuyến Chữ/Ảnh/Dịch, mỗi tuyến có API chính và API dự phòng. API đang nằm trong tuyến thì không tắt hay xoá được (409).
- AI service: FallbackChatClient chuyển sang dự phòng khi gặp 401/403 và báo cờ PrimaryAuthFailed. Ảnh trả mã PROVIDER_AUTH_FAILED khi gặp 401/403.
- Dịch chỉ dùng Gemini/OpenAI, tính theo token. Đã gỡ Azure. Thêm outcome AuthRejected.
- Thêm mã lỗi 503 AI_NOT_CONFIGURED và AI_PROVIDERS_UNAVAILABLE ở các controller AI.
- Quy tắc 8: `AiAlerts` báo mọi Admin (loại thông báo AiPrimaryKeyRejected), tối đa 1 lần/giờ mỗi API, chống báo lặp qua audit AI_PRIMARY_KEY_REJECTED. Đã gắn vào chữ, ảnh, vision và dịch.
- Hợp đồng API: `GET /api/admin/ai-routes`, `PUT /api/admin/ai-routes/{capability}` với body {primaryCredentialId, fallbackCredentialId, version}. Version cũ trả 409.

Test BE (chạy theo module AI + dịch): 320 pass, 37 fail. Phần lớn fail ở AiImageDraftTests, nghi do seed thiếu tuyến Ảnh. Chưa sửa.

Còn lại:
1. Sửa 37 test BE.
2. FE AIP-07/08: admin.service (getAiRoutes/updateAiRoute, gỡ API mặc định, API theo Studio, API dịch); AIConfigurationView tách thành API, Tuyến & dự phòng, Báo cáo; gỡ AdminTranslationProviders; SeriesTranslationSettingsPanel còn 3 trường; gỡ Azure ở services; chuỗi vi/en; test FE.
3. Commit 2 nhánh và merge local vào trungkien (không push). FE main đang có nhiều file VHC chưa commit trùng file, cần kiểm tra trước khi merge.
4. Cập nhật plan 24, plan 11, CODEBASE_MAP.
5. Dọn worktree: rmdir junction node_modules, .agents, note trước khi `git worktree remove`.

2026-12-08 AIP-01..08 xong, merge cục bộ `trungkien`, CHƯA push.

BE: `3b323048` (AIP-01..06), `faabd83d` sửa test và lỗi thật: ảnh ghim model đã trả lời mà bỏ model dự phòng của API (phá Q3), nay ghim cặp `ImageModel`/`ImageFallbackModel` của API. Merge `c9e96ef4`. Test lọc `Ai|Translation|Application.Admin` (trừ Postgres): 1026/1026 xanh. 3 test Postgres tích hợp lỗi xác thực DB cục bộ (28P01), không do mã.

FE: `f72a3f0f`, `60a4ebc8`, merge `01df16d0`. `AIConfigurationView` còn vỏ 3 tab; thân tách vào `roles/admin/views/modules/ai-config/` (AiProvidersPanel, StudioAiPanel, AiRoutesPanel, AiUsageReportsPanel). Tuyến lưu kèm version, 409 báo và tải lại. Gỡ AdminTranslationProviders, API mặc định, API theo Studio, nút thử provider của Producer, Azure ở services. Panel dịch Series còn Manual/Ai, dùng Bible, ép vừa bóng. Producer thấy khai báo dữ liệu API chính và dự phòng từng tuyến (StudioAiRoutesDisclosure). Câu lỗi AI_NOT_CONFIGURED, AI_PROVIDERS_UNAVAILABLE; chữ phụ "Đã dùng API dự phòng" dưới đề xuất AI (đặt trong AiAssistPanel vì SuggestionCard đang được phiên khác sửa). Typecheck 0 lỗi, i18n parity khớp; test AIConfigurationView (14, gồm 3 test màn Tuyến), admin.service, ai-agents, producer liên quan xanh.

Chưa tick: #4/#5 đã code ở BE và có test cho tuyến Dịch (TranslationOrchestratorTests: chuyển dự phòng, ghi sổ một lần theo API trả lời), nhưng chưa có test riêng cho mã lỗi chuyển dự phòng của tuyến Chữ (FallbackChatClient 429/5xx/401/timeout, không chuyển khi chặn an toàn). #10 thiếu phần test đó.

Lỗi có sẵn trên trungkien, không do AIP: SeriesSettingsView.test ("Ổn"), SeriesOverviewView.test (link Bảng việc), aiComponents.test (Producer view); check-copy báo 4 chuỗi notifications.center.trashError/restoreError.

Còn: test chuyển dự phòng tuyến Chữ (AIP-09); chạy migration AddAiRoutes trên DB deploy (đo lại trước); commit hub (plan 24, plan 11, CODEBASE_MAP/INDEX, run_module_tests.ps1 đổi test path) chờ Kiên đồng ý.

2026-12-08 AIP-09 phần tuyến Chữ: `TextRouteFallbackTests` (BE `4005b6a3`, merge cục bộ `trungkien` `1739bb2c`, chưa push). 21 test: 401/403/408/429/500/503, timeout, mất kết nối, mạch mở thì chuyển dự phòng, chỉ 401/403 bật PrimaryAuthFailed; 400, 404, chặn an toàn không chuyển và trả lỗi gốc; lượt đã chuyển gọi thẳng dự phòng; huỷ lượt không chuyển; không có dự phòng thì lỗi nổi lên; lượt dự phòng ghi sổ một lần theo API trả lời (credential, provider, model, IsFallback, giữ chỗ 4.000 token trả một lần); cả hai API hỏng → AI_PROVIDERS_UNAVAILABLE. Lọc Ai|Translation (trừ Postgres) 1036/1036 xanh. Còn: chạy migration AddAiRoutes trên DB deploy.

2026-12-08 Chỉ còn Gemini + OpenAI (Kiên: Gemini chính, OpenAI phụ). Gỡ Cloudflare (validator, model picker, endpoint GetAiProviderModels, seed ảnh, Account ID). Thêm OpenAiImageGenerator (images/generations, images/edits multipart) để OpenAI làm dự phòng tuyến Ảnh. Sửa dự phòng chậm: API chính có dự phòng không retry, 429 cooldown bỏ qua ngay; dịch lỗi tạm thời sang dự phòng ngay. Sửa ghi sổ IsRouteFallback khi API dự phòng được đẩy lên. BE 6976d5e9, FE 12a2eb69, merge cục bộ trungkien, chưa push. Test lọc 573/573 + 286/286, FE 16/16. Còn: Admin đặt tuyến deploy Gemini chính + OpenAI dự phòng (model ảnh OpenAI vd gpt-image-2), xoá API Cloudflare cũ; mã lỗi moderation của OpenAI chưa đối chiếu thật; chạy migration AddAiRoutes trên DB deploy.

2026-12-08 Admin tắt được sinh ảnh AI (Kiên): ai_routes.is_enabled + PUT /api/admin/ai-routes/{capability}/enabled. Tuyến tắt → 403 AI_DISABLED cho nháp panel, nháp Bible, nháp đang chờ; giữ API đã chọn. SeriesDetailDto.AiImageDisabledByAdmin: khoá công tắc AI ảnh của Series (Producer), AI Studio của Editor về trạng thái tắt, màn Ảnh AI Producer hiện thông báo. BE 64c5b69e (merge 72ab6bc4), FE 85017449 (merge bcb63652), chưa push. Migration AddAiRouteIsEnabled cần chạy trên DB deploy.

2026-12-09 Kiểm tra luồng cấu hình AI (lỗi 503 AI_NOT_CONFIGURED khi gợi ý dịch AI). Nguyên nhân: AddAiRoutes không điền ai_routes. Kiên chốt và đã làm: bỏ công tắc AI theo Studio; Producer chỉ chia dung lượng, token dùng chung kho của chủ (sửa D12); bỏ ép vừa bóng (sửa Q6, AC #8); cài đặt AI Producer gom vào mục AI và dịch ở Cài đặt Series, khoá lựa chọn AI khi tuyến Dịch chưa đặt/tắt; câu lỗi song ngữ dùng 'Admin'; tách sinh ảnh AI sang nhánh feature/ai-image (cách A). Migration SplitAiImageAndShareTokenPool: thêm studio_resource_pools.used_tokens, sao lưu mức AI ảnh vào series_ai_image_backup rồi đưa Series về Off, dồn token về kho, Studio trong kho thành trả trước quota 0, điền ai_routes từ cấu hình cũ (ON CONFLICT DO NOTHING). Thử trên DB cục bộ rồi rollback: 8 Series sao lưu, 10 về Off, Text và Translation được điền OpenAI, Ảnh trống. BE fbc03f23, 43c7b268 (merge abd5ffe3); FE 0343ce26, 6efb8605 (merge 31c569ca). feature/ai-image BE a464dfcc (RestoreSeriesAiImageLevels), FE fcb051ab: chưa merge, chờ Kiên. Chưa push. Còn: deploy cần credential mặc định Chữ/Dịch để migration điền tuyến, không có thì Admin đặt tay ở tab Tuyến; 4 chương InProduction của Series AI chưa có phân công, cần giao Artist.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Cấu hình AI còn một bảng API và tuyến chính cộng dự phòng, đã vào trungkien. 10/10 tiêu chí đạt từ 2026-12-09. Tuyến Dịch sau đó gộp vào tuyến Chữ ở TASK-81. Việc Admin đặt tuyến AI trên máy chủ đã deploy nằm ở TASK-67. Đóng khi rà plan 2026-12-25, không chạy lại test.
<!-- SECTION:FINAL_SUMMARY:END -->
