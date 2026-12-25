---
id: TASK-90.26
title: >-
  RDS-S2. Thêm Menu, Popover, Tooltip vào shared/ui, bọc thư viện headless, chưa
  dùng ở màn
status: To Do
assignee: []
created_date: '2026-12-14T07:22:24Z'
updated_date: '2026-12-25T07:28:25Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies: []
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: feature
ordinal: 550000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nền đồng bộ, không đổi giao diện. shared/ui chưa có Menu, Popover, Tooltip nên mỗi màn tự dựng. Thêm ba primitive kiểu adapter (props cố định, ruột thay được), tô bằng token studio-* như dropdown hiện có. Chưa thay vào màn nào, nên giao diện không đổi.

Cần Kiên chốt trước khi làm: RDS-Q6 đã chọn bọc thư viện headless (Radix hoặc React Aria). FE đã có sẵn @floating-ui/react (headless, chưa file nào dùng), và quy tắc 13 của FE CLAUDE.md yêu cầu không thêm dependency khi thư viện có sẵn làm được. Phương án: dùng @floating-ui/react; thêm Radix chỉ khi Floating UI thiếu (ví dụ menu con). Select giữ bản native hiện có trong Field.tsx.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Kiên chốt thư viện (Floating UI có sẵn hay Radix) và ghi vào plan 33
- [ ] #2 Có Menu, Popover, Tooltip trong shared/ui, xuất qua index.ts
- [ ] #3 Props không nhận class màu; màu lấy từ token studio-*
- [ ] #4 Bàn phím: mũi tên, Enter, Esc, Tab đúng; focus trả về nút mở; ARIA role đúng
- [ ] #5 Không màn nào đổi import trong task này
- [ ] #6 Test hành vi Vitest cho cả ba
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25 (rà plan): trùng với TASK-90.36. Menu, SelectMenu, Combobox, Popover, Tooltip trên Base UI đã có trong shared/ui (FE 508b8b55, 7a09fe3f, merge d1db235e). Lưu trữ vì trùng.
<!-- SECTION:NOTES:END -->
