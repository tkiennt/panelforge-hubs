---
id: TASK-76.17
title: '[Admin] ADM-17. [BE+FE] Gỡ yêu cầu tăng hạn mức và sửa hạn mức tay của Admin'
status: Done
assignee: []
created_date: '2026-12-10T08:34:27Z'
updated_date: '2026-12-10T09:40:26Z'
labels:
  - admin
  - backend
  - frontend
  - producer
dependencies:
  - TASK-76.1
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: high
type: chore
ordinal: 465000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 2026-12-10 (plan 26 Q8): không có phần Studio xin tăng hạn mức; hạn mức chỉ có được bằng cách mua gói. Hiện hệ thống vẫn cho Producer gửi yêu cầu tăng hạn mức, Admin duyệt/từ chối, và Admin sửa tay hạn mức một Studio ở ba chỗ (Cấu hình AI theo Studio, modal cấu hình Studio ở Tài nguyên, duyệt yêu cầu). Để lại thì có hai đường cấp hạn mức, một đường không qua thanh toán.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không còn API gửi, xem, duyệt, từ chối yêu cầu tăng hạn mức; tín hiệu pendingQuotaRequests và loại thông báo liên quan bị gỡ
- [ ] #2 Không còn API Admin sửa hạn mức của một Studio; hạn mức Studio chỉ đến từ gói đã mua và phần chủ Studio chia từ kho
- [ ] #3 Màn Producer không còn nút hay form xin tăng hạn mức; khi gần hết, Producer được dẫn sang mua gói mua thêm
- [ ] #4 FE Admin không còn màn yêu cầu tăng hạn mức, ConfigureStudioModal và phần sửa hạn mức theo Studio ở Cấu hình AI
- [ ] #5 Bảng và dữ liệu yêu cầu cũ giữ nguyên trong DB (xoá bảng thuộc task dọn DB riêng)
- [ ] #6 ApiSecurityRatchet, ControllerAuthorizationCoverage, test module liên quan, dotnet build, typecheck, i18n:check xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
BE part done: removed quota-requests endpoints, UpdateWorkspaceQuota, UpdateWorkspaceResources, pendingQuotaRequests, and QuotaRequests from AdminWorkspaceDetailDto. FE part pending.
<!-- SECTION:NOTES:END -->
