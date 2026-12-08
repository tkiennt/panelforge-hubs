---
id: TASK-57
title: '[UI chung] VHC. Tầng nền, phân cấp và tương phản dùng chung cho mọi màn FE'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-08T04:36:01Z'
updated_date: '2026-12-08T05:58:27Z'
labels:
  - frontend
  - ui
  - VHC
dependencies: []
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
  - docs/spec/DESIGN_RULES.md
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
  - docs/note/screenshots/vhc/mock-writer-series-overview.html
priority: high
type: enhancement
ordinal: 397000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên phản ánh nhiều màn FE chỉ là "trắng chữ đen": khối nằm liền nhau, không chia vùng, không có tầng nền hay màu nhấn, khó nhận ra việc chính (ảnh Tổng quan series của Writer: cùng một việc hiện 3 lần, "Tới lượt bạn" và nút "Mở trình soạn kịch bản" không nổi). Đo trên app local 2026-12-08: nền trang `#FAF8F5` so với thẻ trắng chỉ 1.06:1 (tối 1.07:1), viền thẻ 1.2:1; `Panel` (80 chỗ, mọi màn tổng quan) không có dải header `head-wash` như `CardHeader`; không có biến thể cho khối chỉ xem hay hàng "tới lượt bạn"; hành động chính là link gạch chân. Còn ba lỗi WCAG thật: viền ô nhập 1.51:1, chữ cam ngoài thẻ 4.32:1, `ink-faint` dùng làm chữ 2.52:1.

Cần sửa ở tầng token và primitive (`studio-tokens.css`, `src/shared/ui/`) để mọi màn hưởng theo, không vá từng màn. Ràng buộc: OCP cho primitive (ngoại lệ đổi mặc định `Panel` chờ Kiên chốt Q2), không đè `.pf-sidebar`/`--sb-*`, giữ `.pf-paper-light` sáng, dark mode không vỡ, không `slate/gray`, chữ ≥ 12px, icon Lucide, chuỗi vi/en, test hẹp. Hướng chi tiết và câu hỏi Q1–Q7 ở plan 20; chờ Kiên chốt trước khi giao sub-task.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Kiên đã chốt Q1–Q7 của plan 20 và quyết định được ghi vào plan
- [x] #2 Các sub-task VHC-01..VHC-08 đều Done
- [x] #3 Trên mọi màn trong AppShell, thẻ tách khỏi nền trang ở cả sáng và tối theo ngưỡng §3.3 của plan 20, có ảnh trước/sau
- [x] #4 Mọi cặp chữ/nền và viền điều khiển trong bảng §3.3 đạt WCAG AA ở cả hai theme, được kiểm bằng test tự động
- [x] #5 Theme sidebar paper/ink/ocean/plum và vùng trang truyện .pf-paper-light hiển thị như trước ở cả hai theme
- [x] #6 Plan 20 và DESIGN_RULES cập nhật trạng thái và changelog khi mỗi đợt xong
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Kiên chốt Q1–Q7 theo đề xuất (2026-12-08): nền trang #EFEAE0; đổi mặc định Panel; gộp việc lặp thành thẻ "Tới lượt bạn"; cam cho tới lượt bạn; chỉ hàng hạn gần nhất có nút primary; được sửa token theme sidebar paper nếu dính; thí điểm trước.
Thứ tự: 57.1 → 57.2 → 57.3 → 57.4 (một agent, làm trực tiếp trên panelforge-fe trungkien, chỉ commit file của mình vì working tree có thay đổi chưa commit của phiên khác). Dừng sau 57.4 chờ Kiên duyệt ảnh, rồi 57.5/57.6/57.7 song song, 57.8 cuối.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08: Kiên chốt Q1–Q7 theo cột Đề xuất của plan 20 §6 ("Thực hiện"). Bắt đầu 57.1–57.4.
<!-- SECTION:NOTES:END -->
