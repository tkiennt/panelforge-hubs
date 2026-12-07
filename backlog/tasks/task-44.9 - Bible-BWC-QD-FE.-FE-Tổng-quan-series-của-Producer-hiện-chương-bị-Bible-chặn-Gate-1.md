---
id: TASK-44.9
title: >-
  [Bible] BWC-QD-FE. [FE] Tổng quan series của Producer hiện chương bị Bible
  chặn Gate 1
status: Done
assignee: []
created_date: '2026-12-07T06:00:51Z'
updated_date: '2026-12-07T07:08:03Z'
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
- [x] #1 Tổng quan series của Producer có khối liệt kê chương bị Bible chặn Gate 1, mỗi dòng có số chương, số mục đang chặn và mở thẳng tab Tiền sản xuất của chương đó
- [x] #2 Số chương bị chặn khớp với làn GateBlock trên Bảng việc và tab Tiền sản xuất của cùng series
- [x] #3 GateBlock không xuất hiện trong Việc của tôi của Producer
- [x] #4 Khối ẩn khi không có chương nào bị chặn; chuỗi mới có đủ vi/en và dùng primitive trong shared/ui
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 đã làm thử rồi hoàn tác theo yêu cầu Kiên (chưa làm). Cách làm dùng khi làm lại:
- Màn đích: `roles/producer/views/SeriesOverviewView.tsx`, cột phải ngay dưới `panel-stage-or-readiness` (quanh dòng 1001). Không cần đổi BE.
- Tách component mới `roles/producer/views/series-overview/BibleGateBlockPanel.tsx`: `useQuery` với đúng key của Bảng việc `['bible-work-cells', seriesId, 'all']` gọi `bibleService.getBibleWorkCells(seriesId, false)` để số liệu khớp, lọc `kind === 'GateBlock'`, sắp theo `chapterNumber`; mỗi dòng là `<button>` hiện `Ch.N · tiêu đề` và `blockerCount` mục đang chặn, bấm gọi `handleOpenPreChapter` có sẵn (mở `production?chapter=…&tab=pre`). Dùng `Panel` của `shared/ui/dashboard` (icon, count) và `InlineRetry` khi lỗi; ẩn khi không có chương bị chặn.
- Chuỗi đặt ở `production.producerOverview.panels.*`; i18n dự án dùng `{count}` một cặp ngoặc và số nhiều qua hậu tố `_one`/`_other`.
- `SeriesOverviewView.test.tsx` chưa mock `@/services/bible.service`; khi thêm panel phải mock `getBibleWorkCells` (mặc định `[]`), dùng `bibleCell` trong `src/test/bibleCells.ts` để dựng ô GateBlock khi viết test.

2026-12-07 FE 32587cdb, merge cục bộ 35a92259 vào trungkien (chưa push). Component mới `roles/producer/views/series-overview/BibleGateBlockPanel.tsx`: useQuery key `['bible-work-cells', seriesId, 'all']` (chung Bảng việc), lọc GateBlock có chapterId, sắp theo chapterNumber; `Panel` của shared/ui/dashboard (icon BookLock, count), mỗi dòng là button 'Ch.N · tiêu đề' + '{count} mục đang chặn' gọi `handleOpenPreChapter`; `InlineRetry` khi lỗi; trả null khi không có chương bị chặn. Đặt ở cột phải SeriesOverviewView dưới `panel-stage-or-readiness`. Chuỗi ở `production.producerOverview.panels.bibleGateBlock*` vi/en, số nhiều _one/_other. Test SeriesOverviewView mock `getBibleWorkCells`: danh sách sắp xếp + điều hướng `production?chapter=chap-5&tab=pre`, và ẩn khi rỗng; 38 test (SeriesOverviewView + bibleCountConsistency) qua, typecheck/i18n:check qua; sau merge chạy lại qua.
- QA local Producer: khối 'Bible chặn Gate 1 · 1 · Ch.90 · QA BWC 44 · 1 mục đang chặn' khớp làn GateBlock trên Phân công Ch.90 và Tiền kỳ '1 mục chưa xác nhận'; bấm mở production?chapter=a2f4…&tab=pre. Producer mine = 0 và /me/work = 0 suốt vòng (GateBlock không vào Việc của tôi). Sau khóa Canon API trả 0 GateBlock (readiness 0 blocker), nên khối ẩn.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Tổng quan series của Producer có thêm khối 'Bible chặn Gate 1' (Q-d). Khối liệt kê chương Tiền kỳ bị Bible chặn, kèm số mục đang chặn. Bấm vào một dòng sẽ mở tab Tiền sản xuất của chương đó.

Khối dùng chung query key với Bảng việc, nên số đếm khớp làn GateBlock và Tiền kỳ. Khối ẩn khi không có chương bị chặn. GateBlock không vào Việc của tôi của Producer.

FE 32587cdb, merge cục bộ vào trungkien 35a92259, chưa push.

Kiểm chứng:
- Test SeriesOverviewView và bibleCountConsistency.
- typecheck và i18n:check.
- QA trình duyệt trên fixture Ch.90 'QA BWC 44'.
<!-- SECTION:FINAL_SUMMARY:END -->
