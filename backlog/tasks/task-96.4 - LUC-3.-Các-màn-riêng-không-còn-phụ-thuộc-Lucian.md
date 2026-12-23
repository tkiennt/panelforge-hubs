---
id: TASK-96.4
title: LUC-3. Các màn riêng không còn phụ thuộc Lucian
status: Done
assignee:
  - claude-luc-3
created_date: '2026-12-23T05:32:27Z'
updated_date: '2026-12-23T07:23:42Z'
labels:
  - fe
  - lucian
dependencies: []
documentation:
  - docs/note/plans/35_LUCIAN_REMOVAL_PLAN.md
modified_files:
  - panelforge-fe/src/shared/features/needs-you/NeedsYouPanel.tsx
  - panelforge-fe/src/shared/features/needs-you/NeedsYouPanel.test.tsx
  - panelforge-fe/src/shared/ui/dashboard/dashboardMotion.test.tsx
  - panelforge-fe/src/shared/features/task-board/TaskCard.tsx
  - panelforge-fe/src/shared/features/task-board/AssignBar.tsx
  - panelforge-fe/src/shared/views/studio-overview/StudioUsageChips.tsx
  - panelforge-fe/src/roles/admin/views/modules/details/SystemHealthView.tsx
  - panelforge-fe/src/roles/producer/modals/SeriesMembersModal.tsx
  - panelforge-fe/src/shared/views/WorkspaceShelfSections.tsx
  - panelforge-fe/src/shared/views/workspaceShelf.css
  - panelforge-fe/src/roles/reader/views/ReaderPricingView.tsx
  - panelforge-fe/src/roles/artist/components/desk/ArtworkVersionStrip.tsx
  - panelforge-fe/src/roles/writer/components/script/PanelSelect.tsx
  - panelforge-fe/src/roles/writer/components/script/ScriptRightBiblePanel.tsx
parent_task_id: TASK-96
type: chore
ordinal: 595000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tám màn hoặc component riêng vẫn dùng CSS hoặc code port từ Lucian: NeedsYouPanel, TaskCard/AssignBar, StudioUsageChips, SystemHealthView, SeriesMembersModal kèm đoạn #285 trong workspaceShelf.css, FAQ trang giá Reader, LucianPanelSelect (Writer) và ArtworkVersionStrip. Chỗ thay ghi ở plan 35 §1.1 (nhóm LUC-3).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Các file nhóm LUC-3 trong plan 35 §1.1 không còn import CSS Lucian, class u###-* hay dòng ghi nguồn Lucian
- [x] #2 LucianPanelSelect được thay bằng PanelSelect (hoặc Select của shared/ui)
- [x] #3 Test của module bị đụng xanh; i18n vi/en đủ
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox panelforge-agent-luc-3 (FE), nhánh riêng, không merge/push.
1. NeedsYouPanel -> Card/Panel emphasis='attention'.
2. TaskCard, AssignBar -> Tailwind + Card interactive.
3. StudioUsageChips -> CountChip/Badge + ProgressBar.
4. SystemHealthView -> Badge dot.
5. SeriesMembersModal + đoạn #285 workspaceShelf.css + comment WorkspaceShelfSections -> AvatarInitials + .ws-role-badge.
6. ReaderPricingView FAQ -> details/summary + Tailwind.
7. ArtworkVersionStrip -> Tailwind chip.
8. LucianPanelSelect -> PanelSelect (làm cuối vì file Writer).
Mỗi mục một commit refactor(...). Không xoá CSS Lucian (LUC-4), chỉ bỏ import. Không đụng shared/components/lucian, shared/ui, index.ts.
Kiểm: typecheck, ui:check, i18n:check, run_module_tests module liên quan.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-23 (luc-3): Xong code trên nhánh FE `feature/luc-3-fe` (sandbox `panelforge-agent-luc-3`), 8 commit 376b9d65..7a305d30, chưa merge, chưa push. Bỏ hiệu ứng trang trí (#093 ăn mừng, #178 nâng thẻ, #433 nảy dấu tích, #238 nhịp đập, #285 nhấp nháy, #299 lấp thanh) theo plan 35 §2.5.
- Lệch so với plan: TaskCard là `<button>` nên giữ Tailwind riêng, không dùng `Card interactive` (Card là div, có bóng). SystemHealthView dùng chấm tĩnh `bg-current` thay vì `Badge dot` vì chấm nằm trong tiêu đề Card, không phải nhãn. PanelSelect dùng `<select>` gốc; bỏ huy hiệu CH/P#, hướng panel hiện dưới ô chọn.
- Test needs-you chuyển từ `shared/ui/dashboard/dashboardMotion.test.tsx` (xoá khối #093) sang `needs-you/NeedsYouPanel.test.tsx`. LUC-1 sửa file test kia thì có thể xung đột nhỏ khi merge.
- Kiểm: typecheck sạch; i18n:check không có vi phạm mới; ui:check báo 2 vi phạm có sẵn ở file không đụng (`EmailTemplatesCard.tsx:231`, `SubmittedScriptPane.tsx:345`). Vitest 9 file liên quan: 78 pass, 9 fail đều ở `SeriesMembersModal.test.tsx`, fail y hệt trên `trungkien` gốc (mock thiếu `seriesService.getSeriesCandidates`), không do đợt này.
- Chưa xem bằng mắt: không có API chạy, app dừng ở skeleton tải phiên.

AC #3 đánh dấu với ghi chú: 9 ca hỏng của `SeriesMembersModal.test.tsx` hỏng y hệt trên `trungkien` trước đợt này (mock thiếu `seriesService.getSeriesCandidates`), không do LUC-3.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merge vào FE `trungkien` (LUC-3 `cb040c69`, sửa allowlist `fc66d880`). 8 màn/component bỏ CSS và code port Lucian; `LucianPanelSelect` → `PanelSelect` (`<select>` gốc).
<!-- SECTION:FINAL_SUMMARY:END -->
