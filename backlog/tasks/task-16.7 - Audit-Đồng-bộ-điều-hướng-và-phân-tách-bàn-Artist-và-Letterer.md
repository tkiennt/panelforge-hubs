---
id: TASK-16.7
title: '[Audit] Đồng bộ điều hướng và phân tách bàn Artist và Letterer'
status: To Do
assignee: []
created_date: '2026-12-01T05:51:13Z'
updated_date: '2026-12-07T05:09:24Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: task
ordinal: 98000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-8.1/8.6, phần tùy chọn 8.9. TASK-3 và TASK-11 đã có các desk riêng; tập trung đường dẫn còn lẫn vai và đường phân công BR-31.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Role lấy từ phiên đáng tin cậy; người có Letter cell vào bàn Letterer; thao tác edition không còn ở bàn Artist.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-8.6 làm dở — ArtistDeskView hết code ấn bản, Letterer vào `letterer/desk`. Còn: route `artist/desk` vẫn cho EDITOR (routes.tsx:1441-1443), route `letterer` vẫn cho ARTIST/EDITOR (routes.tsx:1209-1210). IMP-8.1 chưa làm: `workspaceRoleGuard.ts:48-56` vẫn tin `localStorage.userRole` và mặc định PRODUCER; cổng admin `routes.tsx:485-489` dùng localStorage; fallback overview `routes.tsx:917-922` không chặn.

2026-12-07 Kiên chốt: tách role, `artist/desk` chỉ dành cho Artist, bỏ EDITOR khỏi route này (`routes.tsx:1550`). Không áp cho `letterer/desk`: ở series AI Editor làm chữ và dịch (Q45, `EditionWorkGuard.cs`), Artist vẫn ở letterer/desk theo BR-31. Rà soát cùng ngày: phần tách edition khỏi ArtistDeskView và chuyển Artist ở ô Letter sang bàn letterer đã xong; còn lại IMP-8.1 (`workspaceRoleGuard.ts:48-56` vẫn tin `localStorage.userRole` và mặc định PRODUCER, cổng admin ở `routes.tsx:524-528` cũng vậy).
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: Claude (audit 02/12)
created: 2026-12-02T16:56:37Z

---

Bằng chứng audit 02/12 (localhost, seed Toei Animation › Dragonball): (1) Studio Hub và /series/.../my-work của artist@ vẫn liệt kê việc Letter của Artist (Ch.7 Trang 1, Ch.1 Trang 1) và dải công đoạn trên thẻ Tiếp tục sản xuất có cả Letter; (2) letterer@ hiện vai "Thành viên" ở Toei, bấm "Xem việc của tôi" ra /series/{id}/overview và 403. Phần điều hướng (2) tách thành TASK-21.1; task này giữ phần nguồn vai tin cậy và ô Letter.

---
<!-- COMMENTS:END -->
