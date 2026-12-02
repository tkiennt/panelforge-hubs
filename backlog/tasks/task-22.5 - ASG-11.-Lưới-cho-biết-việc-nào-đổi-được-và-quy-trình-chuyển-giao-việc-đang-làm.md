---
id: TASK-22.5
title: ASG-11. Lưới cho biết việc nào đổi được và quy trình chuyển giao việc đang làm
status: To Do
assignee: []
created_date: '2026-12-02T17:50:52Z'
labels:
  - assignment
  - task-grid
dependencies:
  - TASK-22.1
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
parent_task_id: TASK-22
priority: high
type: feature
ordinal: 136000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sau khi chia việc, Producer không phân biệt được ô nào chưa làm, ô nào đang làm, ô nào bị khoá, và không biết người đang giữ ô có thật sự làm không. Cần đổi người khi việc đang làm vì người làm nghỉ, chậm hạn, sửa mãi không đạt hoặc rời Series; nếu cấm thì ô kẹt vì chỉ người giữ mới nộp được. Quyết định 2026-12-03: B1 cho đổi qua quy trình bàn giao, B2 Editor được chuyển ô ở công đoạn mình duyệt (Producer được báo), B3 mặc định làm tiếp bản hiện tại và cho chọn làm lại từ bản đã duyệt của công đoạn trước. Ngưỡng màu: xanh có hoạt động trong 24 giờ, vàng 2-3 ngày không động, đỏ quá 3 ngày hoặc quá hạn. Phần chuyển yêu cầu sửa cơ bản làm ở ASG-08.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ô hiện theo 3 nhóm: chưa làm (đổi tự do), đang làm (đổi qua chuyển giao), khoá (rê chuột thấy lý do và việc cần làm)
- [ ] #2 Có lọc Chỉ ô chưa bắt đầu; tích cả cột tự bỏ ô khoá và báo số ô bỏ qua
- [ ] #3 Ô đang làm hiện người, ngày bắt đầu, hoạt động gần nhất, số panel đã có ảnh trên tổng, hạn, vòng sửa và số yêu cầu sửa mở, tô màu theo ngưỡng đã chốt
- [ ] #4 Ngăn chi tiết ô hiện bản đang làm chưa nộp, bản nộp gần nhất kèm góp ý và yêu cầu sửa còn mở
- [ ] #5 Hộp Chuyển giao có người mới (đúng vai trò Series, kèm số việc đang gánh), lý do bắt buộc, cách tiếp nhận, hạn mới và ghi chú bàn giao
- [ ] #6 Chọn làm lại từ đầu đưa lớp công đoạn về bản đã duyệt của công đoạn trước; bản cũ vẫn còn trong lịch sử
- [ ] #7 Sau chuyển giao người cũ bị chặn ghi canvas ô đó và thấy thông báo đã chuyển; người mới nhận thông báo kèm ghi chú
- [ ] #8 Lịch sử ô ghi ai chuyển, từ ai sang ai, lý do và thời điểm
- [ ] #9 Chuyển cả lô: ô chưa bắt đầu chuyển thẳng, ô đang làm xác nhận một lần, ô đã nộp bị bỏ qua và báo lại
- [ ] #10 Editor chỉ chuyển được ô ở công đoạn mình duyệt (403 ngoài phạm vi) và Producer nhận thông báo
- [ ] #11 dryRun trả kết quả theo từng ô: đổi, cần xác nhận hoặc khoá kèm lý do
- [ ] #12 Có test BE cho quyền Editor, chặn người cũ ghi, làm lại từ đầu; test FE cho phân nhóm ô; i18n vi/en
<!-- AC:END -->
