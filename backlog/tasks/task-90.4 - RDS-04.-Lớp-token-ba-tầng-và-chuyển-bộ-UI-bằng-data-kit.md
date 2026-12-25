---
id: TASK-90.4
title: RDS-04. Lớp token ba tầng và chuyển bộ UI bằng data-kit
status: To Do
assignee: []
created_date: '2026-12-14T07:11:59Z'
updated_date: '2026-12-25T07:43:25Z'
labels:
  - v3
  - RDS
  - fe
  - hold
milestone: m-0
dependencies:
  - TASK-90.25
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: feature
ordinal: 528000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
FE đang có ba lớp token chồng nhau (--color-* trong @theme, --studio-*, --ux-*), token Admin riêng, ~166 dòng vá palette cho dark mode và 4 theme sidebar riêng. Muốn đổi bộ UI mà không sửa màn thì cần đúng một lớp token ba tầng (gốc, ngữ nghĩa, component) và chuyển bộ bằng thuộc tính data-theme, giữ song song bộ v2 trong lúc chuyển. Thiết kế ở plan 33 §2A.1, §2A.2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mỗi bộ UI là một file trong styles/themes, có bộ v2 ánh xạ token cũ và bộ v3 sáng, tối
- [ ] #2 @theme chỉ xuất tầng ngữ nghĩa cho Tailwind
- [ ] #3 Đổi data-kit trên html đổi toàn bộ giao diện mà không build lại; có công tắc dev (data-theme vẫn dành cho sáng/tối)
- [ ] #4 Font giao diện tách khỏi font lettering; trang truyện vẫn nền trắng
- [ ] #5 Dark mode là một bộ trỏ của cùng tầng ngữ nghĩa, không còn lớp vá palette
- [ ] #6 contrast.test kiểm mọi cặp chữ/nền trên mọi bộ và xanh
- [ ] #7 App vẫn chạy đúng ở bộ v2 sau khi đổi
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25 (đọc mã): phần lớn đã có. Bộ v2 và v3 sáng, tối nằm trong src/styles/themes; app/uiKit.ts chuyển bằng data-kit; contrast.test chạy trên cả hai bộ. Còn làm: luật vá màu tối trong studio-tokens.css (48 dòng có bộ chọn data-theme dark), kiểm @theme chỉ trỏ tới token. Chưa chạy test nên chưa tick tiêu chí.
<!-- SECTION:NOTES:END -->
