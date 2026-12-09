---
id: TASK-22.9
title: 'Gate 1 không giao việc: chỉ chuyển trạng thái, giao trên lưới'
status: Done
assignee: []
created_date: '2026-12-09T08:56:13Z'
labels:
  - assignment
  - producer
  - gate1
dependencies: []
parent_task_id: TASK-22
type: enhancement
ordinal: 446000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 2026-12-09 (A7 đổi): "Bắt đầu sản xuất" không giao việc sẵn. Gate 1 chỉ kiểm Bible gate, bản kịch bản đang xem (Q26), manifest Bible (D2), đóng băng kịch bản, sinh lưới (trừ Series AI, Q45) và chuyển chương sang InProduction. Producer giao người và hạn trên Lưới V3 sau đó.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Request start-production chỉ còn expectedSubmittedVersionId; kết quả bỏ lots
- [ ] #2 Sau Gate 1 lưới có đủ ô, tất cả Unassigned, không có lô
- [ ] #3 Chương chưa có trang bị từ chối, không đóng băng gì
- [ ] #4 Hộp Gate 1 bỏ phần chia việc, có nhắc giao trên lưới; Series AI hiện ghi chú AI
- [ ] #5 Kế hoạch chia việc cũ vẫn được R1 và gợi ý Tự giao đọc
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE 158e01cc (feature/gate1na-be): StartChapterProductionCommand(ChapterId, UserId, ExpectedSubmittedVersionId) chỉ freeze + sinh lưới + InProduction, audit START_CHAPTER_PRODUCTION kèm TaskCount; bỏ ProductionPageAssignmentRequest và Lots. Test: 115 test Assignments + TaskGrid xanh.
FE 64d77672 (feature/gate1na-fe): StartProductionModal bỏ Gate1SplitPlanner, gate1SplitPlan; gửi { expectedSubmittedVersionId }; ghi chú giao trên lưới; gate1StageRole chuyển sang pipelineStages.creativeStageRole. Typecheck sạch; StartProductionModal 9/9, chapter.service 11/11; i18n production khớp. 3 test có sẵn hỏng do chuỗi cũ (ContributorChapterFrame CTR-05, letterer L04, PostProductionTab) không liên quan.
Docs: 03_ASSIGNMENT_PLAN.md A7 + ghi chú thay thế ASG-09/10.
<!-- SECTION:FINAL_SUMMARY:END -->
