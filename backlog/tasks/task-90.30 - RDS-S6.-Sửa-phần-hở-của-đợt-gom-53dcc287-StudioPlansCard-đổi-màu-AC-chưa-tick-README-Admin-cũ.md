---
id: TASK-90.30
title: >-
  RDS-S6. Sửa phần hở của đợt gom 53dcc287: StudioPlansCard đổi màu, AC chưa
  tick, README Admin cũ
status: To Do
assignee: []
created_date: '2026-12-16T05:51:24Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies: []
parent_task_id: TASK-90
priority: high
type: bug
ordinal: 562000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiểm tra ngày 2026-12-16 trên trungkien 53dcc287: commit gộp 5 task đợt gom nhưng làm đổi hình Admin, trái mục tiêu giữ nguyên hình. Nền thẻ --color-admin-card #ffffff được thay bằng --studio-paper-card #fcfbf8, chữ phụ --color-admin-muted #7c6f66 thay bằng --studio-ink-subtle; Badge tone accent đổi thành brand. Test StudioPlansCard 'splits open Studio and top-up plans' hỏng vì AdminCard thành Card (không còn section). 8 test Admin khác (ResourcesView, EmailSettingsView, PaymentSettings) hỏng từ trước commit này. Task 90.25, 90.6, 90.27, 90.28, 87.7 đã Done nhưng chưa tick AC nào.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Vùng token Admin trong themes/v2.css (ví dụ .pf-admin) gán --studio-* đúng bằng giá trị --color-admin-* cũ ở sáng và tối
- [ ] #2 Badge, Card, ResourceMeters trong màn Admin cho ra đúng hình như b2a0fc5b; ảnh chụp trước/sau giống nhau ở sáng và tối, 1440px
- [ ] #3 Test StudioPlansCard xanh mà không sửa ý nghĩa test; 8 test Admin hỏng từ trước được ghi lại hoặc sửa riêng
- [ ] #4 src/roles/admin/README.md và shared/ui README cập nhật theo code mới
- [ ] #5 AC của 90.25, 90.6, 90.27, 90.28, 87.7 được đối chiếu với code, tick mục đạt; mục chưa đạt ghi vào task này
- [ ] #6 Mỗi task một commit, đi qua Orchestrator trước khi vào trungkien
<!-- AC:END -->
