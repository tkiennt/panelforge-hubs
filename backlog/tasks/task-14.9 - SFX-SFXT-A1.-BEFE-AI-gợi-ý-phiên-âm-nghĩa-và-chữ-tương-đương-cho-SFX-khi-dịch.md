---
id: TASK-14.9
title: >-
  [SFX] SFXT-A1. [BE+FE] AI gợi ý phiên âm, nghĩa và chữ tương đương cho SFX khi
  dịch
status: Done
assignee: []
created_date: '2026-12-03T04:15:54Z'
updated_date: '2026-12-06T04:06:52Z'
labels:
  - translation
  - ai
  - sfx
dependencies:
  - TASK-14.4
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
  - panelforge-hub/docs/note/plans/12_SFX_MULTILINGUAL_PLAN.md
parent_task_id: TASK-14
priority: low
type: feature
ordinal: 163000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dịch nhanh của TRN dịch SFX như câu thường, nên kết quả với từ tượng thanh rất kém. Làm theo plan 14 §3.5: dùng lại provider LLM (SupportsSfxHints), quota dịch và vé chấp nhận của TASK-10, không thêm provider. Đầu vào lấy từ chữ SFX gốc và dòng mô tả hành động/thuyết minh (Action/Narration) của panel trong kịch bản bộ truyện (không còn kho SFX hệ thống theo Q-T17).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Gợi ý cho SOUND_EFFECT trả phiên âm, nghĩa ngắn, 2–3 chữ tương đương (≤ 12 ký tự) và một phương án giữ gốc + chú thích
- [x] #2 Đầu vào gồm chữ SFX gốc và dòng mô tả hành động/thuyết minh của khung từ kịch bản bộ truyện
- [x] #3 Gợi ý chỉ hiển thị để chọn; không đổi bóng dịch cho tới khi Letterer bấm Dùng (kèm AcceptanceToken) hoặc Giữ gốc + chú thích
- [x] #4 Tính vào quota dịch; tắt/báo lỗi khi provider không phải LLM
- [x] #5 Khối gợi ý dùng màu violet; có xUnit (SfxHintTests, SuggestSfxCommandTests) và Vitest (SfxAiSuggest.test.tsx)
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06: Đã rà soát và hoàn thiện cả BE + FE. BE: SuggestSfxCommand (717f0e0b, 30091611), SfxHintTests (6/6) và SuggestSfxCommandTests (4/4). FE: SfxAiSuggest.tsx + LettererTranslationMode.tsx (ef8c634a, 4dabc8dc), dọn comment kho SFX cũ, SfxAiSuggest.test.tsx (2/2).
<!-- SECTION:NOTES:END -->
