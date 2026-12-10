---
id: TASK-76.3
title: '[Admin] ADM-03. [BE] Gỡ từ cấm ảnh AI'
status: Done
assignee: []
created_date: '2026-12-10T08:13:55Z'
updated_date: '2026-12-10T09:01:22Z'
labels:
  - admin
  - backend
  - ai
dependencies:
  - TASK-76.1
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: medium
type: chore
ordinal: 452000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 2026-12-10 bỏ từ cấm ảnh AI (lệch L16). Hiện lệnh đặt từ cấm không có controller nào gọi, nhưng hai lệnh tạo ảnh AI vẫn đọc danh sách và DTO cấu hình AI vẫn trả trường này, nên giao diện và hành vi lệch nhau. Cột DB giữ lại; xoá cột thuộc task dọn DB riêng (theo lệ Q56).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Tạo ảnh AI (khung truyện và Bible) không còn kiểm từ cấm
- [ ] #2 Lệnh đặt từ cấm và trường từ cấm trong DTO cấu hình AI bị gỡ; FE không còn ô từ cấm
- [ ] #3 Không có migration xoá cột trong task này
- [ ] #4 Test module ai xanh; dotnet build và npm run typecheck xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Removed ImageBlockedTerms checks from CreateAiImageDraftCommand & CreateBibleAiImageDraftCommand, and removed ImageBlockedTerms from WorkspaceAiConfigDto & GetWorkspaceAiConfigQuery.
<!-- SECTION:NOTES:END -->
