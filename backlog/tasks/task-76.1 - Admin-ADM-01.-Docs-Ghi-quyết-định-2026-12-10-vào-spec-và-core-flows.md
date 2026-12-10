---
id: TASK-76.1
title: '[Admin] ADM-01. [Docs] Ghi quyết định 2026-12-10 vào spec và core-flows'
status: Done
assignee: []
created_date: '2026-12-10T08:13:34Z'
updated_date: '2026-12-10T08:51:03Z'
labels:
  - admin
  - docs
dependencies: []
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
  - docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
  - docs/architecture/core-flows-sequence-diagrams.md
parent_task_id: TASK-76
priority: high
type: docs
ordinal: 450000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 2026-12-10 năm điểm làm đổi Q57, BR-22, D12, L16 nhưng spec chưa ghi: mở khoá chương chỉ trừ Ví (gỡ VietQR mở khoá); Admin được cấp/thu quyền tạo Studio bằng tay, không cộng tài nguyên; chỉ bán gói mua thêm, bỏ đơn giá lẻ; bỏ từ cấm ảnh AI; SePay khoá cứng nội dung chuyển khoản nên không có duyệt tay nạp Ví, thay bằng ngoại lệ tiền vào + hoàn Ví. Không ghi thì các task BE/FE sau sẽ làm ngược spec. TASK-68 (Studio nhận tiền vào tài khoản riêng) đã bị Q57 thay nhưng còn In Progress.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nhật ký quyết định của spec V2.6 có mục mới ghi đủ năm điểm trên và các mục bị thay (Q57(3), D12, BR-22, L16)
- [ ] #2 core-flows: L12 và L16 đóng hoặc sửa theo quyết định; CF5 bước 16 và §7.2 không còn nói Admin duyệt gói hay từ cấm
- [ ] #3 TASK-68 chuyển sang trạng thái phù hợp kèm ghi chú bị Q57 thay
- [ ] #4 Plan 26 §2 ghi mã mục spec mới
- [ ] #5 Spec ghi Q8: không có yêu cầu tăng hạn mức, hạn mức chỉ có được bằng cách mua gói, Admin không sửa hạn mức tay; các mục spec và core-flows nói về duyệt tăng hạn mức được sửa
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added Q58 to Master Spec V2.6, updated core-flows (CF5, §7.2, L12, L16), linked Q58 in Plan 26 §2, and cancelled TASK-68.
<!-- SECTION:NOTES:END -->
