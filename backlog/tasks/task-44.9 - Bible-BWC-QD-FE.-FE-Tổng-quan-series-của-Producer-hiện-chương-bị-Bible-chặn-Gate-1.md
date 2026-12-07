---
id: TASK-44.9
title: >-
  [Bible] BWC-QD-FE. [FE] Tổng quan series của Producer hiện chương bị Bible
  chặn Gate 1
status: To Do
assignee: []
created_date: '2026-12-07T06:00:51Z'
updated_date: '2026-12-07T06:09:56Z'
labels:
  - bible
  - frontend
  - producer
dependencies: []
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: feature
ordinal: 388000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Quyết định Q-d (Kiên, 2026-12-07): ngoài tab Tiền sản xuất, Producer thấy ô `GateBlock` (chương bị Bible chặn Gate 1) ở Tổng quan series của Producer và trên một cột/làn lọc của Bảng việc; không đưa vào "Việc của tôi" của Producer.

Hiện trạng: Bảng việc đã có làn GateBlock (`shared/features/task-board/taskBoardModel.ts:94,106`). Tổng quan series của Producer chưa đọc ô việc Bible; `roles/producer` không dùng `bibleCells`/`GateBlock` ở view nào. BE đã trả GateBlock trong endpoint ô việc Bible theo series (TASK-44.1), nên không cần đổi API.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Tổng quan series của Producer có khối liệt kê chương bị Bible chặn Gate 1, mỗi dòng có số chương, số mục đang chặn và mở thẳng tab Tiền sản xuất của chương đó
- [ ] #2 Số chương bị chặn khớp với làn GateBlock trên Bảng việc và tab Tiền sản xuất của cùng series
- [ ] #3 GateBlock không xuất hiện trong Việc của tôi của Producer
- [ ] #4 Khối ẩn khi không có chương nào bị chặn; chuỗi mới có đủ vi/en và dùng primitive trong shared/ui
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 đã làm thử rồi hoàn tác theo yêu cầu Kiên (chưa làm). Cách làm dùng khi làm lại:
- Màn đích: `roles/producer/views/SeriesOverviewView.tsx`, cột phải ngay dưới `panel-stage-or-readiness` (quanh dòng 1001). Không cần đổi BE.
- Tách component mới `roles/producer/views/series-overview/BibleGateBlockPanel.tsx`: `useQuery` với đúng key của Bảng việc `['bible-work-cells', seriesId, 'all']` gọi `bibleService.getBibleWorkCells(seriesId, false)` để số liệu khớp, lọc `kind === 'GateBlock'`, sắp theo `chapterNumber`; mỗi dòng là `<button>` hiện `Ch.N · tiêu đề` và `blockerCount` mục đang chặn, bấm gọi `handleOpenPreChapter` có sẵn (mở `production?chapter=…&tab=pre`). Dùng `Panel` của `shared/ui/dashboard` (icon, count) và `InlineRetry` khi lỗi; ẩn khi không có chương bị chặn.
- Chuỗi đặt ở `production.producerOverview.panels.*`; i18n dự án dùng `{count}` một cặp ngoặc và số nhiều qua hậu tố `_one`/`_other`.
- `SeriesOverviewView.test.tsx` chưa mock `@/services/bible.service`; khi thêm panel phải mock `getBibleWorkCells` (mặc định `[]`), dùng `bibleCell` trong `src/test/bibleCells.ts` để dựng ô GateBlock khi viết test.
<!-- SECTION:NOTES:END -->
