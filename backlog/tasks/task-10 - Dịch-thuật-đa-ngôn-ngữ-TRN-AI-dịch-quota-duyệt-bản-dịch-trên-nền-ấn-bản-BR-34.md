---
id: TASK-10
title: >-
  Dịch thuật đa ngôn ngữ (TRN): AI dịch + quota + duyệt bản dịch trên nền ấn bản
  BR-34
status: To Do
assignee: []
created_date: '2026-11-30T06:40:08Z'
updated_date: '2026-12-01T05:52:07Z'
labels:
  - translation
  - edition
dependencies: []
references:
  - >-
    C:/Users/ASUS/Downloads/PanelForge_Translation_Module_Implementation_Plan.txt
  - >-
    PanelForge_FA26SE251/src/PanelForge.Domain/Entities/Content/ChapterEdition.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.API/Controllers/ChapterEditionsController.cs
  - panelforge-fe/src/shared/features/language-edition/TranslationDeskView.tsx
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
priority: high
type: feature
ordinal: 57000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đối chiếu plan "PanelForge Translation Module" (TRN-01..18, file Downloads) với code nhánh `trungkien` (BE + FE) ngày 2026-11-30. Plan được viết như làm mới từ đầu, nhưng phần lớn luồng ấn bản dịch đã có (BR-34). Kế hoạch này CHỈ làm phần còn thiếu, mở rộng code hiện có, không tạo bảng/route trùng.

## Đã có trên trungkien
- **ChapterEdition** (BR-34): Producer mở ấn bản rẽ nhánh từ snapshot chương gốc đã duyệt, giao người làm (Letterer/Writer/Artist, D10), Draft → InReview → EditorApproved → Approved → Published, reopen, IsSourceOutdated, LastReviewComment, Version (409).
- **Lớp bản dịch theo trang** (Marten, `TranslationElementUpsertedEvent`): mỗi ngôn ngữ có bản sao bóng riêng (x/y/w/h, style), bóng gốc không đổi. Có SourceText + `IsSourceChanged` từng bóng, cảnh báo tràn chữ + OverflowAckReason, ExpectedVersion → 409.
- **API** `ChapterEditionsController`: editions list/open/assignee/workspace/edition-art, me/edition-tasks, CRUD bóng dịch `api/pages/{pageId}/translations/{lang}/elements`, submit/review(Editor)/approve(Producer)/publish(Publisher)/reopen.
- **Publish gate**: `EditionMonetizationGate` (IsMonetizationConfigured, Publisher đặt giá – D4). Publisher publish/schedule theo editionId.
- **Dịch máy**: `ITranslationService` + `LibreTranslateService` (1 câu, en↔vi, IsFallback), `POST /api/translations/translate`; LibreTranslate có trong docker-compose dev + staging.
- **Quota/Provider AI (không dành cho dịch)**: `WorkspaceAiConfig` (MonthlyTokenQuota, image quota, LastResetAt), `AiProviderCredential` + admin `/api/admin/ai-providers` (test, models), `AiUsageService`, admin `/workspaces/{id}/quota` (storage).
- **FE**: `TranslationDeskView` (route `chapters/:chapterId/translate/:lang`: sửa tay, kéo bóng, tràn chữ, nút dịch LibreTranslate từng bóng), `ChapterLanguageEditions` (Producer mở/giao), `ReviewView` có duyệt ấn bản, Publisher đặt giá ấn bản. Konva đã có trong package.json.

## Thiếu so với plan
- Provider Azure + Gemini, batch, orchestrator fallback/retry, execution log.
- Quota dịch (ký tự/token) theo Workspace + reserve/settle chống race.
- SeriesTranslationConfig (strategy, primary/fallback, bible context, balloon-fit) + màn Producer.
- Admin bật/tắt/health provider dịch + cấp quota dịch; widget quota cho Producer.
- Duyệt bản dịch theo TRANG (hiện duyệt cả ấn bản), hàng đợi duyệt bản dịch cho Editor, tiến độ theo ngôn ngữ cho Producer.
- Metadata provider/fallback/human-edited trên bóng dịch.

## Xung đột plan ↔ code (cần Kien chốt ở TASK con "Chốt quyết định")
1. **Rolling page-level** (plan: trang qua Gate 2 là dịch được) ↔ BR-34 (`EditionWorkGuard`: chương gốc phải ChapterApproved mới dịch).
2. **Ai Publish**: plan cho Producer publish + `is_pricing_configured` ↔ code: Publisher publish, gate `IsMonetizationConfigured`. Đề xuất giữ code.
3. **Người làm bản dịch**: plan chỉ Letterer ↔ D10 cho Letterer/Writer/Artist. Submit endpoint cũng mở cho Producer/Artist/Letterer/Writer.
4. **Mô hình dữ liệu**: plan có bảng `element_translations` + boxOverride/fontSizeOverride ↔ code đã có lớp bản dịch đầy đủ trong Marten. Đề xuất giữ lớp bản dịch, chỉ thêm metadata; không tạo bảng mới.
5. **Stale**: plan dùng `source_text_hash` ↔ code đã có `IsSourceChanged` (so SourceText) + `IsSourceOutdated`. Đề xuất giữ.
6. **WorkspaceResourceGovernance** không tồn tại dưới tên này. Tương đương: `WorkspaceAiConfig` + hệ Quotas (`QuotaResourceType`, `StudioResourcePool`, `UpdateWorkspaceResources`) đang nằm ở `origin/deploy-b2b`, **chưa merge vào trungkien** (41 commit).
7. `POST /api/translations/translate` mở cho mọi user đã đăng nhập, không RBAC/quota — phải khoá lại khi có quota.
8. Plan ghi PostgreSQL 17 / Azure Container Apps; repo đang dùng Postgres 16 và VM docker-compose.

## Câu hỏi mục 13 của plan (chưa trả lời)
1. Quota: ký tự cho Azure/Libre, token cho Gemini — hay trừ cả hai?
2. Chu kỳ quota: tháng lịch hay theo ngày bắt đầu gói; timezone/thời điểm reset?
3. Giảm limit dưới usage: giữ usage, chuyển Exhausted?
4. Quyền auto-translate: chỉ Letterer hay giữ Writer/Producer?
5. Submit: bắt buộc mọi bóng có chữ hay cho đánh dấu Not Applicable?
6. Approve: Stale/Overflow nào chặn Editor duyệt?
7. Publish gate: is_pricing_configured = IsMonetizationConfigured do Publisher đặt?
8. Quota mở rộng governance hiện có hay bảng riêng? (Đề xuất: thêm loại quota vào hệ Quotas của deploy-b2b.)

## Liên quan
- TASK-7.7 (editor-e5 Bản dịch E12): màn Editor cho bản dịch — phần UI duyệt bản dịch làm trong E12, không làm màn riêng.
- TASK-8.10 (prod-10 P05/P10 Cài đặt): nơi đặt Cài đặt dịch của Series.
- TASK-8.8 (P06 Tổng quan series / P01 Tổng quan studio): nơi đặt widget quota + tiến độ dịch.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## 2026-11-30: Kien đã chốt 9 quyết định (chi tiết ở TASK-10.1, đã Done)
- Quota: Azure/Libre trừ ký tự, Gemini trừ token; reset 00:00 ngày 01 giờ VN; giảm dưới usage → Exhausted; mở rộng Resource Governance + Usage Ledger.
- Chỉ Letterer chạy dịch tự động (thay D10 cho phần này).
- Nộp trang: mọi element có disposition Translated/KeepOriginal/NotApplicable.
- Stale + tràn chữ cứng chặn nộp và duyệt; cảnh báo khác không chặn.
- Editor duyệt từng trang, Producer duyệt + bàn giao Edition, Publisher đặt giá/tiền tệ/trang xem thử và phát hành.
- **Rolling page review thay luật BR-34 hiện tại** (trang qua Gate 2 là dịch được, không chờ chương gốc duyệt).

Xung đột 1, 2, 3, 6 trong mô tả đã giải quyết. Đã cập nhật TASK-10.3/10.5–10.10 và thêm TASK-10.12 (TRN-19 Publish gate) + TASK-10.13 (TRN-20 kiểm thử).

Bảng ánh xạ TRN → task: TRN-01..04→10.3 · TRN-05..08→10.4 · TRN-09→10.5 · TRN-10→10.6 · TRN-11/13→10.7 · TRN-12/18 + Producer TRN-14→10.8 · Editor TRN-14→10.9 · TRN-17→10.10 · TRN-15/16→10.11 · TRN-19→10.12 · TRN-20→10.13.

01/12 phân loại: CLAUDE làm 10.3/10.4/10.5/10.6/10.7/10.11/10.12 (BE, migration, luồng AI); GIAO AGY 10.8/10.9/10.10 (FE theo hợp đồng API, sau BE) và 10.13 (test theo danh sách case).

Điều phối với TASK-16. Ưu tiên IMP-0.3 / TASK-10.5 để khóa truy cập dịch tự động sai phạm vi; triển khai provider/quota theo DAG TRN hiện tại, sau đó nối UI và QA. Không đảo dependency TASK-10.3 → TASK-10.4 → TASK-10.5 vì mô hình ledger/config là đầu vào; guard IMP-0.3 có thể giao trước trong cùng TASK-10.5. Quyết định hiện hành ở TASK-10.1; BC-01 tại TASK-16.1, BC-07..09 tại TASK-16.2, BC-10/11 tại TASK-16.3.
<!-- SECTION:NOTES:END -->
