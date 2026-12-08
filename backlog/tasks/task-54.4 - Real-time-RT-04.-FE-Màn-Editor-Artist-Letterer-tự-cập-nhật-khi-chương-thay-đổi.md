---
id: TASK-54.4
title: >-
  [Real-time] RT-04. [FE] Màn Editor, Artist, Letterer tự cập nhật khi chương
  thay đổi
status: Done
assignee:
  - '@codex'
created_date: '2026-12-07T04:22:40Z'
updated_date: '2026-12-07T04:54:11Z'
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
- [x] #1 Khi nhận ChapterChanged, dữ liệu theo chương đó trên màn duyệt của Editor, ArtistDesk, LetteringWorkspace và readiness của WorkspaceView được tải lại mà không cần reload trang
- [x] #2 Chỉ dữ liệu của đúng chương bị đổi được tải lại, chương khác không bị ảnh hưởng
- [x] #3 Rời màn hình thì rời nhóm chương (LeaveChapter) và gỡ listener, không tạo kết nối trùng khi nhiều màn cùng mở một chương
- [x] #4 So sánh chapterId không phân biệt hoa thường
- [x] #5 Test tự động cho hook dùng chung: nhận sự kiện thì invalidate đúng query, unmount thì gỡ listener
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng chung đăng ký chương và cập nhật cache riêng cho chương đó. Kiểm thử sự kiện và hủy đăng ký.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Hook dùng chung gom các đăng ký, chuẩn hoá ID không phân biệt hoa thường, chỉ invalidate cache của chương tương ứng và rời nhóm khi hết người dùng. Có kiểm thử hook, Editor, Artist, Letterer, TaskGridBoard và ContributorChapterFrame. Chromium xác nhận màn duyệt cập nhật ngay sau xoá trang.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Màn duyệt Editor, ArtistDesk, LetteringWorkspace, WorkspaceView và các lưới liên quan nhận cập nhật theo chương mà không cần reload.
<!-- SECTION:FINAL_SUMMARY:END -->
