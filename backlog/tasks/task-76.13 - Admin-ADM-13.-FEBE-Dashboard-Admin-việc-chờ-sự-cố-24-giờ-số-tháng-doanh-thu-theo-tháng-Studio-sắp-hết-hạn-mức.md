---
id: TASK-76.13
title: >-
  [Admin] ADM-13. [FE+BE] Dashboard Admin: việc chờ, sự cố 24 giờ, số tháng,
  doanh thu theo tháng, Studio sắp hết hạn mức
status: To Do
assignee: []
created_date: '2026-12-10T08:16:15Z'
updated_date: '2026-12-10T08:40:48Z'
labels:
  - admin
  - frontend
  - backend
  - dashboard
dependencies:
  - TASK-76.4
  - TASK-76.6
  - TASK-76.7
  - TASK-76.8
  - TASK-76.18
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
Dashboard hiện có số liệu thật nhưng xếp theo kiểu tường KPI: khối lối tắt lặp sidebar, biểu đồ top Studio trùng màn Tài nguyên, thẻ số admin/thành viên không dẫn tới quyết định nào, khối xu hướng 8 tuần (OperationsInsights) mà Kiên quyết định bỏ ngày 2026-12-10, thiếu tiền nạp Ví và tín hiệu tiền vào lỗi. Admin mở dashboard để biết có việc gì phải làm và có gì hỏng; nên xếp theo đúng thứ tự đó. Bố cục ở plan 26 §6, luật biểu đồ Hallmark ở §4 (không tường KPI, không donut, không đồng hồ).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Khối Việc chờ bạn chỉ hiện dòng có số lớn hơn 0, mỗi dòng mở đúng màn xử lý; không có việc thì một dòng 'Không có việc chờ'
- [ ] #2 Khối Tháng này có 4 ô số (tiền nạp Ví, doanh thu bán gói, token AI chữ kèm chi phí USD, dung lượng R2), không kèm đường xu hướng hay so kỳ trước
- [ ] #3 Khối Sự cố 24 giờ có 6 ô; ô bằng 0 hiển thị mờ, ô lớn hơn 0 có link tới màn chi tiết
- [ ] #4 Bảng Studio sắp hết hạn mức có BulletBar và số ngày còn lại
- [ ] #5 Bỏ khối lối tắt, biểu đồ top Studio theo %, thẻ số admin/thành viên và OperationsInsights; không còn chuỗi ghi cứng ngoài file locale
- [ ] #6 API system-stats gỡ weeks, planSales và tham số start/end, giữ forecasts; test BE liên quan cập nhật
- [ ] #7 Mỗi nguồn lỗi riêng thì khối đó hiện trạng thái lỗi có thử lại, các khối khác vẫn hiện
- [ ] #8 Ảnh chụp 1440 và 390, sáng và tối đính vào task; dotnet build, typecheck, i18n:check và test view xanh
- [ ] #9 Khối Doanh thu theo tháng vẽ cột 12 tháng gần nhất, mỗi cột xếp chồng Nạp Ví và Bán gói, tổng ghi trên đầu cột, gốc 0, cột tối đa 24px, một trục y; tháng hiện tại ghi 'đến hôm nay'; mở khoá chương không cộng vào cột
- [ ] #10 Khối Việc chờ bạn không có dòng yêu cầu tăng hạn mức
- [ ] #11 Ô Dung lượng R2 lấy từ bản đo R2 thật (ADM-18), ghi thời điểm đo, không có mẫu số dung lượng tối đa
<!-- AC:END -->
