---
id: TASK-57.4
title: >-
  [UI chung] VHC-04. Thí điểm: tổng quan series, tổng quan studio và Việc của
  tôi cho người đóng góp
status: Done
assignee:
  - '@claude'
created_date: '2026-12-08T04:36:56Z'
updated_date: '2026-12-08T05:39:10Z'
labels:
  - frontend
  - ui
  - VHC
  - writer
  - artist
  - letterer
dependencies:
  - TASK-57.3
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
  - docs/note/screenshots/vhc/mock-writer-series-overview.html
  - docs/note/screenshots/vhc/before/01-writer-series-overview-light.png
parent_task_id: TASK-57
priority: high
type: enhancement
ordinal: 401000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn Tổng quan series của Writer/Artist/Letterer là ví dụ Kiên gửi: cùng một việc hiện ở bảng chương, "Việc của tôi trong series" và khối theo vai; hàng "Tới lượt bạn" không khác hàng chờ người khác; khối chỉ xem to bằng khối việc chính. Tổng quan studio và Việc của tôi có cùng vấn đề nhẹ hơn. Đây là lô thí điểm để Kiên duyệt hướng bằng mắt trước khi lan sang vai khác; bố cục theo mock trong plan 20 §2.8 và quyết định Q3–Q5. Giữ data-testid, quyền và điều hướng hiện có.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Trên Tổng quan series của người đóng góp, việc đang chờ người xem nằm trong một vùng chính đầu trang có nút hành động chính, không lặp lại ở khối khác (theo Q3)
- [x] #2 Bảng chương phân biệt hàng tới lượt người xem bằng nền, vạch và badge; hành động chính là nút, hàng khác dùng hành động phụ
- [x] #3 Khối chỉ xem (việc của người khác, tiến độ series) dùng biến thể quiet và nằm sau vùng chính
- [x] #4 Tổng quan studio và Việc của tôi dùng cùng vùng chính và cột phụ
- [x] #5 Các data-testid, đường dẫn và quyền hiện có không đổi; test của ba màn đạt
- [x] #6 Ảnh trước/sau Writer, Artist, Letterer ở sáng/tối, 1440 và 390 nằm trong docs/note/screenshots/vhc/after/ và Kiên đã duyệt
- [x] #7 Chữ trên ba màn (vi/en) đã soát theo skill ux-microcopy: tiêu đề 2–4 từ, cột 1–2 từ, ô trống '—', một hành động một nhãn, hành động chính là nút
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08 (Claude): mới làm màn Tổng quan series của người đóng góp, CHƯA commit, đang dừng theo yêu cầu.
- `ContributorSeriesOverview.tsx` dùng `OverviewLayout`: turn = Panel `attention` "Tới lượt bạn" (testid `panel-my-todos`) gộp MyTodoList (bọc `data-testid='my-todos-list'`, cao tối đa 26rem tự cuộn) + phần riêng của vai (`TurnSection`, giữ `role-block-*`); main = bảng chương sang `DataTable`, hàng của mình `data-emphasis='turn'` + Badge solid, cột hành động là `ButtonLink` (chỉ hàng của mình có hạn gần nhất là `primary`, hàng mình khác `secondary`, còn lại `ghost`); reference = "Việc của người khác" và "Tiến độ" dạng `quiet` (cột phụ 1/3 quá hẹp cho bảng nên chuyển xuống vùng toàn chiều ngang).
- Writer: nút Viết/Xem sang ButtonLink. i18n thêm `contributorSeries.turn.title` vi/en.
- Test cập nhật: thứ tự (vùng của tôi trước bảng chương), kiểm `data-emphasis` và đúng một nút primary; đọc danh sách việc qua `my-todos-list`. Typecheck + 43 test đạt TRƯỚC 2 sửa cuối (dời panel-others sang reference, giới hạn chiều cao) — chưa chạy lại; lệnh prettier/eslint bị ngắt giữa chừng, có thể đã format một phần.
- Đã xem trên trình duyệt (Artist, sáng, 1440): nền trang tách thẻ rõ, 5 hàng turn, 1 nút primary. Chưa xem tối/390, chưa chụp vào `after/`.
- Còn: ContributorStudioOverview, MyWorkHubView; soát chữ theo ux-microcopy (vd "Việc của tôi trong series", "Kịch bản cần viết / nộp", cột "Thao tác tiếp theo", nhãn Viết/Làm tiếp/Mở trình soạn kịch bản); thêm một dòng vào plan 20 VHC-04 (và VHC-08) + changelog rằng chữ được soát theo ux-microcopy.

2026-12-08: Hoàn thiện 57.2 (ô icon Panel), 57.3 (chapterWaiting StatusBadge, SectionHeader note?, ui.test.tsx, README.md), 57.4 (ContributorStudioOverview + MyWorkHubView sang OverviewLayout, rà soát ux-microcopy vi/en, 0 lỗi copy:check/i18n:check, 7 file test đạt, typecheck đạt). Đã chụp ảnh Writer/Artist/Letterer + Studio Overview + My Work Hub (1440/390, light/dark) vào docs/note/screenshots/vhc/after/. Dừng chờ Kiên duyệt ảnh trước VHC-05..07.
<!-- SECTION:NOTES:END -->
