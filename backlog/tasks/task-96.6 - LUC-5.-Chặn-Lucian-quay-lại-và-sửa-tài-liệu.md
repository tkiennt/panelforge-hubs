---
id: TASK-96.6
title: LUC-5. Chặn Lucian quay lại và sửa tài liệu
status: Done
assignee:
  - '@claude'
created_date: '2026-12-23T05:32:44Z'
updated_date: '2026-12-23T07:23:59Z'
labels:
  - fe
  - docs
  - lucian
dependencies:
  - TASK-96.5
documentation:
  - docs/note/plans/35_LUCIAN_REMOVAL_PLAN.md
parent_task_id: TASK-96
type: docs
ordinal: 597000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Gỡ xong mà không có chốt chặn thì agent sẽ port lại; tài liệu hub vẫn ghi Lucian là một phần stack FE (AGENTS dòng 6, 22, 53; DESIGN_RULES §1.7 và §3.4; plan 33 RDS-21; RDS_TOKEN_MAP).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 ui:check báo lỗi khi có import styles/modules/lucian, class u\d{3}-* hoặc var(--ux-
- [x] #2 AGENTS.md, DESIGN_RULES.md, plan 33 RDS-21, RDS_TOKEN_MAP.md và IDENTITY_REVIEW Q-J đã cập nhật
- [x] #3 Plan 35 ghi kết quả và commit của từng đợt
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. FE `trungkien`: thêm 3 luật cứng vào script `ui:check` (import styles/modules/lucian, class `\bu\d{3}[a-z]?-`, `var(--ux-`), kèm fixture/test nếu luật khác có; `npm run ui:check` sạch; commit `chore(ui): block lucian classes and tokens in ui check`.
2. Hub `trungkien`: sửa AGENTS.md (bỏ Lucian khỏi stack, ghi Base UI headless), DESIGN_RULES §1.7/§3.4 (+ dòng cấm port lại), plan 33 RDS-21, RDS_TOKEN_MAP, IDENTITY_REVIEW Q-J, plan 13 ghi chú, plan 35 §6 nhật ký merge. `git grep -il lucian` và sửa chỗ còn coi Lucian là luật. Chỉ stage hunk của đợt này ở file có thay đổi của phiên khác.
3. Commit docs(notes) nhiều commit; chạy sync-hub.
4. Cập nhật TASK-96.1..96.6.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FE `f1282eb1`: luật cứng `lucian` trong `scripts/check-ui.mjs` (3 regex, quét ts/tsx và css). Thử bằng file mẫu chứa cả 3 mẫu: báo 3 vi phạm mới; xoá file thì sạch. 17 chỗ còn lại vào `ui-baseline.json`: `u070-type-*` ở `Toast.tsx` (hook tone, test `ToastContext.test.tsx` dùng) và 16 selector `u074-*` chết ở `UserProfileView.css`. Không sửa `src` theo phạm vi task; dọn 17 chỗ này là việc sau.

Hub: AGENTS.md, DESIGN_RULES §1.7/§3.4/§4.9 (+ dòng cấm port lại), plan 33 RDS-21, RDS_TOKEN_MAP (bỏ 16 dòng), IDENTITY_REVIEW Q-J, plan 13, plan 35 §6; thêm plan 26 (§5 hết hiệu lực), plan 02 (`LucianConfirmModal` → `ConfirmDialog`), SYSTEM_DEFINITIONS (Card).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Chặn Lucian quay lại: luật cứng `lucian` trong `ui:check` (FE `f1282eb1`), tài liệu hub bỏ Lucian khỏi luật đang áp dụng, plan 35 ghi nhật ký merge từng đợt. Còn 17 chỗ cũ trong baseline (Toast `u070-type-*`, CSS `u074-*` chết ở UserProfileView.css).
<!-- SECTION:FINAL_SUMMARY:END -->
