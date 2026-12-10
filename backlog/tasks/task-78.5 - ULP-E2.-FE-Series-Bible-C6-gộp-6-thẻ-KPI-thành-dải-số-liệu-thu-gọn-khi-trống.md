---
id: TASK-78.5
title: >-
  ULP-E2. [FE] Series Bible (C6): gộp 6 thẻ KPI thành dải số liệu, thu gọn khi
  trống
status: Done
assignee: []
created_date: '2026-12-10T18:21:42Z'
updated_date: '2026-12-10T18:54:02Z'
labels:
  - ui-loop
  - agy
  - bible
dependencies: []
parent_task_id: TASK-78
priority: medium
type: enhancement
ordinal: 485000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
C6 nằm trong `ui-loop-contributor.md` và mục "Còn lại" của `ui-loop-editor-publisher.md`. Màn `src/shared/features/series-bible/SeriesBibleView.tsx` dùng chung cho Editor và các vai đóng góp. Không đổi luồng khoá Canon.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 6 thẻ KPI gộp thành một SummaryBand
- [ ] #2 Thẻ Việc được giao cho bạn (0) thu gọn thành một dòng khi trống
- [ ] #3 Bỏ chip đếm 0 trên các tab
- [ ] #4 Luồng khoá Canon và các hành động của Editor giữ nguyên; test SeriesBible liên quan đều qua
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Làn Editor tự làm ở `6dd722bf`, merge vào trungkien `68bc056f`, 35/35 test pass. Hàng đợi agy e2 đã huỷ.
<!-- SECTION:NOTES:END -->
