---
id: TASK-10.12
title: >-
  [Bản dịch] TRN-19. [BE+FE] Điều kiện phát hành ấn bản do Publisher: giá VNĐ,
  trang xem thử theo ngôn ngữ
status: Done
assignee: []
created_date: '2026-11-30T06:51:05Z'
updated_date: '2026-12-05T08:54:43Z'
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
ordinal: 255000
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
- [x] #1 Publish ấn bản trả 409 kèm lý do khi thiếu giá/trang xem thử hoặc chưa bàn giao
- [x] #2 isPricingConfigured do Backend tính, không ghi trực tiếp được
- [x] #3 Producer gọi publish nhận 403
- [x] #4 Màn Publisher hiện điều kiện còn thiếu theo từng ngôn ngữ
- [x] #5 typecheck + i18n:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Tái sử dụng gate phát hành hiện có để tính isPricingConfigured và các lý do chặn từng ngôn ngữ. Hiện lý do trên màn Publisher và chặn thao tác với cấu hình thiếu/sai. Kiểm tra tương thích DTO cũ, quyền Publisher và hồi quy Publish/Reader. Chốt 10.12 trước kiểm thử E2E 10.11 để luồng phát hành đã sẵn sàng.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-6.3. Ưu tiên chặn phát hành bản dịch nếu thiếu bàn giao. Có thể bảo vệ theo cờ bàn giao chương hiện hành trong lúc chờ BC-10 ở TASK-16.3; giữ giá VNĐ và cấu hình dẫn xuất; phủ HP-06/07.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Kiểm tra theo từng ngôn ngữ các điều kiện nghiệm thu bởi Editor, bàn giao cho Publisher, cấu hình giá nguyên VND và số trang đọc thử. Publisher thấy lý do chặn theo từng ấn bản. Đã chạy 76 backend (có PostgreSQL), 12 frontend, typecheck và i18n.
<!-- SECTION:FINAL_SUMMARY:END -->
