---
id: TASK-10.8
title: >-
  TRN-G. [FE] Producer: Cài đặt dịch của Series + ô quota + tiến độ dịch
  (TRN-12, TRN-18, phần Producer TRN-14)
status: To Do
assignee: []
created_date: '2026-11-30T06:41:38Z'
updated_date: '2026-12-01T05:52:51Z'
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
ordinal: 65000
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
- [ ] #1 Lưu/đọc cấu hình dịch Series từ API thật, xử lý 409
- [ ] #2 Chỉ chọn được provider Admin đang bật
- [ ] #3 Ô quota chỉ đọc, số khớp Admin
- [ ] #4 Tiến độ theo ngôn ngữ cập nhật sau mỗi lần duyệt
- [ ] #5 typecheck + i18n:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo TASK-10.1 (2, 3, 7, 9):
- Ô quota chỉ đọc: 2 meter ký tự/token, đã dùng/hạn mức/còn lại, chu kỳ (01 → cuối tháng), trạng thái Available/Near Limit/Exhausted/Not Configured; khi Exhausted ghi rõ chế độ nào không chạy được (vd hết token → Tinh chỉnh AI tắt).
- Tiến độ theo ngôn ngữ: số trang NotStarted/InProgress/Submitted/Approved/ReworkRequired/Stale + %.
- Nút Duyệt ấn bản chỉ bật khi 100% trang Approved và chương gốc đã duyệt; nút Bàn giao cho Publisher. Producer KHÔNG có nút Phát hành.
- Producer không chạy dịch hàng loạt; chỉ Kiểm tra provider ở Cài đặt dịch.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-8.3/8.8. Producer xem quota từ API thật, refresh tiến độ theo edition sau mutation. Phối hợp cache với TASK-16.6. Test Providers chờ TASK-16.2.
<!-- SECTION:NOTES:END -->
