---
id: TASK-74.3
title: GĐ3 [BE+FE] Cổng nộp Pencil xét theo trang, FE chỉ hiện lý do của BE
status: To Do
assignee: []
created_date: '2026-12-09T06:42:37Z'
labels:
  - artwork
  - artist
dependencies:
  - TASK-74.1
parent_task_id: TASK-74
priority: high
type: bug
ordinal: 442000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cổng nộp Pencil đang kiểm phủ thoại cả chương nên Artist trang 1 bị chặn vì trang khác. ArtistDesk còn chặn theo luật riêng FE mà BE không có. Sau GĐ1 cách gắn dòng cố định theo kịch bản nên không cần kiểm phủ thoại nữa.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nộp Pencil một trang chỉ kiểm khung của trang đó: đủ khung theo kịch bản, có vị trí, có ảnh
- [ ] #2 Không còn kiểm phủ thoại toàn chương khi nộp
- [ ] #3 ArtistDesk bỏ luật chặn riêng và hiện đúng lý do BE trả về
- [ ] #4 Test BE và Vitest cho trường hợp trang khác chưa xong không chặn trang đang nộp
<!-- AC:END -->
