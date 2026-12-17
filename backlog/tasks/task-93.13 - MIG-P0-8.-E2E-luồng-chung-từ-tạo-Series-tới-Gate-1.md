---
id: TASK-93.13
title: MIG-P0-8. E2E luồng chung từ tạo Series tới Gate 1
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-16T08:09:20Z'
updated_date: '2026-12-17T05:39:01Z'
labels:
  - v3
  - MIG
  - P0
  - qa
milestone: m-0
dependencies:
  - TASK-93.1
  - TASK-93.3
  - TASK-93.6
  - TASK-93.8
  - TASK-93.12
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
parent_task_id: TASK-93
priority: high
type: task
ordinal: 581000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mỗi task con chỉ kiểm phần của mình; cần một kịch bản đi trọn luồng P0 để chắc các phần nối đúng với nhau trước khi demo. Các bước ở plan 34 §4 mục E2E P0. Dữ liệu mẫu tự viết, không dùng nhân vật của truyện có bản quyền.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Spec E2E đi đủ 7 bước ở plan 34 §4: tạo Series, thêm Writer; arc và chương 6, 7; tuyến nối mục Bible; viết 2 trang có nối Bible và dấu mốc S; bảng Toàn Series sáng đúng; gửi duyệt, góp ý, đóng, mở lại; Gate 1 lệch thứ tự có lý do
- [x] #2 Sau Gate 1 kịch bản Frozen và góp ý còn mở thành UnresolvedAtFreeze
- [x] #3 Các case theo vai ở plan 33 §6.5 chạy kèm
- [x] #4 Chạy qua run_module_tests.ps1 -Module script, không chạy full suite
- [x] #5 Ảnh chụp từng bước gửi Kiên duyệt
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17 Spec e2e/specs/11-v3-p0-flow.spec.ts (FE trungkien 8c6cf36c), real local BE+FE+DB, 14 tests: 7 plan-34 steps + Writer/Editor/Producer script pool role cases. Via page.request (setup only, not under test): character Bible entry, Canon lock (Artist concept + Editor confirm), read-only status checks. Gate 1 asserts scriptStatus Frozen and comment UnresolvedAtFreeze. Bugs found and fixed by orchestrator: panel mode 'Trang sau' stuck on page 1 and mode-switch update loop (URL lagged state; fix 2c83435a with regression test), 'Narration' label untranslated (bbd0cdee). Re-run after fixes: 14/14 passed (2.5 min), no bug annotations. FE script module tests 186/187 (only the known CANNOT_DELETE banner). Screenshots: _scratch/e2e-p0/2026-12-17/ (01..24, 08 and 10 at 390px). Not covered: NeedsWriter tier, reminder after N days. Open, not P0: right after login the role guard sometimes shows 'Vai trò USER' until reload; auth rate limit 10/min can 429 on back-to-back runs.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
P0 E2E from Series creation to Gate 1 on the real stack, with role cases and screenshots per step; 14/14 green after fixing two panel-mode bugs it found. FE 8c6cf36c (spec), 2c83435a and bbd0cdee (fixes).
<!-- SECTION:FINAL_SUMMARY:END -->
