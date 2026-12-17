---
id: TASK-93.6
title: MIG-P0-5c. Writer gắn và rút dấu mốc tuyến truyện ngay trên khung
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-16T08:08:20Z'
updated_date: '2026-12-17T04:46:14Z'
labels:
  - v3
  - MIG
  - P0
  - fe
  - writer
milestone: m-0
dependencies:
  - TASK-89.3
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 574000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tuyến truyện chỉ có ích khi Writer đánh dấu được chỗ tuyến tiến lên ngay lúc viết. STY-03 cung cấp lệnh AddThreadBeat, RetractThreadBeat; task này đưa thao tác đó vào cột Liên kết khung. Spec V3 §7.4, §7.5, §7.8; chỉ Writer gắn và rút (STY-Q2), vai khác chỉ thấy. Plan 34 MIG-12.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Từ cột Liên kết khung, Writer chọn tuyến, loại S, H, E, P, R; câu trích lấy từ dòng đang chọn
- [x] #2 Rút dấu mốc bắt nhập lý do; dấu mốc đã rút vẫn hiện trong lịch sử tuyến
- [x] #3 Lỗi B1–B4 của spec V3 hiện tại chỗ bằng câu tiếng Việt, không mất lựa chọn đang nhập
- [x] #4 Vai khác Writer không thấy nút gắn, rút
- [x] #5 Test component xanh; chuỗi song ngữ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17 FE merged trungkien c4727729 (1b8daac0). PanelBeatControls.tsx (+6 tests): Writer picks an open thread and H/E/P/R, quote = excerpt of the selected saved line, thread rowVersion from GET threads; S offered as 'Tuyến mới, thiết lập ở dòng này' (POST threads with setup on the line); retract requires a reason (retracted beats stay in thread history in the story tab); 400/409 incl. B1–B4 shown inline keeping the inputs, 409 refetches without retry; L1/L9/L10 via story i18n; unsaved line shows 'save first'; non-Writer sees beats only.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Writer attaches and retracts plot-thread beats from the panel links column, anchored to a saved script line with its quote, with inline rule errors and Writer-only controls. Merged FE trungkien c4727729.
<!-- SECTION:FINAL_SUMMARY:END -->
