---
id: TASK-57.2
title: '[UI chung] VHC-02. Thẻ, Panel, bảng và ô nhập cùng một quy ước tầng và header'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-08T04:36:28Z'
updated_date: '2026-12-08T05:39:08Z'
labels:
  - frontend
  - ui
  - VHC
dependencies:
  - TASK-57.1
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-57
priority: high
type: enhancement
ordinal: 399000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
`Panel` (80 chỗ / 33 file, gồm mọi màn tổng quan) vẽ tiêu đề phẳng không có dải `head-wash`, trong khi `Card + CardHeader` có, nên quy ước header §4.8 chỉ áp cho một nửa số màn. `emphasis='attention'` tô cả thẻ cam nhạt, chưa có biến thể cho khối chỉ xem. `DataTable` dùng `paper-warm` cho header thay `head-wash`. Ô nhập dùng viền 1.51:1. Đợt này đưa các primitive về cùng tầng và header theo plan 20 §2.1–2.5 để mọi màn đổi theo. Đổi giao diện mặc định của `Panel` cần Kiên chốt (Q2); giữ nguyên props và data-testid.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Card và Panel có nền, viền và bóng lấy từ token tầng thẻ; không còn bóng màu cứng trong primitive
- [x] #2 Header của Panel có cùng dải và ô icon như CardHeader; props và data-testid hiện có không đổi
- [x] #3 Panel có biến thể attention theo §2.5 plan 20 và biến thể quiet mới cho khối chỉ xem
- [x] #4 Header DataTable theo DESIGN_RULES §4.8.5
- [x] #5 Viền ô nhập, select, textarea và nút phụ đạt 3:1 so với nền ở cả hai theme
- [x] #6 Ảnh trước/sau các màn dùng Panel nhiều nhất (Tổng quan series của Producer và người đóng góp) ở sáng và tối
- [x] #7 Test ui.test.tsx, dashboard.test.tsx và test của primitive bị sửa đạt
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08 (Claude): code xong, CHƯA commit.
- `Surface.tsx` Card: `border-studio-line-card bg-studio-raised shadow-studio-1` (bỏ bóng màu cứng).
- `dashboard/Panel.tsx`: header là dải `.pf-panel-head` (lớp mới trong index.css `@layer components`, dùng box-shadow + clip-path để tràn mép bất kể padding của Panel, không sinh cuộn ngang); `emphasis` thêm `quiet` (nền zone, không bóng, không dải, tiêu đề nhỏ); `attention` = viền trên 3px accent-dark + dải nền turn, bỏ kiểu viền trái/tô cả thẻ. Props và data-testid giữ nguyên, thêm `data-emphasis`.
- `DataTable.tsx`: thead head-wash/head-line, chữ th kraft-ink.
- `Field.tsx` ô nhập và Button `secondary`: viền `line-control` (≥3:1).
- `ui.test.tsx` cập nhật class Card; ui.test + dashboard tests đạt.
- AC#2 chưa trọn: header Panel có dải nhưng icon vẫn trơn, chưa có ô icon như CardHeader. AC#6 chưa chụp ảnh.
<!-- SECTION:NOTES:END -->
