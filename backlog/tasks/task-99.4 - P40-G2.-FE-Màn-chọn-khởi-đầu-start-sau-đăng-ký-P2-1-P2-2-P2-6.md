---
id: TASK-99.4
title: P40-G2. [FE] Màn chọn khởi đầu /start sau đăng ký (P2-1, P2-2, P2-6)
status: Done
assignee: []
created_date: '2026-12-26T07:22:45Z'
updated_date: '2026-12-26T07:22:53Z'
labels:
  - plan-40
  - fe
dependencies: []
documentation:
  - docs/note/plans/40_WRITER_SOLO_VS_CONTRIBUTOR_FLOW.md
modified_files:
  - panelforge-fe/src/roles/guest/views/StartChoiceView.tsx
  - panelforge-fe/src/roles/guest/views/StartChoiceView.test.tsx
  - panelforge-fe/src/app/routes.tsx
  - panelforge-fe/src/App.tsx
  - panelforge-fe/src/App.test.tsx
  - panelforge-fe/src/roles/guest/views/RegisterPage.tsx
  - panelforge-fe/src/roles/guest/views/AuthPages.test.tsx
  - panelforge-fe/src/locales/vi/workspace.json
  - panelforge-fe/src/locales/en/workspace.json
parent_task_id: TASK-99
priority: high
type: feature
ordinal: 633000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan 40 A+ §7 Giai đoạn 2: route /start (private, view roles/guest/views/StartChoiceView.tsx) có 3 lối Viết truyện ngay (onStartWriting), Đọc truyện (/catalog), Mở Studio (/catalog/pricing) và dòng "Được Studio mời? Xem lời mời" (/catalog/notifications). Đăng ký xong, Độc giả (PublicCatalog) vào /start; đăng nhập lại giữ /catalog. Không đổi BE, không migration.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 /start có 3 lối, chỉ Viết truyện ngay là nút cam, không lưu nghề
- [x] #2 Đăng ký xong Độc giả vào /start, đăng nhập lại vẫn vào /catalog
- [x] #3 Chuỗi song ngữ vi/en, i18n:check qua
- [x] #4 Test Vitest cho /start và chuyển hướng sau đăng ký qua
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien 23c474a7 (gộp 3e057604), chưa push. Route /start dùng chung ReaderLayout nên dải báo lời mời (TASK-99.2, đã gộp) tự hiện ở đây. Sửa thêm race: route /register khi đã đăng nhập chuyển tới /start thay defaultRedirectPath (lúc isReader chưa biết là /workspaces, ReaderGate đá về /catalog đè /start). Kiểm: typecheck, i18n:check, 35 test (StartChoiceView, AuthPages, App) qua; trình duyệt với reader@panelforge.com: /start hiện đúng, Viết truyện ngay vào /writer; đã xoá không gian riêng tạo lúc kiểm.
<!-- SECTION:FINAL_SUMMARY:END -->
