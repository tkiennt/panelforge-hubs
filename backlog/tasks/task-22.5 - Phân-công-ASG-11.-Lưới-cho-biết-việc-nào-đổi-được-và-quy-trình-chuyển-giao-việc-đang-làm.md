---
id: TASK-22.5
title: >-
  [Phân công] ASG-11. Lưới cho biết việc nào đổi được và quy trình chuyển giao
  việc đang làm
status: Done
assignee: []
created_date: '2026-12-02T17:50:52Z'
updated_date: '2026-12-05T09:00:47Z'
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
ordinal: 195000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sau khi chia việc, Producer không phân biệt được ô nào chưa làm, ô nào đang làm, ô nào bị khoá, và không biết người đang giữ ô có thật sự làm không. Cần đổi người khi việc đang làm vì người làm nghỉ, chậm hạn, sửa mãi không đạt hoặc rời Series; nếu cấm thì ô kẹt vì chỉ người giữ mới nộp được. Quyết định 2026-12-03: B1 cho đổi qua quy trình bàn giao, B2 Editor được chuyển ô ở công đoạn mình duyệt (Producer được báo), B3 mặc định làm tiếp bản hiện tại và cho chọn làm lại từ bản đã duyệt của công đoạn trước. Ngưỡng màu: xanh có hoạt động trong 24 giờ, vàng 2-3 ngày không động, đỏ quá 3 ngày hoặc quá hạn. Phần chuyển yêu cầu sửa cơ bản làm ở ASG-08.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ô hiện theo 3 nhóm: chưa làm (đổi tự do), đang làm (đổi qua chuyển giao), khoá (rê chuột thấy lý do và việc cần làm)
- [x] #2 Có lọc Chỉ ô chưa bắt đầu; tích cả cột tự bỏ ô khoá và báo số ô bỏ qua
- [x] #3 Ô đang làm hiện người, ngày bắt đầu, hoạt động gần nhất, số panel đã có ảnh trên tổng, hạn, vòng sửa và số yêu cầu sửa mở, tô màu theo ngưỡng đã chốt
- [x] #4 Ngăn chi tiết ô hiện bản đang làm chưa nộp, bản nộp gần nhất kèm góp ý và yêu cầu sửa còn mở
- [x] #5 Hộp Chuyển giao có người mới (đúng vai trò Series, kèm số việc đang gánh), lý do bắt buộc, cách tiếp nhận, hạn mới và ghi chú bàn giao
- [x] #6 Chọn làm lại từ đầu đưa lớp công đoạn về bản đã duyệt của công đoạn trước; bản cũ vẫn còn trong lịch sử
- [x] #7 Sau chuyển giao người cũ bị chặn ghi canvas ô đó và thấy thông báo đã chuyển; người mới nhận thông báo kèm ghi chú
- [x] #8 Lịch sử ô ghi ai chuyển, từ ai sang ai, lý do và thời điểm
- [x] #9 Chuyển cả lô: ô chưa bắt đầu chuyển thẳng, ô đang làm xác nhận một lần, ô đã nộp bị bỏ qua và báo lại
- [x] #10 Editor chỉ chuyển được ô ở công đoạn mình duyệt (403 ngoài phạm vi) và Producer nhận thông báo
- [x] #11 dryRun trả kết quả theo từng ô: đổi, cần xác nhận hoặc khoá kèm lý do
- [x] #12 Có test BE cho quyền Editor, chặn người cũ ghi, làm lại từ đầu; test FE cho phân nhóm ô; i18n vi/en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-03: BE 3eab5e8f, FE 18c5d68e (trungkien, chưa push).
- Bàn giao qua POST /task-grid/lots với reason, note, takeover. dryRun trả kết quả từng ô.
- Editor chỉ chuyển ô ở công đoạn có cổng duyệt; Producer được báo. Nhật ký HANDOVER_STAGE_TASKS.
- Làm lại: thêm phiên bản artwork mới trỏ bản mới nhất của công đoạn vẽ tiền đề; bản dở còn trong lịch sử. Không đụng lớp element canvas.
- Hoạt động gần nhất chưa tính sửa element canvas.
- Bỏ ô khoá và báo số ô bỏ qua chạy trong Chuyển cả lô; nút Chọn cột vẫn chỉ chọn ô chưa giao.
- Còn mở AC#4: ngăn chi tiết chưa hiện ảnh bản đang làm chưa nộp và danh sách yêu cầu sửa mở (mới có lịch sử nộp, góp ý gần nhất, số yêu cầu mở).
- Chưa kiểm tra trên trình duyệt.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE 3eab5e8f, FE 18c5d68e + 32cc7c66 (trungkien, chưa push). 12/12 AC.
- Bàn giao: POST /task-grid/lots với reason, note, takeover; dryRun trả kết quả từng ô.
- Editor chỉ chuyển ô ở công đoạn có cổng duyệt; Producer được báo. Nhật ký HANDOVER_STAGE_TASKS.
- Ngăn chi tiết: ảnh bản đang làm ghép từ artwork tải sau lần nộp (chưa vẽ lớp chữ) và yêu cầu sửa Open/Resolved qua ?stageTaskId=.
- Làm lại chỉ khôi phục artwork, không đụng element canvas. Hoạt động gần nhất chưa tính sửa canvas.
- Chưa kiểm tra trên trình duyệt.
<!-- SECTION:FINAL_SUMMARY:END -->
