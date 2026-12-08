---
id: TASK-18
title: '[Producer] UI v2: màn 2 cấp Studio/Series, biểu đồ, thu gọn'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-02T06:33:38Z'
updated_date: '2026-12-05T08:59:31Z'
labels:
  - producer
  - fe
  - ui
dependencies: []
ordinal: 118000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 02/12: màn Producer 2 cấp, mỗi cấp thấy việc cần làm (Studio, Series); thu gọn chỗ chiếm diện tích; đổi thẻ/dòng số thành biểu đồ; bỏ phần thừa; canh lề, màu nổi bật. Thiết kế: .agy-runs/editor-ref/PRODUCER_UI_V2.md (mẫu layout-html/producer.html). Hai worktree song song: fe-producer-ui-studio (trungkien-producer-ui-studio) và fe-producer-ui-series (trungkien-producer-ui-series), từ trungkien 74291a34. Kèm sửa lỗi i18n: producerOverview/producerStudioOverview/producer/chapterManagement không phải namespace đăng ký nên luôn hiện chuỗi fallback tiếng Việt.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
02/12 Kiên yêu cầu tham khảo Kanban + lọc studio/series/chapter: đã tham khảo Kitsu, Linear, GitHub Projects (ShotGrid không truy cập được). Thiết kế Bảng việc ở §10 PRODUCER_UI_V2.md: component chung shared/features/task-board, cột = nhóm trạng thái, lọc Series▸Chương▸Công đoạn▸Người trên URL, swimlane, thẻ gọn, không kéo thả đổi trạng thái (drawer dẫn tới nơi xử lý), Kanban/Danh sách. Nguồn GET /series/{id}/task-grid/active. Làm lượt 2 trong worktree studio sau lượt 1.

02/12 Nhánh series xong code: 970ad67f, 3baf2eee, 3f4157d8, d32522de + sửa review 87d189c7 (quota panel ở Lưu trữ & AI #translation-quota, lọc Archived, todo amber/rose, PipelineTab strict stages, link stage focus được, picker cùng quy tắc phase, bỏ Cancelled). Review độc lập ĐẠT sau sửa; tsc/eslint 0. Test để cuối (SeriesOverviewView, ChapterProductionView, PipelineTab, ProducerTranslationControls). Còn: khoá workspace.producerStudioOverview.todos.readyToStartProduction (agent studio), schedule đọc ?series=.

02/12 Nhánh studio: 8 commit + sửa review 1597bbff (giữ tên chương khi đặt hạn, 409 tải lại), b9a46807. Kiên đồng ý merge: db5b0284 (studio) + e89f710b (series) vào trungkien, không conflict, tsc 0, eslint 0, không push. Đã xoá 2 worktree/nhánh. Còn: lượt 2 Bảng việc Kanban (§10), gom InlineRetry trùng, test một lần các file Producer/Studio/Gantt liên quan khi code xong hết.

02/12: Merged Bảng việc (Kanban dùng chung, /workspaces/:id/board + series/:id/work, P+E, không Admin) — 9163dccf; test fixes cb541e10. 13 file test liên quan pass (165 tests). Còn lại: lượt visual tổng quan series.

03/12: đợt dashboard và bảng việc Producer đã commit trên panelforge-fe trungkien (chưa push), ghi thành subtask Done: 18.1 KPI/tiêu đề/việc cần làm/Nhân sự/Doanh thu, 18.2 điều hướng tổng quan + deep link KPI, 18.3 chuyển động Lucian, 18.4 bảng việc Phân công (chọn thẻ, thanh giao việc). Phần giao việc theo luật ASG ở TASK-22.1–22.3, bản dịch trong Phân công ở TASK-23, bảng việc cho vai sáng tác ở TASK-21.10. Giữ In Progress: còn chờ Kiên nghiệm thu UI và các mục ở TASK-25 (test StudioScheduleView tab=grid, KPI Chờ duyệt có lọc).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Producer UI v2 đã merge vào trungkien:
- Dashboard 2 cấp Studio/Series.
- Bảng việc Kanban dùng chung (9163dccf).
- Các subtask 18.1–18.4 đều Done.

Các mục còn treo ở TASK-25 cũng đã Done. Đóng khi dọn backlog ngày 03/12; chỉ còn Kiên nghiệm thu giao diện bằng tay, lỗi nào phát hiện khi nghiệm thu sẽ ghi thành task mới.
<!-- SECTION:FINAL_SUMMARY:END -->
