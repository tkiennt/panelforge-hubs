---
id: TASK-65.2
title: P2 Công việc cá nhân và xu hướng nâng cao
status: Done
assignee:
  - '@codex'
created_date: '2026-12-09T03:15:33Z'
updated_date: '2026-12-09T04:00:19Z'
labels: []
dependencies: []
parent_task_id: TASK-65
priority: low
ordinal: 427000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mở rộng báo cáo 09/12, theo phạm vi vai trò và dữ liệu lịch sử khả dụng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Việc theo trạng thái, hạn 7 ngày và tiến độ Writer, Artist, Letterer.
- [x] #2 Dự báo dung lượng từ lịch sử, so sánh hiệu quả thương mại, tăng trưởng KPI, gói Studio và email.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Thống kê trên việc đang mở theo bộ lọc, trạng thái, vai trò và hạn bảy ngày. 2. So sánh RPM, biến động tuần, email, số lượt mua gói đã duyệt. 3. Ước tính ngày đầy theo dung lượng tệp còn lưu tạo trong 28 ngày gần đây, loại hạn mức vô hạn và mẫu quá ít. 4. Kiểm thử theo phạm vi.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Bổ sung việc theo vai trò, trạng thái, hạn 7 ngày, so sánh RPM, biến động theo tuần, gói, email và dự báo dung lượng. Ước tính từ tệp tạo trong 28 ngày còn lưu, không phải lịch sử dung lượng ròng. BE 4de3b0a1, FE e43d6623. Tổng kiểm thử theo module cho hai task đạt 154 BE và 85 FE. TypeScript và Vite build thành công. Chưa kiểm thử với giao dịch ngân hàng thật.
<!-- SECTION:FINAL_SUMMARY:END -->
