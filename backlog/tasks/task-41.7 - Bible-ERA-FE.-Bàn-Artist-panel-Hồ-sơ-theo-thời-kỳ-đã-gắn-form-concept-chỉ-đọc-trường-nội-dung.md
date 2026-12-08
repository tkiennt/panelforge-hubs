---
id: TASK-41.7
title: >-
  [Bible] ERA-FE. Bàn Artist: panel Hồ sơ theo thời kỳ đã gắn, form concept chỉ
  đọc trường nội dung
status: Done
assignee: []
created_date: '2026-12-07T05:12:58Z'
updated_date: '2026-12-07T07:00:10Z'
labels:
  - bible
  - era
  - fe
  - artist
dependencies: []
references:
  - TASK-41.6
  - panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx
  - panelforge-fe/src/shared/features/series-bible/SeriesBibleView.tsx
parent_task_id: TASK-41
priority: low
type: bug
ordinal: 386000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hai lệch nhỏ còn lại sau TASK-41.6, phát hiện khi chạy tay bàn Artist ở Dragonball Ch2 ngày 2026-12-05. Thứ nhất, panel tra cứu "Hồ sơ" ở rail trái bàn Artist vẫn hiện bản mặc định của nhân vật (ví dụ GOKU "Mặc định (v2)") thay vì bản thời kỳ chương đã gắn (GOKU "Thiếu niên"), trong khi model sheet theo từng panel đã đúng; Artist có thể vẽ theo sai thời kỳ. Thứ hai, BE (commit `9d77fecd`) đã quyết định Artist không sửa định nghĩa mục khi nộp concept: Name, Description, Age, ArtistNotes và các trường nội dung khác do Writer định nghĩa và bị BE bỏ qua; nhưng form nộp concept ở FE vẫn cho Artist gõ vào các trường đó, nên Artist tưởng mình đã sửa mà thực ra không có gì được lưu.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Panel Hồ sơ ở rail trái bàn Artist hiện đúng bản thời kỳ mà chương đang gắn cho từng nhân vật, khớp với model sheet theo panel
- [x] #2 Nhân vật chưa gắn thời kỳ thì panel Hồ sơ hiện bản đang kế thừa, giống quy tắc của Gate/cast
- [x] #3 Form nộp concept của Artist hiển thị các trường nội dung của Writer ở dạng chỉ đọc; Artist chỉ thao tác được ảnh concept và phần dành cho Artist
- [x] #4 Chuỗi giao diện mới có đủ vi/en; có test cho hai thay đổi
<!-- AC:END -->
