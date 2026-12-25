---
id: TASK-92.4
title: >-
  ERR-04. Kiểm tra thông điệp lỗi hiển thị trên FE: câu tiếng Anh thô, lỗi bị
  nuốt, thiếu bản dịch
status: In Progress
assignee: []
created_date: '2026-12-14T08:12:07Z'
updated_date: '2026-12-25T07:58:56Z'
labels:
  - v3
  - ERR
  - audit
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
  - docs/audit/err-2026-12/APPENDIX.md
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
- [x] #1 Danh sách theo vai và theo màn các chỗ đọc err.message trực tiếp thay vì getApiErrorMessage
- [x] #2 Danh sách khối catch nuốt lỗi (rỗng hoặc chỉ console) mà người dùng không được báo
- [ ] #3 Thử mất mạng, 500 và hết giờ trên màn chính của mỗi vai; chụp câu hiện ra ở tiếng Việt và tiếng Anh
- [x] #4 Kiểm tra getApiErrorMessage có câu riêng cho mất mạng, hết giờ, 5xx hay không
- [x] #5 Đề xuất quy tắc: lỗi nào hiện inline, lỗi nào toast, lỗi nào chuyển trang; ghi vào báo cáo ERR, không sửa code
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Quét mã FE f88a1d10 bằng script, đọc kỹ các chỗ nuốt lỗi trên màn chính. Ghi vào REPORT.md §4 và APPENDIX.md.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25, chỉ đọc tĩnh. Danh sách ở APPENDIX.md mục A đến D, chỗ đã đọc và coi là lỗi ở REPORT.md §4.3 và §4.4. Hiện trạng 14/12 đã cũ: interceptor đã dịch err.message, nên câu tiếng Anh của axios không còn là vấn đề chính. Vấn đề chính là 19/21 hàm rút lỗi ở services bỏ nguyên nhân khi phản hồi không có body (F1), và màn soạn kịch bản, màn duyệt biến lỗi tải thành danh sách rỗng (N1, N2). Không có câu riêng cho hết giờ. Còn thiếu: #3 chạy thử và chụp ảnh vi, en.
<!-- SECTION:NOTES:END -->
