---
id: TASK-33
title: '[Letterer] Bỏ nút "Bắt đầu" thừa, mở ô là bắt đầu như Artist'
status: Done
assignee: []
created_date: '2026-12-03T07:59:36Z'
updated_date: '2026-12-05T09:01:18Z'
labels:
  - letterer
  - fe
dependencies: []
references:
  - panelforge-fe/src/roles/letterer/views/LettererDeskView.tsx
priority: low
type: enhancement
ordinal: 321000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bàn Artist đã tự bắt đầu ô khi người được giao mở việc, nhưng bàn Letterer vẫn bắt bấm "Bắt đầu" trước khi làm, gây thêm một bước và khác hành vi giữa hai bàn. Nguồn: note chung #28.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Letterer được giao mở ô chưa bắt đầu thì ô tự chuyển sang đang làm, không còn nút "Bắt đầu" ở bàn Letterer
- [ ] #2 Ô không bắt đầu được (chưa đủ điều kiện, không phải người được giao) vẫn chỉ xem và hiện lý do
- [ ] #3 Test của bàn Letterer được cập nhật và xanh
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien 312426cf: Letterer desk auto-starts the open cell like the Artist desk; a locked cell (waiting for layout approval) shows the reason "locked" and is not auto-started. Test added in LettererDeskView.test.tsx.
<!-- SECTION:FINAL_SUMMARY:END -->
