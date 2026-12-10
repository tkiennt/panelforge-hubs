---
id: TASK-79
title: '[Publisher] Giảm thẻ và gắn phân trang trên các màn Publisher'
status: To Do
assignee: []
created_date: '2026-12-10T18:29:15Z'
labels:
  - ui-loop
  - publisher
  - fe
dependencies: []
references:
  - >-
    C:/Users/ASUS/AppData/Local/Claude-Data/anthropicpbc.claude_fnn82j28hfe8t/side-session-notes/local_afff247e-48ba-4c5d-8007-035dcf62eab9/UI_LOOP_PROTOCOL.md
  - >-
    C:/Users/ASUS/AppData/Local/Claude-Data/anthropicpbc.claude_fnn82j28hfe8t/side-session-notes/local_071ba8e2-df9d-488f-a643-45c4071a04a1/ui-loop-editor-publisher.md
documentation:
  - panelforge-hub/docs/spec/DESIGN_RULES.md
  - panelforge-hub/docs/note/plans/27_UI_HIERARCHY_PLAN.md
priority: medium
type: enhancement
ordinal: 487000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu rà các màn có quá nhiều thẻ và thêm phân trang cho danh sách dài (UI loop ngày 2026-12-11). Ngày 2026-12-11, Kiên chốt làm phần Editor trước; phần Publisher chuyển sang backlog.

Đã làm ở vòng 2 (trungkien 04642e59):
- KPI doanh thu đi theo kỳ của biểu đồ.
- StatCards dùng KpiCard.
- Thông tin bộ truyện gộp thành 1 dòng.
- Chuỗi trong ma trận chuyển sang i18n.

Còn lại:
- Trang series, tab "Ấn bản ngôn ngữ": mỗi ngôn ngữ một thẻ, trong thẻ lại có 4 ô số (thẻ lồng thẻ).
- PublisherSeriesInsightsView và PublisherChapterManageView: hàng 4 thẻ KPI.
- Danh mục bộ truyện: lưới thẻ.
- Còn chuỗi viết cứng theo lang: ngày ở PublisherSeriesDetailView (khoảng dòng 580–624), và "Tiền tệ: VND" ở PublisherChapterManageView.
- Phân trang: danh sách chương của series, ma trận xuất bản, bảng doanh thu theo bộ truyện, danh mục, lịch phát hành. Chờ có Pagination và useClientPagination dùng chung (src/shared/ui/Pagination.tsx, làn Admin đang làm). Không tự làm bản riêng.

Quy tắc: UI_LOOP_PROTOCOL.md, gồm các mục "Màn hình quá nhiều thẻ", "Phân trang cho các phần dài" và "Hạn chế badge". Ngoài ra DESIGN_RULES.md §10 và plan 27 (SummaryBand tối đa 5 số).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Báo cáo ui-loop-editor-publisher.md có bảng Đề xuất giảm thẻ cho mọi màn Publisher (màn, số thẻ trước, hướng, số thẻ sau, mẫu dùng lại)
- [ ] #2 Mỗi màn Publisher có tối đa 1 badge mỗi dòng hoặc thẻ, và chỉ dùng cho trạng thái người dùng phải xử lý
- [ ] #3 Tab Ấn bản ngôn ngữ không còn thẻ lồng thẻ; số liệu mỗi ngôn ngữ nằm trên một dòng hoặc một SummaryBand
- [ ] #4 Danh sách vượt 20 dòng dùng Pagination dùng chung; API đã có page/pageSize thì phân trang phía server; danh sách lớn mà API chưa phân trang được ghi vào mục Cần API phân trang
- [ ] #5 Không còn chuỗi viết cứng theo lang ở các màn Publisher; i18n:check xanh
- [ ] #6 Chụp ảnh trước và sau ở 1440 px và 375 px; typecheck và test các file Publisher liên quan đều xanh
<!-- AC:END -->
