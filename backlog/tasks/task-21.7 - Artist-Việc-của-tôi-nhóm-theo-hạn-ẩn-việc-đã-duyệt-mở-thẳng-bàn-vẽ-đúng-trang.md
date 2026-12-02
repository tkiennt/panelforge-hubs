---
id: TASK-21.7
title: >-
  Artist: Việc của tôi nhóm theo hạn, ẩn việc đã duyệt, mở thẳng bàn vẽ đúng
  trang
status: To Do
assignee: []
created_date: '2026-12-02T16:56:28Z'
labels:
  - artist
  - fe
  - ui
dependencies: []
parent_task_id: TASK-21
priority: high
type: enhancement
ordinal: 128000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12 (artist@ seed, Dragonball /series/{id}/my-work). Danh sách "Danh sách công việc" dài 24 thẻ, việc đã duyệt (Ch.1 Trang 1, Ch.3) xen lẫn việc đang làm, không nhóm theo hạn hay trạng thái, mỗi thẻ có hai nút "Mở Bàn Vẽ" và "Mở Lưới V3" ngang nhau. Khối "Tiếp tục sản xuất" ghi "Chương 7: Chưa đặt tên" (nơi khác ghi "Chương 7"), câu đệm "Kiểm tra công việc được phân công.", không có hạn và dải công đoạn có cả Letter/Review/Approved. KPI không có Quá hạn/Sắp đến hạn như Producer. Studio Hub liệt kê việc Artist nhưng nút mỗi dòng là "Mở studio" thay vì mở thẳng việc đó. Danh sách chương /artist gắn "Sẵn sàng vẽ" cho mọi chương, kể cả Ch.5 đã nghiệm thu xong, và không chỉ ra chương nào có việc của mình.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Danh sách việc mặc định chỉ hiện việc chưa xong, nhóm Quá hạn / Tuần này / Sau / Chưa đặt hạn giống Lịch hạn Letterer; việc đã duyệt nằm sau một bộ lọc riêng
- [ ] #2 Mỗi thẻ có một nút chính mở bàn vẽ đúng chương, đúng trang, đúng công đoạn; lối sang bảng phân công là nút phụ có nhãn dễ hiểu
- [ ] #3 Khối Tiếp tục sản xuất hiện tên chương nhất quán, hạn, và chỉ các công đoạn vẽ của pipeline series; bỏ câu đệm
- [ ] #4 KPI có Quá hạn và Sắp đến hạn, bấm vào lọc danh sách tương ứng
- [ ] #5 Dòng việc ở Studio Hub mở thẳng việc đó thay vì chỉ mở studio
- [ ] #6 Danh sách chương /artist đánh dấu chương có việc của tôi và không ghi Sẵn sàng vẽ cho chương đã xong hoặc còn tiền sản xuất
- [ ] #7 Test cho nhóm theo hạn và đích của nút chính
<!-- AC:END -->
