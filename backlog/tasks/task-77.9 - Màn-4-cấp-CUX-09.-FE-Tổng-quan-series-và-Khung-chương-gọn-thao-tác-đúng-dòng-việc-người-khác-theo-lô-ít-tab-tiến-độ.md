---
id: TASK-77.9
title: >-
  [Màn 4 cấp] CUX-09. [FE] Tổng quan series và Khung chương gọn: thao tác đúng
  dòng, việc người khác theo lô, ít tab tiến độ
status: Done
assignee: []
created_date: '2026-12-10T09:10:37Z'
updated_date: '2026-12-10T10:13:02Z'
labels:
  - writer
  - artist
  - letterer
  - fe
  - ui
dependencies:
  - TASK-58.3
parent_task_id: TASK-77
priority: low
type: enhancement
ordinal: 477000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tổng quan series:
- Cột "Thao tác" của bảng chương ghi "—" đúng ở những chương người dùng có việc, kể cả dòng "Tới lượt bạn".
- "Việc của người khác" liệt kê từng ô, ví dụ 8 dòng y hệt "Ch.1 · Tr.N · Pencil · Chloe Artist · Đã giao · Hạn 10-12 · 0". Ngày thiếu năm, cột "Yêu cầu sửa" toàn số 0.
- Writer xem yêu cầu sửa ở một màn riêng (`my-work?view=feedback`), còn Artist/Letterer xem ngay trong dòng việc.

Khung chương:
- Stepper "Công đoạn hiện tại", tab "Lưới chương" và tab "Tiến độ chương" là ba cách xem cùng một tiến độ.
- Breadcrumb ghi "Chưa có chương" trong lúc tải.
- Từ 5 chương trở lên, bộ chọn thành `<select>` thuần, mất công đoạn và hạn.
- Phụ đề của Letterer là câu mô tả tính năng.

Sidebar: đổi series từ ô chọn đưa Writer vào màn Kịch bản, Artist vào bàn vẽ, không vào Tổng quan series như Q2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mọi dòng chương người dùng có việc đều có một nút hành động
- [x] #2 Việc của người khác gộp theo lô (chương, dải trang, công đoạn, người), ngày định dạng theo Intl như nơi khác, ẩn cột toàn 0
- [x] #3 Writer xem yêu cầu sửa ngay trong dòng việc như Artist/Letterer; link cũ `?view=feedback` vẫn chuyển hướng đúng
- [x] #4 Người đóng góp thấy ít hơn ba cách xem tiến độ trong khung chương; phụ đề mô tả tính năng bị bỏ
- [x] #5 Breadcrumb không ghi "Chưa có chương" khi URL đã có chương
- [x] #6 Đổi series từ sidebar mở Tổng quan series với mọi vai người đóng góp
- [x] #7 Test liên quan cập nhật; i18n:check và typecheck đạt
<!-- AC:END -->
