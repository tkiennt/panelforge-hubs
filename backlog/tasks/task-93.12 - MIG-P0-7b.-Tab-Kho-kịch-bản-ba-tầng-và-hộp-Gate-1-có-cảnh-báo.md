---
id: TASK-93.12
title: MIG-P0-7b. Tab Kho kịch bản ba tầng và hộp Gate 1 có cảnh báo
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-16T08:09:17Z'
updated_date: '2026-12-16T17:53:00Z'
labels:
  - v3
  - MIG
  - P0
  - fe
  - producer
  - writer
  - editor
milestone: m-0
dependencies:
  - TASK-93.11
  - TASK-93.2
  - TASK-93.10
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 580000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Producer chọn chương đưa vào sản xuất từ Kho kịch bản (spec V3 §5.3, MK-1..3, V-Q1) thay cho danh sách chương hiện tại; hộp Gate 1 hiện tại chưa có các cảnh báo mới của §5.4. Tab Kho là một trong 3 tab của thanh tiêu đề Series (MIG-P0-1b). Gồm plan 32 STY-14, plan 33 RDS-V10, RDS-V11.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tab Kho kịch bản chia Sẵn sàng, Chờ Bible, Cần Writer, mỗi chương ghi lý do theo MK-2
- [x] #2 Nút theo vai đúng V-Q1; Writer thấy khối Kịch bản ngoài kho; ô N chỉ Producer sửa (MK-3)
- [x] #3 Nút Góp ý kịch bản mở màn đọc bản gửi chung (MIG-P0-6b)
- [x] #4 Hộp Gate 1 có ô lý do khi lệch thứ tự, số góp ý mở, cảnh báo PG-4 và Ê-kíp; thiếu lý do thì nút xác nhận khoá
- [x] #5 390px không tràn ngang; test component xanh; chuỗi song ngữ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17 FE merged trungkien c34c8f7e (8fec3ae6 gate 1 reason + warnings, 70920b71 script pool tab). Claude subagent (Codex out of credits). New shared/features/script-pool/ScriptPoolView.tsx (+chapterList.ts, tests), services/scriptPool.service.ts, endpoints SCRIPT_POOL, StartProductionModal reason/crew/PG-4 warnings, routes.tsx script-pool tab renders ScriptPoolView (placeholder lazy import removed). Role buttons: Producer 'Bắt đầu sản xuất' (enabled only in Ready); Editor 'Góp ý kịch bản' → /workspaces/{ws}/series/{s}/production?chapter={id}&tab=script; Writer 'Viết kịch bản' + 'Rút về bản thảo', outsidePool block. Reminder days editable by Producer only. Reasons rendered from i18n by code, never server strings. Gate 1 loads the pool row; if that fails, a 400 VALIDATION_FAILED still opens the reason field. Checks on trungkien: tsc clean, i18n:check + ui:debt green, 4 files / 53 tests green. 390px checked by layout reading only (flex-wrap, min-w-0), browser check in E2E TASK-93.13.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Series script pool tab with Ready / WaitingBible / NeedsWriter tiers and per-code reasons, role buttons per V-Q1, Writer's outside-pool block and Producer-only reminder days; Gate 1 dialog now asks for a reason when out of order (confirm locked until filled) and shows crew and page-count warnings. Merged FE trungkien c34c8f7e; 53 targeted tests green.
<!-- SECTION:FINAL_SUMMARY:END -->
