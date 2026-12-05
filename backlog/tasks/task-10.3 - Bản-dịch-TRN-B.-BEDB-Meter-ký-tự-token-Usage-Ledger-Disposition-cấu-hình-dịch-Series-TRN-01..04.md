---
id: TASK-10.3
title: >-
  [Bản dịch] TRN-B. [BE+DB] Meter ký tự/token, Usage Ledger, Disposition, cấu
  hình dịch Series (TRN-01..04)
status: Done
assignee: []
created_date: '2026-11-30T06:40:46Z'
updated_date: '2026-12-05T08:54:10Z'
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
ordinal: 264000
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
- [x] #1 Admin cấp được quota ký tự và token dịch qua Resource Governance hiện có
- [x] #2 Reset 00:00 ngày 01 giờ VN; giảm limit giữ usage, Remaining không âm, trạng thái Exhausted
- [x] #3 Hai request song song không vượt quota (reservation/settlement nguyên tử)
- [x] #4 Usage Ledger + Execution Log ghi cả ký tự và token, không lưu nội dung thoại
- [x] #5 TranslationDisposition lưu được trên bóng dịch, event cũ đọc được
- [x] #6 SeriesTranslationConfig lưu/đọc được, 409 khi lệch version
- [x] #7 Plan module 11_TRANSLATION_PLAN.md + spec BR-34 cập nhật theo quyết định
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

Bắt đầu bằng phần disposition độc lập. Kiểm tra event/projection backward compatibility và dùng chung validation ở nộp/duyệt. LibreTranslate đã gỡ; không đưa lại vào config. Quota, ledger và cấu hình Series theo dõi tiếp trong task này.

Tiếp tục 02/12: cấp meter ký tự/token dịch qua PUT admin resources hiện có; cột hạn mức nullable trong WorkspaceAiConfig (chưa cấp thì chặn, 0 giữ nghĩa không giới hạn của API). Ledger theo tháng lịch VN, mỗi attempt có requestId/số thứ tự; reserve/settle/release khoá cùng dòng Studio với cấp hạn mức trong transaction, không lưu thoại. SeriesTranslationConfig có xmin, API GET/PUT qua vai Producer. Provider runtime là TASK-10.4/10.5; không chọn hộ model/meter OpenAI. Tạo migration và kiểm thử InMemory/Postgres.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.2. Ledger/reservation theo baseline TASK-10.1; BC-07..09 tại TASK-16.2 quyết định phí lỗi/fallback, Test Providers và package. Hết quota phải giữ nguyên bản dịch và luồng Original.

02/12: backend lưu disposition/lý do trong Marten event, replay event cũ không có field, kiểm tra ở nộp/duyệt, bỏ NotApplicable khỏi ảnh đọc/xuất. 62/62 test nhóm EditionBranch/PageTranslationReview đạt. Đã thêm 11_TRANSLATION_PLAN và cập nhật nhật ký BR-34. AC 1–4,6 còn mở (quota/ledger/config); giao diện chọn disposition thuộc TASK-10.7.

02/12: hoàn thành phần còn lại. Admin cấp hai meter qua API Resource Governance hiện có; quota reset theo tháng lịch VN, giảm hạn mức giữ usage, còn lại không âm. Giữ chỗ và quyết toán dùng transaction + khóa Studio. Ledger cũng là execution log theo lần thử, lưu cả ký tự/token, provider, thứ tự và độ trễ, không lưu thoại. Cấu hình Series đọc/lưu qua API Producer, xmin trả 409 nếu lệch. Migration 20261202032909_AddTranslationGovernance đã chạy trên Postgres cục bộ tách biệt, không đụng DB dự án.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Hoàn thành TRN-B: quota dịch ký tự/token qua Resource Governance, ledger theo tháng và attempt idempotent, cấu hình dịch theo Series với xmin, disposition tương thích dữ liệu cũ. 106/106 test liên quan đạt, gồm migration và tranh quota thật trên PostgreSQL. Provider, tự động dịch và UI tiếp tục theo TASK-10.4/10.5/10.8/10.10.
<!-- SECTION:FINAL_SUMMARY:END -->
