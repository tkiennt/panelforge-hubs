---
id: TASK-54.4
title: >-
  [Real-time] RT-04. [FE] Màn Editor, Artist, Letterer tự cập nhật khi chương
  thay đổi
status: To Do
assignee: []
created_date: '2026-12-07T04:22:40Z'
labels:
  - signalr
  - fe
  - editor
  - artist
  - letterer
dependencies: []
parent_task_id: TASK-54
priority: medium
type: bug
ordinal: 373000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hiện chỉ TaskGridBoard dùng useChapterLiveUpdates để nghe ChapterChanged, và không chỗ nào invalidate cache TanStack Query khi có sự kiện. Màn duyệt của Editor (query task-grid và change requests theo chương), ArtistDesk và LetteringWorkspace không tự cập nhật; readiness trong WorkspaceView chỉ cập nhật khi TaskGridBoard cũng đang mở. Ví dụ: Artist nộp bài trong khi Editor đang mở màn duyệt, Editor không thấy gì cho tới khi tự tải lại trang. Giá trị đầy đủ cần RT-03 để BE phát sự kiện cho mọi loại thay đổi, nhưng task này làm độc lập được với các sự kiện hiện có.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Khi nhận ChapterChanged, dữ liệu theo chương đó trên màn duyệt của Editor, ArtistDesk, LetteringWorkspace và readiness của WorkspaceView được tải lại mà không cần reload trang
- [ ] #2 Chỉ dữ liệu của đúng chương bị đổi được tải lại, chương khác không bị ảnh hưởng
- [ ] #3 Rời màn hình thì rời nhóm chương (LeaveChapter) và gỡ listener, không tạo kết nối trùng khi nhiều màn cùng mở một chương
- [ ] #4 So sánh chapterId không phân biệt hoa thường
- [ ] #5 Test tự động cho hook dùng chung: nhận sự kiện thì invalidate đúng query, unmount thì gỡ listener
<!-- AC:END -->
