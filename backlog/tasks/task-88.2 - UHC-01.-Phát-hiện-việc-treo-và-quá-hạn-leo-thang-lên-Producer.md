---
id: TASK-88.2
title: UHC-01. Phát hiện việc treo và quá hạn, leo thang lên Producer
status: To Do
assignee: []
created_date: '2026-12-14T07:09:33Z'
updated_date: '2026-12-25T07:33:38Z'
labels:
  - v3
  - UHC
  - be
  - fe
milestone: m-0
dependencies:
  - TASK-88.1
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
parent_task_id: TASK-88
priority: high
type: feature
ordinal: 512000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khoá duyệt bị bỏ quên chỉ gỡ được bằng tay và không có mốc thời gian mở khoá; ô đã nộp chờ duyệt lâu không ai được nhắc; lô trễ vì phía duyệt bị bỏ qua; quá hạn hơn 7 ngày không nhắc nữa; phiếu sửa quá hạn không leo thang; hạn chương, hạn ấn bản dịch, hạn thiết kế Bible không được nhắc; chương kẹt ở tiền kỳ không có tín hiệu; nhánh trả sửa chỉ ghi phiếu không kiểm Editor khác đang mở duyệt. Đây là các tình huống S1–S10 ở plan 31 §3.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Khoá duyệt giữ quá ngưỡng được báo Editor đang giữ rồi Producer, kèm nút Gỡ khoá và Nhắc
- [ ] #2 Ô chờ duyệt quá ngưỡng được báo Editor được gợi ý, quá gấp đôi ngưỡng thì báo Producer
- [ ] #3 Việc quá hạn được nhắc lại theo chu kỳ cho đến khi xử lý
- [ ] #4 Hạn ấn bản dịch, hạn thiết kế Bible và concept chờ khoá Canon có nhắc
- [ ] #5 Chương có nguy cơ trễ hạn phát hành được cảnh báo Producer và Publisher
- [ ] #6 Trả sửa chỉ ghi phiếu bị từ chối khi ô chính đang do Editor khác mở duyệt
- [ ] #7 Không job nào tự nhả khoá hay tự chuyển việc
- [ ] #8 Test module assignment và review xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25 (rà plan): 8 bộ phát hiện đã có trên trungkien từ cc65f784 (khoá duyệt treo, hàng đợi duyệt, lô quá hạn, phiếu sửa, hạn ấn bản, hạn thiết kế Bible, tiền kỳ đứng yên, nguy cơ trễ phát hành). Chưa có API đọc danh sách và chưa có màn hiển thị. Chưa nghiệm thu từng tiêu chí. Phần còn lại vẫn tạm giữ theo Kiên. Chi tiết: docs/note/plans/38_ASSIGNMENT_UNHAPPY_CASE_RESEARCH.md.
<!-- SECTION:NOTES:END -->
