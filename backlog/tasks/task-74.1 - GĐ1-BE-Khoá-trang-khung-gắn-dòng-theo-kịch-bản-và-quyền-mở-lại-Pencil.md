---
id: TASK-74.1
title: GĐ1 [BE] Khoá trang, khung, gắn dòng theo kịch bản và quyền mở lại Pencil
status: To Do
assignee: []
created_date: '2026-12-09T06:42:35Z'
labels:
  - script
  - artwork
dependencies: []
parent_task_id: TASK-74
priority: high
type: feature
ordinal: 440000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hiện Artist bất kỳ đổi thứ tự/xoá trang, Writer/Producer vẫn gắn dòng sau Gate 1, Artist thêm/bớt khung lệch kịch bản và tự mở lại Pencil Editor đã duyệt. Đổi thứ tự trang làm lệch kế hoạch chia việc theo số trang. Kiên chốt 2026-12-09: sau Gate 1 chỉ vẽ theo kịch bản.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Sau Gate 1 không vai nào thêm, xoá hay đổi thứ tự trang; trước Gate 1 trang chỉ đổi qua lưu kịch bản
- [ ] #2 Sau Gate 1 không vai nào gắn, gỡ hay tự động gắn dòng vào khung
- [ ] #3 Sau Gate 1 không thêm/xoá khung; dựng lại bố cục phải giữ đúng các khung của kịch bản và dòng đã gắn
- [ ] #4 Trước Gate 1 Artist bị chặn mọi thao tác bố cục với cùng một lý do
- [ ] #5 Artist rút được Pencil đang chờ duyệt; Pencil đã duyệt chỉ Editor/Producer mở lại, bắt buộc lý do, ghi audit và báo Artist
- [ ] #6 Mỗi luật có test; run_module_tests script, artwork, review không thêm lỗi mới
<!-- AC:END -->
