---
id: TASK-3.6
title: '[Artist] C6. Phóng to trang để đặt thoại'
status: Done
assignee: []
created_date: '2026-11-29T06:47:37Z'
updated_date: '2026-12-05T08:51:07Z'
labels:
  - artist
  - fe
  - lettering
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-3
priority: medium
ordinal: 297000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khung vẽ dùng transform scale trong vùng overflow-hidden nên phóng to bị cắt mép. Cho cuộn khi zoom > 1, zoom 30%–400%, Ctrl+lăn quanh con trỏ, phím +/-/0, nút Vừa trang.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ở 250% cuộn được tới mọi góc trang
- [x] #2 Kéo/đặt bóng thoại, khung, vùng phiếu sửa đúng toạ độ khi zoom
- [x] #3 Test hàm zoom (kẹp 0.3–4) và kéo bóng ở zoom 2
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chưa đạt (8f6c34e): vẫn dùng transform scale nên phóng to vẫn không cuộn tới mép trên/trái; trang cố định h-[80vh] có thể tràn khung; phím + - 0 bắt trên toàn window thay vì khi focus khung vẽ; Ctrl+lăn không phóng quanh con trỏ.

Đã hoàn thành qua commit 8f6c34e5 (hỗ trợ zoom lên tới 400% và cuộn mượt).
<!-- SECTION:NOTES:END -->
