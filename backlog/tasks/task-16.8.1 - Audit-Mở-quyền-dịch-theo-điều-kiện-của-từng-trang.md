---
id: TASK-16.8.1
title: '[Audit] Mở quyền dịch theo điều kiện của từng trang'
status: Done
assignee: []
created_date: '2026-12-01T18:01:48Z'
updated_date: '2026-12-05T08:58:11Z'
labels: []
dependencies: []
parent_task_id: TASK-16.8
priority: high
type: feature
ordinal: 235000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Quy tắc cũ đợi Pencil cả chương làm Producer không thể chuẩn bị nhân sự sớm và khiến API đọc/ghi dùng các mốc khác nhau.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Producer tạo ấn bản và giao Letterer từ đầu, kể cả khi chưa có trang đủ điều kiện.
- [x] #2 Trang chỉ cho Letterer được giao sửa/nộp khi Pencil của trang đã được Editor duyệt và Letterer Original đã nộp trang; không chờ duyệt Original.
- [x] #3 Cho dùng bóng Original làm nền hoặc tạo bóng dịch riêng; thay đổi không đụng Original.
- [x] #4 Cùng một quy tắc áp dụng cho API đọc, ghi và UI; kiểm thử trang đủ điều kiện, trang chưa đủ và người không được giao.
- [x] #5 Bàn Letterer dùng chung Đặt chữ và Dịch, giữ chương/trang/zoom khi chuyển; chỉ ẩn ấn bản chưa được Producer mở, các ấn bản đã mở hiển thị cả khi trang chỉ xem.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Tách mở/giao ấn bản và readiness từng trang ở backend; áp điều kiện thống nhất cho quyền API đọc/ghi. Tận dụng LettererDeskShell và URL hiện tại, dùng isOpened cho hiển thị và readiness/assignee cho chỉ xem. Bổ sung kiểm thử theo module cho trang khóa, quyền và deep link.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kiểm thử backend bao phủ mở/giao trước khi có trang, Pencil do Producer so với Editor duyệt, Original chưa/đã nộp, Letterer khác và lớp bóng riêng. Giữ tương thích cho chương legacy đã nghiệm thu/phát hành không có lịch sử TaskGrid V3; các chương có TaskGrid dùng điều kiện từng trang. FE lấy tab từ danh sách ấn bản chương, quyền sửa từ DTO từng trang; không phụ thuộc danh sách việc của tôi.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã hợp nhất Đặt chữ/Dịch trong bàn Letterer hiện có. Chỉ các ấn bản được Producer mở xuất hiện trong bộ chọn, kể cả khi trang chỉ xem. Backend cho Producer mở/giao sớm, kiểm tra Pencil do Editor duyệt và Letterer Original đã nộp trước khi sửa/nộp theo trang; bản dịch dùng lớp riêng. Backend 58/58, frontend module artwork 336/336, hai bộ Letterer chạy lại 19/19, typecheck, i18n parity và git diff --check đạt. Kiểm thử giao diện qua Vitest DOM, chưa kiểm thử trình duyệt với dữ liệu thật.
<!-- SECTION:FINAL_SUMMARY:END -->
