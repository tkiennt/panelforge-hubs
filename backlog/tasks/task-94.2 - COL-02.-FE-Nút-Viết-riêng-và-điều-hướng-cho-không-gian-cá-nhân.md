---
id: TASK-94.2
title: COL-02. [FE] Nút Viết riêng và điều hướng cho không gian cá nhân
status: Done
assignee: []
created_date: '2026-12-17T07:22:47Z'
updated_date: '2026-12-17T08:19:22Z'
labels: []
milestone: m-0
dependencies:
  - TASK-94.1
parent_task_id: TASK-94
priority: high
type: feature
ordinal: 584000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nút Viết riêng ở màn danh sách workspace. buildNav.ts và memberLanding.ts nhận ra ngữ cảnh cá nhân, ẩn Ê-kíp, Bảng việc, Kho, Doanh thu, Gate 1 và tải ảnh.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Viết riêng tạo workspace và đưa người dùng vào đó
- [x] #2 Nav của workspace cá nhân ẩn các mục Studio
- [x] #3 Chuỗi song ngữ, typecheck, i18n:check và ui:debt xanh
- [x] #4 Màn cốt truyện, Series Bible và soạn kịch bản P0 chạy được trong workspace cá nhân (workspaceRoleGuard, buildNav không giả định Studio hay Producer)
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17: worker in panelforge-agent-p1-col-fe, doing COL-02 and COL-05 together.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merged into FE trungkien at 142264e3 (52d67bce).

- **Entry point:** "Viết riêng" and "Mở không gian viết riêng" on the workspace list, and a separate Personal overview with Tạo Series.
- **Nav and header:** buildNav, SeriesHeader and the contributor overview hide Studio items in a Personal workspace.
- **Owner role:** the new isWorkspaceProducer stops treating the Personal owner as a Producer in memberLanding, StudioOverview, WorkspaceList, SeriesBible and StudioSwitcher.
- **COL-16:** EditSeriesBasicsDialog appears when canEditBasics is true.
- **Checks:** tsc, i18n and ui:debt pass; touched tests pass.
- **Browser:** the end-to-end browser run is covered by TASK-94.7.
<!-- SECTION:FINAL_SUMMARY:END -->
