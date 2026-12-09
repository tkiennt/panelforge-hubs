---
id: TASK-65.1
title: P1 Phân tích chất lượng, sản xuất và độc giả
status: Done
assignee:
  - '@codex'
created_date: '2026-12-09T03:15:32Z'
updated_date: '2026-12-09T04:00:17Z'
labels: []
dependencies: []
parent_task_id: TASK-65
priority: medium
ordinal: 426000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mở rộng báo cáo 09/12, theo phạm vi vai trò và dữ liệu lịch sử khả dụng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Duyệt lần đầu, tuổi hàng chờ, tiến độ theo lịch và theo Era.
- [x] #2 Lượt đọc, độc giả duy nhất, đọc hết, thời gian, Web/Mobile, đánh giá và doanh thu theo ngôn ngữ.
- [x] #3 Theo dõi lỗi dịch, quota, lượt gọi AI theo kỳ, tăng trưởng Studio, tài khoản và lưu trữ.
- [x] #4 Admin chỉ xem và đối soát gói Studio, gói tài nguyên. Producer/Owner duyệt đơn chuyển vào Studio, Publisher xem theo Studio và quản lý giá, phát hành.
- [x] #5 Xác nhận mua truyện tự động ghi doanh thu Studio và mở đúng ấn bản một lần. Nạp ví tự động, không hoàn ví thủ công từ Admin.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Bổ sung review-stats với tỷ lệ duyệt lần đầu theo lần nộp đầu đã quyết định, tuổi hàng chờ, lịch phát hành và Era. 2. Thêm lựa chọn chỉ số Reader và so sánh doanh thu theo ngôn ngữ. 3. Tổng hợp tám tuần UTC đã kết thúc cho Admin, gồm AI, dịch và dung lượng tệp còn lưu. 4. Kiểm thử EF, DOM, typecheck và build.

Đồng bộ phạm vi báo cáo qua sidebar, đường dẫn, API và kiểm thử quyền. Kiểm tra Q52 với luồng đối soát hiện hành.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Yêu cầu bổ sung ngày 09/12: Admin quản lý tiền mua gói, Producer và Publisher quản lý tiền ấn bản trong Studio. UI hiện lộ báo cáo 360 qua tab analytics và PaymentLedger(null), Publisher có thẻ doanh thu gói. API Publisher, workspace và sổ nền tảng cần giới hạn đồng bộ.

Chốt ngày 09/12. Giữ nguyên cấu hình tài khoản và định tuyến ngân hàng. Ghi nhận vào Studio là doanh thu giao dịch ChapterUnlock đã duyệt, không tạo ví rút tiền hoặc lệnh chuyển khoản mới.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Bổ sung biểu đồ chất lượng duyệt, tuổi hàng chờ, lịch, Era, thống kê đọc và vận hành. Tách API và màn hình mua gói của Admin khỏi doanh thu ấn bản. Đã kiểm thử SePay gửi lặp chỉ tạo một lượt mở và một khoản doanh thu Studio. Giữ định tuyến tài khoản hiện tại. BE 4de3b0a1, FE e43d6623. Tổng kiểm thử theo module cho hai task đạt 154 BE và 85 FE. TypeScript và Vite build thành công. Chưa kiểm thử với giao dịch ngân hàng thật.
<!-- SECTION:FINAL_SUMMARY:END -->
