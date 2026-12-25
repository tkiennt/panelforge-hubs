---
id: TASK-98.13
title: FIX-FE8. [FE] Mọi mã lỗi máy chủ trả ra đều có câu tiếng Việt và tiếng Anh
status: To Do
assignee: []
created_date: '2026-12-25T08:30:43Z'
updated_date: '2026-12-25T08:34:18Z'
labels:
  - v3
  - ERR
  - fe
  - i18n
milestone: m-0
dependencies:
  - TASK-98.9
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: medium
type: task
ordinal: 621000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nhiều mã lỗi của máy chủ chưa có câu ở web, nên giao diện tiếng Anh hiện câu tiếng Việt. Ngoài ra có hai bộ khoá trùng nhau (có và không có tiền tố ERR_), sửa nhầm bộ thì màn hình không đổi.

Phát hiện ở REPORT.md §3.4, §4.5, F7. Ranh giới với TASK-97.7: MIC-06 ở đó viết lại câu đã có cho có bước tiếp theo; task này chỉ thêm câu cho mã còn thiếu và bỏ bộ khoá thừa. Hai bên cùng sửa file errors.json, cần phối hợp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mã ở REPORT.md §3.4 tới được người dùng đều có câu vi và en, nói nguyên nhân và bước tiếp theo
- [ ] #2 Bốn mã chưa xác minh ở §3.4 được kết luận có ra tới web hay không
- [ ] #3 Chỉ còn một bộ khoá lỗi, không chỗ nào còn trỏ tới bộ đã bỏ
- [ ] #4 Có kiểm tra phát hiện mã mới của máy chủ chưa có câu
- [ ] #5 i18n:check và copy:check đạt
<!-- AC:END -->
