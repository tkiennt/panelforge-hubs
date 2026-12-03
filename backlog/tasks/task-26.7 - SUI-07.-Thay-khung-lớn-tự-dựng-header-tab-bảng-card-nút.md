---
id: TASK-26.7
title: 'SUI-07. Thay khung lớn tự dựng: header, tab, bảng, card, nút'
status: To Do
assignee: []
created_date: '2026-12-03T04:10:11Z'
labels:
  - frontend
  - SUI
dependencies:
  - TASK-26.3
  - TASK-26.4
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
  - docs/note/plans/08_UI_QUALITY_PLAN.md
parent_task_id: TASK-26
priority: low
type: enhancement
ordinal: 153000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần lớn độ lệch giao diện nằm ở khung: 28 `<h1>` thô và 2 header cục bộ (AdminPageHeader, ProducerSharedHeader), 33 tablist tự dựng, 31 bảng ngoài admin, ~220 card tự code, 1077 `<button>` thô (publisher 69/0, admin 15/0, artist 146/3). Rủi ro layout cao hơn SUI-06 nên làm sau và tránh file đang được tách ở UIQ-03/ART-12/REV-06. Trang guest auth/legal giữ header riêng. Cần Lead chốt Tabs hay SegTabs làm chuẩn (plan 13 §4).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Header trang trong roles/* dùng PageHeader (trừ guest auth/legal)
- [ ] #2 Tablist tự dựng chuyển sang tab chuẩn đã chốt
- [ ] #3 Bảng ngoài admin dùng DataTable
- [ ] #4 Publisher, admin, artist không còn `<button>` thô cho nút thường và nút icon
- [ ] #5 Có ảnh chụp trước/sau cho mỗi role đã sửa; test view bị sửa và typecheck xanh
<!-- AC:END -->
