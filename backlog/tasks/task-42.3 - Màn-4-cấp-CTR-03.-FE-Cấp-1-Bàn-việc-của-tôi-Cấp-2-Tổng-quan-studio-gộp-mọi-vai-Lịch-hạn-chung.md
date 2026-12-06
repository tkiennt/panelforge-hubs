---
id: TASK-42.3
title: >-
  [Màn 4 cấp] CTR-03. [FE] Cấp 1 Bàn việc của tôi, Cấp 2 Tổng quan studio gộp
  mọi vai, Lịch hạn chung
status: Done
assignee:
  - claude-ctr-03
created_date: '2026-12-05T08:01:42Z'
updated_date: '2026-12-05T11:01:13Z'
labels:
  - fe
  - ui
  - writer
  - artist
  - letterer
dependencies:
  - TASK-42.1
  - TASK-42.2
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: high
type: feature
ordinal: 336000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Người làm cho nhiều studio cần một chỗ thấy mọi việc (cấp 1, /my-work), và trong một studio cần thấy mình ở series nào với vai gì, phần của mình tới đâu (cấp 2, /workspaces/:ws). Hiện cấp studio của Writer/Artist chỉ là danh sách series thẻ to, Letterer có màn riêng ở /overview, Lịch hạn có hai khuôn. Vì vai gán theo series (D10), hai cấp này gộp mọi vai của người dùng. Khối, route, wireframe: plan 17 §3.2, §3.3, §5.1, §5.2. Chờ Kiên chốt Q1, Q3, Q8.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 /my-work có KPI Cần sửa, Đang làm, Có thể bắt đầu, Quá hạn (bấm để lọc), danh sách việc nhóm theo hạn có chip studio/series/vai, hạn 14 ngày tới, thông báo chưa đọc và danh sách studio của tôi theo kết quả Q8
- [x] #2 /workspaces/:ws hiển cùng một màn tổng quan cho Writer, Artist, Letterer: việc cần làm tối đa 8 dòng, bảng Series của tôi có chip vai và thanh phần của tôi 5 trạng thái, hạn sắp tới
- [x] #3 Người giữ hai vai khác nhau ở hai series cùng studio thấy cả hai series với đúng vai từng series
- [x] #4 /workspaces/:ws/overview chuyển hướng một bước về tổng quan studio, giữ tham số
- [x] #5 Lịch hạn studio dùng một màn chung cho ba vai, gộp hạn kịch bản của Writer và hạn ô lưới của Artist/Letterer
- [x] #6 Khối không có số liệu thật thì ẩn; có trạng thái tải, lỗi, rỗng; chuỗi vi và en; theo DESIGN_RULES
- [x] #7 Có test cho hai màn và cho chuyển hướng /overview
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox panelforge-agent-ctr-03 (feature/ctr-03-fe từ trungkien).
1. myTodos.ts: thêm bộ lọc KPI dùng chung (rework / inProgress / startable / overdue) + đếm; vẫn từ todosFromMyWork như sidebar.
2. series.service: getMySeries(workspaceId?) → GET /me/series; type MySeries theo BE MySeriesDto.
3. Khối dùng chung src/shared/features/my-todos/: MyTodoKpiRow, UpcomingDeadlines (14 ngày), UnreadNotificationsPanel (5 dòng), MyStudiosPanel.
4. MyWorkHubView (cấp 1): chào + n việc, KPI lọc, MyTodoList nhóm theo hạn (chip studio/series/vai), cột phải: Hạn 14 ngày, Thông báo chưa đọc, Studio của tôi. Giữ khối việc dịch. Khi có workspaceId (my-work trong studio) ẩn Studio của tôi.
5. ContributorStudioOverview (cấp 2) thay MemberSeriesPortal trong StudioOverviewView cho vai không phải Producer: header + chip vai gộp, KPI, ≤8 việc + Xem tất cả, Series của tôi (chip vai, StageStackBar myCells, hạn gần nhất, Vào series), Hạn sắp tới 5 dòng, khối Chờ bạn duyệt nếu có vai Editor (Q3). Xoá MemberSeriesPortal.
6. Q1: sau đăng nhập người không phải Producer: 1 studio → tổng quan studio, ≥2 → /my-work (App.tsx handleApiLoginSuccess).
7. /overview → toStudioHome giữ query: thêm test.
8. i18n vi/en, typecheck, test hẹp, kiểm trình duyệt 1440.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
05/12 Main đối chiếu FE 7eeefc65 (merge a365910c vào trungkien). 6 file test CTR-03 pass, 61 test (MyWorkHubView, ContributorStudioOverview, StudioOverviewView, legacyRedirectTargets, memberLanding, myTodos). Đạt #1 #2 #3 #4 #6 #7. #6 chỉ có bằng chứng từ test và i18n vi/en, chưa xem trên trình duyệt. CHƯA đạt #5: StudioScheduleView đã dùng chung cho ba vai (CTR-10) nhưng chỉ hiện targetReleaseDate của chương, chưa gộp hạn kịch bản của Writer và hạn ô lưới của Artist/Letterer. Task giữ In Progress.

05/12 #5 xong: FE feat 01a3fc2f, merge 667083b8 vào trungkien (chưa push). Lịch hạn chung (StudioScheduleView, scope mine, tab Hạn sản xuất) có khối "Hạn của tôi" (src/shared/features/my-todos/MyDeadlinesPanel.tsx): lấy GET /api/me/work qua todosFromMyWork, lọc studio (và ?series=), gộp hạn kịch bản Writer (MyScriptChapterDto.DueDate) và hạn lô lưới Artist/Letterer (MyTaskLotDto.DueDate), bỏ việc chưa có hạn và hàng chờ duyệt; hiển thị bằng MyTodoList (nhóm theo hạn, chip vai từng series). Producer giữ nguyên, không gọi /me/work. Có tải/lỗi+thử lại/rỗng, chuỗi vi/en. Không cần BE. Test: StudioScheduleView.test.tsx 12/12 (thêm 5: Writer series A + Artist series B thấy cả hai hạn, lọc ?series=, rỗng, lỗi thử lại, Producer không có khối) + my-todos + myTodos, tổng 20 pass; typecheck sạch trên trungkien sau merge. Chưa kiểm trên trình duyệt. Ghi chú: worktree_manager -Action finish dừng ở `git checkout` (PowerShell 5.1 coi stderr là lỗi) nên merge làm tay bằng git merge --no-ff cùng thông điệp.
<!-- SECTION:NOTES:END -->
