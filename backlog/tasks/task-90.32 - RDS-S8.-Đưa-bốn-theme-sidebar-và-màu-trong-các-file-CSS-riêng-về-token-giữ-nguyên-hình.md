---
id: TASK-90.32
title: >-
  RDS-S8. Đưa bốn theme sidebar và màu trong các file CSS riêng về token, giữ
  nguyên hình
status: To Do
assignee: []
created_date: '2026-12-16T05:52:17Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies:
  - TASK-90.31
parent_task_id: TASK-90
priority: medium
type: chore
ordinal: 564000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bốn theme sidebar (paper, ink, ocean, plum) có bộ biến --sb-* riêng trong styles/modules/sidebar-theme.css. 51 file CSS riêng (khoảng 5.500 dòng, gồm module Lucian và CSS theo màn như catalog-banner, ranking-board, UserProfileView, WorkspaceListView) ghi cứng màu. Gom giá trị --sb-* vào file bộ (mỗi theme sidebar là một vùng token) và thay màu ghi cứng trong CSS bằng var() khi có token trùng đúng giá trị; chỗ không trùng được ghi lại, không đoán.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Giá trị --sb-* của 4 theme nằm trong file bộ; sidebar-theme.css chỉ còn var(); SIDEBAR_THEMES và onChangeTheme giữ nguyên
- [ ] #2 Trong 51 file CSS, màu hex/rgb trùng đúng một token v2 ở cả sáng và tối được thay bằng var()
- [ ] #3 Màu không trùng token được liệt kê theo file trong RDS_TOKEN_MAP.md để xử lý khi có bộ v3
- [ ] #4 ui:debt đếm thêm màu ghi cứng trong .css và baseline giảm
- [ ] #5 Ảnh chụp sidebar 4 theme và các màn có CSS riêng trước/sau giống nhau
<!-- AC:END -->
