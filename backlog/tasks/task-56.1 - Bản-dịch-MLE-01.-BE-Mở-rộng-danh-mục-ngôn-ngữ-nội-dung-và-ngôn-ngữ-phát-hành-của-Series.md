---
id: TASK-56.1
title: >-
  [Bản dịch] MLE-01. [BE] Mở rộng danh mục ngôn ngữ nội dung và ngôn ngữ phát
  hành của Series
status: To Do
assignee: []
created_date: '2026-12-07T06:21:57Z'
updated_date: '2026-12-07T06:24:55Z'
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
Danh mục ngôn ngữ nội dung ở BE hiện chỉ có vi và en, nên Series không khai báo được tiếng Nhật và mọi API theo `lang` đều từ chối mã `ja`. Đây là nền cho các task MLE còn lại. Theo Master Spec Q48: ngôn ngữ nội dung là `vi`, `en`, `ja`; gốc luôn là `vi`; `en` và `ja` là ngôn ngữ dịch.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Danh mục ngôn ngữ nội dung là vi, en, ja; ngôn ngữ dịch là en, ja; mã ngoài danh mục bị từ chối với lỗi 400 rõ ràng
- [ ] #2 Ngôn ngữ gốc của Series luôn là vi; không đặt được en hay ja làm ngôn ngữ gốc
- [ ] #3 Producer lưu được Series có ngôn ngữ phát hành en, ja hoặc cả hai; bỏ một ngôn ngữ đã có ấn bản mở hoặc đã phát hành bị chặn (409)
- [ ] #4 API ngôn ngữ hỗ trợ trả danh mục cho FE và Mobile, không để client tự ghi cứng
- [ ] #5 Dịch máy nhận cặp vi→ja với các provider đang có; cặp provider không hỗ trợ trả lỗi nghiệp vụ, không trừ quota
- [ ] #6 Dữ liệu Series và ấn bản vi/en hiện có không đổi; migration nếu có chỉ thêm
- [ ] #7 Unit test cho kiểm tra mã ngôn ngữ, ngôn ngữ gốc cố định, lưu/bỏ ngôn ngữ phát hành và cặp vi→ja; Hợp đồng API ghi vào task trước khi FE/MO nối
<!-- AC:END -->
