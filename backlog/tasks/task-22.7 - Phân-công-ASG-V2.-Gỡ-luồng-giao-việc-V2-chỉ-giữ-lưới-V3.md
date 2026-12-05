---
id: TASK-22.7
title: '[Phân công] ASG-V2. Gỡ luồng giao việc V2, chỉ giữ lưới V3'
status: Done
assignee: []
created_date: '2026-12-03T06:54:39Z'
updated_date: '2026-12-05T09:00:52Z'
labels: []
dependencies: []
parent_task_id: TASK-22
priority: high
type: chore
ordinal: 314000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mọi chương giao việc qua lưới V3 (StageTask/StageTaskLot). Gỡ đường V2 (Assignment/Submission) ở BE và FE; bảng `assignments` giữ làm lịch sử, không DROP.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 BE bỏ endpoint và handler V2 (tạo, kế hoạch, bulk, start, submit, review, transfer, impact review, nộp bản thảo)
- [x] #2 Luật dùng chung (quyền, cổng AI, khoá chương, sửa kịch bản, tiến độ, thống kê duyệt, bộ đếm Workspace, nhắc hạn, rời thành viên, xoá công đoạn, phản hồi xem thử) chỉ đọc lưới
- [x] #3 FE không còn gọi endpoint V2; màn duyệt, Việc của tôi, đội ngũ Series dùng lưới
- [x] #4 Test BE và FE của module assignment xanh
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE `f8d473b9`; FE `17bd1b14`, `12fe912d`, `8931d55a`, `892df43e` (trungkien, chưa push). BE test module assignment + PreviewLinks: 229/229; các lớp test seed V2 được chuyển sang lưới (492 xanh). FE typecheck sạch.

Còn để lại:
- 1 bản ghi V2 trên DB dev (Naruto Ch.1, Script/Writer, UnderReview) giữ làm lịch sử, lưới không chứa được việc Script.
- Lưới chưa có BR-06 làm lại khi đổi khung panel (UpdatePanelCoordinates bỏ nhánh V2).
- Duyệt bản dịch "yêu cầu sửa" không còn tạo ChangeRequest (chỉ ghi nhận xét trên ấn bản).
- FE còn chuỗi `ASSIGNMENTS_NOT_APPROVED` và prop V2 trong ChapterReviewTab (không hiển thị); tham số `reason` của ScriptLineRules.ReworkApprovedLetteringAsync không còn dùng.
- ApproveChapter vẫn đọc `assignments` để báo crew cũ (vô hại).

Test FE (producer, editor, collaboration, pipeline-board, modals, ArtistDesk, assignment.service): 76 file, 797/797 xanh.
<!-- SECTION:FINAL_SUMMARY:END -->
