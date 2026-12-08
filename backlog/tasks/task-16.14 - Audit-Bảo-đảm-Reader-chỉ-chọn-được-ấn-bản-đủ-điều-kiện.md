---
id: TASK-16.14
title: '[Audit] Bảo đảm Reader chỉ chọn được ấn bản đủ điều kiện'
status: Done
assignee: []
created_date: '2026-12-01T05:51:30Z'
updated_date: '2026-12-05T08:58:40Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: medium
type: task
ordinal: 105000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-7.1/7.2. TASK-13.4 là polish Reader; ca hồi quy eligibility và fallback ngôn ngữ mobile được theo dõi tại đây.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 HP-08 xác nhận ấn bản chưa phát hành bị ẩn; fallback mobile dùng ngôn ngữ gốc hoặc ấn bản đã phát hành.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-7.1 xong (`LanguageEditionsAndInsightsTests.cs:91,235,261` phủ chỉ hiện ấn bản đã phát hành, không fallback; ma trận ghi HP-08 đạt). Còn IMP-7.2: mobile `comic_reader_page.dart:52,358,706` vẫn ghi cứng 'vi' làm ngôn ngữ dự phòng.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
IMP-7.2: Mobile `938eea6` (merge e19b6ed) chọn ngôn ngữ theo thứ tự: ngôn ngữ ưu tiên nếu đã phát hành, rồi ngôn ngữ gốc của series, rồi ấn bản đầu tiên đã phát hành, không còn ghi cứng 'vi'. Thêm hàm `resolveReaderLanguage` (5 test). BE `f4ce1464`: `PublicSeriesDetailDto.OriginalLanguage`; danh sách ngôn ngữ của chương khi chưa có ấn bản phát hành dùng ngôn ngữ gốc thay 'vi' (có test). IMP-7.1/HP-08 đã đạt từ trước.
<!-- SECTION:FINAL_SUMMARY:END -->
