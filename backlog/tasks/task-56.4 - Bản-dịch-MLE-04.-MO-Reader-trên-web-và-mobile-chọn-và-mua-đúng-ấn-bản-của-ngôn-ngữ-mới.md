---
id: TASK-56.4
title: >-
  [Bản dịch] MLE-04. [MO] Reader trên web và mobile chọn và mua đúng ấn bản của
  ngôn ngữ mới
status: To Do
assignee: []
created_date: '2026-12-07T06:22:00Z'
labels:
  - translation
  - reader
  - mobile
  - frontend
dependencies:
  - TASK-56.1
parent_task_id: TASK-56
priority: medium
type: feature
ordinal: 393000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Reader trên Web Catalog và Mobile Reader chỉ phân biệt vi/en. Khi Series phát hành thêm ngôn ngữ, Reader phải thấy và chọn được các ấn bản đã phát hành của ngôn ngữ đó, mua ngôn ngữ nào đọc ngôn ngữ đó (BR-34), không fallback. Cần danh mục ngôn ngữ của MLE-01.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Web Catalog và Mobile Reader liệt kê đúng các ngôn ngữ đã phát hành của chương, tên ngôn ngữ lấy từ danh mục BE
- [ ] #2 Ngôn ngữ chưa phát hành không hiện hoặc hiện là chưa có; không tự chuyển sang ngôn ngữ khác
- [ ] #3 Mua ấn bản một ngôn ngữ chỉ mở khoá ngôn ngữ đó; giá và số trang xem trước theo cấu hình Publisher của ấn bản đó
- [ ] #4 Test widget/Vitest cho danh sách ngôn ngữ và mở khoá đúng ấn bản; flutter analyze và typecheck sạch
<!-- AC:END -->
