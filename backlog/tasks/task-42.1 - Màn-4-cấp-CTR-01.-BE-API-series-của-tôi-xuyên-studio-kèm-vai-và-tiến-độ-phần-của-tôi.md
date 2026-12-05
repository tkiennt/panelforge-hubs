---
id: TASK-42.1
title: >-
  [Màn 4 cấp] CTR-01. [BE] API series của tôi xuyên studio, kèm vai và tiến độ
  phần của tôi
status: To Do
assignee: []
created_date: '2026-12-05T08:00:49Z'
updated_date: '2026-12-05T09:03:19Z'
labels:
  - be
  - writer
  - artist
  - letterer
dependencies: []
documentation:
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
- [ ] #1 Có endpoint trả mọi series người gọi là thành viên (studio Active), lọc được theo studio
- [ ] #2 Mỗi dòng có studio, series, ảnh bìa, vai series của người gọi, số chương đang sản xuất, số ô của người gọi theo 5 trạng thái (xong, chờ duyệt, đang làm, cần sửa, chưa làm) và hạn gần nhất
- [ ] #3 Series đã rời hoặc studio không còn Active không xuất hiện
- [ ] #4 Có test handler cho người giữ hai vai khác nhau ở hai series của cùng một studio
- [ ] #5 Hợp đồng API (endpoint, DTO, JSON mẫu) ghi vào plan 17 §6 để FE nối
<!-- AC:END -->
