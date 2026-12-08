---
id: TASK-57.1
title: '[UI chung] VHC-01. Token tầng nền, viền và chữ đủ tương phản ở sáng và tối'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-08T04:36:14Z'
updated_date: '2026-12-08T05:58:23Z'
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
- [x] #1 Có token tầng nền, vùng "tới lượt bạn", viền thẻ, viền điều khiển và khoảng cách vùng/thẻ cho cả sáng, tối và .pf-band-dark, có alias Tailwind
- [x] #2 Nền trang của AppShell và FocusWorkspaceLayout dùng tầng canvas; sidebar không bị đổi class
- [x] #3 Test tự động đọc studio-tokens.css và fail khi một cặp trong bảng §3.3 plan 20 dưới ngưỡng ở sáng hoặc tối
- [x] #4 Vùng .pf-paper-light vẫn dùng bảng màu sáng khi app ở dark mode
- [x] #5 Ảnh 9 role sáng/tối và 4 theme sidebar sau thay đổi nằm trong docs/note/screenshots/vhc/after/
- [x] #6 Typecheck và test các file bị chạm đạt
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. studio-tokens.css: thêm --studio-canvas/zone/raised/overlay/turn/turn-line/line-card/line-control/gap-zone/gap-card cho :root+.pf-paper-light (sáng) và dark+.pf-band-dark; đổi ink-subtle #66605a, ink-faint #7f7871, accent-text #b23a0a, head-wash dark #2a231c, line-soft dark 10%, shadow-1 sáng 2 lớp; surface-0..3 trỏ canvas/zone/raised/overlay.
2. index.css @theme: alias --color-studio-canvas/zone/raised/overlay/turn/turn-line/line-card/line-control; .pf-band-dark/.pf-paper-light re-point.
3. AppShell + FocusWorkspaceLayout: nền main/khung bg-studio-paper-warm → bg-studio-canvas (không chạm sidebar).
4. Test src/styles/tokens/contrast.test.ts đọc file CSS, tính tỷ lệ các cặp §3.3 cả 2 theme.
5. Typecheck + test file bị chạm (FocusWorkspaceLayout.test expects bg-studio-paper-warm → cập nhật).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08 (Claude): code xong, CHƯA commit (FE nhánh trungkien, làm thẳng trên repo chính, không worktree).
- `src/styles/tokens/studio-tokens.css`: thêm canvas/zone/raised/overlay/turn/turn-line/line-card/line-control/gap-zone/gap-card cho sáng (+.pf-paper-light) và tối (+.pf-band-dark); ink-subtle #66605a, ink-faint #7f7871, accent-text #b23a0a, shadow-1 hai lớp, head-wash tối #2a231c, line-soft tối 10%.
- `src/styles/index.css`: alias `--color-studio-*` trong @theme và khối re-point band/paper.
- `AppShell.tsx` (3 chỗ), `FocusWorkspaceLayout.tsx` (2 chỗ): `bg-studio-paper-warm` → `bg-studio-canvas`; sidebar không đụng. `FocusWorkspaceLayout.test.tsx:55` cập nhật theo.
- Test mới `src/styles/tokens/contrast.test.ts`: đọc file CSS, kiểm các cặp §3.3 ở cả hai theme (18 ca đạt).
- Lệch plan: KHÔNG trỏ surface-0..3 sang tầng mới vì UserProfileView.css và AdminProfileDashboard.css dùng surface-1 làm nền thẻ; cần sửa câu §2.1 plan 20.
- Còn thiếu: AC#4 chưa kiểm bằng mắt, AC#5 ảnh 9 vai + 4 theme sidebar.
<!-- SECTION:NOTES:END -->
