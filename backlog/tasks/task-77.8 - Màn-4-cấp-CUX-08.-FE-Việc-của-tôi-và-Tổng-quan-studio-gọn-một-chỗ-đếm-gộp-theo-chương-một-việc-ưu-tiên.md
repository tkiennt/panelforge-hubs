---
id: TASK-77.8
title: >-
  [Màn 4 cấp] CUX-08. [FE] Việc của tôi và Tổng quan studio gọn: một chỗ đếm,
  gộp theo chương, một việc ưu tiên
status: Done
assignee: []
created_date: '2026-12-10T09:10:32Z'
updated_date: '2026-12-10T11:14:55Z'
labels:
  - writer
  - artist
  - letterer
  - fe
  - ui
dependencies:
  - TASK-58.3
parent_task_id: TASK-77
priority: medium
type: enhancement
ordinal: 476000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
/my-work có bốn khối cùng đếm một tập việc: danh sách, ô KPI (nằm dưới danh sách), "Tiến độ việc đang giao", "Tiến độ việc đang mở". Khối cuối còn ghi cứng chữ Việt/Anh ngoài i18n. Mỗi lô một dòng nên Artist thấy cùng một chương 3 lần (Phác thảo, Đi nét, Lên màu); Artist có 24 dòng mà không có việc nào được đánh dấu là làm trước. Thẻ "Ưu tiên làm ngay" đã viết sẵn nhưng không màn nào dùng. Tổng quan studio lặp lại gần nguyên danh sách của /my-work, còn sidebar studio có thêm mục "Việc của tôi", nên có ba lối vào cùng một danh sách.

Còn các chi tiết sau:
- Chip vai hiện trên mọi dòng dù người dùng chỉ có một vai.
- Chip "Biên kịch ×5" không nói ×5 là gì.
- Dòng dịch ghi cả "3 trang" lẫn "Trang 1–3", và "Chờ duyệt" hai lần.
- Ghi chú của Editor chỉ hiện khi rê chuột.
- Tiêu đề lặp số chương ("Chương 3: Chương 3: …").

Làm sau TASK-58.3 vì cùng file.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 /my-work còn một hàng ô đếm đặt trên danh sách và dùng làm bộ lọc; không còn khối thống kê lặp lại các con số đó
- [x] #2 Việc cùng chương của cùng người gộp một dòng, công đoạn và trạng thái hiện trong dòng
- [x] #3 Có một khối việc nên làm ngay ở đầu /my-work
- [x] #4 Tổng quan studio không lặp nguyên danh sách cấp 1 và chỉ còn một lối sang danh sách đầy đủ
- [x] #5 Chip vai ẩn khi người dùng chỉ có một vai; dòng có nhận xét của Editor luôn thấy nút xem ghi chú
- [x] #6 Ảnh trước/sau 1440 và 390 cho ba vai; test danh sách việc cập nhật; i18n:check và typecheck đạt
- [x] #7 4 ô đếm phản ánh đúng tập việc và làm mờ viền ô bằng 0; tiêu đề khớp số dòng thực tế
- [x] #8 Bỏ câu mô tả thừa dưới tiêu đề Việc cần làm; gọn badge trùng giữa chuông, sidebar và thẻ studio
<!-- AC:END -->
