---
id: TASK-41.2
title: >-
  ERA-FE-W. [FE] Writer: chọn thời kỳ có trạng thái và tạo nháp thời kỳ ngay
  trong kịch bản (chương + Panel)
status: Done
assignee: []
created_date: '2026-12-04T05:09:31Z'
updated_date: '2026-12-05T07:29:19Z'
labels:
  - fe
  - writer
  - era
  - executor:codex
dependencies:
  - TASK-41.1
references:
  - panelforge-fe/src/roles/writer/components/script/ChapterCastEntityCard.tsx
  - panelforge-fe/src/roles/writer/components/script/chapterCastStage.ts
  - >-
    panelforge-fe/src/roles/writer/components/script/flow/nodes/ScriptLineBlockNode.ts
  - panelforge-fe/src/roles/writer/components/script/flow/scriptFlowAdapter.ts
  - panelforge-fe/src/roles/writer/views/ScriptEditorView.tsx
  - panelforge-fe/src/services/bible.service.ts
  - panelforge-fe/src/services/chapterCast.service.ts
documentation:
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - D:/FPT-STUDY/10_FALL-2026/SEP490/.agy-briefs/era-fe-w.md
parent_task_id: TASK-41
priority: high
type: feature
ordinal: 328000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Executor: Codex. Chờ TASK-41.1 (ERA-BE) merge vì dùng `chapterId`/`bindTo` mới của `POST .../variants`.

Vì sao: TASK-28 cho Writer chọn bản tạo hình có sẵn cho chương (thẻ mục trong Danh sách thực thể chương) và cho Panel, nhưng ô chọn chỉ liệt kê bản đã có; thời kỳ chưa tồn tại thì Writer phải sang màn Bible. Ô chọn cũng chỉ ghi "Đã khóa/Chờ khóa", Writer không biết thời kỳ đang chờ Artist vẽ hay chờ Editor khoá — đúng thứ chặn Gate 1.

Giao diện tối giản (Q40):
- Ô chọn thời kỳ (chương: `ChapterCastEntityCard`; Panel: ô chọn giai đoạn theo Panel trong trình soạn kịch bản) thêm mục cuối "+ Thời kỳ mới…".
- Chọn mục đó mở một form nhỏ tại chỗ (popover/inline, không modal toàn màn): Tên thời kỳ (bắt buộc), Tuổi, Ghi chú cho Artist (tuỳ chọn). Lưu → gọi `bibleService` tạo biến thể với `chapterId` + `bindTo` (`chapter` ở thẻ chương, `panel` ở Panel), rồi chọn ngay bản mới (chương: tải lại cast; Panel: đặt vào `castRevisions`, lưu cùng lần Lưu kịch bản).
- Mỗi lựa chọn hiện chip trạng thái: Nháp – chờ Artist vẽ (amber), Đã nộp – chờ Editor khoá (blue), Vẽ lại (rose), Đã khoá (emerald). Dùng `Badge`/`Tone` có sẵn.
- Vai khác Writer và kịch bản Frozen: không hiện "+ Thời kỳ mới", chỉ xem (Q18, Q32).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ô chọn thời kỳ của chương và của Panel có mục + Thời kỳ mới mở form tên/tuổi/ghi chú tại chỗ, không rời bàn viết
- [x] #2 Lưu form ở thẻ chương tạo bản nháp và gắn ngay cho chương; danh sách thực thể chương cập nhật bản mới với nhãn Writer chọn
- [x] #3 Lưu form ở Panel tạo bản nháp, Panel hiện nhãn thời kỳ và lựa chọn được lưu cùng lần Lưu kịch bản
- [x] #4 Mỗi bản trong ô chọn hiện chip trạng thái Nháp / Đã nộp / Vẽ lại / Đã khoá
- [x] #5 Lỗi 409 (trùng tên, kịch bản Frozen) hiện thông báo rõ, không đổi lựa chọn hiện tại
- [x] #6 Vai khác Writer và kịch bản Frozen không thấy + Thời kỳ mới
- [x] #7 Chuỗi giao diện đủ vi/en; có vitest cho tạo thời kỳ ở chương, ở Panel và trạng thái chỉ xem; typecheck xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05: merged into FE trungkien d80f735c (Writer era picker and draft creation in script). Local only, not pushed.
<!-- SECTION:NOTES:END -->
