---
id: TASK-74.2
title: GĐ2 [BE+FE] Thứ tự đọc khung do một hàm chung tự tính theo manga/comic
status: To Do
assignee: []
created_date: '2026-12-09T06:42:36Z'
updated_date: '2026-12-09T06:43:29Z'
labels:
  - artwork
dependencies: []
parent_task_id: TASK-74
priority: high
type: feature
ordinal: 441000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ba nơi tính thứ tự đọc (khung mẫu, tách khung OpenCV, tách khung Python) cho kết quả khác nhau và lệch spec §1.3 (ART-01). Kiên chốt 2026-12-09: một cách tính duy nhất, 2 loại manga (phải→trái) và comic (trái→phải); Artist không chỉnh tay; làm lại Pencil vẫn phải tải ảnh mới.
Về truyện Dọc, Kiên chốt: cuộn dọc chỉ là cách hiển thị cho người đọc, không ảnh hưởng logic sản xuất. Mọi series luôn có hướng trái hoặc phải để sản xuất. Hiện enum ReadingDirection trộn Dọc chung với hướng, và tạo series không phải manga đang mặc định ra Dọc, nên cần tách hướng sản xuất khỏi kiểu hiển thị.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Khối gom theo hàng (chồng nhau theo chiều dọc), hàng trên→dưới, trong hàng phải→trái với manga, trái→phải với comic
- [ ] #2 Mọi nơi tạo hoặc đổi vị trí khung đều dùng cách tính này; thứ tự đọc client gửi lên bị bỏ qua
- [ ] #3 FE chỉ hiển thị thứ tự đọc, không cho sửa tay
- [ ] #4 Series có hướng sản xuất (trái/phải) tách riêng với kiểu hiển thị (trang/cuộn dọc); Dọc không ảnh hưởng thứ tự khung, tách khung hay khổ ảnh sản xuất
- [ ] #5 Series Dọc hiện có được chuyển sang hướng trái→phải + hiển thị cuộn dọc, trình đọc web và mobile vẫn cuộn dọc như cũ
- [ ] #6 Tạo series mới luôn có hướng trái hoặc phải; không còn mặc định ra Dọc
- [ ] #7 Test cho manga, comic, hàng nhiều khung, khung lệch cao và series cuộn dọc
<!-- AC:END -->
