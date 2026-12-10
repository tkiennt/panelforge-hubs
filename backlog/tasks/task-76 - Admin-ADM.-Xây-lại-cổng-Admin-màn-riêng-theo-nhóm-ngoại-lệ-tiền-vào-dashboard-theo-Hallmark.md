---
id: TASK-76
title: >-
  [Admin] ADM. Xây lại cổng Admin: màn riêng theo nhóm, ngoại lệ tiền vào,
  dashboard theo Hallmark
status: To Do
assignee: []
created_date: '2026-12-10T08:13:02Z'
labels:
  - admin
  - frontend
  - backend
dependencies: []
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
  - docs/spec/DESIGN_RULES.md
  - .agents/skills/hallmark/references/data-viz.md
  - .agents/skills/lucian-uxui/SKILL.md
priority: high
type: enhancement
ordinal: 449000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cổng Admin hiện là một route `/admin?tab=` với 12 tab. Khảo sát 2026-12-10 thấy: API có mà không có màn (khoá người dùng, cấp quyền tạo Studio, hoàn Ví), màn còn mà không còn việc (duyệt gói: gói trừ Ví và duyệt ngay nên không bao giờ chờ), hạn mức Studio sửa ở 3 chỗ, tiền vào mà Webhook SePay bỏ qua (trả hai lần, sai tài khoản) chỉ nằm trong log, dashboard thiếu tiền nạp Ví và có khối thừa.

Mục tiêu: Admin chỉ làm cấu hình, quyết định theo ca và xử lý ngoại lệ; mọi việc theo quy tắc chạy tự động. Mỗi màn có đường dẫn riêng, biểu đồ theo Hallmark data-viz, phần tử tương tác dùng primitive sẵn có hoặc Lucian UX/UI.

Kiên chốt 2026-12-10: mở khoá chương chỉ trừ Ví (gỡ VietQR mở khoá); Admin được cấp/thu quyền tạo Studio; chỉ bán gói mua thêm (bỏ đơn giá lẻ); bỏ từ cấm ảnh AI; SePay khoá cứng nội dung chuyển khoản nên không duyệt tay nạp Ví. Còn chờ: Q57(4) có làm màn doanh thu theo Studio không (subtask Draft).

Toàn bộ màn, biểu đồ, hợp đồng API và thứ tự làm ở plan 26.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi subtask ADM-01..ADM-14 và ADM-16 ở trạng thái Done
- [ ] #2 Cổng Admin dùng đường dẫn /admin/<mục>, đường cũ ?tab= chuyển hướng một bước
- [ ] #3 Không còn API hay màn nào cho việc đã bị quyết định 2026-12-10 loại bỏ
- [ ] #4 Plan 26 cập nhật changelog và trạng thái khi xong
<!-- AC:END -->
