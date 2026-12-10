---
id: TASK-77.5
title: >-
  [Màn 4 cấp] CUX-05. [FE] Bàn viết cảnh báo Bible chặn Gate 1 khi gửi duyệt,
  hiện đúng hạn và lý do khoá nút
status: Done
assignee: []
created_date: '2026-12-10T09:10:17Z'
updated_date: '2026-12-10T09:56:20Z'
labels:
  - writer
  - fe
  - bug
dependencies: []
parent_task_id: TASK-77
priority: medium
type: bug
ordinal: 473000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CF1 bước 13: gửi duyệt kịch bản khi Bible chương chưa đủ chỉ cảnh báo, Gate 1 mới chặn. Hiện bàn viết chỉ ghi cảnh báo ra console (`roles/writer/views/ScriptEditorView.tsx`, `handleSubmitScript`), hộp xác nhận không nhắc gì. Writer gửi xong tưởng đã xong, tới lúc Producer bấm Bắt đầu sản xuất mới bị chặn. Cũng trên màn này: "Hạn" ở header lấy ngày phát hành của chương chứ không phải hạn viết kịch bản. Nút "Gửi lại kịch bản" biến mất khi chưa có thay đổi, thay vì hiện bị khoá kèm lý do. Banner chặn Gate 1 gọi theo hành động của Producer ("Chưa thể bắt đầu sản xuất") và mời Writer "duyệt Canon", trong khi chỉ Editor khoá Canon (Q20).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Hộp xác nhận gửi duyệt liệt kê các mục Bible sẽ chặn Gate 1 (tên mục và lý do), Writer vẫn gửi được
- [x] #2 Header bàn viết hiện hạn viết kịch bản của Writer; ngày phát hành nếu hiện phải có nhãn riêng
- [x] #3 Nút Gửi lại hiện bị khoá kèm lý do khi chưa có thay đổi sau lần gửi
- [x] #4 Banner Gate 1 cho Writer nói việc Writer làm được (hoàn thiện mục nháp, nhờ Editor khoá Canon), không dùng chữ "duyệt Canon"
- [x] #5 Test cho gửi duyệt khi có blockers Bible
<!-- AC:END -->
