---
id: TASK-76.2
title: '[Admin] ADM-02. [BE] Gỡ duyệt gói, VietQR mở khoá và bán lẻ tài nguyên'
status: Done
assignee: []
created_date: '2026-12-10T08:13:45Z'
updated_date: '2026-12-10T09:01:14Z'
labels:
  - admin
  - backend
  - payments
dependencies:
  - TASK-76.1
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: high
type: chore
ordinal: 451000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Theo quyết định 2026-12-10: mở khoá chương chỉ trừ Ví, nên đơn VietQR mục đích mở khoá chương không còn được tạo. Gói Studio và gói mua thêm trừ Ví và duyệt ngay, nên API duyệt/từ chối gói của Admin và tín hiệu "gói chờ đối soát" là code chết. Chỉ bán gói mua thêm, nên mua lẻ dung lượng/token theo đơn giá và API đặt đơn giá của Admin phải gỡ. Còn để lại thì FE vẫn hiện nút và số không bao giờ có việc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Tạo đơn VietQR chỉ nhận mục đích nạp Ví; mục đích mở khoá chương trả lỗi 400
- [ ] #2 Không còn endpoint duyệt/từ chối giao dịch gói của Admin; tín hiệu pendingPackages bị bỏ khỏi System Health
- [ ] #3 Không còn endpoint mua lẻ tài nguyên bằng Ví và đặt đơn giá tài nguyên; mua gói mua thêm vẫn cộng đúng vào kho
- [ ] #4 Giao dịch cũ loại StudioResources vẫn đọc được trong sổ giao dịch
- [ ] #5 Test module payments và ApiSecurityRatchet/ControllerAuthorizationCoverage cập nhật và xanh; dotnet build xanh
- [ ] #6 Không còn API thu hồi quyền tạo Studio; quyền đã cấp giữ vĩnh viễn (Kiên chốt 2026-12-10)
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Removed ChapterUnlock from CreateTopupCommand, removed PlatformPayments approve/reject, removed studio-resources/price & wallet/studio-resources, removed revoke-studio-permission, removed pendingPackages from GetSystemHealthQuery.
<!-- SECTION:NOTES:END -->
