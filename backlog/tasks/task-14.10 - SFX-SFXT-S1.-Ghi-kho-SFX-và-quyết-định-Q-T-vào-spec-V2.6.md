---
id: TASK-14.10
title: '[SFX] SFXT-S1. Ghi kho SFX và quyết định Q-T vào spec V2.6'
status: Done
assignee: []
created_date: '2026-12-03T04:15:55Z'
updated_date: '2026-12-06T06:24:28Z'
labels:
  - sfx
  - docs
dependencies: []
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: docs
ordinal: 164000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên đã chốt toàn bộ Q-T1..Q-T15 ngày 2026-12-03 (ghi ở plan 14_SFX_TOOL_PLAN.md §6). Spec V2.6 chưa có kho SFX hệ thống, ô nhập SFX (font, bậc cỡ), warp tham số và chú thích SFX, nên người đọc spec sẽ không biết các quyết định này. Ngày 03/12 file spec đang có thay đổi chưa commit của session khác, nên chưa sửa được. Hub không có LETTERER_SPEC.md (plan 12 nhắc tới nhưng file không tồn tại trong docs/); công thức warp lấy plan 14 §3.2 làm chuẩn.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Spec V2.6 Module 2 và phần Writer mô tả SFX không có kho (Q-T17), ô nhập SFX (font, bậc cỡ S/M/L/XL), warp tham số và chú thích SFX giữ gốc
- [x] #2 Nhật ký quyết định của spec có các quyết định nghiệp vụ Q-T1..Q-T18 kèm ngày (Q36–Q39)
- [x] #3 Chỉ sửa spec khi file không có thay đổi chưa commit của người khác
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06 (thread SFX): Spec đã có Q36–Q39 (ngày 2026-12-03, dẫn Q-T3..Q-T18), Module 1 mục 2 (Writer chỉ gõ chữ SFX) và Module 2 mục SFX. Viết lại AC #1/#2 theo Q-T17 (bỏ kho SFX hệ thống). Hub 40b3a18 bổ sung Module 2: áp cho mọi SFX của trang, nút đổi thứ tự lớp, chế độ xem Gốc/Dịch/Song song chỉ đọc của Editor ở E12; Q36 ghi rõ Q-T1/Q-T2/Q-T9/Q-T12/Q-T13 bị Q-T17 thay. Sửa khi spec không có thay đổi chưa commit.
<!-- SECTION:NOTES:END -->
