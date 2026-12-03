---
id: TASK-17.4
title: >-
  SPL-04. [FE] Mở rộng thuật toán panelDetection: gỡ bẫy khung bao trang, rãnh
  đen, góc chéo 50°, khử nghiêng ±8° và hướng đọc Vertical
status: Done
assignee: []
created_date: '2026-12-02T03:41:17Z'
updated_date: '2026-12-02T05:09:46Z'
labels:
  - artist
  - fe
  - panel-split
dependencies: []
references:
  - panelforge-fe/src/roles/artist/lib/panelDetection.ts
  - panelforge-fe/src/roles/artist/lib/panelDetection.test.ts
documentation:
  - docs/note/plans/04_ARTWORK_PLAN.md
parent_task_id: TASK-17
priority: high
type: enhancement
ordinal: 228000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nâng cấp lõi thuật toán thuần trong `panelDetection.ts` để giải quyết các trường hợp thực tế hiện đang không cắt được hoặc gộp cả trang làm 1 khung:
1. **Gỡ bẫy `innerOfBox` cho giấy vẽ có khung bao ngoài (`panelDetection.ts` ~dòng 676–683):** Khi bóc khung viền bao quanh trang, không yêu cầu 100% khung con bên trong đều phải là hộp chữ nhật kín 4 cạnh (`children.every(innerOfBox)`). Chấp nhận kết quả bóc viền khi tách được >= 2 khung hợp lệ (kể cả có khung cắt chéo hoặc khung hở cạnh do bóng thoại đè).
2. **Hỗ trợ trang rãnh đen / nền tối (Dark/Black Gutters cho trang hồi tưởng):** Khi không tìm thấy rãnh trắng nhưng phát hiện lề/rãnh phân cách có mật độ tối đồng nhất chạy xuyên vùng (black gutter), tự động chuyển chế độ dò rãnh tối ngăn giữa các khung sáng.
3. **Mở rộng rãnh chéo & mảnh sau cắt chéo:** Tăng `SLANT_MAX_SHIFT` từ `0.6` (~31°) lên ~`1.2` (~50°) cho các khung hành động chém chéo; nới nhẹ điều kiện nhiễu đầu rãnh và cho phép tách tiếp rãnh thẳng có nhiễu nhỏ bên trong mảnh đã cắt chéo một cách có kiểm soát.
4. **Mở rộng góc khử nghiêng & giảm sai số biên cắt:** Tăng `MAX_SKEW_DEG` từ `4°` lên `8°` (dùng tìm kiếm thô–tinh 2 bước để không tăng thời gian chạy) cho ảnh chụp điện thoại; quy đổi bước đệm `padded` theo tỉ lệ ảnh gốc thay vì cứng `±1px` trên ảnh sample `1200px`.
5. **Hỗ trợ hướng đọc `Vertical` (Webtoon):** Bổ sung `'vertical'` vào `ReadingDirection` (bên cạnh `'rtl' | 'ltr'`), ưu tiên sắp thứ tự từ trên xuống dưới theo chuẩn V2.6 (`ART-01`).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Trang có khung bao ngoài chứa khung con cắt chéo hoặc bóng thoại đè viền vẫn tách được đầy đủ các khung con thay vì trả về 1 khung cả trang
- [ ] #2 Trang hồi tưởng có rãnh đen đặc (black gutters) tách được các khung sáng bên trong
- [ ] #3 Tách được đường cắt chéo góc 45 độ, ảnh chụp nghiêng tới ±8 độ và hỗ trợ hướng đọc vertical mà không làm hỏng bộ test hiện có
- [ ] #4 Thời gian chạy detectPanelsFromLuminance trên ảnh mẫu 1200px giữ dưới 150ms và có đầy đủ unit test tổng hợp cho từng ca mới
<!-- AC:END -->
