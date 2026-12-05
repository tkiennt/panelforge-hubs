---
id: TASK-42.10
title: '[Màn 4 cấp] CTR-10. [FE] Một màn Lịch cho mọi vai, bỏ EditorScheduleView'
status: To Do
assignee: []
created_date: '2026-12-05T08:28:24Z'
updated_date: '2026-12-05T09:03:35Z'
labels:
  - fe
  - ui
  - shared-component
  - editor
dependencies: []
references:
  - panelforge-hub/docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - TASK-21.11
parent_task_id: TASK-42
priority: medium
type: enhancement
ordinal: 351000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan 17 §3.7 K2. Hiện có `roles/producer/views/StudioScheduleView.tsx` (prop `readOnly`; Producer sửa, vai sáng tác chỉ xem, hiện mọi chương của studio) và `roles/editor/views/studio/EditorScheduleView.tsx` (chỉ series mình là Editor + khối "Cần chú ý · trễ hoặc còn ≤ 7 ngày"), cùng dùng GanttTimeline. LettererScheduleView đã bỏ ở FE ea6075d5. Mở rộng StudioScheduleView theo OCP (prop tuỳ chọn, giá trị mặc định giữ hành vi Producer): phạm vi "series/chương của tôi" và khối "Cần chú ý"; Editor và Writer/Artist/Letterer dùng phạm vi của tôi (bật sẵn, có công tắc xem cả studio); route `schedule` bỏ nhánh EDITOR; xoá EditorScheduleView. Cân nhắc chuyển file sang `src/shared/` vì không còn riêng Producer.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Một component Lịch cho mọi vai; EditorScheduleView bị xoá, route schedule không còn nhánh theo vai ngoài chế độ sửa/xem
- [ ] #2 Producer: hành vi không đổi (sửa được, mọi chương)
- [ ] #3 Editor và vai sáng tác: mặc định chỉ series/chương của tôi, có khối Cần chú ý, có công tắc xem cả studio; ?series= vẫn lọc đúng
- [ ] #4 Chuỗi mới có vi và en; test component và route cập nhật
<!-- AC:END -->
