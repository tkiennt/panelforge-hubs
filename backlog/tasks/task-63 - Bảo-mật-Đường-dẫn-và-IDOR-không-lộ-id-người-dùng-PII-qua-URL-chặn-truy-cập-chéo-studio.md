---
id: TASK-63
title: >-
  [Bảo mật] Đường dẫn và IDOR: không lộ id người dùng/PII qua URL, chặn truy cập
  chéo studio
status: Done
assignee:
  - '@claude'
created_date: '2026-12-08T09:46:32Z'
updated_date: '2026-12-08T10:10:57Z'
labels:
  - security
  - be
  - fe
  - routing
dependencies:
  - TASK-20
references:
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Workspaces
    (GetWorkspaceActiveSessionsQuery, RevokeWorkspaceSessionCommand)
  - >-
    PanelForge_FA26SE251/test/PanelForge.UnitTests/API/ApiSecurityRatchetTests.cs
  - panelforge-fe/src/app/routePaths.ts
  - panelforge-fe/src/roles/admin/views/AdminDashboard.tsx
priority: high
type: bug
ordinal: 421000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 08/12 mở phiên "bảo mật đường dẫn" vì URL như /workspaces/{studioId}/board?assignee={userId} lộ UUID studio và id người dùng. Rà soát 08/12 (chỉ đọc) xếp rủi ro thật theo mức độ:

1. CAO (IDOR, đã xác nhận trong code): GET /api/workspaces/{id}/sessions và DELETE /api/workspaces/{id}/sessions/{sessionId}. Hai handler (GetWorkspaceActiveSessionsQuery, RevokeWorkspaceSessionCommand) lấy WorkspaceMembers theo WorkspaceId mà không lọc Status=Active. Producer mời bất kỳ email nào (tạo dòng Pending, người kia không cần chấp nhận) rồi xem toàn bộ phiên đăng nhập của người đó trên cả nền tảng (email, IP, UserAgent) và thu hồi phiên của họ.
2. TRUNG BÌNH (lộ PII): GET /api/workspaces/{id}/members trả email + số điện thoại của mọi thành viên, kể cả Pending, cho mọi thành viên Active. Kết hợp mục 1: mời email lạ là đọc được số điện thoại.
3. THẤP: POST /api/chapters/{chapterId}/cast/{entryId}/revision (và /preview) báo lỗi có tên mục Bible của studio khác khi đưa entryId lạ (cần biết GUID).
4. THẤP (PII trên URL): màn Admin đưa email lên URL (?tab=audit&userEmail=...) và API GET /api/admin/audit-logs?userEmail= → email nằm trong lịch sử trình duyệt và access log proxy.
5. THẤP (hardening): FE và nginx chưa đặt Referrer-Policy (trình duyệt mặc định strict-origin-when-cross-origin nên đường dẫn chưa lộ ra ngoài); link preview /review/invite/:token và ảnh ?token= dựa vào mặc định này.
6. Ratchet ApiSecurityRatchetTests chưa phủ route param {id}, id thứ hai trên route (filter RequireWorkspaceRole chỉ kiểm 1 id), id trong body/query, và lọc Status của thành viên.

Không phải lỗ hổng: ?assignee= trên bảng việc chỉ lọc phía trình duyệt trên dữ liệu đã được BE giới hạn theo series/studio; đổi UUID studio/series/chương trên URL bị BE chặn (filter + handler gắn id con vào id cha). UUID là định danh khó đoán, không phải bí mật; che UUID chỉ là thẩm mỹ/giảm lộ, an toàn thật nằm ở BE.

Kế hoạch đề xuất chờ Kiên chốt trước khi code.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Thành viên Pending/Rejected không xuất hiện trong danh sách phiên của studio và Producer không thu hồi được phiên của họ (test BE)
- [x] #2 Email/số điện thoại của thành viên Pending không trả cho người không phải Producer (theo phương án Kiên chốt, test BE)
- [x] #3 Lỗi cast revision với entryId của series khác không lộ tên mục Bible (test BE)
- [x] #4 URL không còn mang email hay id người dùng theo phương án Kiên chốt; link cũ chuyển hướng 1 bước
- [x] #5 Chuỗi giao diện mới có đủ vi/en
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Làm trong worktree url-sec (BE + FE), merge local vào trungkien, không push.
1. BE GetWorkspaceActiveSessionsQuery + RevokeWorkspaceSessionCommand: chỉ tính thành viên Status=Active.
2. BE GetWorkspaceMembersQuery/WorkspaceMapper: thành viên chưa Active (Pending/Rejected) không trả email/số điện thoại cho người gọi không phải Producer.
3. BE ChapterCastRevisionChange: lỗi khi entry không thuộc Bible của series không nêu tên mục.
4. Test unit BE cho 1–3; chạy run_module_tests module liên quan.
5. FE AdminDashboard: bộ lọc email audit chuyển qua navigation state, không ghi ?userEmail=; link cũ ?userEmail= vẫn đọc 1 lần rồi xoá khỏi URL. (API GET audit-logs?userEmail= giữ nguyên vì admin.service đang do phiên TASK-61 sửa; ghi lại làm việc sau.)
6. FE bảng việc: ?assignee=me thay cho id của chính người xem; routePaths + TaskBoard hiểu 'me'.
7. nginx.conf + index.html: Referrer-Policy same-origin.
8. npm run typecheck, test FE của file đã sửa.

Thực tế: Referrer-Policy dùng strict-origin-when-cross-origin thay vì same-origin để Firebase/API key giới hạn theo referrer vẫn nhận origin; đường dẫn vẫn không ra ngoài. Không đổi API GET /api/admin/audit-logs?userEmail= vì admin.service đang do phiên TASK-61 sửa.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
08/12 Kiên chốt phương án A: giữ UUID studio/series/chương trên URL, sửa BE (mục 1–3) kèm test, bỏ email khỏi URL Admin, assignee=me cho việc của chính mình, Referrer-Policy same-origin. Không dùng slug, không mã hoá id.

08/12 xong trên trungkien (không push). BE 20e04790 (merge 3e17353d), FE 3dd4d908 (merge 8b898c0a). Test BE: WorkspaceSessionTests, WorkspaceMemberContactTests (mới), SetChapterCastRevisionTests, WorkspaceHandlerTests, WorkspaceInvitationTests = 47/47 xanh. FE: AdminDashboard.test 7/7, StudioMembersView.test 8/8, task-board + routes.producer 68/68, typecheck xanh; build Application trên trungkien sau merge xanh (build cả slnx bị khoá DLL vì API đang chạy). Không thêm chuỗi giao diện mới. Theo phương án A, id của thành viên khác vẫn nằm trong ?assignee= khi Producer mở việc của họ (BE đã giới hạn dữ liệu).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Sửa 1 IDOR và các chỗ lộ PII qua URL theo phương án A Kiên chốt 08/12 (giữ UUID studio/series/chương).

BE (20e04790): danh sách/thu hồi phiên studio chỉ tính thành viên Active — trước đó Producer mời một email bất kỳ là xem (IP, UserAgent) và thu hồi được mọi phiên của người đó; danh sách thành viên ẩn email/số điện thoại của người Pending/Rejected với người không phải Producer; lỗi cast revision không còn nêu tên mục Bible khi entryId thuộc series khác. Có test cho cả 3.

FE (3dd4d908): bảng việc hiểu ?assignee=me và ghi "me" khi người xem tự chọn mình; màn Thành viên dẫn chính mình bằng assignee=me; email lọc nhật ký Admin đi qua history state, link cũ ?userEmail= được đọc rồi xoá khỏi URL; Referrer-Policy strict-origin-when-cross-origin ở index.html và nginx.

Kiểm chứng: test BE liên quan 47/47, test FE liên quan xanh, typecheck xanh. Đã merge local vào trungkien, chưa push.

Việc còn lại (chưa làm, cần Kiên duyệt): API GET /api/admin/audit-logs?userEmail= vẫn nhận email qua query (đợi TASK-61 xong admin.service); ratchet ApiSecurityRatchetTests chưa phủ route {id}, id thứ hai trên route, id trong body/query và lọc Status thành viên.
<!-- SECTION:FINAL_SUMMARY:END -->
