---
id: TASK-21.9
title: >-
  Letterer: bàn chữ đếm bóng đúng và không đặt thoại trang khác lên trang đang
  mở
status: To Do
assignee: []
created_date: '2026-12-02T16:56:29Z'
labels:
  - letterer
  - fe
dependencies: []
parent_task_id: TASK-21
priority: high
type: bug
ordinal: 130000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12, bàn chữ /series/{id}/letterer/desk?chapter=…&page=2 (Dragonball Ch.3, letterer@ seed). Thanh trên ghi "Trang 2 · 5/5 đã đặt" nhưng danh sách trang bên trái ghi "Trang 2 · 0/5 bóng · Đang làm": hai số mâu thuẫn trên cùng màn. Ngăn "Thoại & SFX" của Trang 2 có cả dòng 16, 17 thuộc "TRANG 3 · KHUNG 3", và hai bóng này đang nằm trên khung 3 của Trang 2, đè lên chữ vẽ sẵn ("Bây giờ đi ăn được chưa?", "Được rồi, đồ ham ăn!"). Nút "Vùng cấm (0)" tô cam đặc như nút chính, tranh chỗ với "Nộp duyệt chữ". Mỗi dòng thoại có hậu tố "(Mặc định)" của biến thể nhân vật, gây rối. Có thể là dữ liệu seed đặt nhầm trang; người làm cần xác minh trước khi sửa code, và nếu là dữ liệu thì bàn chữ vẫn phải cảnh báo dòng thuộc trang khác.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Số bóng đã đặt của một trang giống nhau ở thanh trên và danh sách trang
- [ ] #2 Ngăn Trang này chỉ liệt kê dòng kịch bản của trang đang mở; dòng của trang khác đã bị đặt lên trang này được đánh dấu cảnh báo kèm cách gỡ
- [ ] #3 Nút Vùng cấm dùng kiểu nút phụ; Nộp duyệt chữ là nút chính duy nhất trên thanh trên
- [ ] #4 Hậu tố biến thể nhân vật chỉ hiện khi khác biến thể mặc định
- [ ] #5 Ghi vào task nguyên nhân (dữ liệu hay code) của ca Dragonball Ch.3 Trang 2
- [ ] #6 Test cho đếm bóng theo trang và lọc dòng theo trang
<!-- AC:END -->
