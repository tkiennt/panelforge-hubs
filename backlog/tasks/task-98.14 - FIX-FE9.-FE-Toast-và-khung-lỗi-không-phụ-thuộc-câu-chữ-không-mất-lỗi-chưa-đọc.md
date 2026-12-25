---
id: TASK-98.14
title: >-
  FIX-FE9. [FE] Toast và khung lỗi không phụ thuộc câu chữ, không mất lỗi chưa
  đọc
status: To Do
assignee: []
created_date: '2026-12-25T08:30:57Z'
labels:
  - v3
  - ERR
  - fe
  - ui
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
  - docs/audit/err-2026-12/APPENDIX.md
parent_task_id: TASK-98
priority: medium
type: bug
ordinal: 622000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
47 chỗ gọi toast không ghi loại nên hệ thống đoán theo chữ; câu "Không lưu được" bị coi là trung tính và tự tắt sau 5 giây. Màn soạn kịch bản cũng nhận diện xung đột bằng chuỗi. Khi plan 36 đổi câu "Không thể…", cả hai sẽ hỏng, nên cần xong trước MIC-06 (TASK-97.7).

Toast thứ tư còn đẩy lỗi chưa đọc ra ngoài, một lỗi hiện vừa trong trang vừa ở toast, và ErrorBoundary hiện câu kỹ thuật tiếng Anh.

Phát hiện F5, F6 và REPORT.md §5.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi lời gọi toast ghi rõ loại; không còn đoán loại theo câu chữ
- [ ] #2 Xung đột và lỗi khi lưu kịch bản được nhận diện bằng code hoặc mã HTTP
- [ ] #3 Lỗi chưa đóng không bị toast mới đẩy mất; câu lỗi dài đọc được hết
- [ ] #4 Các chỗ báo trùng ở REPORT.md §5 chỉ còn một nơi báo, theo bảng quy tắc hiển thị
- [ ] #5 ErrorBoundary hiện câu vi hoặc en, có role=alert, cảnh báo trước khi tải lại làm mất chữ chưa lưu
- [ ] #6 Có test cho loại toast, giữ lỗi và nhận diện xung đột
<!-- AC:END -->
