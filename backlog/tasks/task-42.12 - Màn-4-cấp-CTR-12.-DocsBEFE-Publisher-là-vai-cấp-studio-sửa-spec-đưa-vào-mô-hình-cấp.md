---
id: TASK-42.12
title: >-
  [Màn 4 cấp] CTR-12. [Docs+BE+FE] Publisher là vai cấp studio: sửa spec, đưa
  vào mô hình cấp
status: Done
assignee: []
created_date: '2026-12-05T08:28:27Z'
updated_date: '2026-12-05T11:12:33Z'
labels:
  - publisher
  - docs
  - be
  - fe
dependencies: []
references:
  - panelforge-hub/docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - TASK-16.10
parent_task_id: TASK-42
priority: high
type: feature
ordinal: 353000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 05/12 (K4): Publisher là vai cấp studio, không còn là vai cấp hệ thống như trước. Hiện trạng: spec V2.6 (Module 5 §356, BR-32, BR-33(3) "Publisher duy nhất của nền tảng") ghi Publisher là vai trò hệ thống do Admin tạo, quyền phát hành cấp theo Studio (Q12 sửa 2026-12-03, IMP-0.4, TASK-16.10); BE dùng `SystemRole.Publisher` (`WorkspaceRole.Publisher` đã Obsolete); FE có cổng riêng `/publisher/*` (desk, series, revenue) ngoài mô hình studio. Việc: (1) chốt với Kiên nghĩa của "vai cấp studio" (Publisher là thành viên studio như Producer/Member, hay vẫn là tài khoản hệ thống nhưng làm việc trong khung studio đã cấp) rồi ghi Nhật ký quyết định spec và sửa các đoạn mâu thuẫn; (2) BE: phạm vi dữ liệu theo studio, không đổi máy trạng thái phát hành; (3) FE: Publisher vào mô hình cấp theo plan 17 §3.7 (cấp 1 studio đã cấp, cấp 2 Tổng quan · Việc của tôi = Chờ phát hành · Lịch phát hành · Doanh thu, cấp 3 Tổng quan series · Ấn bản & giá · Doanh thu, cấp 4 tab Ấn bản & phát hành trong khung chương chung); route `/publisher/*` cũ chuyển hướng 1 bước. Sidebar Publisher thêm vào buildNav (CTR-08) theo thoả thuận với phiên Share UI.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Spec V2.6 có dòng Nhật ký quyết định cho K4 và các đoạn Module 5, BR-32, BR-33 không còn mâu thuẫn
- [x] #2 BE: Publisher chỉ thấy và thao tác trên studio của mình; test BE theo module release đạt; không đổi máy trạng thái
- [x] #3 FE: Publisher đi qua cấp 1 → 2 → 3 → 4 với sidebar theo plan 17 §3.7; đường dẫn /publisher/* cũ chuyển hướng đúng
- [x] #4 Kiểm trình duyệt 1440 với publisher@ seed
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 (Claude, CTR-12): Kiên chọn (a) Publisher là thành viên studio (WorkspaceRole.Publisher) như Producer/Member → spec Q44 (hub 78ace57), sửa Module 5, BR-32, BR-33(3), Q8/Q12/Q43.

BE (gộp vào trungkien ecc8c2d8): bỏ SystemRole.Publisher và StudioPublisherGrant (giữ bảng cũ làm lịch sử); migration 20261205084851_PublisherStudioMemberRole chuyển grant đang hiệu lực thành workspace_members Publisher và đổi users.role Publisher → User; JWT thêm role Publisher khi có membership Publisher Active; RequireWorkspaceRole/RequireStudioPublisher kiểm theo từng studio; tài khoản ngân hàng nền tảng + duyệt VietQR chỉ Admin; Publisher đọc được danh sách series và ảnh bìa của studio mình. Máy trạng thái phát hành không đổi. Test hẹp: 982/984 đạt (Payments, Exports, Chapters, Catalog, Publisher, Admin, Workspaces, Series, Bible, RequireWorkspaceRoleFilter); 2 test Postgres integration lỗi do mật khẩu DB cục bộ, không do code. Snapshot EF kiểm bằng migrations add thử ra rỗng.

FE (gộp vào trungkien 487827a1): màn Publisher vào khung /workspaces/:ws (Tổng quan, my-work = Chờ phát hành, schedule, revenue + revenue/payments + revenue/readers; series overview/publishing/revenue; chapters/:cid/publishing), helper src/roles/publisher/lib/publisherPaths.ts, /publisher/* cũ chuyển hướng 1 bước qua PublisherLegacyRedirect; nút duyệt/từ chối VietQR ẩn ở màn studio (chỉ Admin).

Kiểm trình duyệt 1440 với publisher@ seed (DB thử riêng panelforge_ctr12): cấp 1 → studio → các màn cấp 2/3/4 hiển thị, redirect cũ đúng.

Còn lại cho AC3: sidebar Publisher trong buildNav (CTR-08) — đã gửi danh sách mục cho phiên Share UI; nhánh publisher cũ trong AppShell.tsx (isPublisher theo vai hệ thống, href /publisher/*) giờ là code chết, Share UI gỡ khi thêm mục mới.

Sửa đích FE theo quy định mới (Kiên qua Main): FE CTR-12 nằm ở `trungkien-ui-fix-0512` 825b3807 (đã gộp ui-fix gồm CTR-08 buildNav + a22bbb21, typecheck sạch, 119 test hẹp đạt); FE `trungkien` đã đưa về a77c874d. BE vẫn ở `trungkien` ecc8c2d8.

Nhánh ui-fix-0512 đã bỏ (Kiên): FE CTR-12 cùng hai sửa tiêu đề (Chờ phát hành, Lịch phát hành riêng) nằm ở FE `trungkien` 9d5e65f0. Share UI thêm PUBLISHER vào buildNav.

2026-12-05 (Claude, ctr-12-nav) AC3: đối chiếu buildNav với plan 17 §3.7 — cấp 2 Publisher: Tổng quan · Việc của tôi (→ my-work = Chờ phát hành) · Lịch (→ schedule = Lịch phát hành) · Quản trị: Doanh thu (revenue + revenue/payments, revenue/readers); SERIES = mọi series của studio; cấp 3: Tổng quan series · Ấn bản & giá · Doanh thu; cấp 4 chapters/:cid/publishing làm sáng mục Ấn bản & giá. /publisher/* cũ (index, desk, series, series/:id, revenue, chapter, readers, workspace revenue, *) chuyển 1 bước qua PublisherLegacyRedirect. Gỡ code chết trong AppShell.tsx (khung PUBLISHER PORTAL, breadcrumb hồ sơ publisher, mục menu /publisher/desk, guard nav rỗng, ngoại lệ href /publisher): FE 78c7cffe, merge vào trungkien 8eb41ba6. typecheck sạch; test hẹp 109/109 (AppShell, nav/buildNav, roles/publisher, legacyRedirectTargets). Lần này chưa kiểm trình duyệt vì BE/FE không chạy; lần kiểm 1440 với publisher@ ở AC4 vẫn còn hiệu lực cho các màn. Kiên nhắc lại: Publisher do Producer phân theo studio, không phải vai hệ thống.

2026-12-05 (agy + Claude review) Test route /publisher/* cũ: agy viết src/roles/publisher/views/PublisherLegacyRedirect.test.tsx (brief .agy-briefs/ctr12-redirect-test.md, FE 981520ee); Claude sửa so khớp đích chính xác thay vì chuỗi con (a490abb3); merge vào trungkien 2e51222b. 16/16 đạt, typecheck sạch. Phủ: 1 studio / 0 / 2 studio / lỗi API, series, doanh thu series giữ query, chương → chapters/:cid/publishing, đường có workspaceId không gọi API, chuyển bằng REPLACE (một bước).
<!-- SECTION:NOTES:END -->
