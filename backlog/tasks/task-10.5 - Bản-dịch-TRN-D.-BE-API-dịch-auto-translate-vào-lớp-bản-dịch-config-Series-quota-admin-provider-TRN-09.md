---
id: TASK-10.5
title: >-
  [Bản dịch] TRN-D. [BE] API dịch: auto-translate vào lớp bản dịch, config
  Series, quota, admin provider (TRN-09)
status: Done
assignee: []
created_date: '2026-11-30T06:41:18Z'
updated_date: '2026-12-05T08:54:22Z'
labels:
  - translation
  - backend
dependencies:
  - TASK-10.4
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 262000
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
- [x] #1 Auto-translate chỉ Letterer được giao gọi được; Writer/Producer nhận 403
- [x] #2 Dịch tự động tạo gợi ý đúng ấn bản/trang; Letterer chấp nhận mới ghi lớp dịch; bóng gốc giữ nguyên và xung đột phiên bản trả 409.
- [x] #3 Quota trừ đúng meter theo provider, khớp Usage Ledger
- [x] #4 Producer đọc quota được, PUT quota bị 403
- [x] #5 Không còn endpoint dịch nào bỏ qua quota/RBAC
- [x] #6 Admin không đọc được nội dung thoại qua API usage/log
- [x] #7 Hợp đồng API ghi trong plan module
- [x] #8 Mở/giao ấn bản cho Writer hoặc Artist bị từ chối; chỉ Letterer của Series được giao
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

Phạm vi theo yêu cầu hiện tại: API Bàn Letterer. Nối POST auto-translate theo một trang và danh sách elementId vào TranslationOrchestrator; route gợi ý một bóng dùng chung lệnh để chặn đường né quota. Kiểm tra vai Letterer của Series, phân công thực tế từng trang và cổng nguồn hiện hành. Trả gợi ý kèm mã chấp nhận ngắn hạn được bảo vệ; tái sử dụng PUT lớp dịch, kiểm lại phân công, nguồn và phiên bản bóng trước ghi. Đồng bộ hành vi chấp nhận của Bàn Letterer và kiểm thử có mục tiêu. Chỉ đóng AC có bằng chứng; các API quản trị/Producer còn theo dõi riêng trong TASK-10.5.

Hoàn tất API quản trị còn lại: dùng cùng read model quota cho Producer và Admin; health check dùng câu mẫu cố định; quản lý trạng thái provider bằng cấu hình hệ thống, chỉ trả metadata, không trả khóa; kiểm tra quyền quota, log và người được giao. Chạy test mục tiêu trước khi đóng task.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-0.3/5.1/5.3. Ưu tiên quyền server theo Letterer được giao, giới hạn tần suất, nhật ký và xử lý đường gọi cũ. QĐ 16: dịch máy/AI tạo gợi ý, chỉ ghi bóng khi chấp nhận. Dùng mốc Pencil 01/12 và page.canEdit TASK-10.14. Admin chỉ quản lý provider/quota.

Đã nối API batch theo trang và fallback theo Series. Cả route batch và route gợi ý một bóng đều qua quyền Letterer được giao, cổng Pencil/Original Letter và ledger. Gợi ý chưa ghi lớp dịch. PUT chỉ ghi gợi ý khi có mã chấp nhận hợp lệ, kiểm lại phân công và phiên bản, ghi provenance và giữ nguyên bóng gốc. Bàn Letterer dùng endpoint mới từ nút gợi ý hiện có. Hợp đồng tại docs/note/plans/11_TRANSLATION_PLAN.md. 96 test backend (gồm PostgreSQL) và 24 test frontend đạt. Giữ In Progress cho phần Producer/Admin, rà soát quyền quota/log và các tiêu chí còn lại.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Hoàn tất API dịch và chấp nhận gợi ý theo quyền Letterer; Producer đọc quota cùng số liệu với Admin và chỉ chạy kiểm tra bằng câu mẫu. Admin bật/tắt provider, kiểm tra trạng thái và giữ khóa trong cấu hình máy chủ. Audit Admin giữ metadata và che nội dung kịch bản/AI cũ ở danh sách, chi tiết và CSV. Mở/giao ấn bản cho Writer/Artist bị từ chối. 142 test backend theo phạm vi, gồm migration PostgreSQL, và 21 test audit/quyền đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
