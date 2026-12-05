---
id: DRAFT-6
title: '[Bible] Nghiệm thu hiển thị era và biến thể nhân vật cho mọi vai'
status: Draft
assignee: []
created_date: '2026-12-03T08:00:23Z'
updated_date: '2026-12-05T08:48:17Z'
labels:
  - bible
  - qa
dependencies: []
type: task
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nhãn era/biến thể đã có ở các vai nhưng chưa ai kiểm xem có rõ và nhất quán không. Note chung #22. Trước đây gắn nhầm TASK-8.10 (Producer Bible/Doanh thu/Cài đặt). Cần chốt các màn cần kiểm trước khi chuyển To Do.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có danh sách màn hiển thị era/biến thể theo từng vai
- [ ] #2 Mỗi màn có kết quả đạt/lỗi khi thử tay; lỗi tìm thấy được ghi thành task riêng
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 đối chiếu tài liệu: BR-15 và Q16 thay Era Versioning bằng biến thể tạo hình (`variant_label`/`stageName`); plan 02 BIB-16/17 đã bỏ UI era, plan 08 11h đổi hiển thị "Era" thành biến thể + tuổi. Nhưng FE 1e68668a (01/12) lại đặt tên "era" cho hàng biến thể ở E05 Bible của Editor (`?era=`), và Master Spec dòng 74 vẫn nói "các Era". Khi nghiệm thu cần kiểm cả thuật ngữ: mọi vai thấy cùng một tên (biến thể tạo hình) theo BR-15.

05/12 tái cấu trúc backlog: thuộc TASK-41 (thời kỳ nhân vật), gần TASK-41.6; không đổi cha được qua MCP. Xem docs/note/BACKLOG_RESTRUCTURE_2026-12-05.md.
<!-- SECTION:NOTES:END -->
