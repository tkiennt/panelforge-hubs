---
id: TASK-22.6
title: >-
  [Phân công] ASG-12. Hạn sửa riêng, cảnh báo sửa nhiều lần, Editor quyết Impact
  Review
status: Done
assignee: []
created_date: '2026-12-02T17:50:53Z'
updated_date: '2026-12-05T09:00:50Z'
labels:
  - assignment
  - review
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
parent_task_id: TASK-22
priority: medium
type: enhancement
ordinal: 194000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ô bị trả sửa quay về lô cũ nên thường quá hạn ngay. Không ai được báo khi một trang sửa đi sửa lại. Impact Review (Pencil đã duyệt bị mở lại khiến ô sau mang cờ đầu vào đã đổi) chỉ Producer quyết được nên dễ nghẽn, trong khi Editor là người so hai bản. Quyết định 2026-12-03: C2 người trả sửa chọn hạn sửa (gợi ý +2 ngày), C3 báo Producer từ vòng sửa 3, C4 Editor quyết Giữ/Làm lại ở công đoạn mình duyệt và Producer vẫn quyết mọi ô, C5 giới hạn cờ theo panel làm sau.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Gửi yêu cầu sửa bắt buộc chọn hạn sửa, gợi ý sẵn +2 ngày; hạn lưu vào yêu cầu sửa, không đổi hạn lô
- [x] #2 Quá hạn sửa được tính theo hạn sửa khi ô đang Cần sửa
- [x] #3 Vòng sửa thứ 3 của một ô gửi thông báo cho Producer
- [x] #4 Editor quyết Giữ/Làm lại được ở ô thuộc công đoạn mình duyệt, 403 ở công đoạn khác; lưu người quyết
- [x] #5 Thẻ trên bảng hiện Sửa lần N, số yêu cầu mở và hạn sửa
- [x] #6 Có test BE cho hạn sửa, thông báo vòng 3 và quyền Editor; i18n vi/en
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE 12d63966 + 22061964, FE 547ce5ef + 10b05e8a (trungkien, chưa push).
- request-changes nhận `reworkDueDate`, lưu vào ChangeRequest.DueDate và không đổi hạn lô. Hạn trong quá khứ bị từ chối. FE gợi ý sẵn +2 ngày; BE vẫn cho để trống.
- Lưới và danh sách việc của Series trả `reworkDueDate` (hạn sớm nhất của các yêu cầu còn mở) và `reworkRound`. Ô Cần sửa tô đỏ theo hạn sửa.
- Báo Producer từ vòng 3 đã có sẵn (BR-40).
- resolve-impact mở cho Editor ở công đoạn có cổng duyệt (403 ở công đoạn khác). Producer được báo; nhật ký RESOLVE_IMPACT_REVIEW ghi người quyết. Gợi ý AI vẫn chỉ Producer.
- Thẻ bảng việc hiện Sửa lần N · số yêu cầu mở · hạn sửa.
- Mở lại ô đã duyệt chưa nhận hạn sửa. C5 (cờ theo panel) để sau.
- Test: BE TaskGrid 148 pass, FE vitest; chưa kiểm tra trên trình duyệt.
<!-- SECTION:FINAL_SUMMARY:END -->
