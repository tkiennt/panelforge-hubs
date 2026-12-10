---
id: TASK-77.2
title: >-
  [Màn 4 cấp] CUX-02. [FE] Ô chưa bắt đầu được hiện "Chờ công đoạn trước" thay
  cho nút Bắt đầu
status: Done
assignee: []
created_date: '2026-12-10T09:09:56Z'
updated_date: '2026-12-10T09:42:41Z'
labels:
  - artist
  - letterer
  - fe
  - bug
dependencies: []
parent_task_id: TASK-77
priority: high
type: bug
ordinal: 470000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BR-19: công đoạn sau chỉ bắt đầu khi công đoạn trước trực tiếp đã duyệt. Danh sách việc lại hiện nút "Bắt đầu" cho mọi ô chưa làm, không xét ô đó có bắt đầu được không (nhãn nút ở `shared/features/my-todos/myWorkBoard.ts` `todoActionKey`; trạng thái dòng ở `MyTodoList.tsx` `stateOf` không có trạng thái chờ). Trên app thật: Artist có 13 nút "Bắt đầu" trong khi ô "Có thể bắt đầu" ghi 8. Dòng "Đi nét · Ch.7" nằm trong nhóm Quá hạn với nút "Bắt đầu" khi Phác thảo còn đang làm. Letterer: /my-work ghi "Đặt chữ · Dragonball Ch.1 · Trang 2 · Bắt đầu", vào khung chương thì trang đó "Đang khoá" mà không nói chờ gì. Tab Vẽ ở khung chương cũng hiện "Đi nét · Chưa làm" kèm nút mở bàn vẽ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ở /my-work, Tổng quan studio và Tổng quan series, việc chưa bắt đầu được hiện trạng thái "Chờ {công đoạn trước}" và không có nút chính "Bắt đầu"
- [x] #2 Số nút "Bắt đầu" trên danh sách bằng con số ô "Có thể bắt đầu" với cùng bộ lọc
- [x] #3 Tab Vẽ (Artist) và tab Đặt chữ (Letterer) của khung chương ghi rõ trang/công đoạn đang chờ gì, không chỉ "Đang khoá"
- [x] #4 Việc chờ công đoạn trước không tính vào số "việc cần bạn" trên tiêu đề
- [x] #5 Test cho ô có và không có `isStartable` ở danh sách việc
<!-- AC:END -->
