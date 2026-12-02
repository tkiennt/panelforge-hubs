---
id: TASK-22.3
title: ASG-09. Gate 1 chia việc theo trang, theo công đoạn hoặc kết hợp
status: To Do
assignee: []
created_date: '2026-12-02T17:50:51Z'
labels:
  - assignment
  - producer
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
parent_task_id: TASK-22
priority: high
type: feature
ordinal: 134000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Gate 1 hiện chỉ chia theo trang bằng dải gõ tay, không chia đều, không kiểm sót trang, lô không có hạn và Letter tự rơi vào Artist. Producer muốn hai cách chia: theo trang (mỗi người một phần trang làm hết Pencil-Ink-Color) và theo công đoạn (mỗi người một công đoạn cả chương). Quyết định 2026-12-03: A2 chia đều theo số trang lệch tối đa 1 trang, A3 dải liền nhau, A4 có mode Kết hợp, A5 sót trang chỉ cảnh báo, A6 Letter mặc định Letterer và Artist không bao giờ nhận việc dịch, A7 cho chọn giao hết hay chỉ công đoạn đầu (mặc định hết), A8 hạn gợi ý theo ngày phát hành, A9 chỉ chia sau khi khoá kịch bản và không thêm/xoá trang sau Gate 1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Producer chọn mode Theo trang, Theo công đoạn hoặc Kết hợp ở Gate 1
- [ ] #2 Chia đều tự động ra dải trang liền nhau lệch tối đa 1 trang (10 trang / 3 người = 4/3/3), vẫn sửa tay được
- [ ] #3 Xem trước trang × công đoạn × người kèm số trang và số việc đang mở của từng người
- [ ] #4 Trang chưa có người hiện cảnh báo nhưng vẫn cho bắt đầu sản xuất
- [ ] #5 Letter mặc định giao Letterer của Series; Artist chỉ nhận Letter khi Producer chọn; việc dịch không bao giờ giao cho người chỉ có vai trò Artist (BE chặn)
- [ ] #6 Mọi lô tạo ở Gate 1 có hạn, gợi ý theo ngày phát hành
- [ ] #7 Cho chọn giao hết công đoạn hoặc chỉ công đoạn đầu, mặc định hết
- [ ] #8 Gate 1 bị từ chối khi kịch bản chưa khoá; sau Gate 1 không thêm/xoá trang được
- [ ] #9 Có test BE cho chia đều, chặn dịch cho Artist, kịch bản chưa khoá; test FE cho hàm chia trang; i18n vi/en
<!-- AC:END -->
