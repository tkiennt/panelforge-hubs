---
id: TASK-92.4
title: >-
  ERR-04. Kiểm tra thông điệp lỗi hiển thị trên FE: câu tiếng Anh thô, lỗi bị
  nuốt, thiếu bản dịch
status: To Do
assignee: []
created_date: '2026-12-14T08:12:07Z'
labels:
  - v3
  - ERR
  - audit
  - fe
milestone: m-0
dependencies: []
parent_task_id: TASK-92
priority: high
type: spike
ordinal: 558000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chỉ kiểm tra, chưa sửa. Hàm chung getApiErrorMessage (src/lib/api-error.ts) chỉ được dùng ở 11 file. Khoảng 174 chỗ trong .tsx đọc err.message trực tiếp, nên có thể hiện "Request failed with status code 500", "Network Error", "timeout of 120000ms exceeded". Khoảng 38 khối catch chỉ ghi console. Cần danh sách đầy đủ theo màn để gom về một cách hiển thị.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Danh sách theo vai và theo màn các chỗ đọc err.message trực tiếp thay vì getApiErrorMessage
- [ ] #2 Danh sách khối catch nuốt lỗi (rỗng hoặc chỉ console) mà người dùng không được báo
- [ ] #3 Thử mất mạng, 500 và hết giờ trên màn chính của mỗi vai; chụp câu hiện ra ở tiếng Việt và tiếng Anh
- [ ] #4 Kiểm tra getApiErrorMessage có câu riêng cho mất mạng, hết giờ, 5xx hay không
- [ ] #5 Đề xuất quy tắc: lỗi nào hiện inline, lỗi nào toast, lỗi nào chuyển trang; ghi vào báo cáo ERR, không sửa code
<!-- AC:END -->
