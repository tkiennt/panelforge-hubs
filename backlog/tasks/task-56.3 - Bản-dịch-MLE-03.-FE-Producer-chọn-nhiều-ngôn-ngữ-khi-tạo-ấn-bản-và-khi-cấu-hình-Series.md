---
id: TASK-56.3
title: >-
  [Bản dịch] MLE-03. [FE] Producer chọn nhiều ngôn ngữ khi tạo ấn bản và khi cấu
  hình Series
status: To Do
assignee: []
created_date: '2026-12-07T06:21:59Z'
updated_date: '2026-12-07T06:24:57Z'
labels:
  - translation
  - frontend
  - producer
dependencies:
  - TASK-56.1
  - TASK-56.2
parent_task_id: TASK-56
priority: high
type: feature
ordinal: 392000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn Producer hiện chỉ chọn được một ngôn ngữ khi giao bản dịch và cài đặt Series chỉ có vi/en. Producer cần khai báo nhiều ngôn ngữ phát hành cho Series và tạo nhiều ấn bản dịch cho một chương trong một thao tác. Cần API của MLE-01 (danh mục ngôn ngữ, ngôn ngữ phát hành) và MLE-02 (mở nhiều ấn bản).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Cài đặt Series cho Producer chọn ngôn ngữ phát hành en, ja hoặc cả hai từ danh mục BE trả về; ngôn ngữ gốc hiện cố định là tiếng Việt; bị chặn bỏ ngôn ngữ thì hiện lý do từ API
- [ ] #2 Form tạo ấn bản dịch cho chọn nhiều ngôn ngữ cùng lúc, mỗi ngôn ngữ có ô người dịch và hạn; chọn được cùng một người cho nhiều ngôn ngữ; ngôn ngữ đã mở hiện là đã mở và không chọn được
- [ ] #3 Lỗi từ API chỉ ra ngôn ngữ nào hỏng, không đóng form, giữ lựa chọn đã nhập
- [ ] #4 Danh sách ấn bản của chương, bàn dịch, màn duyệt dịch của Editor và màn Publisher hiển thị đúng tiếng Nhật, không còn ghi cứng vi/en
- [ ] #5 Chuỗi mới có đủ vi/en; dùng primitive trong shared/ui
- [ ] #6 Test Vitest cho chọn nhiều ngôn ngữ, cùng người cho nhiều ngôn ngữ, ngôn ngữ đã mở bị khoá và hiển thị lỗi theo ngôn ngữ
<!-- AC:END -->
