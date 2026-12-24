---
id: TASK-87.4
title: F4. Ba luật kiểm mạch truyện chạy được với dữ liệu nhập qua app
status: Done
assignee: []
created_date: '2026-12-14T07:08:26Z'
updated_date: '2026-12-18T04:16:17Z'
labels:
  - v3
  - v3-fix
  - bible
  - consistency
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-87
priority: high
type: bug
ordinal: 507000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các luật CHARACTER_AFTER_DEATH, PROP_NOT_BEFORE, KNOWLEDGE_BEFORE_REVEAL đọc các mốc chương (diesAtChapter, revivesAtChapter, availableFromChapter, revealedFromChapter, knownBy) trong DetailsJson của mục Bible. Theo khảo sát code, bộ chuẩn hoá BibleDetailsParser xoá các khoá này khi lưu qua API, nên ba luật chỉ chạy với dữ liệu seed. Kết luận cần test xác nhận trước khi sửa. Tương ứng STY-00 ở plan 32.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có test tái hiện: tạo hoặc sửa mục Bible qua lệnh API với các mốc chương, đọc lại thấy mốc còn hay mất
- [x] #2 Sau khi sửa, các mốc chương còn nguyên sau khi lưu
- [x] #3 Kiểm nhất quán trên chương có nhân vật xuất hiện sau mốc chết ra finding CHARACTER_AFTER_DEATH
- [x] #4 Các trường hiện có (age, artistNotes) không đổi hành vi
- [ ] #5 Nếu test cho thấy mốc không bị mất: ghi kết luận vào plan 32 và đóng task không sửa
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Bug confirmed: BibleDetailsParser.Serialize kept only age/artistNotes, so NormalizeJson dropped diesAtChapter, revivesAtChapter, availableFromChapter, revealedFromChapter, knownBy (and their aliases) on every create/revise/define through the API; a revision edited via the age/artistNotes form also dropped the previous snapshot's markers. Fix (BE trungkien 6eda6e99): continuity keys are copied verbatim by Serialize(age, notes, continuitySource) and NormalizeJson; all call sites pass DetailsJson (revision falls back to the previous snapshot); string-valued markers are no longer folded into artistNotes. Tests in BibleDetailsParserTests: markers survive normalize, form edit carries them over, CHARACTER_AFTER_DEATH fires on normalized JSON; age/artistNotes behaviour unchanged. Targeted Bible+Consistency tests 285/286 (the one failure is the Postgres integration test, DB password on this machine). Tested at parser level, which every save command routes through; no handler-level test added.
<!-- SECTION:FINAL_SUMMARY:END -->
