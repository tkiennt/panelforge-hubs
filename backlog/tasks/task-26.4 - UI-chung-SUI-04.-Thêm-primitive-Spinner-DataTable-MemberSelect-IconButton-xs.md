---
id: TASK-26.4
title: >-
  [UI chung] SUI-04. Thêm primitive Spinner, DataTable, MemberSelect, IconButton
  xs
status: Done
assignee: []
created_date: '2026-12-03T04:09:47Z'
updated_date: '2026-12-05T09:03:00Z'
labels:
  - frontend
  - SUI
dependencies: []
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
parent_task_id: TASK-26
priority: medium
type: feature
ordinal: 184000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chưa có primitive cho các mẫu lặp nhiều nhất: 179 spinner Loader2 tự dựng (cỡ và màu lệch), 46 bảng ad hoc (chỉ admin có token chung `adminTable`), 3 chỗ chọn người tự dựng bằng select ở language-edition, và nhiều nút icon toolbar nhỏ không vừa IconButton hiện tại. Cần có primitive trước khi thay hàng loạt ở SUI-06/07. Không thêm sort/paging cho bảng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Spinner có size, tone, nhãn cho trình đọc màn hình và không quay khi prefers-reduced-motion
- [x] #2 DataTable dùng chung token bảng của admin, có mật độ compact/default
- [x] #3 MemberSelect thay được 3 chỗ chọn người ở language-edition
- [x] #4 IconButton có thêm size xs và variant toolbar, default không đổi
- [x] #5 Mỗi primitive mới có test trong `ui.test.tsx`; chuỗi hiển thị có đủ vi/en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FE `a0531cde`: Spinner (xs..lg, tone, label → role=status, motion-reduce), DataTable (density, minWidth, style qua [&_th]/[&_td] token), MemberSelect trên Field Select (dùng ở EditionPageAssignment, ChapterLanguageEditions, AssignTranslationButton), IconButton size xs + variant toolbar. Test trong ui.test.tsx. Chưa có chuỗi mới cần dịch (nhãn do nơi gọi truyền vào).
<!-- SECTION:NOTES:END -->
