---
id: TASK-76.8
title: >-
  [Admin] ADM-08. [FE] Biểu đồ dùng chung theo Hallmark: StorageMeter, xác nhận
  gõ chữ
status: To Do
assignee: []
created_date: '2026-12-10T08:15:06Z'
updated_date: '2026-12-10T08:26:11Z'
labels:
  - admin
  - frontend
  - ui
dependencies: []
references:
  - https://lucianlabs.dev/uxui-prompt/#472
  - https://lucianlabs.dev/uxui-prompt/#269
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
  - .agents/skills/hallmark/references/data-viz.md
  - .agents/skills/lucian-uxui/SKILL.md
  - .agents/skills/lucian-uxui/references/porting.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-76
priority: high
type: enhancement
ordinal: 457000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các màn Admin mới cần hai thứ `src/shared/ui` chưa có: thanh ngang xếp chồng cho kho tài nguyên (đã dùng / đã chia / còn trống) và hộp xác nhận phải gõ lại tên cho việc không hoàn tác (xoá file mồ côi R2, thu quyền tạo Studio). Kiên chọn Hallmark data-viz cho biểu đồ và Lucian UX/UI cho phần tử: lấy Lucian #472 (storage meter) và #269 (gõ tên để xác nhận). Các biểu đồ đã có (StatLineChart, HBarList, StackedBarChart, BulletBar) cũng phải khớp luật Hallmark ở plan 26 §4, vì hiện chưa ai đối chiếu. Kiên bỏ phần xu hướng 8 tuần nên không làm sparkline.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có primitive StorageMeter port từ Lucian #472 nhận danh sách đoạn và tổng, nhãn và số không mang màu dữ liệu
- [ ] #2 ConfirmDialog có tuỳ chọn bắt gõ đúng một chuỗi mới bật nút xác nhận (theo Lucian #269), mặc định tắt, không đổi hành vi chỗ đang dùng
- [ ] #3 StatLineChart, HBarList, StackedBarChart, BulletBar đối chiếu bảng plan 26 §4 (gốc 0, một trục y, lưới liền 3-5 đường, đường 2px, tabular-nums, chữ không mang màu dữ liệu); chỗ lệch được sửa theo OCP
- [ ] #4 Mọi chuyển động có nhánh prefers-reduced-motion; file port giữ dòng license Lucian; đúng chế độ sáng và tối
- [ ] #5 Test primitive và npm run typecheck xanh
<!-- AC:END -->
