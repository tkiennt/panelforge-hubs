---
id: TASK-43
title: '[Editor] Tab Phân công chỉ xem thay Lưới công đoạn, bỏ Bảng việc riêng'
status: Done
assignee: []
created_date: '2026-12-05T08:02:50Z'
updated_date: '2026-12-05T09:01:44Z'
labels:
  - editor
  - fe
  - task-board
dependencies: []
modified_files:
  - >-
    panelforge-fe/src/roles/editor/views/production/EditorChapterProductionView.tsx
  - panelforge-fe/src/app/AppShell.tsx
  - panelforge-fe/src/app/routes.tsx
  - panelforge-fe/src/app/legacyRedirectTargets.ts
  - panelforge-fe/src/app/editorBreadcrumb.tsx
  - panelforge-fe/src/locales/vi/production.json
  - panelforge-fe/src/locales/en/production.json
priority: medium
type: enhancement
ordinal: 341000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Yêu cầu Kiên: đưa phần Phân công giống Producer thay cho phần công đoạn của Editor, xoá bảng việc riêng lẻ của Editor.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tab grid của Editor tên Phân công, hiện TaskBoard dùng chung khoá theo chương, chỉ xem (không chọn thẻ, không thanh giao việc)
- [x] #2 Chương tiền sản xuất vẫn hiện lưới công đoạn như Producer
- [x] #3 Sidebar Editor (studio và series) không còn mục Bảng việc; breadcrumb bỏ nhánh Bảng việc
- [x] #4 Link cũ không 404: series /work -> production?tab=grid (giữ chapter và bộ lọc); studio /board?series= -> tab Phân công của series đó; studio /board -> Cần duyệt
- [x] #5 Typecheck và test hẹp xanh; kiểm trình duyệt 1440 bằng editor seed
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE commit 7a69b608 trên trungkien. Editor dùng TaskBoard (scope series, viewerRole EDITOR, lockedChapter) trong tab Phân công; TaskBoard sẵn tắt chọn và AssignBar cho EDITOR. Danh sách chương tự đóng ở tab này dưới 1600px như Producer. Gỡ 2 mục sidebar Bảng việc của Editor và nhánh breadcrumb; thêm fromEditorStudioBoard, route series work của EDITOR dùng fromSeriesWorkBoard. Xoá key production.tabs.grid không còn dùng. Lưu ý: commit 7a69b608 lỡ cuốn hunk chưa commit của session khác (xoá LettererScheduleView, seriesListHref ở AppShell, 1 test AppShell); commit dde91b03 của session đó đã hoàn tác chúng trong lịch sử, các thay đổi đó vẫn còn chưa commit trong working tree.
<!-- SECTION:FINAL_SUMMARY:END -->
