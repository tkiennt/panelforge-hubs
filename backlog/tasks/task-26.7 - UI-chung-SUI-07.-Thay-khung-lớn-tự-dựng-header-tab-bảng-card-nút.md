---
id: TASK-26.7
title: '[UI chung] SUI-07. Thay khung lớn tự dựng: header, tab, bảng, card, nút'
status: In Progress
assignee: []
created_date: '2026-12-03T04:10:11Z'
updated_date: '2026-12-06T04:36:59Z'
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
Phần lớn độ lệch giao diện nằm ở khung: 28 `<h1>` thô và 2 header cục bộ (AdminPageHeader, ProducerSharedHeader), 33 tablist tự dựng, 31 bảng ngoài admin, ~220 card tự code, 1077 `<button>` thô (publisher 69/0, admin 15/0, artist 146/3). Rủi ro layout cao hơn SUI-06 nên làm sau và tránh file đang được tách ở UIQ-03/ART-12/REV-06. Trang guest auth/legal giữ header riêng. QĐ-2 (Lead 2026-12-03): giữ cả hai loại tab — `Tabs` (gạch chân) chia khu vực nội dung của trang, `SegTabs` (nút gộp) đổi chế độ xem/bộ lọc trên cùng dữ liệu. Nên làm cùng SUI-09c theo role để mỗi file chỉ sửa một lần.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Header trang trong roles/* dùng PageHeader (trừ guest auth/legal)
- [x] #2 Tablist tự dựng chuyển sang `Tabs` (chia khu vực nội dung) hoặc `SegTabs` (đổi chế độ xem/bộ lọc) theo QĐ-2
- [x] #3 Xử lý phím mũi tên của Tabs và SegTabs dùng chung một hook
- [x] #4 Bảng ngoài admin dùng DataTable
- [ ] #5 Publisher, admin, artist không còn `<button>` thô cho nút thường và nút icon
- [ ] #6 Có ảnh chụp trước/sau cho mỗi role đã sửa; test view bị sửa và typecheck xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FE fb90805 + a3f4b563 + 1a6165bf + 3102952ae: tách useTabListKeyboard dùng chung cho Tabs/SegTabs; chuyển admin, publisher, editor, reader, ChapterEraTable, ScriptImportModal sang PageHeader, DataTable, Tabs/SegTabs. Còn lại: rà <button> thô trong roles/artist và chụp ảnh trước/sau (#5, #6).
<!-- SECTION:NOTES:END -->
