---
id: TASK-89.2
title: STY-02. Arc nhiều chương, thứ tự trong truyện và tóm tắt chương
status: To Do
assignee: []
created_date: '2026-12-14T07:10:43Z'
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
ordinal: 518000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Series chỉ có một chuỗi StoryArc, không chia được thành nhiều arc gắn với chương; thứ tự phát hành và thứ tự thời gian trong truyện là một (chương hồi tưởng không thể hiện được); không có tóm tắt chương sau khi chốt, trong khi AI và người mới vào nhóm cần nó để nắm mạch truyện. Mô hình đề xuất ở plan 32 §3 (StoryArc, StoryArcChapter, InStoryOrder, ChapterSummary). Writer sở hữu, vai khác sửa theo Q61.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writer tạo, sắp xếp, đóng arc và gắn chương vào một hoặc nhiều arc
- [ ] #2 Chương có thứ tự trong truyện và nhãn thời gian riêng, tách khỏi số chương phát hành
- [ ] #3 Chương đã chốt kịch bản có tóm tắt gắn với bản kịch bản đã chốt
- [ ] #4 AI nháp tóm tắt dưới dạng đề xuất; chỉ ghi khi người có quyền chấp nhận
- [ ] #5 Mọi thay đổi có token phiên bản, xung đột trả 409
- [ ] #6 Quyền kiểm ở BE đúng Q61; test module script xanh
<!-- AC:END -->
