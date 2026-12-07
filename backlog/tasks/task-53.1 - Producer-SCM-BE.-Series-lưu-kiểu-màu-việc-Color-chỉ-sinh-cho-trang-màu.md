---
id: TASK-53.1
title: '[Producer] SCM-BE. Series lưu kiểu màu, việc Color chỉ sinh cho trang màu'
status: Done
assignee:
  - Claude
created_date: '2026-12-07T04:21:37Z'
updated_date: '2026-12-07T04:51:31Z'
labels:
  - producer
  - be
dependencies: []
parent_task_id: TASK-53
priority: medium
type: enhancement
ordinal: 368000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần BE của TASK-53. Series cần lưu kiểu màu Producer chọn lúc tạo, thay cho heuristic "format chứa MANGA thì tắt Color". FE (TASK-53.2) làm song song theo hợp đồng dưới đây.

Hợp đồng API (chốt để FE làm song song):
- POST tạo series nhận thêm `colorMode?: 'Monochrome' | 'FullColor' | 'ColorFirstPages'` và `colorFirstPageCount?: number`.
- Không gửi `colorMode`: giữ hành vi cũ theo format (MANGA → Monochrome, khác → FullColor).
- `ColorFirstPages` bắt buộc `colorFirstPageCount` từ 1 đến 100, sai thì 400.
- SeriesDto trả `colorMode` và `colorFirstPageCount` (null nếu không phải ColorFirstPages).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Series lưu colorMode và colorFirstPageCount, có migration
- [x] #2 Tạo series với Monochrome thì công đoạn Color tắt; FullColor và ColorFirstPages thì Color bật
- [x] #3 Sinh việc trên lưới: ColorFirstPages chỉ tạo việc Color cho N trang đầu mỗi chương, FullColor cho mọi trang
- [x] #4 ColorFirstPages thiếu hoặc sai N trả 400
- [x] #5 Test hẹp cho tạo series theo 3 kiểu và sinh việc Color theo trang
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox panelforge-agent-task-53-1 (nhánh feature/task-53-1-be).
1. Domain: enum SeriesColorMode {Monochrome, FullColor, ColorFirstPages}; Series.ColorMode + ColorFirstPageCount, SetColorMode kiểm N 1..100; IsColorPage(pageNumber).
2. EF: cột color_mode varchar(20), color_first_page_count int null; migration cập nhật series cũ theo format (MANGA → Monochrome, khác → FullColor).
3. CreateSeries (command + request): colorMode/colorFirstPageCount; không gửi thì suy theo format. SeriesPipelineFactory nhận colorEnabled (null = heuristic cũ cho dữ liệu demo).
4. SeriesDto/SeriesDetailDto trả colorMode, colorFirstPageCount (Create, GetSeriesById, GetSeriesList).
5. GenerateStageTasks: công đoạn slug color + ColorFirstPages chỉ sinh ô cho trang PageNumber <= N; ô Color chưa giao của trang ngoài N bị huỷ khi sinh lại.
6. Rủi ro chính: BR-19 coi công đoạn trước không có ô là chưa xong, trang không màu sẽ kẹt Letter/duyệt. Thêm TaskGridRules.StagesForPage: công đoạn cấp Trang có ô ở trang khác nhưng không có ô ở trang này được đi xuyên qua như công đoạn tắt. Dùng ở PrerequisitesApproved (cả ô cấp Chương, xét từng trang), AwaitingSiblingBranch, Downstream, TaskGridAutomation, TaskGridNotifications, AssignStageTaskLots, RequestStageTaskChanges.
7. Test hẹp: SeriesCommandTests (3 kiểu + 400), TaskGridHandlerTests (Color chỉ N trang đầu; trang không màu Letter duyệt được không chờ Color).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 Claude: làm trong sandbox panelforge-agent-task-53-1, commit 2080135b, gộp vào trungkien bằng 4529c788 (--no-ff). Lệch so với plan: migration 20261207043404_AddSeriesColorMode đặt FullColor cho series cũ theo trạng thái thật của công đoạn Color trong pipeline của series (đang bật → FullColor), không theo format, để series Producer đã tự bật/tắt Color giữ nguyên. Bộ lọc trang Color chỉ áp dụng với ColorFirstPages (Monochrome mà Producer tự bật Color vẫn tô mọi trang). StagesForPage dùng ở PrerequisitesApproved, AwaitingSiblingBranch, Downstream, TaskGridAutomation (2 chỗ), TaskGridNotifications, RequestStageTaskChanges; AssignStageTaskLots chỉ cần ở luồng làm lại từ bản đã duyệt (ASG-11): sửa ở 2412a36d trên trungkien để trang không màu lấy bản Ink thay vì tìm bản Color không có.

Kiểm tra: dotnet test lọc TaskGrid + Series 105/105 trong sandbox; StartChapterProduction/StageDependencies/ScriptLine 94/94; sau 2412a36d lọc TaskGrid 96/96 (build ra thư mục tạm vì API đang chạy khoá bin). DB deploy cần chạy migration AddSeriesColorMode.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Series lưu kiểu màu (`ColorMode`: Monochrome / FullColor / ColorFirstPages, `ColorFirstPageCount` 1..100) thay heuristic format MANGA. CreateSeries nhận 2 trường mới (không gửi thì suy theo format; ColorFirstPages thiếu/sai N trả 400), bật/tắt công đoạn Color theo kiểu màu, DTO trả 2 trường. Lưới việc chỉ sinh ô Color cho N trang đầu khi ColorFirstPages và huỷ ô Color chưa giao của trang ngoài N khi sinh lại. BR-19 xét công đoạn theo từng trang (`TaskGridRules.StagesForPage`) nên trang không màu không kẹt chờ Color. Commit 2080135b + 2412a36d, merge 4529c788 trên trungkien (chưa push). Test hẹp xanh. Còn lại: chưa sửa được kiểu màu ở EditSeriesModal; DB deploy cần migration.
<!-- SECTION:FINAL_SUMMARY:END -->
