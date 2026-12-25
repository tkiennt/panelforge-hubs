---
id: TASK-97.4
title: >-
  PLR-4. [FE] Chuẩn web: focus bàn phím, tab, popover, tooltip, ngày theo ngôn
  ngữ
status: To Do
assignee: []
created_date: '2026-12-25T07:35:23Z'
labels:
  - v3
  - PLR
  - fe
  - a11y
dependencies:
  - TASK-97.2
  - TASK-97.3
references:
  - TASK-83
  - TASK-62
documentation:
  - docs/note/plans/09_MODERN_WEB_PLAN.md
parent_task_id: TASK-97
priority: medium
type: enhancement
ordinal: 604000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần còn lại của plan 09. Người dùng bàn phím không thấy focus ở một số ô, tám dải tab không đi được bằng phím mũi tên, và bản tiếng Anh vẫn hiện ngày và số kiểu Việt. Làm chung với TASK-83 và TASK-62 vì quét cùng các file; chạy sau các đợt FE khác để tránh xung đột.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi chỗ bỏ viền focus mặc định đều có viền focus thay thế nhìn thấy được (MWG-02)
- [ ] #2 Không còn vi-VN ghi cứng ngoài tiện ích định dạng; bản tiếng Anh hiện ngày và số kiểu Anh (MWG-07)
- [ ] #3 Tám dải tab tự dựng đi được bằng phím mũi tên (MWG-08)
- [ ] #4 Bốn chỗ tự bắt bấm ra ngoài dùng popover chung (MWG-05); nút chỉ có biểu tượng ở thanh công cụ bàn vẽ và bàn chữ có Tooltip và tên truy cập (MWG-06)
- [ ] #5 Form mời thành viên dùng kiểu email và gợi ý của trình duyệt (MWG-11); gỡ @tanstack/react-virtual không dùng (MWG-09)
- [ ] #6 Có luật lint chặn vi-VN ghi cứng và role dialog ngoài shared/ui (MWG-14)
<!-- AC:END -->
