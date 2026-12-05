---
id: TASK-14.8
title: >-
  [SFX] SFXT-I2. [FE] Ô nhập SFX ở bàn chữ, bàn dịch và màn quản lý kho của
  Admin
status: In Progress
assignee: []
created_date: '2026-12-03T04:15:53Z'
updated_date: '2026-12-05T09:02:39Z'
labels:
  - sfx
  - fe
  - letterer
  - translation
  - admin
dependencies:
  - TASK-14.11
  - TASK-14.4
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: feature
ordinal: 162000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sau khi có component SfxInput (TASK-14.11) và kho SFX ở BE (TASK-14.4), Letterer, người dịch và Admin cần dùng cùng một ô nhập để chọn chữ từ kho, chọn font và chỉnh cỡ. Letterer đặt SFX từ dòng kịch bản phải nhận font và bậc cỡ Writer đã chọn, không phải chỉnh lại từ đầu. Plan 14_SFX_TOOL_PLAN.md §3.0 (bậc cỡ quy ra px), §3.3 mục 1, 2, 2b, 3.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Bảng Thuộc tính của Letterer có SfxInput: đổi chữ, chọn font, cỡ bậc S/M/L/XL và cỡ px 14..160, áp mục kho
- [ ] #2 Đặt SFX từ dòng kịch bản dùng kiểu biến thể kho rồi ghi đè font và bậc cỡ của Writer, bậc quy ra px theo khổ trang và kẹp 14..160
- [x] #3 Áp font hoặc kiểu cho mọi SFX của trang/chương, mỗi element một version, gặp 409 thì dừng và báo số đã áp
- [x] #4 Ô dịch SFX dùng SfxInput, font lọc theo hệ chữ ngôn ngữ đích; khối Từ kho SFX hiện biến thể ngôn ngữ đích và chỉ ghi bóng dịch khi bấm Dùng
- [x] #5 Màn Admin liệt kê, soạn, lưu trữ mục kho và biến thể (chữ, phiên âm, nghĩa, font, bậc cỡ)
- [ ] #6 Vitest cho quy bậc ra px, áp hàng loạt dừng ở 409, khối Từ kho; chuỗi mới có đủ vi và en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-03 (branch feature/task-14-4-fe, commit eb0c8134): SfxInput (src/shared/features/lettering/SfxInput.tsx) gắn vào khối SFX của LettererPropertyPanel: gợi ý kho ≤8, chọn font xem trước bằng chính font, cỡ S/M/L/XL theo chiều cao trang, Ctrl+[ / Ctrl+]. Typecheck xanh, chưa chạy test/i18n:check. Còn: ô dịch SFX + khối 'Từ kho SFX', màn Admin quản lý kho, 'Áp cho mọi SFX'. Cùng nhánh: aa37cd75 bàn dịch vẽ bóng thật + xoay + kéo đuôi + 4 góc.

2026-12-03 (feature/task-14-4-fe, ff2bdb42 + 8be4454e, CHƯA merge vào trungkien vì main checkout có thay đổi chưa commit của phiên khác ở src/app/AppShell.tsx): ô dịch SFX có khối 'Từ kho SFX' (tra SFX gốc, hiện cách viết ngôn ngữ đích kèm font/bậc cỡ, chỉ ghi khi bấm Dùng), chọn font SFX lọc theo hệ chữ ngôn ngữ đích, bậc S/M/L/XL; chữ+font+cỡ lưu một lần, một bước undo. Màn Admin /admin?tab=sfx-library: tìm, lọc nhóm, hiện lưu trữ, thêm/sửa mục và cách viết, lưu trữ/mở lại, báo 409. Typecheck xanh; chưa chạy test/i18n:check. Còn: #2 đặt SFX từ dòng kịch bản theo font/bậc của Writer (cần TASK-14.11), #3 áp hàng loạt, #6 Vitest.

2026-12-03 (feature/task-14-4-fe d0e0537f): bảng Thuộc tính SFX có 'Áp font cho mọi SFX' và 'Áp cả kiểu' cho cả trang; mỗi bóng lưu theo version riêng, gặp 409/lỗi thì dừng, tải lại trang và báo số đã áp. Phạm vi chương chưa làm.
<!-- SECTION:NOTES:END -->
