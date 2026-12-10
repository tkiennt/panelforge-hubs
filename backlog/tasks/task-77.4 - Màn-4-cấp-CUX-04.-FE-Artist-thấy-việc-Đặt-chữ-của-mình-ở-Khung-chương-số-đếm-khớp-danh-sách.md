---
id: TASK-77.4
title: >-
  [Màn 4 cấp] CUX-04. [FE] Artist thấy việc Đặt chữ của mình ở Khung chương, số
  đếm khớp danh sách
status: Done
assignee: []
created_date: '2026-12-10T09:10:10Z'
updated_date: '2026-12-10T09:42:58Z'
labels:
  - artist
  - fe
  - bug
dependencies: []
parent_task_id: TASK-77
priority: high
type: bug
ordinal: 472000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BR-31 cho phép giao việc Đặt chữ cho Artist. Trên app thật (Artist seed, Dragonball Ch.7): bộ chọn chương ghi "Việc của bạn: 4", tab Vẽ chỉ liệt kê 3 dòng (Phác thảo, Đi nét, Lên màu). Việc Đặt chữ bị lọc khỏi tab vì cấu hình vai Artist loại công đoạn chữ (`shared/features/production/contributorChapterConfig.ts`), còn bộ đếm dùng mọi việc của series. Kết quả là Artist không có lối vào việc Đặt chữ ở cấp chương.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Việc Đặt chữ giao cho Artist hiện trong Khung chương của Artist và mở đúng bàn chữ
- [x] #2 Số "Việc của bạn" trên bộ chọn chương bằng số dòng việc hiện trong khung chương của vai đó (cả Writer, Artist, Letterer)
- [x] #3 Test cho Artist có lô Đặt chữ
<!-- AC:END -->
