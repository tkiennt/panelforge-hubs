---
id: TASK-96.2
title: LUC-1. Primitive dùng chung không còn phụ thuộc Lucian
status: Done
assignee:
  - claude-luc-1
created_date: '2026-12-23T05:31:24Z'
updated_date: '2026-12-23T07:23:34Z'
labels:
  - fe
  - lucian
dependencies: []
documentation:
  - docs/note/plans/35_LUCIAN_REMOVAL_PLAN.md
  - docs/note/plans/FEEDBACK_UI_AUDIT.md
parent_task_id: TASK-96
type: chore
ordinal: 593000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Alert (157 nơi dùng), ConfirmDialog, SegTabs, Skeleton, các thanh tiến độ và empty/error state của dashboard đang lấy style từ CSS Lucian. Khi chúng còn phụ thuộc Lucian, các đợt sau không xoá được token --ux-*. Danh sách và chỗ thay ở plan 35 §1.1 (nhóm LUC-1). Đã chốt: LQ-1 bỏ hiệu ứng lăn số, LQ-3 skeleton dùng animate-pulse.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Các primitive nhóm LUC-1 không còn import CSS Lucian hay dùng class u###-*/pf-delete-*
- [x] #2 LucianInlineAlert, TypeToConfirmModal, DashboardEmptyState đã bị xoá; nơi gọi chuyển sang Alert / ConfirmDialog variant type-to-confirm / EmptyState
- [x] #3 Props và data-testid của primitive giữ nguyên; test của các primitive và module bị đụng xanh
- [x] #4 Giao diện phẳng: không bóng, không blur, viền 1px, token studio-*
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox FE feature/luc-1-fe (panelforge-agent-luc-1). 1) Alert, ConfirmDialog viết lại bằng Tailwind + token. 2) Xoá shared/components/lucian + AppShellRail; nơi gọi sang Alert / ConfirmDialog type-to-confirm. 3) Dashboard: SkeletonBone = Skeleton, bỏ u439-in ở KpiCard/Panel, Odometer tĩnh, bỏ animation #472/#163/#095, SegTabs dùng --studio-ease-standard, SegTabPanel không trượt, DashboardErrorState = Alert danger + Thử lại, DashboardEmptyState → EmptyState. 4) typecheck, ui:check, i18n:check, test shared/ui và module bị đụng; xem gallery dev sáng/tối.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Code xong trên FE `feature/luc-1-fe` @ f85a1f41 (46a1004d Alert/ConfirmDialog, c3348ba8 xoá thư mục lucian, a9d6e409 dashboard, f85a1f41 prettier). Chưa merge (checkout chính còn thay đổi chưa commit). Typecheck, i18n:check sạch; ui:check chỉ còn 2 vi phạm có sẵn ở EmailTemplatesCard.tsx:231 và SubmittedScriptPane.tsx:345. Test shared/ui 76/76; producer/writer/admin/workspace 432/434, 2 ca era ScriptEditorView quá 5 s khi chạy chung, chạy riêng qua. Gallery dev đã xem sáng/tối. Chưa xem Tổng quan Studio/Series/Admin/hộp xoá chương trên dữ liệu thật (không có API). Không sửa shared/ui/index.ts. dashboardMotion.test.tsx cũng bị LUC-3 sửa, có thể conflict nhỏ khi gộp.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merge vào FE `trungkien` (LUC-1 `bbf01988`). Alert, ConfirmDialog, SegTabs, Skeleton, thanh tiến độ, DashboardErrorState viết lại bằng Tailwind + token studio-*; xoá `shared/components/lucian/`, `AppShellRail`, `DashboardEmptyState`. Còn xem các màn thật bằng mắt: theo dõi ở TASK-96.5 AC #4.
<!-- SECTION:FINAL_SUMMARY:END -->
