---
id: TASK-28
title: >-
  Khôi phục ô chọn bản tạo hình của chương và giai đoạn theo Panel cho Writer
  (Q18, Q23)
status: Done
assignee: []
created_date: '2026-12-03T07:59:31Z'
updated_date: '2026-12-03T12:42:54Z'
labels:
  - writer
  - bible
  - fe
dependencies: []
references:
  - panelforge-fe/src/roles/writer/views/ScriptEditorView.tsx
  - panelforge-fe/src/services/chapterCast.service.ts
  - TASK-16.11
documentation:
  - panelforge-hub/docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
  - panelforge-hub/docs/note/plans/02_BIBLE_PLAN.md
priority: high
type: feature
ordinal: 316000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Spec V2.6 (Q18, Q19, Q21, Q23, Q24; BR-15; plan 02 BIB-16) quy định: trong Danh sách thực thể chương, chỉ Writer chọn bản tạo hình (mọi biến thể và bản, kể cả chưa khoá) cho cả chương, có nút "Về bản kế thừa", khi đổi thì liệt kê chương sau sẽ kế thừa và cảnh báo (không chặn) chương đã chốt lệch bản; Writer còn đặt giai đoạn riêng cho một số Panel (vd hồi tưởng), lưu cùng kịch bản. "Era" trong note chung (#18, #21) chính là biến thể tạo hình (BR-15 thay Era Versioning).

Plan BIB-16 đánh dấu các mục này đã xong, nhưng FE commit 5388d2d4 (24/11, "remove deprecated script drawers") đã xoá `ChapterCastDrawer.tsx` và `SetPanelStageModal.tsx`. Hiện `chapterCastService.setChapterCastRevision` không màn nào gọi, `isPanelStageModalOpen` trong `ScriptEditorView.tsx` khai báo mà không mở. BE vẫn có `POST /api/chapters/{chapterId}/cast/{entryId}/revision` và resolver kế thừa. Hệ quả: Writer không chọn được biến thể cho chương, lỗi chỉ lộ ra ở Gate 1 (TASK-16.11).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Trong bàn viết kịch bản, Danh sách thực thể chương hiện bản đang gắn kèm nhãn "Kế thừa từ chương N" hoặc "Writer chọn"
- [ ] #2 Writer chọn được bất kỳ biến thể/bản nào của mục (kể cả chưa khoá) và bấm "Về bản kế thừa" để bỏ lựa chọn; lựa chọn được lưu qua API cast
- [ ] #3 Khi đổi bản, Writer thấy danh sách chương phía sau sẽ kế thừa và cảnh báo (không chặn) nếu có chương đã chốt dùng bản khác
- [ ] #4 Writer đặt được giai đoạn riêng cho một hoặc nhiều Panel; Panel có giai đoạn riêng hiện nhãn cạnh tiêu đề và lưu cùng lần Lưu kịch bản
- [ ] #5 Vai khác Writer và kịch bản Frozen chỉ xem, không đổi được
- [ ] #6 Chuỗi giao diện có đủ vi/en; có test cho đổi bản chương, về bản kế thừa và giai đoạn theo Panel
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12: đã merge FE trungkien; phần dry-run (AC3) FE 2e803c72 + BE 54324be9.
<!-- SECTION:NOTES:END -->
