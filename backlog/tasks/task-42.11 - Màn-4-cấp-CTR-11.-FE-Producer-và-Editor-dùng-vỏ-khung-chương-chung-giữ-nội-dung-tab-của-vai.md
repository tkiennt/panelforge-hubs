---
id: TASK-42.11
title: >-
  [Màn 4 cấp] CTR-11. [FE] Producer và Editor dùng vỏ khung chương chung, giữ
  nội dung tab của vai
status: Done
assignee:
  - '@claude-ctr-11'
created_date: '2026-12-05T08:28:26Z'
updated_date: '2026-12-05T11:46:26Z'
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
- [x] #1 Producer và Editor dùng cùng vỏ khung chương với 3 vai sáng tác; đầu chương, thanh chọn chương, bước công đoạn trông giống nhau
- [x] #2 Nội dung và hành vi tab của Producer, Editor không đổi; tham số URL (chapter, tab, bộ lọc) giữ nguyên
- [x] #3 Test hiện có của ChapterProductionView và EditorChapterProductionView đạt; kiểm trình duyệt 1440 với producer@, editor@
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 vỏ `ChapterFrame` (`src/shared/features/production/ChapterFrame.tsx`, FE merge `a77c874d`) sẵn cho Producer/Editor: dùng `selector={<ChapterRail …/>}`, `headerLeading` cho nút ẩn/hiện rail, `meta` cho dòng phát hành/hạn riêng, `renderHistory={({isOpen,onClose}) => <ChapterHistoryDrawer của vai … initialPageNumber onOpenFullProvenance />}` kèm `historyOpen`/`onHistoryOpenChange` để mở Lịch sử theo trang, `stepper` cho ProductionStageStepper. Lưu ý: vỏ đặt `selector` phía trên khung; Producer/Editor đang đặt ChapterRail thành cột `aside` bên trái → giữ cột ở màn của vai và bỏ qua `selector`, hoặc thêm prop bố cục theo OCP khi làm.

2026-12-05 @claude-ctr-11: sandbox `panelforge-agent-ctr-11`, nhánh `feature/ctr-11-fe`. FE `5f3b06ba` refactor(ui): Producer và Editor dùng `ChapterFrame` (headerLeading = nút ẩn/hiện rail, meta riêng của vai, stepper, renderHistory + historyOpen/onHistoryOpenChange cho Lịch sử theo trang; ChapterRail giữ cột aside, không dùng `selector`). typecheck sạch; ChapterProductionView.test + EditorChapterProductionView.test 40/40. Trình duyệt 1440 (vite sandbox :5174, BE trungkien :5044): producer@ và editor@ đúng khung, tab, tham số URL, Lịch sử cả chương và theo trang. Chờ CTR-05 thêm prop `phase?` vào ChapterFrame (phase Producer khác chapter.status khi đủ điều kiện chốt hoặc đã bàn giao); agy đang bổ sung test (`ctr11-frame-tests`).

2026-12-05 @claude-ctr-11: agy thêm 5 ca test (FE `8375677f` test(ui): cover producer and editor chapter frame shell), đã đọc diff; 2 file test 45/45. Phát hiện sandbox ctr-05 cũng đang sửa chưa commit `ChapterProductionView.tsx` và thêm prop `rail`/`phase` vào ChapterFrame; đã nhắn CTR-05 để ctr-05 giữ ChapterFrame, bỏ phần Producer; ctr-11 sẽ chuyển sang `rail`+`phase` sau khi ctr-05 merge. Chưa merge vào trungkien.

2026-12-05 @claude-ctr-11: theo chốt của Kiên, ctr-11 làm trên nhánh `feature/ctr-05-fe` (sau FE `84d8de6e` thêm prop `rail`/`phase`). Nhánh ctr-11 = ctr-05 + 3 commit: `8199e9f9` refactor(ui) Producer/Editor dùng ChapterFrame · `f04b200f` test(ui) 5 ca test khung (agy, đã đọc diff) · `a8ccb019` refactor(ui) cột chương qua prop `rail`, Producer truyền `phase` (pill đúng khi đủ điều kiện chốt hoặc đã bàn giao). Stepper Producer/Editor vẫn là ProductionStageStepper. Kiểm: typecheck sạch; ChapterProductionView.test + EditorChapterProductionView.test + ChapterFrame.test 47/47; trình duyệt 1440 (BE trungkien :5044) producer@ và editor@ đúng khung, cột chương mở/đóng, tab, URL, Lịch sử. Lưu ý: BE trả 403 cho editor@ ở progress/task-grid/preview-feedback/page-comments của series b2000000…0001 (lần kiểm đầu không lỗi; từ BE). Fast-forward `feature/ctr-05-fe` lên `a8ccb019`; sandbox ctr-11 và nhánh `feature/ctr-11-fe` đã gỡ. Chờ ctr-05 merge vào trungkien rồi chuyển Done. Lint có sẵn từ trước: Editor import chéo `ProductionStageStepper` từ producer (no-restricted-imports).

2026-12-05 @claude-ctr-11: CTR-05 đã merge ctr-05 + ctr-11 vào trungkien ở FE `64621ef3`. Sau đó ctr-11 đổi stepper Producer/Editor sang `ChapterFrameStepper` dùng chung với ba vai sáng tác (FE `6cd67c9e`; Producer query lưới việc ['task-grid', chapterId] khi phase !== preProduction; gỡ luôn lỗi lint import chéo của Editor; sửa 1 test cũ của Producer từ thanh 3 giai đoạn sang bước công đoạn), merge vào trungkien ở `899699ad` (không push). Kiểm: typecheck + eslint 2 màn sạch; ChapterProductionView.test + EditorChapterProductionView.test + ChapterFrame.test 47/47; trình duyệt 1440 producer@ thấy stepper công đoạn từ lưới chương. Sandbox ctr-11 và nhánh feature/ctr-11-fe đã gỡ.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Producer (`ChapterProductionView`) và Editor (`EditorChapterProductionView`) dùng vỏ `ChapterFrame` chung với Writer/Artist/Letterer: đầu chương, pill giai đoạn (Producer truyền `phase`), cột chương qua prop `rail`, drawer Lịch sử của vai qua `renderHistory` (mở được theo trang), và `ChapterFrameStepper` dùng chung. Nội dung tab, tham số URL, logic phân công và cổng duyệt giữ nguyên. Commit FE: 8199e9f9, f04b200f, a8ccb019 (merge 64621ef3 cùng ctr-05), 6cd67c9e (merge 899699ad). Test: 47/47 ở 3 file; trình duyệt 1440 với producer@, editor@. Lưu ý mở: BE trả 403 cho editor@ ở progress/task-grid/preview-feedback/page-comments của series b2000000…0001 (không do FE).
<!-- SECTION:FINAL_SUMMARY:END -->
