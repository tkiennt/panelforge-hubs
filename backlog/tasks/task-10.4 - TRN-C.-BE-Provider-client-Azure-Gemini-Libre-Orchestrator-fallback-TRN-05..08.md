---
id: TASK-10.4
title: >-
  TRN-C. [BE] Provider client Azure/Gemini/Libre + Orchestrator fallback
  (TRN-05..08)
status: To Do
assignee: []
created_date: '2026-11-30T06:40:47Z'
updated_date: '2026-12-01T05:52:46Z'
labels:
  - translation
  - backend
dependencies:
  - TASK-10.3
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 61000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
- Thay `ITranslationService` (1 câu) bằng `ITranslationProviderClient` dạng batch theo elementId; chuyển `LibreTranslateService` sang interface mới, mở rộng cặp ngôn ngữ theo ContentLanguages (hiện chỉ en/vi).
- Thêm AzureTranslatorClient (Text API v3 batch) và GeminiTranslationClient (structured output, bible context, maxChars, lấy prompt/output tokens). Gemini có thể đi qua PanelForge.AI / LlmGateway hiện có thay vì gọi thẳng — chốt khi làm.
- CheckHealthAsync cho từng provider.
- TranslationOrchestrator: strategy → danh sách provider, bỏ provider tắt/hết quota, Polly timeout+retry, primary → fallback, post-validate 1-1 elementId, ghi TranslationExecutionLog, reserve/settle quota.
- Mã lỗi ổn định: PROVIDER_DISABLED/UNAVAILABLE/TIMEOUT/RATE_LIMITED/INVALID_RESPONSE, TRANSLATION_ID_MISMATCH, QUOTA_EXCEEDED, SOURCE_NOT_READY (thêm vào ResultErrorCodes).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Unit test: primary OK; primary 429 → fallback; fallback tắt; tất cả lỗi; hết token → machine; hết tất cả → lỗi QUOTA_EXCEEDED
- [ ] #2 Kết quả thiếu/thừa/trùng elementId bị từ chối, không lưu
- [ ] #3 attempt_chain ghi đúng thứ tự provider
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.1/5.4. Provider và fallback; lỗi rõ, kết quả batch một phần, retry chống tính trùng, dịch tay tiếp tục. Phí lỗi/fallback chờ TASK-16.2.
<!-- SECTION:NOTES:END -->
