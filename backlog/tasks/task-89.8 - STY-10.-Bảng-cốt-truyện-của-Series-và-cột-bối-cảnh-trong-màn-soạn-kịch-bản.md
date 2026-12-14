---
id: TASK-89.8
title: STY-10. Bảng cốt truyện của Series và cột bối cảnh trong màn soạn kịch bản
status: To Do
assignee: []
created_date: '2026-12-14T07:11:53Z'
updated_date: '2026-12-14T07:15:38Z'
labels:
  - v3
  - STY
  - fe
milestone: m-0
dependencies:
  - TASK-89.2
  - TASK-89.3
  - TASK-89.4
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-89
priority: medium
type: feature
ordinal: 524000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dữ liệu của STY-02..05 cần một chỗ nhìn tổng thể và một chỗ dùng ngay khi viết. Writer viết chương mới phải thấy được tóm tắt chương trước, tuyến truyện đang mở, trạng thái nhân vật có mặt, thay vì mở nhiều màn. Bố cục ở plan 32 §5. Dựng trên primitive mới của plan 33 nếu đã có.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Series có tab Cốt truyện cạnh Bible: dòng thời gian theo thứ tự phát hành và trong truyện, dải arc, danh sách tuyến truyện, lưới nhân vật × chương
- [ ] #2 Màn soạn kịch bản có cột bối cảnh với tiền đề, arc, dàn ý, tóm tắt chương trước, tuyến đang mở, trạng thái nhân vật có mặt
- [ ] #3 Nút và ô sửa chỉ hiện với vai có quyền theo Q61; Publisher chỉ đọc
- [ ] #4 Chuỗi song ngữ, i18n:check xanh, có test view
<!-- AC:END -->
