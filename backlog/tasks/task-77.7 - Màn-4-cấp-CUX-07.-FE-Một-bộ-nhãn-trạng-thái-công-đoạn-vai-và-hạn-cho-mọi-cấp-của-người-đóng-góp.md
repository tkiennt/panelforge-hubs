---
id: TASK-77.7
title: >-
  [Màn 4 cấp] CUX-07. [FE] Một bộ nhãn trạng thái, công đoạn, vai và hạn cho mọi
  cấp của người đóng góp
status: Done
assignee: []
created_date: '2026-12-10T09:10:27Z'
updated_date: '2026-12-10T10:12:44Z'
labels:
  - writer
  - artist
  - letterer
  - fe
  - copy
  - i18n
dependencies: []
references:
  - TASK-58.1
  - TASK-58.3
parent_task_id: TASK-77
priority: medium
type: enhancement
ordinal: 475000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cùng một khái niệm mang nhiều tên giữa các cấp nên người dùng không biết có phải một thứ không. Ví dụ thấy khi audit:
- "Cần sửa" (ô KPI), "Sửa chữa" (cột Kanban), "Yêu cầu chỉnh sửa" (sidebar Writer).
- "Có thể bắt đầu" và "Cần làm" cùng đếm một nhóm.
- Tên công đoạn lẫn Anh–Việt trên cùng màn ("Pencil" ở bảng việc người khác, "Phác thảo" ở cột chờ).
- Vai Letterer có chip "Thoại & chữ" nhưng tab và công đoạn ghi "Đặt chữ".
- "Hạn" lúc là hạn việc, lúc là ngày phát hành, không có nhãn.
- Chữ sai vai: "người điều phối" (không phải vai nào), "đóng băng" thay cho khoá ở Gate 1, "Accept Script", "Storyboard".
- Nút "Về Việc của tôi" của Letterer lại về Tổng quan studio.
- Chuỗi ghi cứng ngoài i18n: `ScriptEditorView.tsx` (trang đã có bản vẽ không xoá được), `AppShellSidebar.tsx` ("Series: ").
Dùng sổ nhãn chuẩn của TASK-58.1; không làm lại phần TASK-58.3 đang giữ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mỗi khái niệm (cần sửa, sẵn sàng làm, đang làm, chờ duyệt) dùng một khoá nhãn ở cả /my-work, Tổng quan studio, Tổng quan series, Khung chương và sidebar
- [x] #2 Tên công đoạn luôn tiếng Việt ở bản VI (Phác thảo, Đi nét, Lên màu, Đặt chữ)
- [x] #3 Tên vai Letterer giống nhau ở chip vai, tab và công đoạn
- [x] #4 Mọi chỗ hiện "Hạn" ghi rõ hạn việc của bạn hay ngày phát hành
- [x] #5 Không còn "người điều phối", "đóng băng", "Accept", "Storyboard" trong chuỗi VI của màn người đóng góp
- [x] #6 Nút quay về của Letterer đi đúng đích ghi trên nhãn
- [x] #7 Chuỗi ghi cứng đã nêu chuyển vào i18n; i18n:check và copy:check đạt
<!-- AC:END -->
