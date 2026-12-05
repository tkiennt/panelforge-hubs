---
id: TASK-14.10
title: '[SFX] SFXT-S1. Ghi kho SFX và quyết định Q-T vào spec V2.6'
status: To Do
assignee: []
created_date: '2026-12-03T04:15:55Z'
updated_date: '2026-12-05T09:02:42Z'
labels:
  - sfx
  - docs
dependencies: []
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: docs
ordinal: 164000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên đã chốt toàn bộ Q-T1..Q-T15 ngày 2026-12-03 (ghi ở plan 14_SFX_TOOL_PLAN.md §6). Spec V2.6 chưa có kho SFX hệ thống, ô nhập SFX (font, bậc cỡ), warp tham số và chú thích SFX, nên người đọc spec sẽ không biết các quyết định này. Ngày 03/12 file spec đang có thay đổi chưa commit của session khác, nên chưa sửa được. Hub không có LETTERER_SPEC.md (plan 12 nhắc tới nhưng file không tồn tại trong docs/); công thức warp lấy plan 14 §3.2 làm chuẩn.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Spec V2.6 Module 2 và phần Writer mô tả kho SFX hệ thống, ô nhập SFX (font, bậc cỡ S/M/L/XL), warp tham số và chú thích SFX giữ gốc
- [ ] #2 Nhật ký quyết định của spec có các quyết định nghiệp vụ Q-T1..Q-T15 kèm ngày 2026-12-03
- [ ] #3 Chỉ sửa spec khi file không có thay đổi chưa commit của người khác
<!-- AC:END -->
