---
id: TASK-90.25
title: >-
  RDS-S1. Tách bộ màu hiện tại thành file bộ UI v2, có test hợp đồng và công tắc
  data-kit
status: Done
assignee: []
created_date: '2026-12-14T07:22:22Z'
updated_date: '2026-12-16T09:08:20Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies: []
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: task
ordinal: 549000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nền đồng bộ, không đổi giao diện. Giá trị của token ngữ nghĩa --studio-* (sáng và tối) đang nằm lẫn trong studio-tokens.css cùng cầu nối Tailwind, lớp vá palette tối và tiện ích focus. Tách riêng thành src/styles/themes/v2.css thì một bộ UI mới chỉ là thêm một file cùng tên token.

Ghi chú khi làm:
- data-theme đã dùng cho sáng/tối (app/colorMode.ts), nên chọn bộ UI bằng thuộc tính khác: data-kit. v2 là mặc định trên :root; bộ khác đặt dưới :root[data-kit='<tên>'] và :root[data-kit='<tên>'][data-theme='dark'].
- Giữ tên --studio-* làm tầng ngữ nghĩa (đã dùng khoảng 8.100 chỗ), không đổi tên. Tầng gốc là giá trị nằm trong file bộ.
- Đã thử ngày 2026-12-14 rồi trả lại theo lệnh Kiên; bản vá ở SEP490/_handoff/rds-s1-kit-v2.patch (contrast.test và test hợp đồng xanh, 22 test).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Giá trị --studio-* sáng và tối nằm trong src/styles/themes/v2.css, chuyển nguyên văn, không đổi giá trị nào
- [x] #2 Không file CSS nào ngoài styles/themes gán giá trị trực tiếp cho --studio-*; có test chặn
- [x] #3 Test hợp đồng: mọi file bộ khai báo đủ tên --studio-* của v2 ở sáng và tối, mọi var() trỏ tới token có thật
- [x] #4 contrast.test chạy trên mọi file bộ trong styles/themes
- [x] #5 Công tắc dev ?kit=<tên> đặt data-kit trên html, lưu localStorage; tắt ở bản build trừ khi bật biến môi trường
- [x] #6 Ảnh chụp vài màn trước và sau giống nhau ở sáng và tối; typecheck xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16 đối chiếu với code trungkien 8ccb0db7 (RDS-S6 AC#5): #1 src/styles/themes/v2.css; #2 không file CSS nào ngoài styles/themes gán --studio-*, chặn bởi kitContract.test.ts; #3 kitContract + legacyTokens.test.ts (đủ tên, var() trỏ token có thật); #4 tokens/contrast.test.ts chạy readKits() trên mọi bộ; #5 app/uiKit.ts (?kit=, localStorage pf.ui-kit, VITE_ENABLE_UI_KIT_SWITCH); #6 đạt theo quyết định nghiệm thu bằng test giá trị (Kiên 2026-12-16). Phát hiện: contrast.test đỏ 18 test ở bộ probe (RDS-S11 thêm probe.css cố ý khó đọc), cần loại probe khỏi contrast.test.

2026-12-16: contrast.test đỏ ở bộ probe đã sửa (FE eb3338f7): loại probe khỏi contrast.test, src/styles 31/31.
<!-- SECTION:NOTES:END -->
