---
id: TASK-10.12
title: >-
  TRN-19. [BE+FE] Điều kiện phát hành ấn bản do Publisher: giá VNĐ, trang xem
  thử theo từng ngôn ngữ
status: To Do
assignee: []
created_date: '2026-11-30T06:51:05Z'
updated_date: '2026-12-01T05:52:55Z'
labels:
  - translation
  - publisher
  - backend
  - frontend
dependencies:
  - TASK-10.6
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 69000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Theo TASK-10.1 quyết định 7. Kien chốt 2026-11-30: **tiền tệ chỉ VNĐ** cho mọi ngôn ngữ, không thêm Currency. Đã có: `ChapterEdition.SetMonetization` (IsPaid, PriceVnd, FreePreviewPages, MonetizationConfiguredAt), `EditionMonetizationGate.PublishBlocker`, Publisher publish/schedule theo editionId, màn Publisher đặt giá ấn bản. Chỉ bổ sung phần thiếu:
- is_pricing_configured = Backend suy ra (giá VNĐ/trang xem thử hợp lệ), trả trong DTO; không có checkbox.
- Gate phát hành ấn bản: Edition Approved + đã bàn giao (HandOff) + cấu hình thương mại hợp lệ; Producer không gọi được publish (403).
- Màn Publisher hiện rõ điều kiện còn thiếu cho từng ngôn ngữ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Publish ấn bản trả 409 kèm lý do khi thiếu giá/trang xem thử hoặc chưa bàn giao
- [ ] #2 isPricingConfigured do Backend tính, không ghi trực tiếp được
- [ ] #3 Producer gọi publish nhận 403
- [ ] #4 Màn Publisher hiện điều kiện còn thiếu theo từng ngôn ngữ
- [ ] #5 typecheck + i18n:check pass
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-6.3. Ưu tiên chặn phát hành bản dịch nếu thiếu bàn giao. Có thể bảo vệ theo cờ bàn giao chương hiện hành trong lúc chờ BC-10 ở TASK-16.3; giữ giá VNĐ và cấu hình dẫn xuất; phủ HP-06/07.
<!-- SECTION:NOTES:END -->
