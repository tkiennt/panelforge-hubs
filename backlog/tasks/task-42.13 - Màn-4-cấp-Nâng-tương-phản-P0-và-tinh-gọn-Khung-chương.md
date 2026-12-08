---
id: TASK-42.13
title: '[Màn 4 cấp] Nâng tương phản P0 và tinh gọn Khung chương'
status: Done
assignee:
  - codex
created_date: '2026-12-06T04:49:29Z'
updated_date: '2026-12-06T05:12:52Z'
labels: []
dependencies: []
references:
  - https://lucianlabs.dev/uxui-prompt/
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-42
priority: high
type: enhancement
ordinal: 358000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Người dùng cần đọc được nút chính, trạng thái và điều hướng trên hai theme và nhận ra bước có thể làm trong chương. Ảnh CTR-07 cho thấy hai thông báo về việc được giao cạnh một CTA soạn kịch bản hợp lệ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Các cặp màu P0 chính đạt ngưỡng WCAG AA trên bản chạy sáng và tối, có kiểm tra focus bằng bàn phím.
- [x] #2 Khung chương của Writer/Artist/Letterer làm rõ ngữ cảnh và hành động hiện tại, với tiến độ đầy đủ trong tab Tiến độ chương.
- [x] #3 Các đường dẫn, quyền và hành vi lịch sử hiện có tiếp tục hoạt động; có ảnh đối chiếu sáng và tối.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Chỉnh cặp màu nền/chữ của nút chính, chữ phụ và focus bằng token hiện có, bổ sung biến thể SegTabs tùy chọn cho Khung chương.
2. Đặt tiêu đề chương, pha/hạn và lịch sử trong một đầu khung. Thu gọn thông tin công đoạn trên các tab tác nghiệp, hiển thị stepper đầy đủ trong tab tiến độ. Làm rõ việc được giao và quyền soạn với Writer. Giữ URL, quyền và vỏ dùng chung tương thích với Producer/Editor.
3. Chạy test FE theo module, kiểm tra typecheck/i18n, render Vite bằng Chromium ở dark/light và kiểm tra focus, trạng thái chọn, ảnh desktop/mobile.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Khung chương Writer/Artist/Letterer dùng tiêu đề chương, tab gạch chân và công đoạn gọn. Tab Tiến độ chương chứa dải đầy đủ. Khung dùng chung giữ tùy chọn mặc định cho Producer/Editor. Breadcrumb sản xuất giữ bộ đổi studio trên màn hẹp, nhường chỗ cho nút ngôn ngữ và thông báo.

Chromium qua route đầy đủ của AppShell với API fixture, VI, 1440×900 và 390×844, theme sáng/tối. Nút chính 5,18:1 và 6,24:1. Hạn 5,48:1 và 5,88:1. Focus tab tối thiểu 5,18:1 và 7,73:1. Đã kiểm phím mũi tên, tab tiến độ, thoát Lịch sử bằng Escape, đích trình soạn mang đúng chương, và breadcrumb không đè nút header. Ảnh chụp dùng font dự phòng do môi trường chặn Google Fonts.

102 test đích và 54 test AppShell/FocusWorkspaceLayout đạt. Chạy lại 13 test Khung chương sau chỉnh bố cục đều đạt. Typecheck và i18n đạt. Module Assignment đạt 414/415; ca approveStageTask ở assignment.service.test.ts:193 mong axios.post chỉ có URL nhưng nhận thêm undefined. File service và test nằm ngoài thay đổi.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã nâng tương phản P0 và triển khai mẫu Khung chương theo Lucian #416, ghép ngữ cảnh chương với hành động hiện tại và đưa tiến độ đầy đủ vào tab riêng. Kiểm tra AppShell sáng/tối ở desktop và mobile bằng dữ liệu mẫu, có ảnh và số đo. Commit frontend cục bộ trên trungkien.
<!-- SECTION:FINAL_SUMMARY:END -->
