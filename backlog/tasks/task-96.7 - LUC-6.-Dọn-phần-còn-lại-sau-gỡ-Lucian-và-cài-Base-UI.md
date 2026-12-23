---
id: TASK-96.7
title: LUC-6. Dọn phần còn lại sau gỡ Lucian và cài Base UI
status: Done
assignee: []
created_date: '2026-12-23T08:22:11Z'
updated_date: '2026-12-23T08:35:07Z'
labels:
  - frontend
  - ui
dependencies: []
modified_files:
  - panelforge-fe/scripts/ui-baseline.json
  - panelforge-fe/src/shared/ui/Toast.tsx
  - panelforge-fe/src/shared/context/ToastContext.test.tsx
  - panelforge-fe/src/shared/views/UserProfileView.css
  - panelforge-fe/package.json
  - panelforge-fe/package-lock.json
  - panelforge-fe/src/roles/producer/modals/SeriesMembersModal.tsx
  - panelforge-fe/src/roles/producer/modals/SeriesMembersModal.test.tsx
  - panelforge-hub/docs/note/plans/09_MODERN_WEB_PLAN.md
parent_task_id: TASK-96
type: chore
ordinal: 599000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sau đợt gỡ Lucian (TASK-96) và cài Base UI (TASK-90.36) còn 17 chỗ cũ được miễn trong scripts/ui-baseline.json (class u070-type-* ở Toast làm móc test, 16 selector u074-* chết ở UserProfileView.css), gói @floating-ui/react có thể không còn dùng, hộp thành viên series hiển thị 'Series' dính liền số thành viên, 9 ca hỏng có từ trước trong SeriesMembersModal.test.tsx, và 09_MODERN_WEB_PLAN.md trỏ tới file đã xoá ArtistAuxiliaryRadialMenu.tsx.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Phần lucian trong scripts/ui-baseline.json rỗng và npm run ui:check sạch
- [x] #2 @floating-ui/react được gỡ nếu không còn file nào import
- [x] #3 Đầu hộp thành viên series có khoảng cách giữa tên series và số thành viên
- [x] #4 SeriesMembersModal.test.tsx và ToastContext.test.tsx chạy xanh, nguyên nhân hỏng được ghi lại
- [x] #5 09_MODERN_WEB_PLAN.md không còn trỏ tới ArtistAuxiliaryRadialMenu.tsx
- [x] #6 typecheck, i18n:check, build xanh; đã merge vào trungkien của FE, không push
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien merge 22d1f8bc (no push): 7f36498d Toast dùng data-tone thay u070-type-*, xoá 16 selector u074-*, baseline lucian rỗng; 5bd62657 gỡ @floating-ui/react (git grep: không còn import); 30d41e84 gap-3 ở đầu hai cột hộp thành viên series; 9967910c test mock getSeriesCandidates. Nguyên nhân 9 ca hỏng: component đã chuyển sang seriesService.getSeriesCandidates nhưng test vẫn mock workspaceService.getMembers, nên mỗi lần tải ném lỗi. Assertion publisher Pending bị bỏ vì GetSeriesCandidatesQuery đã chỉ lấy thành viên Active. Hub 109a14d: MWG-05 bỏ 4 file đã xoá, ghi floating-ui đã gỡ. Kiểm tra: typecheck, ui:check, i18n:check, build xanh; shared/ui + ToastContext + SeriesMembersModal 118/118; typecheck + ui:check xanh lại trên trungkien. Để lại: ảnh nền mờ Reader và theme Giấy sáng chờ Kiên; ghi chú luc-check không nêu lỗi nhỏ nào khác (không có mục chip lọc trạng thái).
<!-- SECTION:FINAL_SUMMARY:END -->
