---
id: TASK-79
title: '[Publisher] Giảm thẻ và gắn phân trang trên các màn Publisher'
status: Done
assignee: []
created_date: '2026-12-10T18:29:15Z'
updated_date: '2026-12-25T07:26:59Z'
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
- [x] #1 Báo cáo ui-loop-editor-publisher.md có bảng Đề xuất giảm thẻ cho mọi màn Publisher (màn, số thẻ trước, hướng, số thẻ sau, mẫu dùng lại)
- [x] #2 Mỗi màn Publisher có tối đa 1 badge mỗi dòng hoặc thẻ, và chỉ dùng cho trạng thái người dùng phải xử lý
- [x] #3 Tab Ấn bản ngôn ngữ không còn thẻ lồng thẻ; số liệu mỗi ngôn ngữ nằm trên một dòng hoặc một SummaryBand
- [x] #4 Danh sách vượt 20 dòng dùng Pagination dùng chung; API đã có page/pageSize thì phân trang phía server; danh sách lớn mà API chưa phân trang được ghi vào mục Cần API phân trang
- [x] #5 Không còn chuỗi viết cứng theo lang ở các màn Publisher; i18n:check xanh
- [x] #6 Chụp ảnh trước và sau ở 1440 px và 375 px; typecheck và test các file Publisher liên quan đều xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 lane ui-editor-publisher vòng 4: FE `feature/ui-editor-publisher-fe` `5c690580..befcd82c` (3a54dc54 publisher, 89244104 editor, e6e90ac9 merge agy 52759fb3 i18n, befcd82c test). CHƯA merge vào trungkien, chờ Main báo OK merge.
- Danh mục, chương series, ấn bản và desk chuyển sang dòng, mỗi dòng tối đa 1 badge. Ma trận chỉ đặt badge ở ô chờ phát hành. KPI dùng SummaryBand.
- Phân trang: desk (Chờ phát hành/Lịch) phân trang server với cỡ 20. Ma trận, chương series, danh mục và bảng doanh thu phân trang client với cỡ 20.
- Cần API: tham số `language` cho `/api/publisher/chapters`; page/pageSize cho `/api/publisher/series` và `/revenue`.
- typecheck, i18n:check và 63/63 test đều xanh. badge:check đỏ 7 lỗi ngoài làn, đã có sẵn trên trungkien.
- AC6: ảnh sau có đủ ở 1440/375. Ảnh trước chỉ có catalog, series và editions. Báo cáo ở ui-loop-editor-publisher.md, mục Vòng 4.

2026-12-11 Đã merge vào trungkien ở `8b4fd9ca` (chưa push). Đã bổ sung ảnh trước ở 1440/375 cho mọi màn (`ep-r4-shots/*-before.png`); ảnh chụp trên bản trungkien `2e96d9c3` chạy tạm ở cổng 5175. Server :3000 không dùng được vì HMR cũ làm hỏng trang /login (useLandingGate). Trước khi merge: tsc sạch, i18n:check sạch, 86/86 test xanh.

2026-12-11 (gom nhánh): `feature/ui-editor-publisher-fe` (Intl ngày ở Editor, i18n ReviewInsights) đã merge trungkien vào nhánh (e9915acf). typecheck, i18n:check, 237/237 test editor + ReviewInsights xanh. Đã vào trungkien FE ở `fafa555d` (chưa push). Nhánh và worktree đã xoá.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Màn Publisher giảm thẻ và có phân trang, merge FE 8b4fd9ca và fafa555d (2026-12-11), 6/6 tiêu chí đạt. Giao diện sau đó đổi tiếp sang dạng không khung. Đóng khi rà plan 2026-12-25, không chạy lại test.
<!-- SECTION:FINAL_SUMMARY:END -->
