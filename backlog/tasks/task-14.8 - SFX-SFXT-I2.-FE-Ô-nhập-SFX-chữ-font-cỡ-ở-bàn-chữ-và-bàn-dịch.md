---
id: TASK-14.8
title: '[SFX] SFXT-I2. [FE] Ô nhập SFX (chữ, font, cỡ) ở bàn chữ và bàn dịch'
status: Done
assignee: []
created_date: '2026-12-03T04:15:53Z'
updated_date: '2026-12-06T06:24:17Z'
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
Sau khi gỡ kho SFX hệ thống (Q-T17, 9511f57a, f98fad95), dùng component SfxInput (ô chữ thuần, chọn font lọc theo hệ chữ, cỡ S/M/L/XL) ở bảng Thuộc tính Letterer và ô dịch SFX. Bỏ màn Admin quản lý kho và khối Từ kho SFX.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Bảng Thuộc tính của Letterer có SfxInput: đổi chữ, chọn font, cỡ bậc S/M/L/XL và cỡ px 14..160
- [x] #2 Đặt SFX từ dòng kịch bản nhận font và bậc cỡ gợi ý của dòng kịch bản (nếu có), quy bậc ra px theo khổ trang và kẹp 14..160
- [x] #3 Áp font hoặc kiểu cho mọi SFX của trang/chương, mỗi element một version, gặp 409 thì dừng và báo số đã áp
- [x] #4 Ô dịch SFX dùng SfxInput, font lọc theo hệ chữ ngôn ngữ đích
- [x] #5 Vitest cho quy bậc ra px, áp hàng loạt dừng ở 409; chuỗi mới có đủ vi và en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-03 (branch feature/task-14-4-fe, commit eb0c8134): SfxInput (src/shared/features/lettering/SfxInput.tsx) gắn vào khối SFX của LettererPropertyPanel: gợi ý kho ≤8, chọn font xem trước bằng chính font, cỡ S/M/L/XL theo chiều cao trang, Ctrl+[ / Ctrl+]. Typecheck xanh, chưa chạy test/i18n:check. Còn: ô dịch SFX + khối 'Từ kho SFX', màn Admin quản lý kho, 'Áp cho mọi SFX'. Cùng nhánh: aa37cd75 bàn dịch vẽ bóng thật + xoay + kéo đuôi + 4 góc.

2026-12-03 (feature/task-14-4-fe, ff2bdb42 + 8be4454e, CHƯA merge vào trungkien vì main checkout có thay đổi chưa commit của phiên khác ở src/app/AppShell.tsx): ô dịch SFX có khối 'Từ kho SFX' (tra SFX gốc, hiện cách viết ngôn ngữ đích kèm font/bậc cỡ, chỉ ghi khi bấm Dùng), chọn font SFX lọc theo hệ chữ ngôn ngữ đích, bậc S/M/L/XL; chữ+font+cỡ lưu một lần, một bước undo. Màn Admin /admin?tab=sfx-library: tìm, lọc nhóm, hiện lưu trữ, thêm/sửa mục và cách viết, lưu trữ/mở lại, báo 409. Typecheck xanh; chưa chạy test/i18n:check. Còn: #2 đặt SFX từ dòng kịch bản theo font/bậc của Writer (cần TASK-14.11), #3 áp hàng loạt, #6 Vitest.

2026-12-03 (feature/task-14-4-fe d0e0537f): bảng Thuộc tính SFX có 'Áp font cho mọi SFX' và 'Áp cả kiểu' cho cả trang; mỗi bóng lưu theo version riêng, gặp 409/lỗi thì dừng, tải lại trang và báo số đã áp. Phạm vi chương chưa làm.

2026-12-06: Thu hẹp AC theo Q-T17, bỏ màn Admin kho SFX và khối Từ kho SFX.

2026-12-06 (thread SFX): AC #2 đã có ở FE 187a2e04 (useLetteringBalloons.addElement: SFX từ dòng kịch bản nhận ScriptLine.sfx font/bậc cỡ, quy ra px theo chiều cao trang bằng sfxSizeToPx, kẹp 14..160). AC #5: FE 43ab3637 thêm src/shared/features/lettering/sfxStyleBulk.test.ts (quy bậc S/M/L/XL ra px và kẹp, gợi ý font/cỡ khi đặt SFX từ dòng, applySfxStyleToPage gửi version riêng từng bóng và dừng ở 409 báo số đã áp). i18n:check 100%.
<!-- SECTION:NOTES:END -->
