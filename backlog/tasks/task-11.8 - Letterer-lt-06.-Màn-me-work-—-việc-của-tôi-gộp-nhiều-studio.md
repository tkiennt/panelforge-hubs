---
id: TASK-11.8
title: '[Letterer] lt-06. Màn /me/work — việc của tôi gộp nhiều studio'
status: Done
assignee: []
created_date: '2026-11-30T10:10:22Z'
updated_date: '2026-12-05T08:55:36Z'
labels:
  - letterer
  - agy
dependencies: []
parent_task_id: TASK-11
ordinal: 244000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Quyết định 5.1-B (Kiên 30/11). Màn ngoài workspace `/me/work`: assignmentService.getMyWork() (GET /api/me/work) + getMyEditionTasks(), SegTabs "Tất cả studio · <tên studio>…", thẻ series ghi tên studio; mỗi việc/series có đường dẫn vào đúng studio (/workspaces/:wid/...). Làm sau lt-05.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 phân loại: GIAO AGY (màn dựng từ getMyWork + component có sẵn), Claude nghiệm thu. Phiên Letter điều phối.

01/12 03:3x: màn xuyên studio đã có (MyWorkHubView, route my-work, UIQ-11q). lt-06 = chỉnh theo 5.1-B: lô Letterer mở bàn chữ letterer/desk, SegTabs studio có số đếm (≥ 2 studio), việc dịch lọc theo studio + ghi tên studio, lỗi tải có Thử lại, 3 test. Brief .agy-briefs/lt-06-me-work.md, agy đang chạy (tab c7).

01/12 03:5x: agy lt-06 bda6f55d (lô Letterer → letterer/desk, SegTabs studio có số đếm khi ≥ 2 studio, việc dịch lọc theo studio + tên studio, lỗi tải có Thử lại) + 8f307dba test. Claude nghiệm thu ĐẠT + 3250eaf1 (tải dữ liệu một chỗ, nút Thử lại dùng Button). tsc 0, eslint 0, MyWorkHubView.test 9/9. DONE.
<!-- SECTION:NOTES:END -->
