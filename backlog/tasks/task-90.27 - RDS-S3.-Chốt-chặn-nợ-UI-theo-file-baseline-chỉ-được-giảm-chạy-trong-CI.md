---
id: TASK-90.27
title: RDS-S3. Chốt chặn nợ UI theo file, baseline chỉ được giảm, chạy trong CI
status: To Do
assignee: []
created_date: '2026-12-14T07:22:25Z'
updated_date: '2026-12-14T07:34:48Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies: []
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: chore
ordinal: 551000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nền đồng bộ, không đổi giao diện. Khoá số chỗ ghi cứng hiện có để code mới không thêm nợ trong lúc chờ bản sắc v3. ui:check hiện khoá baseline theo từng đoạn mã, không hợp với khoảng 8.000 chỗ, nên đếm theo file và theo loại.

Loại cần đếm: palette Tailwind thô (stone-*, orange-*…, white, black), giá trị tuỳ ý bg-[ text-[ border-[ ring-[ shadow-[, mã hex trong .ts/.tsx, phần tử thô button/input/select/textarea/table ngoài shared/ui. Bỏ qua file test.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script mới (npm run ui:debt) đếm theo file và theo loại, baseline JSON lưu trong scripts/
- [ ] #2 File có số đếm vượt baseline hoặc file mới có nợ thì exit 1 và chỉ rõ dòng
- [ ] #3 --update chỉ hạ baseline, không nâng
- [ ] #4 Chạy trong CI cạnh ui:check và trong npm run quality
- [ ] #5 Không sửa file màn nào
<!-- AC:END -->
