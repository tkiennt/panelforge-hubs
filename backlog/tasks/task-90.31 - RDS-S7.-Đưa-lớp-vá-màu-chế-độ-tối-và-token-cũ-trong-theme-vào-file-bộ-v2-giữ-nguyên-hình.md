---
id: TASK-90.31
title: >-
  RDS-S7. Đưa lớp vá màu chế độ tối và token cũ trong @theme vào file bộ v2, giữ
  nguyên hình
status: In Progress
assignee: []
created_date: '2026-12-16T05:52:15Z'
updated_date: '2026-12-16T08:30:21Z'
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
- [x] #1 Giá trị màu gốc của lớp vá tối, các họ token cũ trong @theme và --ux-* chuyển vào themes/v2.css (sáng và tối); nơi cũ chỉ còn var()
- [x] #2 Test so giá trị tính ra (getComputedStyle hoặc parse CSS) trước và sau bằng nhau cho mọi token, cả sáng và tối
- [x] #3 Test hợp đồng bộ UI mở rộng: mọi token màu mà @theme xuất ra phải đến từ file bộ
- [x] #4 Họ token không còn ai dùng được liệt kê để gỡ ở RDS-21, chưa gỡ ở đây
- [ ] #5 Ảnh chụp gallery và vài màn mẫu trước/sau giống nhau, sáng và tối
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Capture the clean 631d9a50 light/dark values, including the paper palette reset. Replace color literals with equivalent kit references, keep Tailwind theme mode and patch selectors intact, add probe parity and snapshot tests, then compare the scoped checks against baseline.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: giao Codex qua Orca (dispatch ctx_f1b9b40351bb), worktree panelforge-agent-rds-s7, nhánh feature/rds-s7-fe từ trungkien 631d9a50, brief _scratch/.agy-runs/tasks/rds-s7.md. Bằng chứng giữ hình: test so giá trị tính ra với snapshot lấy từ 631d9a50.

2026-12-16 Claude review: Codex (Orca) commit 5618893f, merge trungkien 5635f6f1. 166 literal ở lớp vá tối và 103 literal trong @theme chuyển vào v2.css (token mới --studio-legacy-*, probe.css bổ sung cùng tên); 24 alias --ux-* vốn đã trỏ token; bỏ 27 fallback thừa trong --color-studio-*. Test legacyTokens.test.ts: không còn literal màu ngoài file bộ, mọi var() trỏ token có trong v2, giá trị tính ra sáng/tối bằng snapshot lấy từ 631d9a50 (__fixtures__/legacy-colors-before.json). tsc qua, vitest themes 9/9, vite build qua, ui:debt không vượt baseline. Họ token không còn ai dùng (gỡ ở RDS-21): tangerine, ai, status, body, muted, hairline, surface, charcoal, editorial, orb, shadow-manga, shadow-editorial, shadow-glow. Còn mở AC#5 (ảnh chụp trước/sau).

2026-12-16: AC#5 (ảnh trước/sau) chờ ảnh mốc RDS-S5 (TASK-90.29, Codex đang làm). Đợt này đã merge trước khi có ảnh mốc; cần Kiên chốt chấp nhận test so giá trị tính ra (legacyTokens.test.ts) làm bằng chứng hay chụp lại từ 631d9a50 để so.
<!-- SECTION:NOTES:END -->
