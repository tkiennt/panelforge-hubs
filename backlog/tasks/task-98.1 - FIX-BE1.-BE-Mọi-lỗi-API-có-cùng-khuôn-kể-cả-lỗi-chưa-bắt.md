---
id: TASK-98.1
title: FIX-BE1. [BE] Mọi lỗi API có cùng khuôn, kể cả lỗi chưa bắt
status: To Do
assignee: []
created_date: '2026-12-25T08:24:03Z'
labels:
  - v3
  - ERR
  - be
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: high
type: bug
ordinal: 609000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
API không có exception handler chung. Ở Staging và Production, lỗi 500 trả body rỗng và mất header CORS, nên web tưởng mất mạng và bảo người dùng kiểm tra kết nối; người hỗ trợ cũng không có mã để tra log. 429 của rate limiter trả body rỗng, 400 của model binding trả khuôn khác và không có code, nên FE không chỉ ra được ô nào sai.

Phát hiện B1, B2, B3, B7. Khuôn đề xuất ở REPORT.md §3.5. Bản web và mobile cũ đang đọc cả error lẫn message nên phải giữ cả hai trường, giữ blockers và dạng details hiện có.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Exception chưa bắt trả 500 có code, error, message, traceId; không có stack trace ở mọi môi trường; traceId tìm được trong log
- [ ] #2 Lỗi 500 gọi từ domain của web vẫn có header CORS ở Staging và Production
- [ ] #3 400 của model binding có code và nêu lỗi theo từng ô
- [ ] #4 429 của rate limiter có body cùng khuôn
- [ ] #5 Các trường error, message, blockers, details đang có không bị mất hay đổi dạng
- [ ] #6 Có test tích hợp cho 500 (kèm CORS), 400 model binding và 429
<!-- AC:END -->
