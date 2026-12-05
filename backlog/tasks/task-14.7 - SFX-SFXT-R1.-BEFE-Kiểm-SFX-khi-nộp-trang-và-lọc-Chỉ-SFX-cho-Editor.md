---
id: TASK-14.7
title: '[SFX] SFXT-R1. [BE+FE] Kiểm SFX khi nộp trang và lọc Chỉ SFX cho Editor'
status: To Do
assignee: []
created_date: '2026-12-03T04:15:52Z'
updated_date: '2026-12-05T09:02:38Z'
labels:
  - letterer
  - editor
  - sfx
dependencies:
  - TASK-14.2
  - TASK-14.3
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: feature
ordinal: 161000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Lỗi hình thức của SFX (chạm sát mép khung mà không đè, chú thích đè vùng cấm) hiện lọt qua duyệt. Editor cũng khó soát riêng SFX trên trang dày chữ. Không thêm trạng thái mới: luật gắn vào cổng nộp trang chữ và nộp trang dịch đang có. Plan 14_SFX_TOOL_PLAN.md §3.4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nộp trang chữ trả cảnh báo (không chặn) khi hộp bao SFX cách mép khung 0 < d < 6px
- [ ] #2 Nộp trang dịch bị chặn khi chú thích đè vùng cấm hoặc quá 40 ký tự
- [ ] #3 Màn duyệt trang của Editor có bộ lọc Chỉ SFX làm nổi các SFX trên trang
- [ ] #4 Không đổi state machine nào; có xUnit cho luật và Vitest cho bộ lọc
<!-- AC:END -->
