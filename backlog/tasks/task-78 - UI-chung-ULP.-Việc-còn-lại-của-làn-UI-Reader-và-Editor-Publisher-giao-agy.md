---
id: TASK-78
title: '[UI chung] ULP. Việc còn lại của làn UI Reader và Editor/Publisher (giao agy)'
status: To Do
assignee: []
created_date: '2026-12-10T18:20:27Z'
labels:
  - ui-loop
  - agy
  - frontend
dependencies: []
references:
  - layout-html/reader-header.html
  - panelforge-hub/docs/note/plans/27_UI_HIERARCHY_PLAN.md
priority: medium
type: enhancement
ordinal: 480000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ngày 2026-12-11 Kiên dừng 2 làn Claude của vòng kiểm thử UI là Reader/công khai và Editor/Publisher, để tiết kiệm hạn mức. Việc còn lại giao cho agy. Main hoặc Claude nghiệm thu bằng cách đọc hết diff.

Nguồn:
- Quy ước chung: `side-session-notes/local_afff247e-48ba-4c5d-8007-035dcf62eab9/UI_LOOP_PROTOCOL.md`.
- Báo cáo của 2 làn: `ui-loop-reader.md` và `ui-loop-editor-publisher.md` trong cùng thư mục.

Trạng thái code khi dừng:
- Editor/Publisher: mọi commit trên `feature/ui-editor-publisher-fe` (đến `8702709d`) đã merge vào `trungkien`. Worktree sạch.
- Reader: vòng 2 đã merge (`a976aa60`). Header A đang làm dở, chưa commit, nằm trong worktree `panelforge-agent-ui-reader-header` (nhánh `feature/ui-reader-header`). Gồm 6 file: `ReaderLayout.tsx`, `readerContext.ts`, `PublicCatalogView.tsx`, `catalog-banner.css` và locale `workspace` (vi, en).

Kiên đã duyệt:
- header Reader theo phương án A, thanh tab dưới có chữ;
- làm theo mọi đề xuất giảm thẻ, kể cả gộp thẻ ở Ví và bỏ bảng so sánh ở Bảng giá.

Không push.
<!-- SECTION:DESCRIPTION:END -->
