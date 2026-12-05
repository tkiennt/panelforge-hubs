---
id: TASK-10.2
title: >-
  [Bản dịch] TRN-A. [BE] Merge hệ Quotas từ deploy-b2b vào trungkien (tiền đề
  quota dịch)
status: Done
assignee: []
created_date: '2026-11-30T06:40:24Z'
updated_date: '2026-12-05T08:54:04Z'
labels:
  - translation
  - backend
dependencies: []
parent_task_id: TASK-10
priority: high
type: chore
ordinal: 265000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
`origin/deploy-b2b` có 41 commit chưa vào trungkien, gồm Features/Quotas (QuotaResourceType, QuotaPolicy, StudioResourcePool, UpdateWorkspaceResources, QuotaIncreaseRequest, StudioPlan) và endpoint `/api/workspaces/{id}/usage` (NFR Workspace Resource Governance). Quota dịch phải xây trên hệ này để không có 2 cơ chế quota. Có thể bỏ qua nếu Kien quyết định quota dịch đi riêng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 trungkien chứa Features/Quotas và migration resource pool của deploy-b2b
- [ ] #2 dotnet build xanh, migration chạy được trên DB dev
- [ ] #3 Không mất thay đổi language-edition đã có trên trungkien
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-11-30: thử merge origin/deploy-b2b vào trungkien (120b359d) chỉ xung đột 2 file: Domain/Enums/NotificationType.cs (trùng số enum từ 20: trungkien 20–33, b2b QuotaIncreaseRequested=20… → đánh số lại phần b2b từ 34) và AiAgents/.../RecordAgentStepCommand.cs (gộp ReservedTokens của b2b + NotifyRequesterOfFinish của trungkien). Kiểm lại model snapshot sau merge. Kien tạm dừng TASK-10, đã hủy merge thử.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
01/12 Kiên yêu cầu merge nhánh landing-page (BE) vào trungkien; nhánh này chính là deploy/deploy-b2b (hệ Quotas, resource pool, studio plans, upload/AI request limits, platform bank accounts, 13 migration). Merge 1be4a669 trên trungkien của PanelForge_FA26SE251 (không conflict vì trungkien không có commit nào ngoài landing-page), không push. Build 0 lỗi (build ra artifacts-path riêng vì API đang chạy khoá bin); 13 lớp test vùng quota/b2b/workspace 138/138 xanh. Migration DropStudioBankColumns sao lưu dữ liệu ngân hàng studio vào audit_logs trước khi xoá cột. Nhánh trungkien-letterer-api (từ 120b359d, 2 migration mới) sẽ phải gộp ModelSnapshot khi merge.
<!-- SECTION:FINAL_SUMMARY:END -->
