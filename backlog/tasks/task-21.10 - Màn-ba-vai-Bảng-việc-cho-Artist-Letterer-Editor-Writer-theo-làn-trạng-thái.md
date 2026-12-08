---
id: TASK-21.10
title: >-
  [Màn ba vai] Bảng việc cho Artist, Letterer, Editor, Writer theo làn trạng
  thái
status: Done
assignee:
  - '@claude'
created_date: '2026-12-02T19:02:09Z'
updated_date: '2026-12-05T09:00:22Z'
labels:
  - artist
  - letterer
  - editor
  - writer
  - fe
  - be
  - task-board
dependencies: []
references:
  - panelforge-fe@14b96013
  - PanelForge_FA26SE251@31f9cd20
parent_task_id: TASK-21
priority: high
type: feature
ordinal: 193000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 03/12: mở Bảng việc của Producer cho các vai sáng tác. Cột = công đoạn, làn = Đang làm / Chờ duyệt / Cần sửa / Hoàn thành / Chưa giao. Lọc Của tôi / Người khác / Tất cả, chọn người, chip làn, series/chương, cờ nhanh và 'Đang chờ công đoạn trước', tất cả trên URL. Sidebar có mục Bảng việc ở cấp studio và series. Không có UI giao việc cho các vai này.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Route /workspaces/:ws/board và /workspaces/:ws/series/:id/work cho ARTIST, LETTERER, WRITER, EDITOR; sidebar có mục Bảng việc
- [x] #2 Làn trạng thái thu gọn được, có đếm; làn Hoàn thành lấy ô Approved qua includeApproved=true
- [x] #3 Bộ lọc người / làn / series / chương / cờ lưu trên URL
- [x] #4 Drawer: Artist/Letterer mở bàn làm việc của việc mình; Editor vào duyệt; Writer chỉ xem; không có checkbox giao việc
- [x] #5 Bảng của Producer không đổi hành vi (không truyền tuỳ chọn vai)
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE 14b96013 (trungkien): TaskBoard chế độ vai sáng tác, chỉ bật khi viewerRole là ARTIST/LETTERER/EDITOR/WRITER và không nhúng; route + sidebar Bảng việc. BE 31f9cd20: GET /api/series/{id}/task-grid/active?includeApproved=true thêm ô Approved của chương InProduction, mặc định không đổi; test SeriesActiveTasks_IncludeApproved_AddsApprovedTasksOnlyWhenAsked. API đã khởi động lại 03/12, Dragonball: 10 việc không cờ, 33 việc có cờ. Chưa push. Liên quan 21.3 (sidebar) và 21.7 (mở bàn vẽ từ drawer). Còn mở chung: xem task theo dõi việc còn mở đợt 02–03/12.
<!-- SECTION:FINAL_SUMMARY:END -->
