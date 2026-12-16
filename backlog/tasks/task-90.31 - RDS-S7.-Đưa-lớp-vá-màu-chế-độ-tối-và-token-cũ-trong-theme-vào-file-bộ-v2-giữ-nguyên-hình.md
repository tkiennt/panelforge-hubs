---
id: TASK-90.31
title: >-
  RDS-S7. Đưa lớp vá màu chế độ tối và token cũ trong @theme vào file bộ v2, giữ
  nguyên hình
status: To Do
assignee: []
created_date: '2026-12-16T05:52:15Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies:
  - TASK-90.30
parent_task_id: TASK-90
priority: high
type: chore
ordinal: 563000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ngoài --studio-*, màu còn nằm ở ba chỗ không đổi theo bộ UI: khoảng 50 luật vá palette cho chế độ tối trong styles/tokens/studio-tokens.css; các họ token cũ trong @theme của styles/index.css (landing, paper, ink, tangerine, orb, charcoal, kraft, hairline, canvas, surface, muted, status, ai, accent); và alias --ux-* trong lucian-tokens.css. Mục tiêu: mọi giá trị màu gốc nằm trong styles/themes/v2.css, các chỗ kia chỉ còn var() trỏ vào token, giá trị tính ra không đổi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Giá trị màu gốc của lớp vá tối, các họ token cũ trong @theme và --ux-* chuyển vào themes/v2.css (sáng và tối); nơi cũ chỉ còn var()
- [ ] #2 Test so giá trị tính ra (getComputedStyle hoặc parse CSS) trước và sau bằng nhau cho mọi token, cả sáng và tối
- [ ] #3 Test hợp đồng bộ UI mở rộng: mọi token màu mà @theme xuất ra phải đến từ file bộ
- [ ] #4 Họ token không còn ai dùng được liệt kê để gỡ ở RDS-21, chưa gỡ ở đây
- [ ] #5 Ảnh chụp gallery và vài màn mẫu trước/sau giống nhau, sáng và tối
<!-- AC:END -->
