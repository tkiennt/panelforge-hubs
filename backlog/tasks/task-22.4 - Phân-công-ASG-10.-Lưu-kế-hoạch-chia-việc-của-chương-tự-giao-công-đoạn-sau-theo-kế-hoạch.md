---
id: TASK-22.4
title: >-
  [Phân công] ASG-10. Lưu kế hoạch chia việc của chương, tự giao công đoạn sau
  theo kế hoạch
status: Done
assignee: []
created_date: '2026-12-02T17:50:51Z'
updated_date: '2026-12-05T09:00:44Z'
labels:
  - assignment
  - automation
dependencies:
  - TASK-22.3
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
parent_task_id: TASK-22
priority: medium
type: feature
ordinal: 197000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi Gate 1 chỉ giao công đoạn đầu, R1 tự giao công đoạn sau theo cài đặt chung của Studio (KeepPageOwner hoặc BalanceOnly), không biết chương được chia theo mode nào, nên mode Theo công đoạn bị chia lại sai. Quyết định A1 (2026-12-03): mode và cách chia đặt mặc định ở Series, từng chương được đổi. Cần ASG-09 xong trước (cấu trúc kế hoạch theo công đoạn).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Series có mode và cách chia mặc định; Gate 1 điền sẵn từ Series và cho chương đổi
- [x] #2 Kế hoạch chia việc được lưu cùng chương khi qua Gate 1
- [x] #3 R1 giao công đoạn sau đúng người theo kế hoạch của chương ở cả mode Theo trang và Theo công đoạn
- [x] #4 Chương không có kế hoạch vẫn chạy R1 theo cài đặt Studio như cũ
- [x] #5 Có test BE cho R1 theo từng mode
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
ASG-10 done on trungkien (not pushed). BE 77a28f1c: Chapter.SplitMode + SplitPlanJson (jsonb) and Series.DefaultSplitMode, migration 20261203130000_AddChapterSplitPlan (3 nullable columns; not applied to the dev DB). Gate 1 saves the whole per-stage plan, including stages left for R1 by first-stage-only, and optionally the series default; SeriesDetailDto exposes DefaultSplitMode. R1 assigns from the chapter plan first (with planned due date), falls back to the studio mode if the planned person left; new studio mode KeepStageHolder. 233 related BE tests green. FE 145af4da: modal opens on the series default, sends splitMode, 'save as series default' checkbox; Studio Automation shows the third R1 mode. Not checked in the browser.
<!-- SECTION:FINAL_SUMMARY:END -->
