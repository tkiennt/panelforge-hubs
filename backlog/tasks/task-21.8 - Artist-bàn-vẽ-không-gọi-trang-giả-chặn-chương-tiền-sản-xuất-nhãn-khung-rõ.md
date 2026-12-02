---
id: TASK-21.8
title: 'Artist: bàn vẽ không gọi trang giả, chặn chương tiền sản xuất, nhãn khung rõ'
status: To Do
assignee: []
created_date: '2026-12-02T16:56:28Z'
labels:
  - artist
  - fe
dependencies: []
parent_task_id: TASK-21
priority: medium
type: bug
ordinal: 129000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12, bàn vẽ /series/{id}/artist/desk?chapterId=… (Dragonball Ch.7). Console có 2 lỗi 404 GET /api/pages/page-default-1/elements: bàn vẽ gọi API bằng id trang giả do FE tự sinh (panelforge-fe/src/roles/artist/lib/artistDeskHelpers.ts ~59 `page-default-${i+1}`), trong khi pageArtworks.ts và useLetteringBalloons.ts đã có chặn tiền tố này. Ở danh sách chương, Ch.2 còn tiền sản xuất (kịch bản chưa chốt) vẫn bật nút "Mở bàn vẽ". Ô trang dưới cùng ghi "6/2" không có chú thích (số khung so với số khung kịch bản?). Có hai ô chọn chương (thanh trên và ngăn kịch bản). Không có hạn của công đoạn đang làm trên thanh trên. Việc Letter còn giao cho Artist thuộc TASK-16.7, không làm ở đây.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mở bàn vẽ không phát sinh request nào tới /api/pages/page-default-* hay id trang giả khác; console không có lỗi 404 tương ứng
- [ ] #2 Chương chưa chốt kịch bản không mở được bàn vẽ; nút bị tắt kèm lý do hoặc bàn vẽ hiện trạng thái chờ rõ
- [ ] #3 Ô trạng thái trang có nhãn hoặc tooltip nói rõ hai con số là gì
- [ ] #4 Chỉ còn một ô chọn chương trong bàn vẽ
- [ ] #5 Thanh trên hiện hạn của công đoạn đang làm
- [ ] #6 Test cho việc bỏ qua id trang giả và trạng thái chương tiền sản xuất
<!-- AC:END -->
