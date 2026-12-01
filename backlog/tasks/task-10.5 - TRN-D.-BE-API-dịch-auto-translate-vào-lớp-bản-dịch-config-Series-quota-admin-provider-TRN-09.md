---
id: TASK-10.5
title: >-
  TRN-D. [BE] API dịch: auto-translate vào lớp bản dịch, config Series, quota,
  admin provider (TRN-09)
status: To Do
assignee: []
created_date: '2026-11-30T06:41:18Z'
updated_date: '2026-11-30T06:53:28Z'
labels:
  - translation
  - backend
dependencies:
  - TASK-10.4
parent_task_id: TASK-10
priority: medium
type: feature
ordinal: 62000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Route theo controller hiện có, không mở route song song:
- `POST api/chapters/{chapterId}/editions/{lang}/auto-translate` (ChapterEditionsController): mode FastDraft/ContextRefine, pageId hoặc elementIds; chỉ Letterer được giao; trang phải qua Gate 2 bản gốc (rolling, TASK-10.6 đổi EditionWorkGuard); ghi qua `page.UpsertTranslationElement` hiện có — không tạo PATCH /api/elements/... mới.
- Thêm metadata vào TranslationElementUpsertedEvent/DTO: ProviderUsed, IsFallbackUsed, IsHumanEdited, Disposition + lý do. Field nullable, tương thích event cũ.
- `GET/PUT api/series/{seriesId}/translation-config`, `POST .../test` (Producer).
- Quota đọc cho Producer: mở rộng `/api/workspaces/{id}/usage` thêm meter dịch, không tạo route mới.
- Admin: provider dịch bật/tắt/health/secretConfigured (mở rộng `/api/admin/ai-providers` hoặc thêm `api/admin/translation-providers` nếu khác bản chất); quota dịch qua `PUT /api/admin/workspaces/{id}/resources`.
- Khoá `POST /api/translations/translate`.
- Bàn giao Hợp đồng API (DTO + ví dụ JSON) vào plan module cho FE.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Auto-translate chỉ Letterer được giao gọi được; Writer/Producer nhận 403
- [ ] #2 Auto-translate ghi đúng lớp bản dịch, bóng gốc không đổi, 409 khi lệch version
- [ ] #3 Quota trừ đúng meter theo provider, khớp Usage Ledger
- [ ] #4 Producer đọc quota được, PUT quota bị 403
- [ ] #5 Không còn endpoint dịch nào bỏ qua quota/RBAC
- [ ] #6 Admin không đọc được nội dung thoại qua API usage/log
- [ ] #7 Hợp đồng API ghi trong plan module
- [ ] #8 Mở/giao ấn bản cho Writer hoặc Artist bị từ chối; chỉ Letterer của Series được giao
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo quyết định TASK-10.1 (3, 4, 5, 6):
- auto-translate: CHỈ Letterer được giao (bỏ Writer/Producer). Producer chỉ có `POST api/series/{id}/translation-config/test` (câu mẫu giới hạn, có trừ quota hay không → ghi rõ khi làm).
- Mỗi lần gọi: reserve quota theo meter của provider (ký tự Azure/Libre, token Gemini) → settle theo usage thật → release nếu provider chưa xử lý; ghi Usage Ledger.
- Không dịch đè bóng đã Stale mà không báo; trả TRANSLATION_STALE / SOURCE_NOT_READY khi trang chưa qua Gate 2 bản gốc.
- Sửa tay set IsHumanEdited + Disposition; KeepOriginal/NotApplicable bắt buộc lý do.
- Phân loại tràn chữ: hard overflow (bị cắt/chồng lấn) là blocking, gần giới hạn là warning; bỏ khả năng ack bỏ qua hard overflow (OverflowAckReason).
- Producer đọc quota (mở rộng /api/workspaces/{id}/usage), Admin provider + quota qua admin resources.
- Khoá POST /api/translations/translate.

Kien chốt 2026-11-30: người được giao ấn bản (AssigneeUserId) BẮT BUỘC là Letterer của Series. Sửa `EditionWorkGuard` (kiểm tra D10 hiện cho Letterer/Writer/Artist) + Open/Assign edition chỉ nhận Letterer; FE `ChapterLanguageEditions` chỉ liệt kê Letterer. Ấn bản đang giao cho Writer/Artist cần giao lại (ghi trong migration note).
<!-- SECTION:PLAN:END -->
