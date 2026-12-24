---
id: TASK-89.1
title: >-
  STY-01. Writer sửa được tiền đề Series và dàn ý chương ngay trong màn soạn
  kịch bản
status: Done
assignee: []
created_date: '2026-12-14T07:10:42Z'
updated_date: '2026-12-18T05:05:36Z'
labels:
  - v3
  - STY
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-89
priority: medium
type: enhancement
ordinal: 517000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BE đã có API sửa StoryArc của Series và Outline của chương, FE đã có service, nhưng màn soạn kịch bản không gọi; hai ô này chỉ nhập được lúc tạo Series hoặc chương, trong khi AI Writer và Artist đọc chúng làm đầu vào. PlotFact của Bible bị gộp chung tab thuật ngữ nên khó tìm. Việc này không cần chờ Q61 vì dùng quyền hiện có.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Trong màn soạn kịch bản, Writer xem và sửa được tiền đề Series và dàn ý chương
- [x] #2 Xung đột phiên bản trả 409 và hiện thông báo tải lại
- [x] #3 Chương không còn sửa được thì dàn ý chỉ đọc
- [x] #4 PlotFact có tab hoặc bộ lọc riêng trong Bible
- [x] #5 Chuỗi song ngữ, i18n:check xanh, test ScriptEditorView xanh
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE merged trungkien c94402dd. agy fb4ff903: ScriptStoryStrip shows the Series premise and chapter outline with edit dialogs (Writer or Producer; outline read-only when the chapter is locked); outline save sends expectedChapterVersion, 409 shows a reload Alert. PlotFact gets its own "Cốt truyện" tab in Series Bible. Orchestrator fix f6b644c3: creating an entry from the new plot tab was saved as Character, now PlotFact; six category tabs rendered from one list and the plot badge uses the shared AI tone chip (ui:debt back under baseline). Checks: tsc 0, series-bible + ScriptStoryStrip + ScriptEditorView 206/206, ui:debt OK, i18n:check passed (agy).
<!-- SECTION:FINAL_SUMMARY:END -->
