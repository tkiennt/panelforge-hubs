---
id: TASK-16.7
title: '[Audit] Đồng bộ điều hướng và phân tách bàn Artist và Letterer'
status: Done
assignee:
  - codex
created_date: '2026-12-01T05:51:13Z'
updated_date: '2026-12-07T05:24:17Z'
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
- [x] #1 Vai trong workspace lấy từ phiên/API đáng tin cậy, không đọc `localStorage.userRole` và không mặc định PRODUCER (`workspaceRoleGuard`); cổng admin cũng không tin localStorage
- [x] #2 `artist/desk` chỉ cho Artist (Kiên chốt 2026-12-07); `letterer/desk` giữ Artist (BR-31) và Editor trên series AI (Q45)
- [x] #3 Người có ô Letter vào bàn Letterer; thao tác ấn bản không còn ở bàn Artist
- [x] #4 Có test cho nguồn vai tin cậy và quyền vào `artist/desk`
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng vai từ trạng thái phiên và membership đã xác minh để chọn route; loại bỏ vai Producer mặc định và quyền Admin suy từ cache. Giữ chuyển hướng các liên kết Letter cũ và quyền truy cập theo ô được giao. Kiểm thử route guard và hai bàn làm việc.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-8.6 làm dở — ArtistDeskView hết code ấn bản, Letterer vào `letterer/desk`. Còn: route `artist/desk` vẫn cho EDITOR (routes.tsx:1441-1443), route `letterer` vẫn cho ARTIST/EDITOR (routes.tsx:1209-1210). IMP-8.1 chưa làm: `workspaceRoleGuard.ts:48-56` vẫn tin `localStorage.userRole` và mặc định PRODUCER; cổng admin `routes.tsx:485-489` dùng localStorage; fallback overview `routes.tsx:917-922` không chặn.

2026-12-07 Kiên chốt: tách role, `artist/desk` chỉ dành cho Artist, bỏ EDITOR khỏi route này (`routes.tsx:1550`). Không áp cho `letterer/desk`: ở series AI Editor làm chữ và dịch (Q45, `EditionWorkGuard.cs`), Artist vẫn ở letterer/desk theo BR-31. Rà soát cùng ngày: phần tách edition khỏi ArtistDeskView và chuyển Artist ở ô Letter sang bàn letterer đã xong; còn lại IMP-8.1 (`workspaceRoleGuard.ts:48-56` vẫn tin `localStorage.userRole` và mặc định PRODUCER, cổng admin ở `routes.tsx:524-528` cũng vậy).

2026-12-07 rà soát: viết lại AC. #3 tick theo code: không còn code ấn bản trong `ArtistDeskView`; Artist ở ô Letter được chuyển sang bàn letterer (`ArtistDeskView.tsx:3777-3791`, `shared/lib/myTodos.ts:110-133`). Ngõ cụt điều hướng đã chuyển sang TASK-21.1 (Done). Ghi chú 03/12 về `S/letterer` đã cũ: route này giờ chuyển ARTIST/LETTERER sang khung chương, chỉ EDITOR còn danh sách cũ (`routes.tsx:1304-1318`).

07/12 gộp origin/trungkien với rà soát local: code studio (FE 93738841) đã vào trungkien qua merge FE e29399a3. Đủ 4 AC: `workspaceRoleGuard.ts` bỏ localStorage và mặc định PRODUCER, trả USER; `artist/desk` chỉ còn ARTIST và LETTERER (LETTERER bị chuyển sang bàn letterer), bỏ EDITOR; test ở `RequireWorkspaceRole.test.tsx`, `routes.producer.test.tsx`. localStorage còn lại trong `routes.tsx` chỉ dùng lấy avatar.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: Claude (audit 02/12)
created: 2026-12-02T16:56:37Z

---

Bằng chứng audit 02/12 (localhost, seed Toei Animation › Dragonball): (1) Studio Hub và /series/.../my-work của artist@ vẫn liệt kê việc Letter của Artist (Ch.7 Trang 1, Ch.1 Trang 1) và dải công đoạn trên thẻ Tiếp tục sản xuất có cả Letter; (2) letterer@ hiện vai "Thành viên" ở Toei, bấm "Xem việc của tôi" ra /series/{id}/overview và 403. Phần điều hướng (2) tách thành TASK-21.1; task này giữ phần nguồn vai tin cậy và ô Letter.

---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Guard chỉ dùng vai từ phiên và membership đã xác nhận. Không suy quyền Producer/Admin từ cache. Giữ điều hướng ô Letter sang bàn Letterer và chặn Editor ở bàn vẽ Artist. 157 ca route, guard, Artist và Letterer đạt. Typecheck đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
