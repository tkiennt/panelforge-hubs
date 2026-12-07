---
id: TASK-56
title: >-
  [Bản dịch] MLE. Ấn bản đa ngôn ngữ: Producer chọn nhiều ngôn ngữ khi tạo ấn
  bản dịch
status: To Do
assignee: []
created_date: '2026-12-07T06:21:06Z'
updated_date: '2026-12-07T06:24:19Z'
labels:
  - translation
  - edition
  - producer
dependencies: []
references:
  - TASK-10
  - TASK-10.4
documentation:
  - panelforge-hub/docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
priority: high
type: feature
ordinal: 389000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Spec (BR-34, mục 7 phần mở đầu) cho mỗi cặp (Chương, Ngôn ngữ) là một ấn bản riêng, nhưng hệ thống hiện chỉ biết hai ngôn ngữ: tiếng Việt (gốc) và tiếng Anh. Nên một Series chỉ phát hành được tối đa một bản dịch, và Producer mở ấn bản dịch từng ngôn ngữ một. Studio muốn phát hành cùng chương sang thị trường Nhật thì không làm được.

Quyết định của Kiên (2026-12-07, Master Spec Q48):
- (a) Ngôn ngữ nội dung: `vi`, `en`, `ja`.
- (b) Khi chọn nhiều ngôn ngữ, mỗi ngôn ngữ có người dịch và hạn riêng; giao cùng một người cho nhiều ngôn ngữ hay mỗi ngôn ngữ một người là tuỳ Producer.
- (c) Ngôn ngữ gốc của mọi Series cố định là tiếng Việt; `en` và `ja` là ngôn ngữ dịch.

Mục tiêu:
- Series khai báo được ngôn ngữ phát hành `en`, `ja` hoặc cả hai.
- Khi tạo ấn bản dịch, Producer chọn nhiều ngôn ngữ trong một lần.
- Mọi bước sau đó vẫn tách theo từng ngôn ngữ như hiện nay: dịch máy có quota, Letterer nộp từng trang, Editor duyệt, Producer nghiệm thu, Publisher đặt giá và phát hành, Reader mua ngôn ngữ nào đọc ngôn ngữ đó.

Không đổi máy trạng thái ấn bản (D5) và không đổi quy tắc 4 mắt (BR-06).

Liên quan: TASK-10 (luồng dịch máy và ấn bản đã xong cho cặp vi→en), TASK-10.4 (đơn vị quota OpenAI chưa chốt).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Kiên đã chốt (a) danh sách ngôn ngữ, (b) người dịch theo từng ngôn ngữ, (c) ngôn ngữ gốc; quyết định ghi vào Nhật ký quyết định của Master Spec
- [ ] #2 Một Series gốc tiếng Việt phát hành cả en và ja đi hết luồng cho từng ngôn ngữ: mở ấn bản, dịch, duyệt trang, nghiệm thu, bàn giao, đặt giá, phát hành, Reader mua và đọc
- [ ] #3 Các ấn bản của cùng một chương độc lập với nhau: trả lại, mở lại hay phát hành một ngôn ngữ không đổi trạng thái ngôn ngữ khác
- [ ] #4 Máy trạng thái ấn bản (D5) và quy tắc 4 mắt (BR-06) giữ nguyên
- [ ] #5 Master Spec, Ubiquitous Language và plan dịch cập nhật theo danh sách ngôn ngữ mới
- [ ] #6 Các task con [BE], [FE], [MO], [QA] đều Done
<!-- AC:END -->
