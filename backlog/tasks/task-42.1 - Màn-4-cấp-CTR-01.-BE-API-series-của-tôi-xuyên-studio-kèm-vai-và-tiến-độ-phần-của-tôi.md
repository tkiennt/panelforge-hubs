---
id: TASK-42.1
title: >-
  [Màn 4 cấp] CTR-01. [BE] API series của tôi xuyên studio, kèm vai và tiến độ
  phần của tôi
status: Done
assignee: []
created_date: '2026-12-05T08:00:49Z'
updated_date: '2026-12-05T09:46:25Z'
labels:
  - be
  - writer
  - artist
  - letterer
dependencies: []
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
modified_files:
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Account/Queries/GetMySeries/GetMySeriesQuery.cs
  - PanelForge_FA26SE251/src/PanelForge.API/Controllers/AccountController.cs
  - >-
    PanelForge_FA26SE251/test/PanelForge.UnitTests/Application/Account/GetMySeriesQueryTests.cs
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: medium
type: feature
ordinal: 334000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cấp 1 (khối "Studio của tôi") và Cấp 2 (khối "Series của tôi") của plan 17 cần biết người dùng tham gia series nào, với vai gì (vai theo series, spec D10), và phần việc của họ ở mỗi series đã tới đâu. Hiện FE phải gọi danh sách series từng studio rồi ghép với GET /api/me/work, không có vai series và không có số đếm ô theo trạng thái. Xem plan 17 §6.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có endpoint trả mọi series người gọi là thành viên (studio Active), lọc được theo studio
- [x] #2 Mỗi dòng có studio, series, ảnh bìa, vai series của người gọi, số chương đang sản xuất, số ô của người gọi theo 5 trạng thái (xong, chờ duyệt, đang làm, cần sửa, chưa làm) và hạn gần nhất
- [x] #3 Series đã rời hoặc studio không còn Active không xuất hiện
- [x] #4 Có test handler cho người giữ hai vai khác nhau ở hai series của cùng một studio
- [x] #5 Hợp đồng API (endpoint, DTO, JSON mẫu) ghi vào plan 17 §6 để FE nối
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Hợp đồng API (cho FE: CTR-03, CTR-09)

`GET /api/me/series?workspaceId={guid?}` — `[Authorize]`, tài khoản lấy từ token. Bản đầy đủ: plan 17 §6.1.

- Phạm vi giống `/api/account/projects/recent` (`AccountScope`): Studio người gọi là chủ hoặc thành viên Active; Producer thấy mọi Series của Studio mình, vai khác chỉ Series còn được gán. Admin → `[]`.
- `workspaceId` bỏ trống = mọi Studio; Studio ngoài phạm vi → 403.
- `myRole`: vai trong Series (D10), Producer không được gán riêng → `"Producer"`. Enum dạng chuỗi.
- `myCells`: ô trong lô của tôi, bỏ lô Closed, ô Cancelled, chương Archived. done = Approved; pendingReview = Submitted + UnderReview; inProgress; rework = ReworkRequired; notStarted = Assigned; total = tổng.
- `nextDueDate`: hạn sớm nhất (UTC) của lô còn ô chưa duyệt, kể cả quá hạn; null nếu hết.
- `chaptersInProduction`: số chương InProduction của cả Series.
- Sắp theo workspaceName rồi title. Writer chưa có ô lưới: việc kịch bản vẫn lấy từ `GET /api/me/work`.

```json
[{
  "workspaceId": "6f1c…", "workspaceName": "Alpha Studio",
  "seriesId": "a3d2…", "title": "Kiếm Sĩ Mực", "coverUrl": "/api/series/a3d2…/cover?v=9f8e…",
  "myRole": "Artist", "isCompleted": false, "chaptersInProduction": 1,
  "myCells": { "done": 1, "pendingReview": 2, "inProgress": 1, "rework": 1, "notStarted": 2, "total": 7 },
  "nextDueDate": "2026-12-10T00:00:00Z"
}]
```
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Thêm `GET /api/me/series` (handler `GetMySeriesQuery` ở `Features/Account/Queries/GetMySeries`, action trên `AccountController`), dùng lại `AccountScope` thay vì tạo service mới. BE commit c0cc6ab1, merge vào `trungkien` (e7c11208), chưa push.

Test: `GetMySeriesQueryTests` (4 ca: một người giữ Artist và Letterer ở hai Series cùng Studio với số đếm 5 trạng thái và hạn gần nhất; Series đã rời và Studio không còn Active bị loại; lọc workspaceId và 403; Producer thấy mọi Series với vai Producer). Chạy `dotnet test --filter FullyQualifiedName~Application.Account`: 21/21 xanh. `dotnet build PanelForge.slnx` xanh.

Hợp đồng API ở Implementation Notes và plan 17 §6.1.
<!-- SECTION:FINAL_SUMMARY:END -->
