---
id: TASK-99.2
title: P40-P2-3. [FE] Dải báo lời mời Studio ở đầu khu Độc giả
status: Done
assignee: []
created_date: '2026-12-26T07:13:25Z'
updated_date: '2026-12-26T07:13:32Z'
labels:
  - plan-40
  - fe
dependencies: []
documentation:
  - docs/note/plans/40_WRITER_SOLO_VS_CONTRIBUTOR_FLOW.md
modified_files:
  - panelforge-fe/src/roles/reader/components/PendingInvitationBanner.tsx
  - panelforge-fe/src/roles/reader/components/PendingInvitationBanner.test.tsx
  - panelforge-fe/src/roles/reader/layout/ReaderLayout.tsx
  - panelforge-fe/src/locales/vi/workspace.json
  - panelforge-fe/src/locales/en/workspace.json
parent_task_id: TASK-99
priority: high
type: feature
ordinal: 631000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan 40 §7 P2-3 (T5 ở §5.1): Độc giả có lời mời vào Studio đang chờ thấy một dải báo ở đầu mọi trang /catalog, không chặn toàn màn hình. Dải báo dẫn tới /catalog/notifications, nơi nhận lời.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có 1 lời mời: dải báo nêu tên Studio và vai, nút dẫn /catalog/notifications
- [x] #2 Nhiều lời mời: nêu số lượng
- [x] #3 Không có lời mời hoặc lỗi: không hiện gì
- [x] #4 Ẩn trên /catalog/notifications và khi chưa đăng nhập
- [x] #5 Component dùng lại được ở /start (props enabled, className)
- [x] #6 i18n vi/en, test Vitest qua
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien: c681959e (gộp ac434f25), chưa push. Component PendingInvitationBanner({ enabled = true, className }) ở roles/reader/components, đọc workspaceService.getPendingInvitations qua React Query (key ['workspace','pending-invitations'], staleTime 0). Gắn trong ReaderLayout cho người đã đăng nhập, trừ /catalog/notifications. Vai lời mời ở cấp workspace (Producer, Publisher, Member) được dịch qua workspace.shelf.role.*. Chuỗi mới: workspace.reader.inviteBanner.{one,many,view}. Kiểm: typecheck, i18n:check, eslint các file sửa, 6 test Vitest qua; trình duyệt :5173 với reader@ có lời mời Member từ KomaForge Studio, đã gỡ lời mời sau khi kiểm.
<!-- SECTION:FINAL_SUMMARY:END -->
