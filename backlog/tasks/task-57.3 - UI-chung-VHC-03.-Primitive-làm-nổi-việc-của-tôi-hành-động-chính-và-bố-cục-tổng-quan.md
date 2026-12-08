---
id: TASK-57.3
title: >-
  [UI chung] VHC-03. Primitive làm nổi việc của tôi, hành động chính và bố cục
  tổng quan
status: To Do
assignee: []
created_date: '2026-12-08T04:36:41Z'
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
- [ ] #1 Có primitive link điều hướng mang kiểu Button (variant, size, focus) dùng được với router
- [ ] #2 DataTable cho phép đánh dấu hàng của mình và hàng bị chặn theo §2.5 plan 20 mà không đổi bảng hiện có
- [ ] #3 Trạng thái chờ của chương có một màu và một nhãn vi/en trong statusTone, hiển thị qua StatusBadge
- [ ] #4 SectionHeader nhận ghi chú phụ tuỳ chọn; có bố cục tổng quan với các vùng turn, main, aside, reference xếp dọc khi khung hẹp
- [ ] #5 Mỗi primitive mới có test trong ui.test.tsx và một dòng trong src/shared/ui/README.md
- [ ] #6 i18n:check và typecheck đạt
<!-- AC:END -->
