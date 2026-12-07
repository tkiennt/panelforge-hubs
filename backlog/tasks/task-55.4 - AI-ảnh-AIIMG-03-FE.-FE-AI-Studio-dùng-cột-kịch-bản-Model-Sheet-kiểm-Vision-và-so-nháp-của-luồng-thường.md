---
id: TASK-55.4
title: >-
  [AI ảnh] AIIMG-03-FE. [FE] AI Studio dùng cột kịch bản, Model Sheet, kiểm
  Vision và so nháp của luồng thường
status: Done
assignee:
  - '@Claude'
created_date: '2026-12-07T04:35:07Z'
updated_date: '2026-12-07T05:26:55Z'
labels:
  - ai-image
  - fe
dependencies:
  - TASK-55.3
documentation:
  - docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-55
priority: high
type: feature
ordinal: 382000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Editor cần đối chiếu nháp ảnh với kịch bản và Model Sheet ngay trên AI Studio (`/series/:id/ai-images`) trước khi chốt. Quyết định 2026-12-07 (Plan 19 §6.8 mục 3–5): dùng lại component của luồng thường thay vì dựng mới: cột kịch bản panel như `ArtistScriptReader`, khối Model Sheet `PanelModelSheetBlock` (chuyển từ `roles/artist` sang `shared/features/series-bible/` để Artist và Editor cùng dùng), kiểm Vision như `ArtistVisualConsistencyPanel` (chỉ cảnh báo), so nháp bằng `AiVersionGraphModal`. Cần endpoint sinh lại có tham chiếu và Vision trên nháp từ AIIMG-03-BE (TASK-55.3). Việc chuyển `PanelModelSheetBlock` chạm bàn vẽ Artist nên làm trước AIIMG-10-FE.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 AI Studio hiện kịch bản của panel đang chọn bằng cùng component bàn vẽ Artist đang dùng
- [x] #2 PanelModelSheetBlock nằm ở shared, bàn vẽ Artist và AI Studio cùng dùng, bàn vẽ Artist không đổi hành vi
- [x] #3 Sinh lại cho chọn gửi ảnh nháp đang xem làm tham chiếu kèm prompt đã sửa
- [x] #4 Editor chạy kiểm Vision trên nháp, thấy cảnh báo lệch nhân vật nhưng vẫn chốt được ảnh
- [x] #5 So hai nháp của cùng panel bằng AiVersionGraphModal
- [x] #6 Chuỗi hiển thị có đủ vi/en, typecheck xanh, test của EditorAiStudioView và các component chuyển chỗ cập nhật
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Commit `5532b3c0`, merge vào FE `trungkien` `ad0e44bb`.
- AC#1: cột kịch bản panel (`scriptRowsForPanel`) đã có sẵn từ trước trên AI Studio.
- `PanelModelSheetBlock` (cùng test) chuyển sang `shared/features/series-bible/`; `ArtistCanvaSidebar` import từ chỗ mới, không đổi props.
- Service: `regenerateDraft` có thêm `editedPrompt` và `useParentAsReference`; thêm `checkDraftConsistency`.
- Inspector:
  - khối Bible của panel;
  - checkbox "Sinh từ ảnh đang xem" (chỉ hiện khi nháp Ready hoặc Used), bật thì đi qua regenerate;
  - nút Kiểm tra nhất quán: điểm, lệch theo nhân vật, ghi chú chỉ tham khảo; nút Chọn ảnh vẫn bấm được;
  - nút So sánh phiên bản mở `AiVersionGraphModal`.
- Kiểm tra: typecheck xanh, 17/17 test xanh (`EditorAiStudioView` có 2 test mới, `PanelModelSheetBlock`, `AiChapterSubmissionBar`), vi/en đủ khoá. Chưa thử trên trình duyệt (để TASK-55.7).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
AI Studio của Editor giờ có:
- khối Bible/Model Sheet của panel, dùng chung component với bàn vẽ Artist (đã chuyển sang shared);
- tuỳ chọn sinh lại từ ảnh đang xem, có gửi kèm prompt đã sửa;
- kiểm Vision trên nháp, chỉ để tham khảo, không chặn Chọn ảnh;
- nút mở đồ thị phiên bản để so các nháp.

Typecheck và test hẹp đều xanh. Đã merge vào FE `trungkien` (`ad0e44bb`), chưa push. Chưa kiểm trên trình duyệt; việc này để TASK-55.7.
<!-- SECTION:FINAL_SUMMARY:END -->
