---
id: TASK-42.3
title: >-
  [Màn 4 cấp] CTR-03. [FE] Cấp 1 Bàn việc của tôi, Cấp 2 Tổng quan studio gộp
  mọi vai, Lịch hạn chung
status: To Do
assignee: []
created_date: '2026-12-05T08:01:42Z'
updated_date: '2026-12-05T09:03:21Z'
labels:
  - fe
  - ui
  - writer
  - artist
  - letterer
dependencies:
  - TASK-42.1
  - TASK-42.2
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: high
type: feature
ordinal: 336000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Người làm cho nhiều studio cần một chỗ thấy mọi việc (cấp 1, /my-work), và trong một studio cần thấy mình ở series nào với vai gì, phần của mình tới đâu (cấp 2, /workspaces/:ws). Hiện cấp studio của Writer/Artist chỉ là danh sách series thẻ to, Letterer có màn riêng ở /overview, Lịch hạn có hai khuôn. Vì vai gán theo series (D10), hai cấp này gộp mọi vai của người dùng. Khối, route, wireframe: plan 17 §3.2, §3.3, §5.1, §5.2. Chờ Kiên chốt Q1, Q3, Q8.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 /my-work có KPI Cần sửa, Đang làm, Có thể bắt đầu, Quá hạn (bấm để lọc), danh sách việc nhóm theo hạn có chip studio/series/vai, hạn 14 ngày tới, thông báo chưa đọc và danh sách studio của tôi theo kết quả Q8
- [ ] #2 /workspaces/:ws hiển cùng một màn tổng quan cho Writer, Artist, Letterer: việc cần làm tối đa 8 dòng, bảng Series của tôi có chip vai và thanh phần của tôi 5 trạng thái, hạn sắp tới
- [ ] #3 Người giữ hai vai khác nhau ở hai series cùng studio thấy cả hai series với đúng vai từng series
- [ ] #4 /workspaces/:ws/overview chuyển hướng một bước về tổng quan studio, giữ tham số
- [ ] #5 Lịch hạn studio dùng một màn chung cho ba vai, gộp hạn kịch bản của Writer và hạn ô lưới của Artist/Letterer
- [ ] #6 Khối không có số liệu thật thì ẩn; có trạng thái tải, lỗi, rỗng; chuỗi vi và en; theo DESIGN_RULES
- [ ] #7 Có test cho hai màn và cho chuyển hướng /overview
<!-- AC:END -->
