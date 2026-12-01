---
id: TASK-10.10
title: >-
  TRN-I. [FE] Admin: provider dịch + quota dịch trong màn Cấu hình AI / Tài
  nguyên (TRN-17)
status: To Do
assignee: []
created_date: '2026-11-30T06:41:55Z'
updated_date: '2026-12-01T05:52:53Z'
labels:
  - translation
  - frontend
  - admin
dependencies:
  - TASK-10.5
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 67000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Không tạo route /admin/translation-providers riêng nếu nhét gọn được:
- Provider dịch: thêm khối "Dịch thuật" vào `roles/admin/views/modules/AIConfigurationView.tsx` — 3 dòng (Gemini/Azure/Libre): bật/tắt, trạng thái + độ trễ, "Đã cấu hình khoá: Có/Không", nút Kiểm tra. Không hiện khoá sau khi lưu.
- Quota dịch: thêm 2 cột ký tự/token vào màn Tài nguyên Studio (từ deploy-b2b, OPS-23) và form chỉnh có lý do; lịch sử dùng audit RESOURCE_ALLOCATION_UPDATED sẵn có.
- Usage: tổng theo provider/tháng, không hiện nội dung thoại.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Admin bật/tắt và kiểm tra provider dịch được
- [ ] #2 Admin cấp quota ký tự/token cho từng Studio
- [ ] #3 Không có raw key trong DOM/network/log
- [ ] #4 typecheck + i18n:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo TASK-10.1 (1, 2, 3, 8): quota dịch nằm trong màn Tài nguyên hiện có (cùng storage, token AI, request) — 2 meter Ký tự dịch và Token; quota mặc định cho Workspace mới (đổi mặc định không đổi Workspace cũ); giảm dưới usage hiển thị Exhausted, không cho nhập số âm; lịch sử thay đổi qua audit có lý do.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.1. Admin bật/tắt và quản lý provider/quota, bảo vệ key và chỉ hiển thị trạng thái cấu hình. Admin không mở, phân công hoặc sửa ấn bản.
<!-- SECTION:NOTES:END -->
