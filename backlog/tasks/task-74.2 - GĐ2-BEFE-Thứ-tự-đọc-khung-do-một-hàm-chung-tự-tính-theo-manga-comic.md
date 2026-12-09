---
id: TASK-74.2
title: GĐ2 [BE+FE] Thứ tự đọc khung do một hàm chung tự tính theo manga/comic
status: To Do
assignee: []
created_date: '2026-12-09T06:42:36Z'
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
Ba nơi tính thứ tự đọc (khung mẫu, tách khung OpenCV, tách khung Python) cho kết quả khác nhau và lệch spec §1.3 (ART-01). Kiên chốt: một cách tính duy nhất, 2 loại manga (phải→trái) và comic (trái→phải); Artist không chỉnh tay; làm lại Pencil vẫn phải tải ảnh mới. Chưa chốt: series hướng Dọc (webtoon) tính như comic hay bỏ lựa chọn Dọc — hỏi Kiên trước khi làm.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Khối gom theo hàng (chồng nhau theo chiều dọc), hàng trên→dưới, trong hàng phải→trái với manga, trái→phải với comic
- [ ] #2 Mọi nơi tạo hoặc đổi vị trí khung đều dùng cách tính này; thứ tự đọc client gửi lên bị bỏ qua
- [ ] #3 FE chỉ hiển thị thứ tự đọc, không cho sửa tay
- [ ] #4 Xử lý series Dọc theo quyết định của Kiên
- [ ] #5 Test cho manga, comic, hàng nhiều khung và khung lệch cao
<!-- AC:END -->
