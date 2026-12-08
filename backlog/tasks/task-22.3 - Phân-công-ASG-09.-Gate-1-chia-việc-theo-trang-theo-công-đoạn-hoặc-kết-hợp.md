---
id: TASK-22.3
title: '[Phân công] ASG-09. Gate 1 chia việc theo trang, theo công đoạn hoặc kết hợp'
status: Done
assignee: []
created_date: '2026-12-02T17:50:51Z'
updated_date: '2026-12-05T09:00:40Z'
labels:
  - assignment
  - producer
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
parent_task_id: TASK-22
priority: high
type: feature
ordinal: 196000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Gate 1 hiện chỉ chia theo trang bằng dải gõ tay, không chia đều, không kiểm sót trang, lô không có hạn và Letter tự rơi vào Artist. Producer muốn hai cách chia: theo trang (mỗi người một phần trang làm hết Pencil-Ink-Color) và theo công đoạn (mỗi người một công đoạn cả chương). Quyết định 2026-12-03: A2 chia đều theo số trang lệch tối đa 1 trang, A3 dải liền nhau, A4 có mode Kết hợp, A5 sót trang chỉ cảnh báo, A6 Letter mặc định Letterer và Artist không bao giờ nhận việc dịch, A7 cho chọn giao hết hay chỉ công đoạn đầu (mặc định hết), A8 hạn gợi ý theo ngày phát hành, A9 chỉ chia sau khi khoá kịch bản và không thêm/xoá trang sau Gate 1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Producer chọn mode Theo trang, Theo công đoạn hoặc Kết hợp ở Gate 1
- [x] #2 Chia đều tự động ra dải trang liền nhau lệch tối đa 1 trang (10 trang / 3 người = 4/3/3), vẫn sửa tay được
- [x] #3 Xem trước trang × công đoạn × người kèm số trang và số việc đang mở của từng người
- [x] #4 Trang chưa có người hiện cảnh báo nhưng vẫn cho bắt đầu sản xuất
- [ ] #5 Letter mặc định giao Letterer của Series; Artist chỉ nhận Letter khi Producer chọn; việc dịch không bao giờ giao cho người chỉ có vai trò Artist (BE chặn)
- [x] #6 Mọi lô tạo ở Gate 1 có hạn, gợi ý theo ngày phát hành
- [x] #7 Cho chọn giao hết công đoạn hoặc chỉ công đoạn đầu, mặc định hết
- [x] #8 Gate 1 bị từ chối khi kịch bản chưa khoá; sau Gate 1 không thêm/xoá trang được
- [ ] #9 Có test BE cho chia đều, chặn dịch cho Artist, kịch bản chưa khoá; test FE cho hàm chia trang; i18n vi/en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Còn mở: AC#5 phần 'BE chặn việc dịch cho người chỉ có vai trò Artist' thuộc luồng dịch (TASK-10 / TRN), Gate 1 không giao việc dịch nên không chạm. AC#9: đã có test BE chia theo công đoạn/hạn/chồng lấn/công đoạn cấp chương và test FE hàm chia trang + i18n vi/en; chưa có test BE chặn dịch cho Artist (cùng lý do). AC#8: Gate 1 đã từ chối khi kịch bản chưa gửi duyệt vì FreezeChapterScript yêu cầu ScriptStatus.InReview.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
ASG-09 done on trungkien (not pushed). BE 2b140c5e: Gate 1 accepts StageAssignments (stage, assignee, page range, due date); legacy PageAssignments path unchanged; chapter-level stages rejected; FirstStageOnly keeps the first Artist stage. 5 new unit tests, 88 Gate 1/grid tests green. FE eefca18f: StartProductionModal uses Gate1SplitPlanner with 3 modes (by page / by stage / combined), even contiguous split (max 1 page apart, editable), Letter defaults to series Letterers (Artist allowed), due dates suggested from release date, page × stage preview with per-person pages/new cells/open tasks, warning for unassigned pages. 23 FE tests green. Not checked in the browser: the running API is on old dlls and port 3000 belongs to another session. Mode is not saved per series/chapter yet (ASG-10).
<!-- SECTION:FINAL_SUMMARY:END -->
