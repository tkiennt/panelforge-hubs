---
id: TASK-57.1
title: '[UI chung] VHC-01. Token tầng nền, viền và chữ đủ tương phản ở sáng và tối'
status: To Do
assignee: []
created_date: '2026-12-08T04:36:14Z'
labels:
  - frontend
  - ui
  - VHC
dependencies: []
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-57
priority: high
type: enhancement
ordinal: 398000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nền trang (`paper-warm` #FAF8F5) gần trùng thẻ trắng (1.06:1, tối 1.07:1), viền thẻ và bóng quá nhạt nên mọi màn trông như một mặt trắng; tầng `--studio-surface-0..3` có trong DESIGN_RULES nhưng shell không dùng. Ba cặp màu trượt WCAG: viền ô nhập 1.51:1, chữ cam ngoài thẻ 4.32:1, `ink-faint` làm chữ 2.52:1. Đợt này đặt các tầng canvas/zone/raised/overlay/turn, ba loại viền và chỉnh giá trị chữ theo plan 20 §2.1–2.3, đổi nền shell sang canvas. Giữ nguyên `--sb-*`, `.pf-paper-light` và giá trị `paper-warm` (608 chỗ dùng làm giếng/hover).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có token tầng nền, vùng "tới lượt bạn", viền thẻ, viền điều khiển và khoảng cách vùng/thẻ cho cả sáng, tối và .pf-band-dark, có alias Tailwind
- [ ] #2 Nền trang của AppShell và FocusWorkspaceLayout dùng tầng canvas; sidebar không bị đổi class
- [ ] #3 Test tự động đọc studio-tokens.css và fail khi một cặp trong bảng §3.3 plan 20 dưới ngưỡng ở sáng hoặc tối
- [ ] #4 Vùng .pf-paper-light vẫn dùng bảng màu sáng khi app ở dark mode
- [ ] #5 Ảnh 9 role sáng/tối và 4 theme sidebar sau thay đổi nằm trong docs/note/screenshots/vhc/after/
- [ ] #6 Typecheck và test các file bị chạm đạt
<!-- AC:END -->
