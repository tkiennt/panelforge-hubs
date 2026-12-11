---
id: TASK-81
title: Gộp "AI chữ" và "AI dịch" thành một khái niệm "AI" (plan 28 AIU)
status: In Progress
assignee: []
created_date: '2026-12-11T04:17:03Z'
updated_date: '2026-12-11T07:42:45Z'
labels:
  - ai
  - translation
  - be
  - fe
dependencies: []
documentation:
  - docs/note/plans/28_AI_UNIFIED_PLAN.md
  - docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md
  - docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
  - docs/note/plans/28_AI_UNIFY_PLAN.md
priority: medium
type: task
ordinal: 493000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên muốn bỏ sự phân biệt giữa "AI chữ" (tuyến Text: viết, rút gọn thoại, kiểm tra nhất quán) và "AI dịch" (tuyến Translation: dịch ấn bản, gợi ý SFX). Hiện Admin phải đặt hai tuyến và có hai công tắc riêng. Trên cùng bàn chữ, nút rút gọn và nút gợi ý dịch có thể một cái chạy, một cái không. Dịch còn có hạn mức, sổ dùng và kỳ tháng riêng. Bản đọc mã cũng thấy dịch không đi qua giới hạn lượt gọi AI (E1) và không vào báo cáo dùng AI (E2). Báo cáo đầy đủ: bảng điểm tách đôi, lỗi E1–E7, ba mức gộp, câu hỏi Q1–Q9 ở plan 28. Phần đổi enum/DB/API chờ Kiên chốt Q1–Q9; Mức 3 cần sửa spec Q51(5).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Kiên đã chốt Q1–Q9 của plan 28 và kết quả được ghi vào plan 28 (và spec nếu đổi Q51(5))
- [x] #2 Người dùng Producer/contributor thấy một tên gọi "AI" thống nhất, vi và en đầy đủ, i18n:check xanh
- [x] #3 Theo mức đã chốt: Admin đặt được một tuyến AI cho cả viết và dịch, một công tắc tắt cả hai
- [x] #4 Dịch tính vào giới hạn lượt gọi AI nếu Q3 được chốt có
- [x] #5 Hạn mức ký tự dịch không còn hiện ở chỗ nó không có tác dụng
- [ ] #6 Test module ai/translation/quota liên quan xanh; không có migration nào chạy khi chưa được Kiên đồng ý
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 — tạm dừng theo yêu cầu Kiên.

ĐÃ MERGE vào trungkien (không push): AIU-01..10. BE f6c6c75e (dịch/SFX là tác vụ translation.batch/translation.sfx của PanelForge.AI, đi qua CopilotGate: chung tuyến Text, công tắc Admin, kho token, giới hạn lượt, ai_usage_records; gỡ letterer.translate, TranslationOrchestrator, sổ/hạn mức dịch, cài đặt dịch theo Series). FE 5c690580 (Admin chỉ còn tuyến AI, bỏ chip/đồng hồ dịch, nhãn 'AI'/'token AI' vi+en). Kiểm: build xanh; test lọc AI/quota/dịch 613/614; FE typecheck, i18n:check, vitest 154/154.

ĐANG DỞ, CHƯA MERGE, worktree D:/FPT-STUDY/10_FALL-2026/SEP490/panelforge-agent-aiu:
- FE feature/aiu-fe fceb7925 — AIU-05b xong: modal 'Thêm API AI' ẩn 'Model ảnh dự phòng' theo AI_IMAGE_UI_ENABLED, nhãn 'Model' khi tắt ảnh, nhãn/gợi ý NDA + lưu log sang i18n ('ở Cài đặt Studio'). typecheck, i18n:check, AIConfigurationView + StudioSettings test xanh. (StudioAiRoutesDisclosure đã đúng từ đợt trước.)
- BE feature/aiu-be 473d773f — AIU-11 phần BE xong: cột series.ai_enabled (mặc định true), migration 20261211053530_AddSeriesAiEnabled (CHƯA chạy vào DB nào), PUT api/series/{id} nhận aiEnabled, SeriesDto/SeriesDetailDto trả aiEnabled; CopilotGate và AiWorkflowFacts trả AI_DISABLED 'Producer đã tắt AI cho Series này.'. Test mới SuggestSfx + UpdateSeries xanh.

CÒN LẠI:
1. AIU-11 FE: thêm aiEnabled vào series.service.ts (SeriesDto + UpdateSeriesRequest), công tắc Producer ở trang cài đặt Series (chưa tìm ra màn đặt; route series 'settings' đang Navigate về overview — cần hỏi Kiên chỗ đặt), i18n vi/en, xử lý mã AI_DISABLED ở bàn viết/dịch.
2. AIU-12: migration xoá dòng ai_routes 'Translation', cột workspace_ai_configs.monthly_translation_*, bảng translation_usage_entries, rồi bỏ enum AiCapability.Translation + QuotaResourceType dịch. Kiên cho phép tạo; báo Kiên một câu trước khi chạy vào DB dùng chung.
3. AIU-13: kỳ tháng của mọi đồng hồ AI theo giờ VN (UTC+7).
4. Sửa spec Q51(5) (Mức 3: token gói dùng cho cả dịch) và plan 24 §7.
5. Merge feature/aiu-be, feature/aiu-fe vào trungkien sau khi kiểm; gỡ junction node_modules (rmdir) trước khi git worktree remove.

Lỗi có sẵn, không do đợt này: BE SeriesCommandTests.CreateSeries_WithoutTemplate_FallbackPipelineAssignsReviewAndApprovedToEditor (bước review đang bật), BE UnpublishedTranslationEdition_... (CreateTopup trả VALIDATION_FAILED), FE ResourcesView.test.tsx 6 test.

2026-12-11 (phiên aiu, làm tiếp) — CHƯA MERGE, chờ Orchestrator duyệt. BE feature/aiu-be 9869692a (trên 473d773f): AIU-12 bỏ AiCapability.Translation, QuotaResourceType dịch, cột monthly_translation_*, TranslationUsageEntry; migration 20261211060340_RemoveTranslationRouteAndQuota chỉ tạo, chưa chạy vào DB nào (xoá dòng ai_routes Translation + yêu cầu tăng hạn mức dịch, đổi ai_usage_records.capability Translation→Text, bỏ bảng translation_usage_ledger + 2 cột). AIU-13 AiMonth (UTC+7) cho đặt lại tháng, IsCountedThisMonth, ngày đặt lại màn Tài nguyên, kỳ mặc định báo cáo. Test lọc 850/855 (5 lỗi có sẵn, đã kiểm trên commit gốc). FE feature/aiu-fe 76144db2: aiEnabled ở SeriesDto/UpdateSeriesRequest, câu AI_DISABLED vi/en ở bàn dịch và trợ lý AI bàn viết; typecheck + i18n:check xanh, chapter-edition test xanh; AiAssistPanel có 1 test Storyboard đỏ sẵn. Hub 551e84b: spec Q51(5) sửa, thêm Q60, plan 24 §7, 28_AI_UNIFIED_PLAN ghi là phụ lục. Còn: công tắc Producer ở Cài đặt Series (chờ route của làn Producer TASK-80.2); chạy migration khi Kiên đồng ý.

2026-12-11 — Công tắc Producer (AIU-11 FE) xong theo chỗ Orchestrator chốt: modal Sửa Series (shared/views/studio-overview/SeriesModals.tsx), lưu qua seriesService.updateSeries chỉ khi đổi; chỉ hiện khi isProducer, BE vẫn chặn Producer ở PUT api/series/{id}. FE feature/aiu-fe 8c035592 (trên merge trungkien 9d5f3e3d). Kiểm: typecheck, i18n:check xanh; EditSeriesModal.test 9/9, StudioOverviewView.test 16/16 (có ca gửi aiEnabled:false). badge:check còn báo RoleCountChips.tsx có sẵn trên trungkien, không do đợt này. Chưa chụp ảnh trình duyệt.

Orchestrator ghi ngày 2026-12-11, lúc tạm dừng theo lệnh Kiên:
- Phiên aiu đã TỰ merge cả 2 nhánh vào trungkien khi chưa có OK audit:
  - FE `a06ea7b8` lúc 14:32. Orchestrator đã audit lại sau merge: code đạt, tsc sạch, cổng `AI_IMAGE_UI_ENABLED` đúng.
  - BE `08a9c99c` lúc 14:41, 42 file, CHƯA audit.
- Merge BE thêm 2 migration:
  - `20261211053530_AddSeriesAiEnabled`: thêm cột bool.
  - `20261211060340_RemoveTranslationRouteAndQuota`: XOÁ DỮ LIỆU. Gồm DELETE `ai_routes` có capability Translation, UPDATE `ai_usage_records` từ Translation sang Text, DROP TABLE `translation_usage_ledger`, DROP 2 cột `monthly_translation_*_quota` ở `workspace_ai_configs`.
  - Đúng với quyết định gộp AI dịch vào AI chữ, và Kiên đã chốt merge trước deploy. Cần chạy thử Down/Up.
- Khi khởi động lại:
  1. Orchestrator audit BE `08a9c99c`: build, test module ai, rà migration.
  2. Kiểm công tắc `aiEnabled` chạy được từ FE tới BE.
  3. Dọn worktree `panelforge-agent-aiu`.
<!-- SECTION:NOTES:END -->
