---
id: TASK-42.11
title: >-
  [Màn 4 cấp] CTR-11. [FE] Producer và Editor dùng vỏ khung chương chung, giữ
  nội dung tab của vai
status: To Do
assignee: []
created_date: '2026-12-05T08:28:26Z'
updated_date: '2026-12-05T09:46:35Z'
labels:
  - fe
  - ui
  - producer
  - editor
  - shared-component
dependencies:
  - TASK-42.5
parent_task_id: TASK-42
priority: medium
type: enhancement
ordinal: 352000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan 17 §3.7 K3 bước 2. Sau khi CTR-05 tạo vỏ khung chương chung (đầu chương, thanh chọn chương, ChapterStageStepper, drawer Lịch sử) cho 3 vai sáng tác, cho `ChapterProductionView` (Producer) và `EditorChapterProductionView` (Editor) dùng cùng vỏ đó. Nội dung tab giữ nguyên: Producer Phân công · Tiến độ · Xuất bản; Editor Duyệt · Phân công (chỉ xem). Không đổi logic phân công, cổng duyệt, máy trạng thái.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Producer và Editor dùng cùng vỏ khung chương với 3 vai sáng tác; đầu chương, thanh chọn chương, bước công đoạn trông giống nhau
- [ ] #2 Nội dung và hành vi tab của Producer, Editor không đổi; tham số URL (chapter, tab, bộ lọc) giữ nguyên
- [ ] #3 Test hiện có của ChapterProductionView và EditorChapterProductionView đạt; kiểm trình duyệt 1440 với producer@, editor@
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 vỏ `ChapterFrame` (`src/shared/features/production/ChapterFrame.tsx`, FE merge `a77c874d`) sẵn cho Producer/Editor: dùng `selector={<ChapterRail …/>}`, `headerLeading` cho nút ẩn/hiện rail, `meta` cho dòng phát hành/hạn riêng, `renderHistory={({isOpen,onClose}) => <ChapterHistoryDrawer của vai … initialPageNumber onOpenFullProvenance />}` kèm `historyOpen`/`onHistoryOpenChange` để mở Lịch sử theo trang, `stepper` cho ProductionStageStepper. Lưu ý: vỏ đặt `selector` phía trên khung; Producer/Editor đang đặt ChapterRail thành cột `aside` bên trái → giữ cột ở màn của vai và bỏ qua `selector`, hoặc thêm prop bố cục theo OCP khi làm.
<!-- SECTION:NOTES:END -->
