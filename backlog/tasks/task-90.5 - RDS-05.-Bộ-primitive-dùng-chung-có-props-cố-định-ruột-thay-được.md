---
id: TASK-90.5
title: RDS-05. Bộ primitive dùng chung có props cố định, ruột thay được
status: To Do
assignee: []
created_date: '2026-12-14T07:12:01Z'
updated_date: '2026-12-25T07:45:30Z'
labels:
  - v3
  - RDS
  - fe
  - hold
milestone: m-0
dependencies:
  - TASK-90.4
  - TASK-90.36
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: feature
ordinal: 529000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đổi bộ UI chỉ nhanh khi mọi quyết định hình nằm trong primitive và màn chỉ truyền props ngữ nghĩa (plan 33 §2A.3). Phần lớn primitive đã có trong src/shared/ui; Menu, Popover, Tooltip, Select, Combobox bọc Base UI. Còn thiếu Avatar dùng chung, và ảnh mốc hiện chỉ chụp bộ v2 trong khi Studio chạy bộ v3.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có Button, Field, Input, Select, Textarea, Badge, Tabs, Modal, Drawer, Toast, DataTable, EmptyState, Skeleton, Avatar, Menu, Popover, Tooltip, Card, PageHeader
- [ ] #2 Props mỗi primitive được chốt và ghi trong gallery; màn không truyền class màu vào primitive
- [ ] #3 Menu, Popover, Tooltip, Select bọc thư viện headless, dùng được bằng bàn phím và có ARIA đúng
- [ ] #4 Primitive cũ giữ tương thích ngược hoặc có bước chuyển rõ, không làm vỡ màn đang dùng
- [ ] #5 Mỗi primitive có test hành vi và ảnh trên bộ v2 và v3
<!-- AC:END -->
