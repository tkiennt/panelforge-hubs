---
id: TASK-57.7
title: '[UI chung] VHC-07. Màn duyệt của Editor theo tầng nền và thẻ dùng chung'
status: Done
assignee: []
created_date: '2026-12-08T04:37:26Z'
updated_date: '2026-12-08T05:53:04Z'
labels:
  - frontend
  - ui
  - VHC
  - editor
dependencies:
  - TASK-57.3
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-57
priority: medium
type: enhancement
ordinal: 404000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ChapterReviewView, ReviewView và ScriptReviewView (khoảng 5.900 dòng) không dùng Card/Panel: 36 chỗ nền trắng và 30 khung viền tự dựng, nên cột công cụ, vùng xem và danh sách finding/ChangeRequest cùng một mặt trắng. Đợt này đưa bố cục 3 cột §3.4 lên tầng nền mới, thay khối tự dựng bằng primitive và dùng dải đầu theo trạng thái cho finding chặn (§4.8.4). Chưa có ảnh hiện trạng vì tài khoản mẫu đã chụp không có vai Editor.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Cột trái/phải của ba màn duyệt ở tầng thẻ, vùng giữa ở tầng nền trang, ở cả sáng và tối
- [x] #2 Khối tự dựng trong ba màn được thay bằng Card/Panel/DataTable, trừ vùng trang truyện .pf-paper-light
- [x] #3 Finding và ChangeRequest đang chặn nhận ra được bằng dải đầu theo trạng thái kèm chữ hoặc icon
- [x] #4 data-testid và luồng duyệt hiện có không đổi; test của ba màn đạt
- [ ] #5 Ảnh trước/sau bằng tài khoản Editor ở sáng và tối trong docs/note/screenshots/vhc/
<!-- AC:END -->
