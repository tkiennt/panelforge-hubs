---
id: TASK-89.3
title: STY-03. Tuyến truyện mở/đóng với các mốc neo vào dòng kịch bản
status: To Do
assignee: []
created_date: '2026-12-14T07:10:45Z'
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
ordinal: 519000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Không có chỗ theo dõi các nút thắt, chi tiết cài cắm, lời hứa với người đọc: mở ở chương nào, đã giải quyết chưa, có bị bỏ quên không. Writer phải tự nhớ. Mô hình đề xuất ở plan 32 §3 (PlotThread, PlotThreadBeat, PlotThreadEntryLink). Mốc neo vào dòng kịch bản kèm trích nguyên văn, để vẫn đúng khi chương đã chốt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writer tạo tuyến truyện với loại, chương mở và chương dự kiến giải quyết
- [ ] #2 Bôi đen dòng kịch bản để gắn mốc (cài, gợi, đẩy, giải, đánh lạc) vào tuyến
- [ ] #3 Mốc là append-only và giữ trích nguyên văn
- [ ] #4 Tuyến liên kết được với mục Bible
- [ ] #5 Đóng hoặc bỏ tuyến theo quyết định STY-Q2
- [ ] #6 Test module script xanh
<!-- AC:END -->
