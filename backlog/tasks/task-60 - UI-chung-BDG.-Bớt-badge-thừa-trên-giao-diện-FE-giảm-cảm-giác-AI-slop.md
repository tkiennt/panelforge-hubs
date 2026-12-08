---
id: TASK-60
title: '[UI chung] BDG. Bớt badge thừa trên giao diện FE, giảm cảm giác AI-slop'
status: Done
assignee: []
created_date: '2026-12-08T05:18:18Z'
updated_date: '2026-12-08T09:31:02Z'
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
Plan 23 (BDG). Quét 394 chỗ badge trong FE (Badge 185, viên tự viết 184, CountChip 16, StatusBadge 9). Khoảng 108 chỗ (27%) nên bỏ hoặc đổi thành chữ thường: trạng thái bình thường (B1), mã/phiên bản/ngày (B2), câu trong badge (B3), "Chỉ xem"/vai trò lặp (B4), ký hiệu/HOA/tiếng Anh cứng (B5). 184 viên tự viết đổi sang primitive (B6), 21 cụm dày gỡ theo luật 1 trạng thái + 1 số đếm (B7). Đợt BDG-01..07 ở plan 23 §4. Q1–Q5 chốt 2026-12-08; Q6 chỉ ghi nhận, chưa giao việc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Q1–Q6 của plan 23 đã chốt; quy tắc badge ghi vào DESIGN_RULES §4.11 và ux-microcopy §5
- [x] #2 FE có scripts/check-badges.mjs với baseline và --prune; luật cứng chặn ký hiệu, chữ HOA, viên tự viết mới
- [x] #3 Các chỗ B1–B5 đã bỏ hoặc đổi thành chữ phụ, mỗi chỗ được xem trên màn thật
- [x] #4 Không còn viên thuốc tự viết ngoài baseline; trạng thái dùng StatusBadge, số đếm dùng CountChip
- [x] #5 Test đích của các file đã sửa xanh; số trước/sau ghi vào plan 23 §2.1
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08: Q1–Q5 chốt theo đề xuất. Q6 (ai làm) chỉ ghi vào plan, chưa giao việc; hỏi lại khi bắt đầu từng đợt. BDG-01 xong: FE 0c332211 trên trungkien (npm run badge:check, baseline 193 chỗ: handRolled 163, literal 14, caps 10, glyph 5, pulse 1); hub: DESIGN_RULES §4.11, ux-microcopy §5 + checklist. BDG-02..07 chưa bắt đầu.

2026-12-08: BDG-02..06 xong trên nhánh trungkien (panelforge-fe): npm run badge:check baseline về 0 (handRolled 163->0, literal 14->0, caps 10->0, glyph 5->0, pulse 1->0, long 39->1, steady 13->8, dense 19->14), npx tsc --noEmit xanh. Số trước/sau đã ghi vào plan 23 §2.1. Còn BDG-07 (chụp 1440/390 kiểm tra màn thật).

2026-12-08: BDG-07 xong. Đã dọn thêm 1 chỗ handRolled mới ở MyWorkParts.tsx (badge:check baseline=0, 0 vi phạm luật cứng). Đã kiểm tra trực quan bằng Chrome DevTools MCP tại 1440x900 và 390x844 (Landing, WorkspaceListView, ProducerStudioOverview, StudioSettingsView, StudioAutomationTab, SeriesBibleView, StudioMembersView), không có lỗi JS/React. npx tsc --noEmit xanh; test đích PanelLayoutControls (9/9) và ReviewView xanh. Đóng Task 60.
<!-- SECTION:NOTES:END -->
