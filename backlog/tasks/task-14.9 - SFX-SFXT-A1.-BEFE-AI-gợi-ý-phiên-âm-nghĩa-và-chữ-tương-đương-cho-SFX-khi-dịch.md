---
id: TASK-14.9
title: >-
  [SFX] SFXT-A1. [BE+FE] AI gợi ý phiên âm, nghĩa và chữ tương đương cho SFX khi
  dịch
status: To Do
assignee: []
created_date: '2026-12-03T04:15:54Z'
updated_date: '2026-12-05T09:02:41Z'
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
Dịch nhanh của TRN dịch SFX như câu thường, nên kết quả với từ tượng thanh rất kém. Đây là SFX-06 của plan 12, làm theo plan 14_SFX_TOOL_PLAN.md §3.5: dùng lại provider, quota dịch và AiSuggestion của TASK-10 (Q7), không thêm provider. Chỉ bật với provider LLM. Dùng kho SFX hệ thống (TASK-14.4) làm ngữ cảnh: mục kho khớp được ưu tiên trả trước khi sinh chữ mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Gợi ý cho SOUND_EFFECT trả phiên âm, nghĩa ngắn, 2–3 chữ tương đương (≤ 12 ký tự) và một phương án giữ gốc + chú thích
- [ ] #2 Đầu vào gồm chữ gốc, dòng mô tả hành động của khung và các mục từ điển khớp nếu có
- [ ] #3 Gợi ý lưu thành AiSuggestion và không đổi bóng dịch cho tới khi Letterer bấm Dùng; quyết định ghi AiSuggestionDecision
- [ ] #4 Tính vào quota dịch; tắt khi provider không phải LLM
- [ ] #5 Khối gợi ý dùng màu violet; có xUnit và Vitest
<!-- AC:END -->
