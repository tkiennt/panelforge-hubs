---
id: TASK-98.9
title: FIX-FE4. [FE] Câu lỗi nêu đúng nguyên nhân ở mọi màn
status: To Do
assignee: []
created_date: '2026-12-25T08:29:58Z'
labels:
  - v3
  - ERR
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
  - docs/audit/err-2026-12/APPENDIX.md
parent_task_id: TASK-98
priority: high
type: bug
ordinal: 617000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
19 trong 21 hàm rút lỗi ở tầng service bỏ mất câu đã dịch, nên mất mạng hay lỗi máy chủ chỉ hiện "Không thể lưu kịch bản." và người dùng không biết phải làm gì. Đã thấy khi chạy thử màn soạn. Tải file lỗi không đọc được nguyên nhân vì lỗi về dạng Blob. Mã lỗi chung còn che câu cụ thể của máy chủ: Admin xác thực email đã xác thực lại thấy câu về xung đột dữ liệu.

Phát hiện F1, F3, F4. Vị trí ở REPORT.md §4.3. Nên xong trước MIC-06 (TASK-97.7), nếu không câu mới viết sẽ không tới được màn hình.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mất mạng, 5xx và 429 hiện đúng câu của từng loại ở mọi màn gọi API
- [ ] #2 Lỗi có câu cụ thể từ máy chủ không bị câu của mã chung che
- [ ] #3 Tải file bị từ chối quyền hoặc hết hạn hiện đúng lý do
- [ ] #4 Chỉ còn một cách rút câu lỗi dùng chung cho các service
- [ ] #5 Giao diện tiếng Anh hiện câu tiếng Anh với mọi mã đã có bản dịch
- [ ] #6 Có test cho mất mạng, 5xx, 429, mã chung kèm câu cụ thể và lỗi dạng Blob
<!-- AC:END -->
