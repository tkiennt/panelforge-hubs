---
id: TASK-22
title: '[Phân công] Chia việc theo mode và bàn giao việc trên lưới V3 (ASG-07..12)'
status: Done
assignee: []
created_date: '2026-12-02T17:49:37Z'
updated_date: '2026-12-05T09:00:31Z'
labels:
  - assignment
  - producer
  - task-grid
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
  - docs/note/proposals/ASSIGNMENT_GRID_V3_PROPOSAL.md
priority: high
type: feature
ordinal: 200000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Producer cần chia việc chương theo trang hoặc theo công đoạn, đổi người an toàn khi việc đang làm, và luồng sửa bài không mất yêu cầu sửa. Rà soát 2026-12-03 thấy Gate 1 chỉ chia theo trang bằng tay, lô không có hạn, R1 không theo mode, danh sách người nhận lấy sai vai trò, đổi người làm mất yêu cầu sửa. Kiên đã chốt 18 quyết định (A1–A10, B1–B3, C1–C5) ghi ở mục 2B của plan 03. Các subtask theo thứ tự: ASG-08 sửa lỗi trước, sau đó ASG-07, ASG-09, ASG-10, ASG-11, ASG-12.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mọi subtask ASG-07..12 Done
- [x] #2 Mục 2B plan 03 khớp với hành vi đã làm
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12: đã xong và commit (trungkien, chưa push) ASG-08 = TASK-22.1 (BE bb13f51a, FE 666c80fe), ASG-07 = TASK-22.2 (BE 218bc8b6, FE dc4ada53), ASG-09 = TASK-22.3 (BE 2b140c5e, FE eefca18f; AC#5 phần BE chặn dịch cho Artist và AC#9 test tương ứng còn mở). ASG-10..12 (TASK-22.4–22.6) chưa có commit nào. Chưa kiểm trên trình duyệt: lưới chỉ xem trước Gate 1 và 409 lệch phiên bản thật (theo dõi ở TASK-25). Chuyển In Progress; chưa Done vì AC#1 cần mọi subtask Done.

03/12 (tiếp): ASG-10..12 xong (xem subtask). Kiểm luồng giao việc: BE 4159eda8, FE 26955ddc + 19b9568d. Nút Lưới ô việc ở tab Phân công lúc sản xuất (FE afb094cd), modal phân công bỏ header trùng (FE 2854ce2f). ASG-07 phần V2: CreateAssignment / CreateAssignmentPlan / CreateBulkAssignment / StartAssignment trả 409 cho công đoạn Artist/Letterer/Editor khi chương còn PreProduction, SubmitChapterManuscript chặn luôn (BE 830a61f8, 489 test Assignments/Chapters/TaskGrid pass). Plan 03 mục 2B đã cập nhật (hub 2edbaac). Chưa push. Chưa kiểm trên trình duyệt: hộp Bắt đầu sản xuất (vướng Bible Dragonball) và ô Hạn sửa của Editor.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
ASG-07..12 xong: chia việc theo mode ở Gate 1, lưu kế hoạch và R1 theo kế hoạch, bàn giao việc đang làm có lý do, hạn sửa và Impact Review do Editor quyết, chặn việc sản xuất trước Gate 1 trên cả lưới V3 và đường V2. Commit cục bộ trên trungkien, chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
