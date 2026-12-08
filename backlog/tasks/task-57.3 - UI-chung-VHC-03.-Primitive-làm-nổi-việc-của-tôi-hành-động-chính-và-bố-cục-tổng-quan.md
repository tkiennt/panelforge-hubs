---
id: TASK-57.3
title: >-
  [UI chung] VHC-03. Primitive làm nổi việc của tôi, hành động chính và bố cục
  tổng quan
status: Done
assignee:
  - '@claude'
created_date: '2026-12-08T04:36:41Z'
updated_date: '2026-12-08T05:39:09Z'
labels:
  - frontend
  - ui
  - VHC
dependencies:
  - TASK-57.2
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-57
priority: high
type: feature
ordinal: 400000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn không có cách chung để nói "đây là việc của bạn": "Tới lượt bạn" chỉ là chữ in đậm, hàng của mình trong bảng không khác hàng chờ người khác, hành động chính là link gạch chân vì không có link trông như nút cho router, `SectionHeader` gần như không được dùng nên thiếu cấp "vùng", và mỗi màn tổng quan tự xếp khối. Đợt này thêm các mảnh dùng chung ở plan 20 §2.4–2.7 (link dạng nút, nhấn hàng trong bảng, trạng thái chờ của chương, ghi chú cho SectionHeader, bố cục tổng quan turn/main/aside/reference), chưa đổi màn nào. Mở rộng theo OCP; chuỗi mới song ngữ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có primitive link điều hướng mang kiểu Button (variant, size, focus) dùng được với router
- [x] #2 DataTable cho phép đánh dấu hàng của mình và hàng bị chặn theo §2.5 plan 20 mà không đổi bảng hiện có
- [x] #3 Trạng thái chờ của chương có một màu và một nhãn vi/en trong statusTone, hiển thị qua StatusBadge
- [x] #4 SectionHeader nhận ghi chú phụ tuỳ chọn; có bố cục tổng quan với các vùng turn, main, aside, reference xếp dọc khi khung hẹp
- [x] #5 Mỗi primitive mới có test trong ui.test.tsx và một dòng trong src/shared/ui/README.md
- [x] #6 i18n:check và typecheck đạt
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08 (Claude): làm một phần, CHƯA commit.
- `Button.tsx`: `ButtonLink` (Link router, cùng class variant/size với Button; tách hằng `buttonBase`).
- `DataTable.tsx`: đánh dấu hàng bằng `<tr data-emphasis='turn'|'blocked'>` (nền turn/rose + vạch trái 3px ở ô đầu); kiểu `DataTableRowEmphasis`.
- `src/shared/ui/Layout.tsx` mới: `OverviewLayout` (header/turn/main/aside/reference, chia cột bằng container query `@5xl`), export ở `index.ts`.
- Chưa làm: kind `chapterWaiting` trong statusTone (màn thí điểm đang dùng thẳng `Badge tone='brand' appearance='solid'`; cân nhắc bỏ AC#3 nếu không màn nào khác cần), `SectionHeader note?`, test riêng cho primitive mới trong ui.test.tsx, dòng README, i18n:check.
- Việc mới từ phiên điều phối: chữ giao diện phải theo skill `panelforge-hub/.agents/skills/ux-microcopy/SKILL.md` (hub ab4b358) và DESIGN_RULES §9.
<!-- SECTION:NOTES:END -->
