---
id: TASK-65
title: '[STAT] Hoàn thiện thống kê và trực quan hóa PanelForge'
status: Done
assignee:
  - '@codex'
created_date: '2026-12-09T03:14:19Z'
updated_date: '2026-12-09T03:33:01Z'
labels: []
dependencies: []
priority: high
ordinal: 425000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Báo cáo 09/12/2026. Dùng dữ liệu thật, giữ phân quyền BR-32, tái sử dụng dashboard, phân biệt chưa có dữ liệu với giá trị 0.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 STAT-01 Doanh thu thật Producer theo tháng, bộ, chương và ngôn ngữ.
- [x] #2 STAT-02 Đồng bộ bộ lọc ngôn ngữ KPI và xu hướng BR-32.
- [x] #3 STAT-03 Số trang hoàn thành từng tuần theo Series.
- [x] #4 STAT-04 Nguyên nhân yêu cầu sửa cho Producer và Editor theo phạm vi.
- [x] #5 STAT-05 Điểm nghẽn công đoạn và quá hạn theo bộ.
- [x] #6 STAT-06 Canon theo trạng thái và chương bị chặn.
- [x] #7 STAT-07 Ma trận tiến độ dịch chương × ngôn ngữ.
- [x] #8 STAT-08 Xếp hạng Studio gần hạn mức từng tài nguyên.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đối chiếu quyền BR-32. Nối dữ liệu doanh thu và bộ lọc ngôn ngữ. Tổng hợp trang, lý do, công đoạn và bản dịch qua review-stats. Hiển thị Canon cùng danh sách chương bị chặn đã có và xếp hạng hạn mức. Kiểm thử theo module. Theo dõi P1, P2 ở TASK-65.1 và TASK-65.2.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
BE 062de9ac, FE bd56c7c5. API build và tsc --noEmit đạt. 21 test BE đạt. Vitest 10 file 81/81 đạt, sau khi thêm một ca quá hạn và tinh chỉnh doanh thu chạy lại 3 file Producer 29/29 đạt. Kiểm tra DOM và EF InMemory, chưa chạy trên PostgreSQL hoặc trình duyệt với dữ liệu thật.

Tuần UTC theo ContentReadyAt của các trang hiện IsContentReady. Lý do theo tháng UTC trong Series phụ trách, mã None hiển thị Chưa phân loại. Ma trận đếm trang duyệt, chờ, cần sửa tách trạng thái ấn bản. Bảng hạn mức Top 5 theo ngưỡng cấu hình, loại hạn mức vô hạn.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã hoàn thành STAT-01 đến STAT-08. Doanh thu lấy từ giao dịch mở khóa đã duyệt. Dashboard và biểu đồ dùng cùng bộ lọc ngôn ngữ. Có thống kê sản xuất, Canon, bản dịch và tài nguyên. P1, P2 theo dõi riêng.
<!-- SECTION:FINAL_SUMMARY:END -->
