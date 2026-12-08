---
id: TASK-54.3
title: >-
  [Real-time] RT-03. [BE] Phát ChapterChanged cho mọi thay đổi trang, panel,
  bóng thoại và job nền
status: Done
assignee:
  - '@codex'
created_date: '2026-12-07T04:22:39Z'
updated_date: '2026-12-07T04:52:00Z'
labels:
  - signalr
  - be
  - chapter
dependencies: []
parent_task_id: TASK-54
priority: high
type: bug
ordinal: 372000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ChapterChangeBroadcastFilter chỉ phát ChapterChanged khi route có tham số chapterId. Các thay đổi qua route api/pages/{pageId}/* (sắp xếp, xoá, tách ảnh, khôi phục phiên bản, canvas settings, keep-out zones), toàn bộ PanelsController, ElementsController (bóng thoại), callback /internal/ai và job nền đều không phát, dù chú thích trong filter ghi là có hỗ trợ bóng thoại. Ví dụ: Producer xoá một trang khi Editor đang mở lưới giao việc, lưới của Editor không tự tải lại. Filter còn gửi sự kiện kèm RequestAborted, nên client ngắt ngay sau khi nhận response có thể làm huỷ việc phát sự kiện. Rà soát mới đối chiếu Pages, Panels, Elements, Assignments; các controller khác chưa đối chiếu hết.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Thay đổi trang, panel, bóng thoại (element) và ô lưới việc đều phát ChapterChanged tới đúng nhóm chương, dù route không có chapterId
- [x] #2 Thay đổi do callback AI nội bộ và job nền cũng phát ChapterChanged
- [x] #3 Sự kiện chỉ phát sau khi thay đổi đã commit, và không bị huỷ khi client ngắt request sớm
- [x] #4 Request thất bại hoặc bị rollback không phát sự kiện
- [x] #5 Danh sách đầy đủ các controller/handler làm đổi dữ liệu chương được đối chiếu và ghi vào ghi chú task
- [x] #6 Test tự động phủ ít nhất: xoá trang, sửa panel, sửa bóng thoại đều phát sự kiện cho đúng chương
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo dõi thay đổi dữ liệu chương từ API, callback và job. Xác minh sự kiện sau commit bằng ca trang, panel và bóng thoại.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đã đối chiếu Chapters, Scenes, ScriptLines, Bible, Pages, Panels, FrameTemplates, Assets, Elements, ChapterEditions, Series.UpdateSeriesLanguages, Assignments, TaskGrid, PageComments, PreviewLinks, PublisherMonetization, Exports, AiAgents, AiImageDrafts và InternalAi.RecordAgentStep. Tác vụ nền gồm AiImageDraftWorker, AiRunSweeper và ExportWorker. AssignmentReminderWorker và ReadHeartbeatFlushWorker chỉ ghi thông báo hoặc số liệu đọc. SplitArtwork chỉ tạo đề xuất; ReplacePageLayout hoặc ApplyFrameTemplate mới ghi dữ liệu.

64 kiểm thử backend đạt. Có ca xóa trang, sửa panel, sửa chữ qua repository Marten, callback RecordAgentStep, worker MarkStaleRuns, huỷ phía client sau commit, thao tác thất bại và transaction rollback. Kiểm thử rollback dùng trình quản lý transaction mô phỏng; luồng xoá trang đã được xác nhận trên PostgreSQL và Chromium cục bộ.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Gom thay đổi EF và Marten theo chương, chỉ phát sau khi lưu thành công và dùng thời hạn phát độc lập với request. Giữ hợp đồng chapterId và kind.
<!-- SECTION:FINAL_SUMMARY:END -->
