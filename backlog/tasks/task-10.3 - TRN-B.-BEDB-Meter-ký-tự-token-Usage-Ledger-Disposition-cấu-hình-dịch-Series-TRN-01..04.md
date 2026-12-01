---
id: TASK-10.3
title: >-
  TRN-B. [BE+DB] Meter ký tự/token, Usage Ledger, Disposition, cấu hình dịch
  Series (TRN-01..04)
status: To Do
assignee: []
created_date: '2026-11-30T06:40:46Z'
updated_date: '2026-12-01T05:52:45Z'
labels:
  - translation
  - backend
  - db
dependencies:
  - TASK-10.2
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 60000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chỉ thêm phần còn thiếu:
- Quota: thêm QuotaResourceType TranslationCharacters + TranslationTokens vào hệ Quotas (không tạo WorkspaceTranslationQuota riêng); counters tháng ở WorkspaceAiConfig hoặc bảng usage; reserve/settle nguyên tử (UPDATE ... WHERE used + n <= limit) để chống race.
- Entity `SeriesTranslationConfig` 1-1 Series: strategy, primary/fallback, auto_fallback, timeout, retries, use_bible_context, enforce_balloon_fit, xmin. Ngôn ngữ đích lấy từ ReleaseLanguages đã có (UpdateSeriesLanguagesCommand), không lưu lặp.
- Entity `TranslationExecutionLog` (workspace/series/chapter, provider, fallback, attempt_chain JSONB, tokens, chars, latency, status) — không lưu nội dung thoại.
- Options cấu hình provider dịch (Azure key/region, Libre base URL đã có `TranslationService:BaseUrl`, Gemini dùng lại AiProviderCredential hay key riêng → theo TRN-0). Azure F0 + LT_LOAD_ONLY cho Libre trong compose.
- Migration Up/Down.
KHÔNG tạo chapter_editions / element_translations / page review ở đây (đã có hoặc thuộc TRN-E).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Admin cấp được quota ký tự và token dịch qua Resource Governance hiện có
- [ ] #2 Reset 00:00 ngày 01 giờ VN; giảm limit giữ usage, Remaining không âm, trạng thái Exhausted
- [ ] #3 Hai request song song không vượt quota (reservation/settlement nguyên tử)
- [ ] #4 Usage Ledger + Execution Log ghi cả ký tự và token, không lưu nội dung thoại
- [ ] #5 TranslationDisposition lưu được trên bóng dịch, event cũ đọc được
- [ ] #6 SeriesTranslationConfig lưu/đọc được, 409 khi lệch version
- [ ] #7 Plan module 11_TRANSLATION_PLAN.md + spec BR-34 cập nhật theo quyết định
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo quyết định TASK-10.1 (1, 2, 3, 5, 8):
- Mở rộng Resource Governance (hệ Quotas từ deploy-b2b): thêm meter TranslationCharacters (Azure/Libre) và AiTokens dùng cho Gemini-dịch (hoặc meter TranslationTokens riêng nếu cần tách khỏi token AI khác — chốt khi đọc schema b2b). Không tạo hệ cấp quota thứ hai.
- Chu kỳ tháng lịch: reset 00:00 ngày 01 Asia/Ho_Chi_Minh, lưu UTC; quota mặc định chỉ áp Workspace mới.
- Giảm limit dưới usage: giữ usage, Remaining = max(0, …), status Exhausted.
- Translation Usage Ledger (workspace, provider, period, chars, tokens, reservation/settlement, status) + TranslationExecutionLog (attempt_chain JSONB, latency) — không lưu nội dung thoại.
- TranslationDisposition (Pending/Translated/KeepOriginal/NotApplicable + reason) trên bóng lớp bản dịch (field nullable trong TranslationElementUpsertedEvent, event cũ = Translated nếu có chữ, Pending nếu không).
- SeriesTranslationConfig 1-1 Series (strategy, primary/fallback, auto_fallback, timeout, retries, bible context, balloon-fit, xmin); ngôn ngữ đích dùng ReleaseLanguages đã có.
- Options provider (Azure key/region, Libre base URL, Gemini), Azure F0 + LT_LOAD_ONLY trong compose.
- Viết plan module hub `docs/note/plans/11_TRANSLATION_PLAN.md` từ quyết định TASK-10.1 + cập nhật BR-34 / Nhật ký quyết định spec (rolling page review, Letterer-only).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.2. Ledger/reservation theo baseline TASK-10.1; BC-07..09 tại TASK-16.2 quyết định phí lỗi/fallback, Test Providers và package. Hết quota phải giữ nguyên bản dịch và luồng Original.
<!-- SECTION:NOTES:END -->
