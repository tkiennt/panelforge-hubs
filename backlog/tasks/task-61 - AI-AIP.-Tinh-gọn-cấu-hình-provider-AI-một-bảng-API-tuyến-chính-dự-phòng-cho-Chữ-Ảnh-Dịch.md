---
id: TASK-61
title: >-
  [AI] AIP. Tinh gọn cấu hình provider AI: một bảng API, tuyến chính + dự phòng
  cho Chữ, Ảnh, Dịch
status: To Do
assignee: []
created_date: '2026-12-08T05:41:42Z'
updated_date: '2026-12-08T05:51:15Z'
labels:
  - be
  - fe
  - ai
  - admin
  - plan-24
dependencies: []
documentation:
  - docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md
  - docs/note/plans/11_TRANSLATION_PLAN.md
  - docs/note/plans/10_PLATFORM_OPS_PLAN.md
priority: medium
type: enhancement
ordinal: 419000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cấu hình AI đang có hai hệ provider tách rời (bảng API của Admin cho chữ/ảnh; cấu hình máy chủ + cờ + 8 ô mỗi Series cho dịch) và ba kiểu dự phòng khác nhau. Chữ không có dự phòng: API chính hỏng là mọi tính năng AI chữ dừng; không có API thì vẫn gọi Gemini với key rỗng. Producer phải chỉnh provider, timeout, retries cho dịch dù đó là việc vận hành. Màn Cấu hình AI của Admin dài 2.276 dòng.

Kiên yêu cầu 2026-12-08: tinh gọn phần cấu hình provider và AI, đủ dự phòng. Bảng giá gói Studio và gói mua thêm ngoài phạm vi, chỉ ghi định hướng ở plan 24 §7.

Plan: panelforge-hub/docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md (đợt AIP-00..09). Q1–Q9 đã chốt 2026-12-08 (Q7 bỏ Azure), ghi ở spec Q50.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Q1–Q9 của plan 24 §8 được Kiên chốt và ghi vào Nhật ký quyết định của Master Spec
- [ ] #2 Admin khai báo mọi API AI ở một bảng duy nhất; không còn key dịch ở cấu hình máy chủ
- [ ] #3 Mỗi chức năng Chữ, Ảnh, Dịch có một API chính và tối đa một API dự phòng do Admin đặt
- [ ] #4 Lượt gọi chuyển sang dự phòng khi API chính timeout, 408, 429, 5xx, 401/403; không chuyển khi bị chặn an toàn, lỗi nội dung hoặc Studio hết hạn mức
- [ ] #5 Một lượt dùng dự phòng chỉ trừ hạn mức một lần theo API đã trả lời
- [ ] #6 Chức năng chưa có tuyến trả lỗi AI_NOT_CONFIGURED, không gọi provider với key rỗng
- [ ] #7 Azure bị gỡ khỏi luồng dịch; Series đang đặt Dịch máy chạy như Dịch AI qua tuyến Dịch
- [ ] #8 Cấu hình dịch của Series chỉ còn chiến lược (Thủ công / AI), dùng Bible và ép vừa bóng
- [ ] #9 Màn Cấu hình AI của Admin tách thành API, Tuyến & dự phòng, Báo cáo; chuỗi hiển thị đủ vi/en
- [ ] #10 Test BE cho chuyển dự phòng và tính hạn mức, test FE cho màn Tuyến, chạy theo module
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08: Kiên chốt Q1–Q9 của plan 24. Q7 bỏ Azure (khác đề xuất), còn lại theo đề xuất. Đã ghi spec Q50 và gạch Azure ở khối chốt 2026-12-02. Còn của AIP-00: đo DB (Studio chọn API riêng, Series dùng Azure/Machine) và cập nhật plan 11.

2026-12-08 AIP-00 xong. DB dev cục bộ (chỉ đọc): 3 Studio, 2 chọn API chữ riêng cùng một API OpenAI, 1 dựa vào API mặc định nhưng chưa có API mặc định; 0 Studio chọn API ảnh riêng; 1/9 Series có cấu hình dịch (Machine, OpenAI, không dự phòng); sổ dịch 27 dòng OpenAI theo token, 0 Azure. Plan 24 thêm quy tắc điền tuyến cho AIP-01; plan 11 thêm mục Thay đổi đích theo Q50. Chưa đo DB trên máy deploy: đo lại trước khi áp migration AIP-01.
<!-- SECTION:NOTES:END -->
