---
id: TASK-97.3
title: PLR-3. [FE] Phần còn thiếu của bàn viết, Bible và màn duyệt
status: To Do
assignee: []
created_date: '2026-12-25T07:35:20Z'
labels:
  - v3
  - PLR
  - fe
  - writer
  - bible
  - editor
dependencies: []
documentation:
  - docs/note/plans/01_SCRIPT_PLAN.md
  - docs/note/plans/02_BIBLE_PLAN.md
  - docs/note/plans/05_REVIEW_PLAN.md
  - docs/note/plans/12_SFX_MULTILINGUAL_PLAN.md
parent_task_id: TASK-97
priority: medium
type: feature
ordinal: 603000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các mục giao diện còn hở của plan 01, 02, 05, 12. Writer chưa tìm-thay hay lọc được trong kịch bản, chưa có thống kê và chưa xuất được kịch bản. Bible chưa báo trước rằng tên mới sẽ tạo bản nháp, và nút khoá Canon của Editor chạy ngay không hỏi lại. Màn duyệt chương cũ vẫn tồn tại song song với tab duyệt mới và chỉ nhớ danh sách kiểm trên một máy.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writer lọc được dòng theo loại và nhân vật, tìm và thay thế chữ trong chương (SCR-31)
- [ ] #2 Writer xem được số chữ theo nhân vật, số dòng theo loại, và cảnh báo trang quá 7 khung (SCR-28, SCR-32)
- [ ] #3 Writer xuất được kịch bản của chương (SCR-33)
- [ ] #4 Gõ tên chưa có trong Bible thì thấy trước là sẽ tạo bản nháp (BIB-16); hộp trả sửa concept hiện ảnh cạnh nhận xét (BIB-06)
- [ ] #5 Khoá Canon từ bảng duyệt của Editor có bước xác nhận
- [ ] #6 Chỉ còn một màn duyệt chương, không mất thao tác nào của màn cũ (REV-06)
- [ ] #7 Kiểm chồng và tràn của SFX tính cả góc xoay (SFX-01)
- [ ] #8 typecheck, i18n:check, ui:check đạt; test các file đã sửa xanh
<!-- AC:END -->
