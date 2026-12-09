---
id: TASK-69
title: '[Admin] Nâng cấp giao diện quản trị và báo cáo mua gói theo audit'
status: Done
assignee:
  - '@codex'
created_date: '2026-12-09T04:53:46Z'
updated_date: '2026-12-09T05:32:12Z'
labels: []
dependencies: []
priority: high
ordinal: 431000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Triển khai ADMIN-01 đến ADMIN-10. Giữ quyền tài chính Admin trong phạm vi gói Studio và tài nguyên.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Điều hướng 5 nhóm, tách gói và ngân hàng, giữ bộ lọc người dùng
- [x] #2 Phân trang, lọc trạng thái, loại và ngày giao dịch mua gói
- [x] #3 Nhật ký và CSV lọc bản ghi hệ thống trước phân trang
- [x] #4 Dashboard có KPI, doanh thu theo kỳ, loại gói, trạng thái, ưu tiên cảnh báo
- [x] #5 Điều hướng cảnh báo đến đúng Studio, yêu cầu, báo cáo AI, email và thanh toán
- [x] #6 Kiểm thử module, phân quyền và bố cục responsive
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Tách điều hướng và quản lý gói. 2. Đồng bộ API lọc giao dịch và nhật ký, tổng hợp doanh thu theo ngày. 3. Làm dashboard, bộ lọc và liên kết cảnh báo. 4. Kiểm tra DOM, bố cục, build và test theo module.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Tích hợp cục bộ vào trungkien. BE 9c1d211a qua ed5337c0, FE 75919ff0 qua f0c378fe. GET system-stats hỗ trợ start/end, bộ lọc audit dùng chung với CSV. Test BE 127 đạt. FE lần đầu 157/158, sau khi đồng bộ nhãn email chạy lại 43/43 và 12/12 ca liên quan, có trùng ca giữa các lượt. Chrome dùng dữ liệu mô phỏng ở 360/390/1440 px cho Tổng quan và Doanh thu, xác nhận quay lại danh sách giữ bộ lọc và mở cảnh báo đơn chờ. Chưa kiểm thử môi trường production.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Hoàn tất ADMIN-01 đến ADMIN-10 theo phạm vi audit. Tách gói, sổ giao dịch, ngân hàng và điều hướng 5 nhóm. Bổ sung thống kê theo kỳ, cảnh báo có đường dẫn xử lý, lọc nhật ký đồng nhất với CSV. Đã xác minh TypeScript trên trungkien, Vite build, kiểm thử module và Chrome với dữ liệu mô phỏng. Không thay đổi định tuyến ngân hàng hoặc quyền tiền ấn bản.
<!-- SECTION:FINAL_SUMMARY:END -->
