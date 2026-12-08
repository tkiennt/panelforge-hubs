---
id: TASK-60
title: '[UI chung] BDG. Bớt badge thừa trên giao diện FE, giảm cảm giác AI-slop'
status: To Do
assignee: []
created_date: '2026-12-08T05:18:18Z'
labels:
  - ui
  - frontend
  - antislop
dependencies: []
documentation:
  - docs/note/plans/23_UI_BADGE_DIET_PLAN.md
  - docs/note/plans/22_UI_SLOP_AUDIT_PLAN.md
  - docs/spec/DESIGN_RULES.md
priority: medium
type: enhancement
ordinal: 418000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan 23 (BDG). Quét 394 chỗ badge trong FE (Badge 185, viên tự viết 184, CountChip 16, StatusBadge 9). Khoảng 108 chỗ (27%) nên bỏ hoặc đổi thành chữ thường: trạng thái bình thường (B1), mã/phiên bản/ngày (B2), câu trong badge (B3), "Chỉ xem"/vai trò lặp (B4), ký hiệu/HOA/tiếng Anh cứng (B5). 184 viên tự viết đổi sang primitive (B6), 21 cụm dày gỡ theo luật 1 trạng thái + 1 số đếm (B7). Đợt BDG-01..07 ở plan 23 §4. Chưa code; Q1–Q6 (§6) chờ Kiên chốt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Q1–Q6 của plan 23 đã chốt; quy tắc badge ghi vào DESIGN_RULES và ux-microcopy §4
- [ ] #2 FE có scripts/check-badges.mjs với baseline và --prune; luật cứng chặn ký hiệu, chữ HOA, viên tự viết mới
- [ ] #3 Các chỗ B1–B5 đã bỏ hoặc đổi thành chữ phụ, mỗi chỗ được xem trên màn thật
- [ ] #4 Không còn viên thuốc tự viết ngoài baseline; trạng thái dùng StatusBadge, số đếm dùng CountChip
- [ ] #5 Test đích của các file đã sửa xanh; số trước/sau ghi vào plan 23 §2.1
<!-- AC:END -->
