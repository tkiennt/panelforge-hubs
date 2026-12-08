---
id: TASK-55.6
title: >-
  [AI ảnh] AIIMG-10-FE. [FE] Bàn vẽ Artist không còn công cụ và dấu vết sinh ảnh
  AI
status: Done
assignee:
  - codex
created_date: '2026-12-07T04:35:10Z'
updated_date: '2026-12-07T05:26:59Z'
labels:
  - ai-image
  - fe
dependencies: []
documentation:
  - docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
parent_task_id: TASK-55
priority: medium
type: bug
ordinal: 384000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bàn vẽ Artist vẫn hiện công cụ AI khi Series bật AI (`PanelAiTools`, tab AI ở inspector), còn hỏi nền AI khi nộp (`AiBackgroundQuestionsModal`) và theo dõi ảnh AI đã tải (`pf_pending_ai_downloads_v1`, `declineDownloadedAi`). Q45 gỡ những phần này khỏi Artist (Plan 19 §4.1, §6.8 mục 8). Giữ nguyên tách khung, tự kiểm Vision, vẽ tay và badge nguồn AI chỉ đọc (§4.2). Làm sau AIIMG-03-FE (TASK-55.4) vì việc đó chuyển `PanelModelSheetBlock` ra khỏi bàn vẽ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Bàn vẽ Artist không còn PanelAiTools, tab AI của inspector và hộp hỏi nền AI khi nộp, kể cả trên Series bật AI
- [x] #2 Không còn đọc ghi pf_pending_ai_downloads_v1 và tham số declineDownloadedAi khi Artist tải ảnh lên
- [x] #3 Tách khung, tự kiểm Vision, dải phiên bản vẽ tay và badge nguồn AI chỉ đọc vẫn hoạt động
- [x] #4 Không còn import tới component đã gỡ; typecheck xanh; test bàn vẽ và upload cập nhật
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Giao Codex 2026-12-07 (chạy trước 55.4, bỏ phụ thuộc: PanelModelSheetBlock giữ nguyên chỗ, Claude chuyển sau khi merge). Brief `.agy-briefs/codex-task-55-6.md`, worktree `panelforge-agent-task-55-6/panelforge-fe`.

Codex commit `e07556a3`, Claude nghiệm thu diff, merge FE `trungkien` `3c1ae8cb`; typecheck xanh, test bàn vẽ/upload cập nhật xanh. `PanelModelSheetBlock` chuyển sau đó ở TASK-55.4.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Gỡ khỏi bàn vẽ Artist:
- `PanelAiTools` và tab AI của inspector;
- `AiBackgroundQuestionsModal` (hộp hỏi nền AI khi nộp);
- localStorage `pf_pending_ai_downloads_v1` và tham số `declineDownloadedAi`;
- `getAiBackgroundQuestions`.

Giữ nguyên tách khung, tự kiểm Vision, vẽ tay và badge nguồn AI chỉ đọc. Đã merge vào FE `trungkien` (`3c1ae8cb`), chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
