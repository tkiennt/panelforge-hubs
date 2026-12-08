---
id: TASK-64
title: >-
  [Admin] OPS-43. Gói mở Studio (có gói Miễn phí) và gói mua thêm token AI +
  dung lượng
status: Done
assignee: []
created_date: '2026-12-08T15:59:19Z'
updated_date: '2026-12-08T16:43:21Z'
labels:
  - admin
  - payments
  - be
  - fe
dependencies: []
documentation:
  - docs/note/plans/10_PLATFORM_OPS_PLAN.md
  - docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md
modified_files:
  - docs/note/plans/10_PLATFORM_OPS_PLAN.md
  - docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md
  - docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
priority: high
type: feature
ordinal: 424000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu 2026-12-08: Admin cấu hình hai loại gói. Gói mở Studio (Miễn phí, 50.000đ, 100.000đ) để người mới mở Studio đầu tiên; gói mua thêm token AI và dung lượng cho chủ Studio. Token trong gói dành cho AI kịch bản; AI dịch và AI ảnh ngoài phạm vi. Ràng buộc giữ nguyên: VNĐ (BR-33), mua một lần (Q4, D11), Admin không cấp tài nguyên miễn phí cho riêng ai (C7); gói Miễn phí là gói công khai ai cũng nhận được một lần. Plan 10 OPS-43, plan 24 §7.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Admin tạo, sửa, ẩn được gói mở Studio và gói mua thêm, chọn loại khi tạo
- [x] #2 Gói giá 0đ chỉ cho loại mở Studio; gói mua thêm phải từ 1.000đ
- [x] #3 Người chưa có quyền tạo Studio nhận gói Miễn phí một lần, không trừ Ví, không tạo giao dịch, có audit
- [x] #4 Gói mua thêm bị chặn khi chưa có quyền tạo Studio; mua xong tài nguyên vào kho
- [x] #5 Số lượt mua ở màn Admin đếm cả lượt nhận gói Miễn phí
- [x] #6 Seed danh mục mặc định idempotent, gói cũ giữ nguyên
- [x] #7 Trang Bảng giá chỉ hiện gói mở Studio; màn Tài nguyên Studio hiện gói mua thêm
- [x] #8 Test BE và FE của module xanh; plan 10, plan 24 §7, Nhật ký quyết định spec cập nhật
- [x] #9 Gói mở Studio có số Studio tối đa; tạo Studio vượt số của gói cao nhất bị chặn 409
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Kiên chốt thêm 2026-12-08: gói mở Studio Miễn phí/50k/100k cho 1/3/5 Studio (lấy gói cao nhất, chặn thật 409 STUDIO_LIMIT_REACHED); gói mua thêm cộng thật token AI kịch bản + dung lượng vào kho; Admin cấu hình mọi con số; tính theo token, không theo lượt gọi AI.

BE `bd946701` (merge `ba0d6228` trên trungkien): StudioPlanKind, MaxStudios trên gói và kho, nhận gói Miễn phí một lần (không giao dịch, audit STUDIO_PLAN_FREE_CLAIMED), gói mua thêm cần quyền tạo Studio, đếm lượt nhận ở Admin, seeder danh mục mặc định, migration AddStudioPlanKindAndStudioLimit. Test StudioPlan/StudioResourcePool 57/57.

FE `a28c7143` (merge `52d22499`): StudioPlansCard hai nhóm, Bảng giá/landing/banner chỉ gói mở Studio + nút Dùng miễn phí, màn Tài nguyên có TopUpPlansCard và x/y Studio. Test 38/38; typecheck, i18n:check xanh.

Docs: plan 10 OPS-43, plan 24 §7, spec D12/D13/Q51. Chưa push, chưa chạy migration trên máy deploy.
<!-- SECTION:FINAL_SUMMARY:END -->
