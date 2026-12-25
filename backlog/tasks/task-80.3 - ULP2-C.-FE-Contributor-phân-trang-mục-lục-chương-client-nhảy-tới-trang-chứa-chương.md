---
id: TASK-80.3
title: >-
  ULP2-C. [FE] Contributor: phân trang mục lục chương (client, nhảy tới trang
  chứa chương)
status: Done
assignee: []
created_date: '2026-12-10T18:53:53Z'
updated_date: '2026-12-25T07:28:05Z'
labels:
  - ui-loop
  - contributor
dependencies: []
parent_task_id: TASK-80
priority: low
type: enhancement
ordinal: 491000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã merge (lần cuối `07a8e6fa`):
- skeleton khi đang chờ tải vai trò;
- `/my-work` dạng danh sách dòng, số thẻ giảm từ 26 xuống 7;
- Đọc bộ truyện dạng phẳng;
- thông báo phân trang phía server.

Còn lại:
- Mục lục chương ở màn Đọc bộ truyện đang lọc chương đã duyệt ở client và có link sâu `?chapterId=`. Phân trang phía server sẽ làm hỏng link tới chương nằm ở trang khác. Đề xuất (chờ Kiên chốt): dùng `useClientPagination`, và khi có `chapterId` thì tự nhảy tới trang chứa chương đó. Chi tiết ở báo cáo của làn, mục 3b.
- BE `GET /api/me/work` chưa có phân trang. Chỉ cần làm khi một người có trên khoảng 200 việc.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 (ui-workbench, chưa merge): mục lục trang đọc chia 20 chương/trang, tự nhảy tới trang chứa chương đang mở. Theo yêu cầu Kiên trong phiên: trang đọc chỉ hiện một chương mỗi lần, có nút Chương trước/sau ở cuối. Seed local [seed-ui] Mục lục dài (25 chương). Còn lại: ở 375 mục lục mở sẵn chiếm gần hết màn, nên thu mặc định dưới md.

### Dừng 2026-12-11
- Code nằm trong commit `eb131b61` trên nhánh `feature/ui-workbench-fe` (worktree `panelforge-agent-ui-workbench`), commit cuối của nhánh `87bebe52` (đã gộp trungkien). Orchestrator audit OK, **chưa merge vào trungkien**. Không push.
- Đã xong: mục lục 20 chương/trang, tự nhảy tới trang chứa chương đang mở; đọc mỗi lần một chương với nút chương trước/sau (Kiên yêu cầu). Test SeriesReaderView 20/20.
- Còn thiếu: ở 375 px mục lục mở sẵn chiếm gần hết màn, nên thu mặc định dưới `md`. BE `GET /api/me/work` chưa phân trang (chỉ cần khi >200 việc).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Mục lục chương phân trang 20 và nhảy tới chương đang mở, merge FE 3f506d54 (2026-12-11). Phần thu gọn mục lục ở 375 px chuyển sang TASK-62. Đóng khi rà plan 2026-12-25.
<!-- SECTION:FINAL_SUMMARY:END -->
