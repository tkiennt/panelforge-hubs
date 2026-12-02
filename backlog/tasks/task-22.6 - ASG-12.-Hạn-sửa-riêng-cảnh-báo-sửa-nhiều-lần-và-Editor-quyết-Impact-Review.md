---
id: TASK-22.6
title: ASG-12. Hạn sửa riêng, cảnh báo sửa nhiều lần và Editor quyết Impact Review
status: To Do
assignee: []
created_date: '2026-12-02T17:50:53Z'
labels:
  - assignment
  - review
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
parent_task_id: TASK-22
priority: medium
type: enhancement
ordinal: 137000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ô bị trả sửa quay về lô cũ nên thường quá hạn ngay. Không ai được báo khi một trang sửa đi sửa lại. Impact Review (Pencil đã duyệt bị mở lại khiến ô sau mang cờ đầu vào đã đổi) chỉ Producer quyết được nên dễ nghẽn, trong khi Editor là người so hai bản. Quyết định 2026-12-03: C2 người trả sửa chọn hạn sửa (gợi ý +2 ngày), C3 báo Producer từ vòng sửa 3, C4 Editor quyết Giữ/Làm lại ở công đoạn mình duyệt và Producer vẫn quyết mọi ô, C5 giới hạn cờ theo panel làm sau.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Gửi yêu cầu sửa bắt buộc chọn hạn sửa, gợi ý sẵn +2 ngày; hạn lưu vào yêu cầu sửa, không đổi hạn lô
- [ ] #2 Quá hạn sửa được tính theo hạn sửa khi ô đang Cần sửa
- [ ] #3 Vòng sửa thứ 3 của một ô gửi thông báo cho Producer
- [ ] #4 Editor quyết Giữ/Làm lại được ở ô thuộc công đoạn mình duyệt, 403 ở công đoạn khác; lưu người quyết
- [ ] #5 Thẻ trên bảng hiện Sửa lần N, số yêu cầu mở và hạn sửa
- [ ] #6 Có test BE cho hạn sửa, thông báo vòng 3 và quyền Editor; i18n vi/en
<!-- AC:END -->
