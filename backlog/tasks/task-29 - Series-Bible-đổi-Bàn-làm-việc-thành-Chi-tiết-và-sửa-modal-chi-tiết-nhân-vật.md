---
id: TASK-29
title: >-
  Series Bible: đổi "Bàn làm việc" thành "Chi tiết" và sửa modal chi tiết nhân
  vật
status: To Do
assignee: []
created_date: '2026-12-03T07:59:32Z'
labels:
  - bible
  - fe
dependencies: []
references:
  - panelforge-fe/src/shared/features/series-bible/SeriesBibleView.tsx
  - .agy-briefs/agy-bible-label.md
priority: medium
type: enhancement
ordinal: 317000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nhãn "Bàn làm việc" trên mục Bible không nói rõ bấm vào sẽ ra gì; người dùng cần "Chi tiết" để xem thông tin nhân vật. Modal chi tiết nhân vật cũng cần sửa cho dễ đọc. Nguồn: note chung #20. Lúc tạo task (03/12) đã có worktree agy `panelforge-agent-agy-bible-label` (nhánh `feature/agy-bible-label-fe`, brief `.agy-briefs/agy-bible-label.md`) đang sửa phần nhãn, chưa commit.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nút mở thực thể trong Series Bible ghi "Chi tiết" (en: Details) ở mọi vai đang thấy nút này
- [ ] #2 Bấm "Chi tiết" mở màn hoặc modal chi tiết nhân vật
- [ ] #3 Modal chi tiết nhân vật hiển thị đủ thông tin hiện có của thực thể, không có ô trống vô nghĩa
- [ ] #4 Chuỗi giao diện có đủ vi/en; test liên quan được cập nhật
<!-- AC:END -->
