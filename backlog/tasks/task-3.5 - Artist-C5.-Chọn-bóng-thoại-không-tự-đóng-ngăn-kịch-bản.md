---
id: TASK-3.5
title: '[Artist] C5. Chọn bóng thoại không tự đóng ngăn kịch bản'
status: Done
assignee: []
created_date: '2026-11-29T06:47:36Z'
updated_date: '2026-12-05T08:51:03Z'
labels:
  - artist
  - fe
  - lettering
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-3
priority: medium
ordinal: 298000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Effect trong ArtistDeskView đóng drawer lettering mỗi khi chọn thoại. Xoá effect; ngăn chỉ đóng khi bấm đóng hoặc Esc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ngăn lettering đang mở, chọn thoại thì ngăn vẫn mở
- [ ] #2 LetteringPropertyPanel vẫn hiện, không bị che
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (7a29ddc): xoá effect đóng ngăn.
<!-- SECTION:NOTES:END -->
