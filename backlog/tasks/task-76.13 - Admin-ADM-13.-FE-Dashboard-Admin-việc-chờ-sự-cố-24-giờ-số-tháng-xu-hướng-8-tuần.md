---
id: TASK-76.13
title: >-
  [Admin] ADM-13. [FE] Dashboard Admin: việc chờ, sự cố 24 giờ, số tháng, xu
  hướng 8 tuần
status: To Do
assignee: []
created_date: '2026-12-10T08:16:15Z'
labels:
  - admin
  - frontend
  - dashboard
dependencies:
  - TASK-76.4
  - TASK-76.6
  - TASK-76.7
  - TASK-76.8
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
  - .agents/skills/hallmark/references/data-viz.md
parent_task_id: TASK-76
priority: high
type: feature
ordinal: 462000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dashboard hiện có số liệu thật nhưng xếp theo kiểu tường KPI: khối lối tắt lặp sidebar, biểu đồ top Studio trùng màn Tài nguyên, thẻ số admin/thành viên không dẫn tới quyết định nào, thiếu tiền nạp Ví và tín hiệu tiền vào lỗi, và một số chuỗi ghi cứng vi/en. Admin mở dashboard để biết có việc gì phải làm và có gì hỏng; nên xếp theo đúng thứ tự đó. Bố cục ở plan 26 §6, luật biểu đồ Hallmark ở §4 (một số chính, một biểu đồ hỗ trợ, một bảng; không tường KPI, không donut, không đồng hồ).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Khối Việc chờ bạn chỉ hiện dòng có số lớn hơn 0, mỗi dòng mở đúng màn xử lý; không có việc thì một dòng 'Không có việc chờ'
- [ ] #2 Khối Tháng này có 4 ô số (tiền nạp Ví, doanh thu bán gói, token AI chữ kèm chi phí USD, dung lượng R2), mỗi ô có sparkline 8 tuần
- [ ] #3 Khối Sự cố 24 giờ có 6 ô; ô bằng 0 hiển thị mờ, ô lớn hơn 0 có link tới màn chi tiết
- [ ] #4 Khối Xu hướng 8 tuần có một đường người dùng mới và Studio mới, và bảng Studio sắp hết hạn mức có BulletBar và số ngày còn lại
- [ ] #5 Bỏ khối lối tắt, biểu đồ top Studio theo % và thẻ số admin/thành viên; không còn chuỗi ghi cứng ngoài file locale
- [ ] #6 Mỗi nguồn lỗi riêng thì khối đó hiện trạng thái lỗi có thử lại, các khối khác vẫn hiện
- [ ] #7 Ảnh chụp 1440 và 390, sáng và tối đính vào task; typecheck, i18n:check và test view xanh
<!-- AC:END -->
