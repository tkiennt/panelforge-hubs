---
id: TASK-55.1
title: >-
  [AI ảnh] AIIMG-09-BE. [BE] Tiến độ AI trả trạng thái kịch bản, chỉ sinh ảnh
  cho chương đã qua Gate 1
status: Done
assignee:
  - Claude
created_date: '2026-12-07T04:34:07Z'
updated_date: '2026-12-07T05:26:25Z'
labels:
  - ai-image
  - be
dependencies: []
documentation:
  - docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
parent_task_id: TASK-55
priority: high
type: feature
ordinal: 379000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn AI sinh ảnh cần biết kịch bản của từng chương đang ở đâu để hiện bước Kịch bản trước bước Chốt ảnh (Plan 19 §6.8 mục 1–2). Hiện `GET /api/series/{id}/ai-progress` chỉ trả trạng thái chương và số panel, không có trạng thái kịch bản. Trạng thái lấy theo luồng thường (`Chapter.ScriptStatus`, Gate 1), không thêm luật riêng cho AI. Sinh ảnh panel chỉ có nghĩa khi kịch bản đã chốt qua Gate 1. FE (AIIMG-09-FE) đọc các trường mới này.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `GET /api/series/{id}/ai-progress` trả trạng thái kịch bản của từng chương theo cùng giá trị luồng thường đang dùng
- [x] #2 Sinh ảnh panel cho chương chưa qua Gate 1 trả 409 với mã lỗi riêng, kèm trạng thái kịch bản
- [x] #3 Series không bật AI không đổi hành vi
- [x] #4 Hợp đồng API (trường mới, mã lỗi) ghi vào task để FE nối
- [x] #5 Test handler cho tiến độ và ca chặn sinh ảnh chạy xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Hợp đồng API (BE `feature/task-55-claude-be`, chưa merge):
- `GET /api/series/{id}/ai-progress`: mỗi dòng `AiChapterProgressDto` thêm `scriptStatus`: `"Draft" | "InReview" | "Frozen"` (cùng enum `Chapter.ScriptStatus` của luồng thường). Trường `status` (ChapterStatus) giữ nguyên: `PreProduction` = chưa qua Gate 1.
- `POST .../panels/{panelId}/ai-image-drafts` (cả `/preview`, `/batch`, regenerate) khi chương còn `PreProduction` → 409 `{ code: "AI_CHAPTER_NOT_STARTED", error, details: { chapterStatus, scriptStatus } }`.
- Test: `AiImageDraftTests.Create_BeforeGate1_IsChapterNotStarted_ProgressShowsScriptStatus`; 41/41 AiImageDraftTests xanh.

Merge vào BE `trungkien`: `5eb3b164` (commit `fbb07443`). AC#3: chặn Gate 1 chạy sau kiểm AI_DISABLED nên Series tắt AI giữ mã cũ (đọc code + `Create_ToolDisabledInSettings_IsRejected_IncludingReference`).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
`ai-progress` trả `scriptStatus` (Draft/InReview/Frozen) cho từng chương. Sinh, xem trước, sinh nhiều và sinh lại ảnh cho chương còn PreProduction trả 409 `AI_CHAPTER_NOT_STARTED`, kèm `chapterStatus` và `scriptStatus`. Test `Create_BeforeGate1_IsChapterNotStarted_ProgressShowsScriptStatus` xanh. Đã merge vào BE `trungkien` (`5eb3b164`), chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
