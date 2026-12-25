---
id: TASK-98.16
title: FIX-MO1. [MO] App không văng phiên và không treo khi làm mới phiên gặp lỗi
status: To Do
assignee: []
created_date: '2026-12-25T08:31:22Z'
labels:
  - v3
  - ERR
  - mobile
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: high
type: bug
ordinal: 624000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã chạy thử với lớp xử lý phiên thật: làm mới phiên gặp mất mạng, 429 hay 503 đều bị coi là hết phiên. Theo mã, kết thúc phiên còn xoá dấu trang, lịch sử đọc, theo dõi và danh sách chương tải về trên máy. Nếu làm mới được nhưng lần gửi lại trả 500 hoặc 404 thì request treo, và mọi request lỗi sau đó cũng treo tới khi mở lại app.

Phát hiện M1, M2. Cách thử ở REPORT.md §8.1. Test hiện có chỉ thử trường hợp gửi lại thành công.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Làm mới phiên bị mất mạng, hết giờ, 429 hoặc 5xx thì giữ phiên và dữ liệu trên máy
- [ ] #2 Làm mới phiên bị 401 hoặc 403 thì kết thúc phiên như hiện nay
- [ ] #3 Gửi lại request bị 4xx, 5xx hoặc mất mạng thì trả lỗi về màn hình, không treo
- [ ] #4 Request lỗi tiếp theo vẫn nhận kết quả bình thường
- [ ] #5 Nhiều request 401 cùng lúc chỉ làm mới phiên một lần
- [ ] #6 Có test cho từng tình huống trên
<!-- AC:END -->
