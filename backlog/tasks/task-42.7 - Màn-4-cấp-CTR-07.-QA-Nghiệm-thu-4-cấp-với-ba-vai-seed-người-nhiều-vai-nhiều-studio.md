---
id: TASK-42.7
title: >-
  [Màn 4 cấp] CTR-07. [QA] Nghiệm thu 4 cấp với ba vai seed, người nhiều vai,
  nhiều studio
status: To Do
assignee: []
created_date: '2026-12-05T08:02:15Z'
updated_date: '2026-12-05T09:03:28Z'
labels:
  - qa
  - writer
  - artist
  - letterer
dependencies:
  - TASK-42.6
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: medium
type: task
ordinal: 340000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mục tiêu của plan 17 là người dùng đi từ mọi studio xuống đúng trang cần làm mà số việc không lệch giữa các cấp và không lạc vai. Cần một lượt đi thật bằng tài khoản seed sau khi CTR-06 xong, gồm trường hợp một người giữ vai khác nhau ở các series và làm cho hai studio. Chỉ chạy khi Kiên yêu cầu; test theo module, không chạy toàn bộ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Đi writer@, artist@, letterer@ seed qua cấp 1 → 4 ở 1440×900, ảnh chụp mỗi cấp lưu vào side-session notes hoặc thư mục audit của hub
- [ ] #2 Số việc của cùng một người khớp nhau ở /my-work, tổng quan studio, tổng quan series, khung chương
- [ ] #3 Một người giữ hai vai ở hai series và thuộc hai studio được kiểm: đúng vai từng series, deep link thông báo chéo studio mở đúng đích
- [ ] #4 Từ mỗi bàn làm việc quay về đúng chương và tab
- [ ] #5 Lỗi phát hiện được ghi thành sub-task của TASK-42
<!-- AC:END -->
