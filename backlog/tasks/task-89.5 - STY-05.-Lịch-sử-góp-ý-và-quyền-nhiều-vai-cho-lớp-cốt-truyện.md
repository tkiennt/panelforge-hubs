---
id: TASK-89.5
title: STY-05. Lịch sử, góp ý và quyền nhiều vai cho lớp cốt truyện
status: To Do
assignee: []
created_date: '2026-12-14T07:10:49Z'
labels:
  - v3
  - STY
  - be
  - db
  - fe
milestone: m-0
dependencies:
  - TASK-91
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-89
priority: medium
type: feature
ordinal: 521000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt Writer sở hữu cốt truyện nhưng các vai khác cũng góp ý và sửa (V3-D4). Muốn vậy mà Writer vẫn giữ quyền chủ, mỗi lần sửa phải có lịch sử, Writer phải được báo và hoàn tác được. Hiện mỗi loại đối tượng có cơ chế góp ý riêng (ScriptComment, BibleConceptComment, PageComment), chưa có góp ý cho arc, tuyến truyện hay trạng thái nhân vật. Bảng quyền ở plan 32 §2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi thay đổi trên arc, tuyến truyện, dữ kiện nhân vật, tóm tắt ghi một bản lịch sử append-only
- [ ] #2 Vai khác Writer sửa thì Writer nhận thông báo kèm phần thay đổi
- [ ] #3 Writer hoàn tác một thay đổi bằng một lần bấm, tạo bản mới chứ không xoá lịch sử
- [ ] #4 Góp ý có trả lời một cấp và đánh dấu đã xong
- [ ] #5 Publisher chỉ đọc; quyền kiểm ở BE, gọi sai quyền trả 403
- [ ] #6 Kịch bản và Bible vẫn giữ luật V2.6
<!-- AC:END -->
