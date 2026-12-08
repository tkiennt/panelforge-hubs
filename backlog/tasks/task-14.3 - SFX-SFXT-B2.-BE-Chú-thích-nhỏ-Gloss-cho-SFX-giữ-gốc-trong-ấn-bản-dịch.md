---
id: TASK-14.3
title: '[SFX] SFXT-B2. [BE] Chú thích nhỏ (Gloss) cho SFX giữ gốc trong ấn bản dịch'
status: Done
assignee: []
created_date: '2026-12-03T04:15:00Z'
updated_date: '2026-12-06T05:54:57Z'
labels:
  - translation
  - sfx
  - be
dependencies: []
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
  - panelforge-hub/docs/note/plans/12_SFX_MULTILINGUAL_PLAN.md
parent_task_id: TASK-14
priority: high
type: feature
ordinal: 157000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên đã chốt Q1 (plan 12) ngày 2026-12-01: SFX giữ gốc trong bản dịch có trường Gloss ≤ 40 ký tự, ảnh xuất vẽ chú thích nhỏ cạnh SFX gốc. Disposition KeepOriginal đã có từ TASK-10.3, nhưng chưa có Gloss nên ấn bản dịch chỉ giữ được chữ gốc, không có nghĩa. Thiết kế: plan 14_SFX_TOOL_PLAN.md §3.1 (Gloss, GlossX, GlossY) và §3.4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Bóng dịch nhận Gloss, GlossX, GlossY qua UpsertTranslationElement; Gloss chỉ hợp lệ khi Disposition là KeepOriginal và dài tối đa 40 ký tự
- [x] #2 Event và DTO cũ không có Gloss vẫn đọc được
- [x] #3 Ảnh trang theo ngôn ngữ vẽ Gloss bằng font thoại của ngôn ngữ đó, cỡ ≥ 14, mặc định ngay dưới SFX gốc khi GlossX/GlossY null
- [x] #4 Nộp trang dịch bị chặn khi Gloss đè vùng cấm
- [x] #5 xUnit cho các luật trên
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06: đối chiếu BE trungkien: 808d2e2f, b4b2771f (Gloss/GlossX/GlossY trên ElementState, UpsertTranslationElementCommand, SfxGloss kiểm khi nộp/duyệt trang dịch, PageImageBuilder vẽ Gloss), test SfxGlossTests. Đóng theo yêu cầu Long Thần.
<!-- SECTION:NOTES:END -->
