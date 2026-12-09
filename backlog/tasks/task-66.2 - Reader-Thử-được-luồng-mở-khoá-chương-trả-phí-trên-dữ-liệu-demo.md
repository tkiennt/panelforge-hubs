---
id: TASK-66.2
title: '[Reader] Thử được luồng mở khoá chương trả phí trên dữ liệu demo'
status: To Do
assignee: []
created_date: '2026-12-09T05:30:24Z'
labels:
  - reader
  - be
  - fe
  - seed
dependencies: []
references:
  - TASK-66.1
  - TASK-67
parent_task_id: TASK-66
priority: medium
type: task
ordinal: 433000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi rà đường dẫn công khai (TASK-66.1) không thử tay được luồng trả tiền của Reader: seed demo chỉ có một chương trả phí (Mặc Kiếm Lục: Trảm Long Nhai, chương 2, 10.000đ) mà chương này 0 trang. Khách mở chương chỉ thấy "Chương này chưa có trang bản vẽ nào được hoàn thiện", không có nút mở khoá hay lời mời đăng nhập, nên không kiểm được: khách bấm mở khoá → đăng nhập → quay lại chương → trừ Ví → đọc được. Smoke test sau deploy (TASK-67 T7) cũng cần một chương như vậy.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Seed demo có ít nhất một chương đã phát hành, trả phí, có trang xem trước miễn phí và trang bị khoá
- [ ] #2 Khách mở chương đó thấy trang xem trước và nút mở khoá có giá; bấm mở khoá được mời đăng nhập và quay lại đúng chương sau khi đăng nhập
- [ ] #3 Reader đủ số dư mở khoá xong đọc được mọi trang và Ví giảm đúng giá; thiếu số dư được đưa sang nạp Ví với số tiền còn thiếu
- [ ] #4 Chương trả phí đã phát hành mà không có trang nào không hiện thông báo 'chưa có trang' trơn: hoặc không phát hành được, hoặc hiện giá và lời mời mở khoá
- [ ] #5 Có test cho seed hoặc màn đọc chương tương ứng; kết quả thử tay ghi vào task
<!-- AC:END -->
