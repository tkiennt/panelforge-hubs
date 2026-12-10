---
id: TASK-76
title: >-
  [Admin] ADM. Xây lại cổng Admin: màn riêng theo nhóm, ngoại lệ tiền vào,
  dashboard theo Hallmark
status: In Progress
assignee: []
created_date: '2026-12-10T08:13:02Z'
updated_date: '2026-12-10T08:50:20Z'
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
Cổng Admin hiện là một route `/admin?tab=` với 12 tab. Có API mà không có màn (khoá người dùng, cấp quyền tạo Studio, hoàn Ví), có màn mà không còn việc (duyệt gói), hạn mức sửa ở 3 chỗ, tiền vào SePay bỏ qua chỉ nằm trong log, dashboard thiếu tiền nạp Ví.

Mục tiêu: Admin chỉ cấu hình, quyết định theo ca và xử lý ngoại lệ. Mỗi màn có đường dẫn riêng, biểu đồ theo Hallmark, phần tử theo primitive sẵn có hoặc Lucian.

Quyết định (Kiên, 2026-12-10) ở plan 26 §2: Q1–Q8, quyền tạo Studio đã cấp không thu hồi, hạn mức chỉ mua bằng gói, dung lượng R2 đo thật, tuyến AI chọn từ cấu hình Gemini/OpenAI. Luật chống AI slop ở §9a.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi subtask TASK-76.1..76.19 ở trạng thái Done
- [ ] #2 Cổng Admin dùng đường dẫn /admin/<mục>, đường cũ ?tab= chuyển hướng một bước
- [ ] #3 Không còn API hay màn nào cho việc đã bị quyết định 2026-12-10 loại bỏ
- [ ] #4 Plan 26 cập nhật changelog và trạng thái khi xong
- [ ] #5 Mọi màn và code ADM qua luật chống AI slop ở plan 26 §9a: không dòng mô tả/chú thích giải thích dài trên màn, không số ảo, không comment kể lại code
<!-- AC:END -->
