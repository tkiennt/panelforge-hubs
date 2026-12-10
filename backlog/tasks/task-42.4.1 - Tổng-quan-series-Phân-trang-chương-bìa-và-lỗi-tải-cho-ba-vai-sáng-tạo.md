---
id: TASK-42.4.1
title: '[Tổng quan series] Phân trang chương, bìa và lỗi tải cho ba vai sáng tạo'
status: Done
assignee:
  - '@codex'
created_date: '2026-12-10T07:30:54Z'
updated_date: '2026-12-10T08:02:04Z'
labels: []
dependencies: []
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-42.4
type: bug
ordinal: 448000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Writer, Artist và Letterer bị thiếu chương sau trang đầu, thiếu bìa ở tiêu đề Series và nhận thông báo phân quyền sai khi API chi tiết Series trả 500.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Duyệt được các trang chương sau trang đầu trên Tổng quan Series của cả ba vai.
- [x] #2 Header dùng ảnh bìa Series và dùng bìa screentone khi thiếu ảnh hoặc tải ảnh thất bại.
- [x] #3 Overview trực tiếp và đường dẫn Dashboard cũ hiển thị lỗi tải khi API chi tiết Series trả 500, đồng thời giữ xử lý từ chối truy cập.
- [x] #4 Các kiểm thử frontend liên quan đạt.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Phân trang bảng chương qua API, lưu vị trí trang trong URL và tái dùng nút chung.
2. Giữ đúng chương đích khi mở chương ngoài danh sách đầu ở khung sản xuất.
3. Thêm bìa 56 px vào PageHeader bằng AuthenticatedImage và ScreentoneCover.
4. Dùng lại thông báo lỗi tải Series trên Overview và Dashboard cũ, giữ xử lý từ chối truy cập.
5. Kiểm thử phân trang, mở chương 101, bìa và trạng thái lỗi; chạy test frontend, typecheck và i18n.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chromium dùng API mô phỏng với series 101 chương. Cả ba vai chuyển tới trang 6 và bấm để mở đúng Chương 101. Đã xác minh ảnh bìa hợp lệ, ảnh lỗi và trường hợp thiếu ảnh ở 390 px và 1440 px.

API chi tiết Series trả 500 hiển thị lỗi tải tại Overview và Dashboard cũ. HTTP 403 hiển thị thông báo từ chối truy cập.

Typecheck và i18n đạt. Lượt Vitest mở rộng đạt 187/188 với một ca cũ điều hướng vào desk bị hết thời gian chờ. Hai ca Artist/Writer của cùng kịch bản đạt khi chạy riêng với thời gian chờ khung chương dài hơn, giữ nguyên các assert.

Xác minh lại theo yêu cầu: ca điều hướng Artist/Writer chờ đúng chương và bàn làm việc tại từng điểm đến tải lười, kể cả khi quay về. Một lượt Vitest chạy cả 11 tệp đạt 188/188 ca, trong 93,43 giây.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Frontend 99e49d8c. Overview của Writer, Artist và Letterer dùng 20 chương/trang, giữ trang trong URL và mở đúng chương ngoài 100 chương đầu. Header dùng ảnh bìa Series hoặc screentone. Overview và Dashboard cũ hiển thị lỗi tải với HTTP 500 và giữ trạng thái từ chối truy cập với 403. Chromium xác nhận luồng mở chương 101 ở cả ba vai. Đã chạy Vitest liên quan, kiểm tra kiểu và i18n.
<!-- SECTION:FINAL_SUMMARY:END -->
