---
id: TASK-99.1
title: P40-G1. [FE] Mở lối Bàn viết cho Độc giả (P1-1..P1-5, P2-5)
status: Done
assignee: []
created_date: '2026-12-26T06:06:01Z'
updated_date: '2026-12-26T06:29:27Z'
labels:
  - plan-40
  - fe
dependencies: []
modified_files:
  - panelforge-fe/src/app/useStartWriting.ts
  - panelforge-fe/src/app/useStartWriting.test.tsx
  - panelforge-fe/src/App.tsx
  - panelforge-fe/src/app/routes.tsx
  - panelforge-fe/src/roles/reader/layout/SiteHeader.tsx
  - panelforge-fe/src/roles/reader/layout/ReaderLayout.tsx
  - panelforge-fe/src/roles/guest/landing/homepage/HomePage.tsx
  - panelforge-fe/src/roles/reader/views/ReaderPricingView.tsx
  - panelforge-fe/src/shared/components/StudioSwitcher.tsx
  - panelforge-fe/src/shared/components/StudioSwitcher.test.tsx
  - panelforge-fe/src/shared/views/WorkspaceListView.tsx
  - panelforge-fe/src/services/workspace.service.ts
  - panelforge-fe/src/locales/vi/workspace.json
  - panelforge-fe/src/locales/en/workspace.json
parent_task_id: TASK-99
priority: high
type: feature
ordinal: 630000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hook useStartWriting (src/app/useStartWriting.ts), App.tsx startWriting truyền qua routes.tsx onStartWriting. Nút Bàn viết ở SiteHeader, dòng miễn phí ở /catalog/pricing, mục Bàn viết trong StudioSwitcher.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Độc giả bấm Bàn viết thì vào /writer, ReaderGate không đá về
- [x] #2 Gặp 409 PERSONAL_WORKSPACE_EXISTS thì vào không gian cũ
- [x] #3 Trang Giá có dòng Chỉ viết kịch bản thì miễn phí kèm nút Bàn viết
- [x] #4 StudioSwitcher có mục Bàn viết cho người là Writer
- [x] #5 Chuỗi mới song ngữ, i18n:check qua; test file mới qua
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE commit 3e4e9331 (merge) / 413e5275 trên trungkien, chưa push. useStartWriting(markStudioMember) ở src/app/useStartWriting.ts; App.tsx: const startWriting = useStartWriting(readerAccount.markStudioMember), truyền qua AppRoutes prop onStartWriting?: () => Promise<void> tới HomePage, ReaderLayout→SiteHeader, ReaderPricingView. Luật: đã là Writer ở đâu (isWriterSomewhere) thì mở /writer; chưa thì workspaceService.openPersonalWorkspace() (409 dùng không gian cũ, dùng chung với WorkspaceListView). StudioSwitcher hiện mục Bàn viết khi isWriterSomewhere, không tạo không gian. Test: useStartWriting.test.tsx (4), StudioSwitcher.test.tsx (+2), WorkspaceListView, ReaderPricingView, HomePage, routes.public đều qua. Kiểm Playwright với reader@: nút ở header và trang Giá, bấm vào /writer, POST personal 201, lần 2 không POST, BE trả 409 đúng; đã xoá không gian riêng để reader@ về PublicCatalog. Thêm theo yêu cầu Kiên: tiêu đề Bàn viết "Việc cần làm" / "To do".
<!-- SECTION:FINAL_SUMMARY:END -->
