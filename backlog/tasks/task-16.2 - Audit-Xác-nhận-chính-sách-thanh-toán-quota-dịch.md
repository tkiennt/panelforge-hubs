---
id: TASK-16.2
title: '[Audit] Xác nhận chính sách thanh toán quota dịch'
status: To Do
assignee: []
created_date: '2026-12-01T05:50:58Z'
updated_date: '2026-12-05T08:47:15Z'
labels:
  - workflow-audit
  - needs-business-confirmation
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: spike
ordinal: 93000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BC-07, BC-08, BC-09. Giữ ký tự Azure/Libre, token Gemini, reset theo tháng của Studio như TASK-10.1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Chốt tính phí lỗi/fallback và dedupe retry; Test Providers có tính quota hay không; phân bổ theo workspace hay cả package.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chốt 2026-12-02 · BC-07: giữ chỗ quota trước khi gọi, chỉ quyết toán một lần cho gợi ý hợp lệ kể cả fallback thành công, giải phóng phần giữ chỗ khi lỗi hoặc chỉ trả nguyên văn, retry cùng yêu cầu không trừ lại. Người dùng yêu cầu thêm ChatGPT vào các lựa chọn dịch máy; chi tiết model và quy tắc meter riêng chưa chốt. BC-08: Test Providers dùng câu mẫu giới hạn, ghi log riêng, không trừ quota dịch Studio. BC-09: workspace giữ một sổ quota; gói xác định hạn mức cấp cho workspace; giữ chu kỳ tháng lịch và đơn vị provider đã chốt.

Chốt lại 2026-12-02: bỏ LibreTranslate khỏi danh sách provider và meter ký tự; Azure giữ meter ký tự, Gemini giữ meter token; ChatGPT/OpenAI được đưa vào kế hoạch, meter riêng chưa chốt.
<!-- SECTION:NOTES:END -->
