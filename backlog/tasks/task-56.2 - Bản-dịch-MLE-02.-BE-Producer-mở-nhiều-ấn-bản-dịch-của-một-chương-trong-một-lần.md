---
id: TASK-56.2
title: >-
  [Bản dịch] MLE-02. [BE] Producer mở nhiều ấn bản dịch của một chương trong một
  lần
status: To Do
assignee: []
created_date: '2026-12-07T06:21:58Z'
updated_date: '2026-12-07T06:24:56Z'
labels:
  - translation
  - backend
  - producer
dependencies:
  - TASK-56.1
parent_task_id: TASK-56
priority: high
type: feature
ordinal: 391000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Producer hiện mở ấn bản dịch từng ngôn ngữ một, mỗi lần chọn một người dịch. Khi Series phát hành cả en và ja, Producer cần chọn nhiều ngôn ngữ trong một lần, mỗi ngôn ngữ kèm người dịch và hạn. Theo Master Spec Q48 (b), giao cùng một người cho nhiều ngôn ngữ hay mỗi ngôn ngữ một người là tuỳ Producer. Cần danh mục ngôn ngữ của MLE-01.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Một lệnh mở được nhiều ấn bản dịch của cùng một chương, mỗi ngôn ngữ có người dịch và hạn riêng
- [ ] #2 Cùng một người được giao cho nhiều ngôn ngữ trong một lệnh, và mỗi ngôn ngữ vẫn là một việc riêng của người đó
- [ ] #3 Tất cả hoặc không: một ngôn ngữ không hợp lệ (không thuộc ngôn ngữ phát hành, đã mở, người dịch sai vai, hạn ở quá khứ) thì không ấn bản nào được mở, lỗi nêu rõ ngôn ngữ nào
- [ ] #4 Chỉ Producer của Series thực hiện được (403 cho vai khác); vi không mở được như ấn bản dịch
- [ ] #5 Mỗi người dịch nhận thông báo giao việc theo từng ngôn ngữ; ô việc dịch trên lưới hiện theo từng ngôn ngữ
- [ ] #6 Endpoint mở từng ngôn ngữ hiện có vẫn chạy như cũ
- [ ] #7 Unit test cho mở en và ja cùng lúc (khác người và cùng người), một ngôn ngữ lỗi làm hỏng cả lệnh, và phân quyền; Hợp đồng API ghi vào task
<!-- AC:END -->
