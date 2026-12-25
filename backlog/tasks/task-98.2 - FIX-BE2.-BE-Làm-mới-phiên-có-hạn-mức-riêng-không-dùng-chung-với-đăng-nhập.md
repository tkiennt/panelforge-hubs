---
id: TASK-98.2
title: FIX-BE2. [BE] Làm mới phiên có hạn mức riêng, không dùng chung với đăng nhập
status: To Do
assignee: []
created_date: '2026-12-25T08:25:44Z'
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
ordinal: 610000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hạn mức 10 lần/phút/IP của đăng nhập áp luôn cho /Auth/refresh. Cả nhóm ngồi chung một mạng dùng chung hạn mức này, nên chỉ cần nhiều người mở app cùng lúc là có người bị 429 khi làm mới phiên; web và mobile hiện coi đó là hết phiên và đăng xuất họ.

Phát hiện B6. Phần client ở FIX-FE1 và FIX-MO1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Đăng nhập nhiều lần từ một IP không làm hết hạn mức làm mới phiên của người khác cùng IP
- [ ] #2 Đăng nhập vẫn giữ mức chặn dò mật khẩu như hiện nay
- [ ] #3 Làm mới phiên vẫn có giới hạn chống lạm dụng
- [ ] #4 Phản hồi 429 có Retry-After
- [ ] #5 Có test cho hai hạn mức tách nhau
<!-- AC:END -->
