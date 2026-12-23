---
id: TASK-96.1
title: LUC-0. Xoá phần Lucian không còn chạy
status: Done
assignee:
  - claude-luc-0
created_date: '2026-12-23T05:31:06Z'
updated_date: '2026-12-23T07:23:31Z'
labels:
  - fe
  - lucian
dependencies: []
documentation:
  - docs/note/plans/35_LUCIAN_REMOVAL_PLAN.md
modified_files:
  - panelforge-fe/src/styles/modules/lucian/
  - panelforge-fe/src/roles/artist/components/
  - panelforge-fe/scripts/ui-allowlist.json
  - panelforge-fe/scripts/ui-debt-baseline.json
  - panelforge-fe/src/styles/themes/__fixtures__/css-colors-before.json
parent_task_id: TASK-96
type: chore
ordinal: 592000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khoảng 1.560 dòng CSS Lucian và vài component không được nạp hay import ở đâu, nhưng agent vẫn đọc chúng như luật đang áp dụng. Danh sách nằm ở plan 35 §1.2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mọi file ở plan 35 §1.2 đã bị xoá hoặc được ghi lý do giữ lại (riêng lucian-444 phải kiểm tra AiChapterSteps trước)
- [x] #2 Không màn nào đổi giao diện; typecheck và ui:check sạch
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Worktree luc-0 (frontend) tách từ trungkien.
2. Grep lại từng file trong §1.2 phần của LUC-0 (index.css, lucian-036/088/091/104/117/122/250, lucian-011 + ArtistAuxiliaryRadialMenu, InkStageWorkspaceBar, PencilStageWorkspaceBar, test riêng nếu có) để xác nhận 0 nơi import.
3. lucian-444: tìm AiChapterSteps; nếu thiếu style vì file không được import thì giữ và ghi notes, không thì xoá.
4. Không đụng shared/components/lucian/, AppShellRail.tsx, lucian-040.css (LUC-1).
5. typecheck + ui:check; commit chore(ui): remove unused lucian css and components trên nhánh sandbox, không merge, không push.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-23 LUC-0 xong trên nhánh FE `feature/luc-0-fe` (worktree `panelforge-agent-luc-0/panelforge-fe`), commit `9c7de4d2`. Chưa merge, chưa push.

Đã xoá (15 file): `styles/modules/lucian/index.css`, `lucian-011`, `-036`, `-088`, `-091`, `-104`, `-117`, `-122`, `-250`, `-444-ai-steps` (.css); `roles/artist/components/ArtistAuxiliaryRadialMenu.tsx`, `InkStageWorkspaceBar.tsx` + test, `PencilStageWorkspaceBar.tsx` + test. Gỡ mục tương ứng trong `scripts/ui-allowlist.json`, `scripts/ui-debt-baseline.json` và `styles/themes/__fixtures__/css-colors-before.json` (test `featureCssTokens` đọc từng file trong fixture, để lại sẽ lỗi ENOENT).

#444: không có component `AiChapterSteps` nào trong `src`, không file nào dùng class `u444a-*`, nên xoá. DESIGN_RULES §3.4 đang nhắc tên không tồn tại; LUC-5 sửa đoạn đó.

Không đụng `lucian-040.css`, `CollapsibleNavRail`, `AppShellRail.tsx` (thuộc LUC-1).

Kiểm tra: typecheck sạch; `featureCssTokens.test.ts` pass; ui:check báo 2 vi phạm luật cứng có sẵn trên base `trungkien` (`EmailTemplatesCard.tsx:231` text-[11px], `SubmittedScriptPane.tsx:345` div onClick), commit `7a812356d`, không do đợt này.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merge vào FE `trungkien` (LUC-0 `655ac9fd`). Xoá 15 file Lucian chết theo plan 35 §1.2, kể cả #444 (`AiChapterSteps` không tồn tại). Không màn nào đổi giao diện.
<!-- SECTION:FINAL_SUMMARY:END -->
