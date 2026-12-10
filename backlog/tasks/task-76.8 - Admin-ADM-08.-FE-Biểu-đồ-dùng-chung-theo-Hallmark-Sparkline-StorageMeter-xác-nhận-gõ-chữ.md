---
id: TASK-76.8
title: >-
  [Admin] ADM-08. [FE] Biểu đồ dùng chung theo Hallmark: Sparkline,
  StorageMeter, xác nhận gõ chữ
status: To Do
assignee: []
created_date: '2026-12-10T08:15:06Z'
labels:
  - admin
  - frontend
  - ui
dependencies: []
references:
  - https://lucianlabs.dev/uxui-prompt/#098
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
Dashboard và các màn Admin mới cần ba thứ `src/shared/ui` chưa có: đường xu hướng nhỏ trong ô số (KpiCard có ô `visual` nhưng chưa có sparkline), thanh ngang xếp chồng cho kho tài nguyên (đã dùng / đã chia / còn trống), và hộp xác nhận phải gõ lại tên cho việc không hoàn tác (xoá file mồ côi R2, thu quyền tạo Studio). Kiên chọn Hallmark data-viz cho biểu đồ và Lucian UX/UI cho phần tử: lấy Lucian #098 (đường xu hướng), #472 (storage meter), #269 (gõ tên để xác nhận). Các biểu đồ đã có (StatLineChart, HBarList, StackedBarChart, BulletBar) cũng phải khớp luật Hallmark ở plan 26 §4, vì hiện chưa ai đối chiếu.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có primitive Sparkline port từ Lucian #098: không trục, không lưới, một màu nhấn, tô mờ dần, nhãn truy cập mô tả xu hướng; dùng được trong KpiCard
- [ ] #2 Có primitive StorageMeter port từ Lucian #472 nhận danh sách đoạn và tổng, nhãn và số không mang màu dữ liệu
- [ ] #3 ConfirmDialog có tuỳ chọn bắt gõ đúng một chuỗi mới bật nút xác nhận (theo Lucian #269), mặc định tắt, không đổi hành vi chỗ đang dùng
- [ ] #4 StatLineChart, HBarList, StackedBarChart, BulletBar đối chiếu bảng plan 26 §4 (gốc 0, một trục y, lưới liền 3-5 đường, đường 2px, tabular-nums, chữ không mang màu dữ liệu); chỗ lệch được sửa theo OCP
- [ ] #5 StatLineChart vẽ được hai chuỗi cùng đơn vị (chuỗi thứ hai cùng sắc cam, sáng hơn), mặc định vẫn một chuỗi
- [ ] #6 Mọi chuyển động có nhánh prefers-reduced-motion; file port giữ dòng license Lucian; đúng chế độ sáng và tối
- [ ] #7 Test primitive và npm run typecheck xanh
<!-- AC:END -->
