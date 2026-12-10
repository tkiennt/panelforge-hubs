---
id: TASK-77.3
title: >-
  [Màn 4 cấp] CUX-03. [FE] Writer thấy đúng việc kịch bản ở Tổng quan studio và
  Khung chương
status: Done
assignee: []
created_date: '2026-12-10T09:10:03Z'
updated_date: '2026-12-10T09:42:50Z'
labels:
  - writer
  - fe
  - bug
dependencies: []
parent_task_id: TASK-77
priority: high
type: bug
ordinal: 471000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Việc của Writer là kịch bản, không phải ô lưới, nên nhiều chỗ chỉ đếm ô lưới đều báo sai cho Writer. Trên app thật (Writer seed, studio Toei Animation): khối "Series của tôi" ở Tổng quan studio ghi "Việc theo chương: Chưa có việc" ở cả 5 series, dù Writer có 9 kịch bản cần viết (`shared/views/studio-overview/ContributorStudioOverview.tsx`, cột dùng `myCells`). Ở Khung chương, tab "Viết kịch bản" chỉ có tiêu đề "Việc được giao" với phần thân rỗng. Cùng một đích (bàn viết) có ba nút: nút "Viết kịch bản" trên tab, nút trong tab Kịch bản và "Mở bàn viết". Ở /my-work, mọi chương kịch bản bản nháp đều là "Làm tiếp" và tính vào "Đang làm", kể cả chương chưa từng mở.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 "Series của tôi" ở Tổng quan studio hiện số kịch bản cần viết/đã gửi của Writer, không ghi "Chưa có việc" khi có kịch bản mở
- [x] #2 Tab việc của Writer ở Khung chương hiện trạng thái kịch bản (Đang viết / Đã gửi / Đã khoá), hạn viết và số góp ý mở
- [x] #3 Khung chương chỉ còn một nút mở bàn viết, nhãn khác tên tab
- [x] #4 Chương Writer chưa mở lần nào hiện "Bắt đầu", không tính vào "Đang làm" (nếu cần BE trả thêm cờ thì ghi Hợp đồng API vào task)
- [x] #5 Test cho Writer không có ô lưới ở Tổng quan studio và Khung chương
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Hop dong API can BE bo sung: GET /api/me/work -> scriptChapters[] can them co hasStarted: boolean de phan biet chuong Draft chua mo lan nao (hien Bat dau, khong tinh vao Dang lam).
<!-- SECTION:NOTES:END -->
