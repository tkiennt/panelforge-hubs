---
id: TASK-58.4
title: >-
  [UI chung] UXC-04. [FE] Chữ và skill pass cho tổng quan Producer, Editor,
  Publisher và màn nhân sự, lịch, cài đặt (đi cùng VHC-05)
status: To Do
assignee: []
created_date: '2026-12-08T04:50:10Z'
updated_date: '2026-12-10T08:06:40Z'
labels:
  - ui
  - copy
  - frontend
  - producer
dependencies:
  - TASK-58.2
  - TASK-58.3
references:
  - TASK-57.5
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
parent_task_id: TASK-58
priority: medium
type: enhancement
ordinal: 410000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The Producer, Editor and Publisher overviews, plus the studio members, schedule and settings screens, are the VHC-05 wave (TASK-57.5). They use the `production` (producer part), `publisher`, `members` and `workspace` namespaces, which together carry about 120 flagged strings. Do this in the same commit as VHC-05. It starts only after Kiên approves the VHC-04/UXC-03 pilot screenshots.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Every screen in the VHC-05 list passed the skill pass with before/after screenshots and a row in plan 21 §3.3
- [ ] #2 Titles, table headers, buttons and empty states follow ux-microcopy; actions use canonical label keys
- [ ] #3 copy:check shows no hard-rule hits in the touched namespaces
- [ ] #4 Text-based tests updated; i18n:check, typecheck, copy:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đợt 3 theo yêu cầu trực tiếp: chỉ Dashboard, Tổng quan Studio và Tổng quan Series của Producer, Editor và Publisher. Đưa hàng xử lý/rủi ro lên trước số liệu, nêu phạm vi KPI và kiểm đường dẫn. Rà riêng Admin/Reader trên Chromium 390 và 1440 px. Các màn quản lý còn lại và nghiệm thu VHC toàn bộ vẫn thuộc phạm vi task tổng.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đợt 3 — FE 72e032fb: ưu tiên việc cần xử lý và ghi phạm vi số liệu ở Dashboard, Tổng quan Studio và Tổng quan Series của Producer, Editor, Publisher. Chromium 390/1440: 26 lượt màn hình không tràn ngang. Dữ liệu mô phỏng một chương chờ phát hành kiểm tra CTA trên ba cấp, giữ workspaceId khi xoá lọc và thử lại sau 503.

Rà riêng: Admin nên đưa Cần xử lý lên trên cụm KPI (khoảng 1.450 px ở màn 390 px); Reader Thư viện, Ví và Series vừa viewport, CTA đọc chương đầu/mới nhất hiển thị trong màn đầu của mẫu chưa có lịch sử đọc. Giữ trạng thái task tổng để theo dõi các mục VHC còn lại.

Hồi quy Chromium đợt 3: Bible 2/2/2 ở ba cấp, Editor Studio và Series hiện Thử lại khi hàng duyệt trả 503 và phục hồi ở HTTP 200, Publisher mở Series từ danh mục và tải lại được. Typecheck, parity VI/EN, copy:check và 74 test Overview liên quan đã đạt.

Dashboard Admin triển khai riêng tại FE commit aee8da23. Đặt cảnh báo và Cần xử lý trước 5 KPI toàn hệ thống, thêm biểu đồ doanh thu đã duyệt theo nhóm ngày và hạn mức Studio theo dung lượng/token AI cạnh biểu đồ vận hành. Chromium 390/1440 dùng dữ liệu mẫu xác nhận hiển thị, tổng doanh thu, đổi hạn mức và thử lại. Các yêu cầu còn lại giữ theo task tổng.

Điều chỉnh Dashboard Admin theo phạm vi nền tảng: tổng doanh thu đã duyệt, doanh thu từng gói, mua thêm tài nguyên, tổng token khả dụng tính một lần mỗi kho và storage đã ghi nhận/tổng đã cấp. Tổng quan không gọi dữ liệu từng Studio. FE acefc178, BE 87100612. Chromium 390/1440 kiểm với dữ liệu mẫu và thử lại độc lập khi API kho lỗi.
<!-- SECTION:NOTES:END -->
