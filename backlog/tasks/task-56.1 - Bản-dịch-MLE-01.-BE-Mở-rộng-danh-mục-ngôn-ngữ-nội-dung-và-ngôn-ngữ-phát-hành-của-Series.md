---
id: TASK-56.1
title: >-
  [Bản dịch] MLE-01. [BE] Mở rộng danh mục ngôn ngữ nội dung và ngôn ngữ phát
  hành của Series
status: To Do
assignee: []
created_date: '2026-12-07T06:21:57Z'
labels:
  - translation
  - backend
dependencies: []
parent_task_id: TASK-56
priority: high
type: feature
ordinal: 390000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Danh mục ngôn ngữ nội dung ở BE hiện chỉ có vi và en, nên Series không khai báo được ngôn ngữ phát hành khác và mọi API theo `lang` đều từ chối mã mới. Đây là nền cho các task MLE còn lại. Danh sách ngôn ngữ theo quyết định (a) ở TASK-56.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Danh mục ngôn ngữ nội dung gồm đúng các mã Kiên chốt ở TASK-56 (a); mã ngoài danh mục bị từ chối với lỗi 400 rõ ràng
- [ ] #2 Producer lưu được Series có nhiều ngôn ngữ phát hành; bỏ một ngôn ngữ đã có ấn bản mở hoặc đã phát hành bị chặn (409)
- [ ] #3 API ngôn ngữ hỗ trợ trả danh mục cho FE và Mobile, không để client tự ghi cứng
- [ ] #4 Dịch máy nhận cặp ngôn ngữ mới với các provider đang có; cặp provider không hỗ trợ trả lỗi nghiệp vụ, không trừ quota
- [ ] #5 Dữ liệu Series và ấn bản vi/en hiện có không đổi; migration nếu có chỉ thêm
- [ ] #6 Unit test cho kiểm tra mã ngôn ngữ, lưu/bỏ ngôn ngữ phát hành và cặp dịch máy mới; Hợp đồng API ghi vào task trước khi FE/MO nối
<!-- AC:END -->
