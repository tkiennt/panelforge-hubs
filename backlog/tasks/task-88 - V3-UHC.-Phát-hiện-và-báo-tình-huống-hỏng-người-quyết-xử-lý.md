---
id: TASK-88
title: '[V3] UHC. Phát hiện và báo tình huống hỏng, người quyết xử lý'
status: To Do
assignee: []
created_date: '2026-12-14T07:07:32Z'
labels:
  - v3
  - UHC
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
  - docs/note/plans/30_V3_MASTER_PLAN.md
priority: high
type: feature
ordinal: 500000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hiện nay khoá duyệt bị bỏ quên, ô chờ duyệt lâu, người rời Studio giữa chừng, trang bị sửa sau khi nộp, tiền vào không khớp đơn… đều không ai được báo hoặc chỉ gỡ được bằng tay. Kiên chốt (V3-D2): hệ thống phát hiện, báo người liên quan và Producer (Admin với tiền), đưa nút xử lý; job nền không tự đổi dữ liệu nghiệp vụ. Phạm vi, bảng tình huống và mức rủi ro ở plan 31.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi subtask UHC ở trạng thái Done
- [ ] #2 Không job nền nào tự đổi dữ liệu nghiệp vụ, trừ các ngoại lệ Kiên chốt ở Q63
- [ ] #3 Plan 31 cập nhật trạng thái từng task
<!-- AC:END -->
