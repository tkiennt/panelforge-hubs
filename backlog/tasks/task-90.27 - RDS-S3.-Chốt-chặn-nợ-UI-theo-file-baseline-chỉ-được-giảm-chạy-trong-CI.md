---
id: TASK-90.27
title: RDS-S3. Chốt chặn nợ UI theo file, baseline chỉ được giảm, chạy trong CI
status: Done
assignee: []
created_date: '2026-12-14T07:22:25Z'
updated_date: '2026-12-16T08:29:47Z'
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
- [x] #1 Script mới (npm run ui:debt) đếm theo file và theo loại, baseline JSON lưu trong scripts/
- [x] #2 File có số đếm vượt baseline hoặc file mới có nợ thì exit 1 và chỉ rõ dòng
- [x] #3 --update chỉ hạ baseline, không nâng
- [x] #4 Chạy trong CI cạnh ui:check và trong npm run quality
- [ ] #5 Không sửa file màn nào
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: ui:debt đỏ lại do dc8af70c thêm <input> thô ở form hoàn tiền ví của AdminUserDetailView (rawElement 8 > baseline 7). agy sửa sang Field + Input của shared/ui (commit 5a0ac5e3, merge trungkien b1679378), đồng thời gắn nhãn cho ô số tiền và lý do. Claude nghiệm thu: ui:debt xanh, tsc sạch. Baseline không đổi.

2026-12-16 đối chiếu AC với code trungkien 8ccb0db7: #1 scripts/check-ui-debt.mjs + scripts/ui-debt-baseline.json; #2 exit 1 kèm dòng (thấy khi AdminUserDetailView vượt); #3 --update lấy Math.min, không nâng; #4 .github/workflows/ci.yml và npm run quality đều chạy ui:debt. #5 chưa đối chiếu commit của task nên chưa tick.
<!-- SECTION:NOTES:END -->
