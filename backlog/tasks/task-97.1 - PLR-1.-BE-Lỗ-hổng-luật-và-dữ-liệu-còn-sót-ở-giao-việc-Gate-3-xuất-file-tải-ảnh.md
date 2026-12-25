---
id: TASK-97.1
title: >-
  PLR-1. [BE] Lỗ hổng luật và dữ liệu còn sót ở giao việc, Gate 3, xuất file,
  tải ảnh
status: To Do
assignee: []
created_date: '2026-12-25T07:35:11Z'
labels:
  - v3
  - PLR
  - be
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
  - docs/note/plans/04_ARTWORK_PLAN.md
  - docs/note/plans/06_RELEASE_PLAN.md
parent_task_id: TASK-97
priority: high
type: bug
ordinal: 601000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Rà plan 2026-12-25 thấy vài chỗ luật nghiệp vụ hở hoặc API thiếu: dời khung sau khi Phác thảo đã duyệt không báo cho công đoạn sau (ASG-04); chương không có lưới việc vẫn qua được Gate 3 với cảnh báo (REL-02); xuất file và link xem thử chỉ ra ngôn ngữ gốc (REL-05, REL-08); hai người tải cùng một ảnh mới cùng lúc thì người sau bị 409 (ART-17); chưa ai kiểm tách khung chạy trong Docker (ART-13).

Khôi phục lịch sử cốt truyện (trả về bản trước bản được chọn) chờ Kiên chốt cách chạy. Lưu snapshot trên ExportJob cần migration nên cũng chờ duyệt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Dời hoặc đổi cỡ khung sau khi Phác thảo được duyệt khiến ô công đoạn sau đã làm được đánh dấu đầu vào đã cũ, có test
- [ ] #2 Cách xử lý chương không có lưới việc ở Gate 3 khớp spec V3; nếu spec không nói rõ thì ghi câu hỏi cho Kiên thay vì đổi luật
- [ ] #3 API xuất file và link xem thử nhận ngôn ngữ; không truyền thì giữ kết quả như hiện nay
- [ ] #4 Tải song song cùng một ảnh mới: cả hai lượt thành công và dùng chung asset
- [ ] #5 Có kết quả chạy tách khung trong ảnh Docker Linux hoặc ghi rõ lý do chưa chạy được
- [ ] #6 Không thêm migration; hợp đồng API mới ghi vào task
<!-- AC:END -->
