---
id: TASK-90.6
title: RDS-06. Gộp bộ UI riêng của Admin vào shared/ui, giữ nguyên hình
status: Done
assignee: []
created_date: '2026-12-14T07:12:36Z'
updated_date: '2026-12-16T08:43:46Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies:
  - TASK-90.25
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: chore
ordinal: 530000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Refactor, giữ nguyên giao diện (kéo lên giai đoạn B0 theo Kiên, 2026-12-14). Admin có bộ primitive và token riêng (AdminUi 406 dòng, DetailUi, ResourceUi, --color-admin-*). Mỗi bộ riêng là thêm một chỗ phải sửa khi đổi bản sắc. Gộp bây giờ thì lúc đổi giao diện, Admin đi cùng đường với các vai khác.

Cách giữ nguyên hình:
- Màu Admin thành một vùng token trong themes/v2.css (ví dụ .pf-admin gán lại --studio-* đúng bằng giá trị --color-admin-* hiện có, cả sáng và tối), thay cho họ --color-admin-*. Như vậy vẫn đúng hợp đồng của RDS-S1: chỉ file trong styles/themes được gán giá trị --studio-*.
- Chỗ primitive shared/ui khác hình AdminUi (bo góc, mật độ, kích thước) thì thêm prop tuỳ chọn có mặc định, không đổi hình mặc định của primitive (quy tắc OCP).
- Gộp hai hệ biểu đồ (Recharts và SVG tự vẽ) không nằm trong task này, vì khó giữ nguyên hình; chuyển sang RDS-19.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Màn Admin chỉ dùng primitive của shared/ui; xóa AdminUi, DetailUi, ResourceUi
- [x] #2 Không còn token --color-admin-*; màu Admin là vùng token trong themes/v2.css, test hợp đồng RDS-S1 vẫn xanh
- [x] #3 Primitive shared/ui chỉ thêm prop tuỳ chọn, hình mặc định của các màn khác không đổi
- [x] #4 Ảnh chụp các màn Admin trước và sau giống nhau ở sáng và tối, 1440px
- [x] #5 Test Admin và test shared/ui xanh; typecheck xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16 đối chiếu với code trungkien 8ccb0db7 (RDS-S6 AC#5): #1 không còn AdminUi, DetailUi, ResourceUi; #2 0 chỗ --color-admin-*, vùng .pf-admin trong v2.css, kitContract xanh; #3 shared/ui chỉ thêm prop tuỳ chọn (Card as, SummaryBand layout, BulletBar trackClassName); #4 đạt theo test giá trị .pf-admin (Kiên chốt 2026-12-16); #5 shared/ui xanh, Admin còn 3 test đỏ có sẵn (AIConfigurationView 409, EmailSettingsView, PaymentSettings) đã ghi ở RDS-S6, không do task này.
<!-- SECTION:NOTES:END -->
