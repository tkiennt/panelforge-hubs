---
id: TASK-10.8
title: >-
  TRN-G. [FE] Producer: Cài đặt dịch của Series + ô quota + tiến độ dịch
  (TRN-12, TRN-18, phần Producer TRN-14)
status: Done
assignee: []
created_date: '2026-11-30T06:41:38Z'
updated_date: '2026-12-02T05:14:48Z'
labels:
  - translation
  - frontend
  - producer
dependencies:
  - TASK-10.5
  - TASK-10.6
  - TASK-8.10
  - TASK-8.8
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 258000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Giữ đơn giản, gắn vào màn Producer mới của TASK-8, không tạo trang riêng:
- Cài đặt dịch: một mục trong P05/P10 Cài đặt Series (TASK-8.10): chọn 1 trong 3 chiến lược (radio), provider chính + thứ tự dự phòng (danh sách kéo/↑↓), 2 công tắc (Ngữ cảnh Bible, Vừa bóng thoại). Timeout/retry/expansion ratio để mục "Nâng cao" thu gọn. Nút Kiểm tra provider. Ngôn ngữ đích dùng lại cài đặt ngôn ngữ phát hành đã có (prod-07), không lặp.
- Ô quota chỉ đọc (ký tự, token: đã dùng/hạn mức/trạng thái) trên P01/P06 Tổng quan (TASK-8.8).
- Tiến độ dịch theo ngôn ngữ (số trang theo trạng thái, %): mở rộng `ChapterLanguageEditions` / tổng quan series hiện có.
- Approve ấn bản giữ nút hiện có; Publish vẫn ở Publisher.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Lưu/đọc cấu hình dịch Series từ API thật, xử lý 409
- [x] #2 Chỉ chọn được provider Admin đang bật
- [x] #3 Ô quota chỉ đọc, số khớp Admin
- [x] #4 Tiến độ theo ngôn ngữ cập nhật sau mỗi lần duyệt
- [x] #5 typecheck + i18n:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo TASK-10.1 (2, 3, 7, 9):
- Ô quota chỉ đọc: 2 meter ký tự/token, đã dùng/hạn mức/còn lại, chu kỳ (01 → cuối tháng), trạng thái Available/Near Limit/Exhausted/Not Configured; khi Exhausted ghi rõ chế độ nào không chạy được (vd hết token → Tinh chỉnh AI tắt).
- Tiến độ theo ngôn ngữ: số trang NotStarted/InProgress/Submitted/Approved/ReworkRequired/Stale + %.
- Nút Duyệt ấn bản chỉ bật khi 100% trang Approved và chương gốc đã duyệt; nút Bàn giao cho Publisher. Producer KHÔNG có nút Phát hành.
- Producer không chạy dịch hàng loạt; chỉ Kiểm tra provider ở Cài đặt dịch.

Dùng API translation-config với version, provider khả dụng và probe câu mẫu. Thêm mục chỉnh chiến lược trong Cài đặt Series, hiển thị quota Studio chỉ đọc bằng cùng số liệu với Admin ở tổng quan, và tóm tắt tiến độ theo trạng thái trang trên ấn bản hiện có (làm mới khi quay lại/đổi trạng thái).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-8.3/8.8. Producer xem quota từ API thật, refresh tiến độ theo edition sau mutation. Phối hợp cache với TASK-16.6. Test Providers chờ TASK-16.2.

Ô quota chỉ đọc: dùng cùng số liệu với Admin. Tách số đã dùng và đang giữ theo provider và đơn vị, hiển thị hạn mức/số dư Studio một lần theo mỗi đơn vị dùng chung. OpenAI hiện chưa xác định đơn vị nếu chưa có số liệu từ sổ.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Cài đặt dịch Series dùng API versioned, xử lý 409 bằng tải lại, chỉ chọn provider khả dụng và kiểm tra bằng mẫu. Tổng quan Producer dùng chung quota Studio theo đơn vị, có chi tiết provider. Tiến độ trang theo ngôn ngữ dùng dữ liệu ấn bản và làm mới định kỳ. 26 test frontend, typecheck và i18n đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
