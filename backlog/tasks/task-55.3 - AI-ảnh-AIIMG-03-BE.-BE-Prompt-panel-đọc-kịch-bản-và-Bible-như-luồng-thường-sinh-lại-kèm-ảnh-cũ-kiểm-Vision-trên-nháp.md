---
id: TASK-55.3
title: >-
  [AI ảnh] AIIMG-03-BE. [BE] Prompt panel đọc kịch bản và Bible như luồng
  thường, sinh lại kèm ảnh cũ, kiểm Vision trên nháp
status: Done
assignee:
  - '@Claude'
created_date: '2026-12-07T04:34:39Z'
updated_date: '2026-12-07T05:26:54Z'
labels:
  - ai-image
  - be
dependencies: []
documentation:
  - docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
parent_task_id: TASK-55
priority: high
type: feature
ordinal: 381000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ảnh panel AI phải bám kịch bản và Bible đã khoá, nếu không Editor phải tự gõ lại nội dung panel vào prompt. Hiện prompt panel vẫn dựa trên ImagePrompt / hướng dẫn panel và danh sách nhân vật, chưa đọc dòng kịch bản của panel, liên kết Bible của dòng và bản Bible hiệu lực của chương. Sinh lại chưa gửi ảnh nháp cũ làm tham chiếu, và chưa có kiểm nhất quán nhân vật trên nháp trước khi chốt (Plan 19 §2.5, AIIMG-03).

Quyết định 2026-12-07 (Plan 19 §6.8 mục 3–6): đọc kịch bản và Bible theo cùng cách luồng thường đang cấp cho bàn vẽ Artist; Vision trên nháp dùng lại kiểm Vision của luồng thường (`POST /api/panels/{panelId}/check-image-consistency` làm mẫu) và chỉ cảnh báo, không chặn chốt; giữ provider Gemini + Cloudflare FLUX, không làm inpainting. Mọi prompt vẫn giữ ràng buộc ảnh thuần không chữ, không bóng thoại, không SFX.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Prompt panel chứa các dòng kịch bản của panel theo thứ tự và mô tả ngoại hình từ bản Bible hiệu lực của chương, kể cả nhân vật gắn qua liên kết Bible và biến thể của panel; bỏ qua mục đám đông
- [x] #2 Ảnh Model Sheet Canon của các nhân vật trong panel được gửi làm ảnh tham chiếu, trong trần số ảnh tham chiếu hiện có
- [x] #3 Lời thoại chỉ dùng làm ngữ cảnh biểu cảm; ràng buộc ảnh thuần luôn có trong prompt và tổng độ dài không vượt trần prompt
- [x] #4 Sinh lại nhận prompt đã sửa và tuỳ chọn gửi ảnh nháp cha làm tham chiếu; nháp mới lưu nháp cha và provenance
- [x] #5 Editor chạy được kiểm Vision trên nháp đã sẵn sàng; kết quả trả về ngay để tham khảo, không ghi finding và không chặn chốt ảnh
- [x] #6 Artist và Producer gọi các endpoint mới nhận 403; Series tắt AI nhận AI_DISABLED
- [x] #7 Hợp đồng API ghi vào task; test handler cho prompt, sinh lại và Vision chạy xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Hợp đồng API (BE `trungkien` `5eb3b164`, commit `fbb07443`):
- `POST /api/series/{seriesId}/ai-image-drafts/{draftId}/regenerate`: body `{ instruction?, discardOldest?, editedPrompt?, useParentAsReference? }`. `useParentAsReference=true` gửi ảnh nháp cha làm tham chiếu bố cục, chỉ khi nháp cha đã có ảnh; nếu chưa có ảnh thì trả lỗi validation. Nháp mới lưu `parentDraftId`; template có hậu tố `+parent` (và `+edited` khi sửa prompt), không cần migration.
- `POST /api/series/{seriesId}/ai-image-drafts/{draftId}/check-consistency` → 200 `ImageConsistencyResultDto` (`score`, `threshold`, `passed`, `deviations`, `characters[]`, `skipped`). Chỉ Editor của Series gọi được; Artist/Producer nhận 403, Series tắt AI nhận AI_DISABLED, nháp chưa có ảnh nhận 409. So với Model Sheet của đúng các mục Bible đã dùng để sinh (`RevisionRef = ai-draft:{id}`, `RecordFinding=false`): không ghi finding, không đổi trạng thái nháp.
- Prompt panel: thêm khối `Panel script` (các dòng Action/Caption/lời thoại theo thứ tự, bỏ SFX), mô tả Bible lấy theo bản hiệu lực (`SnapshotDescription`), bỏ mục đám đông; ảnh Model Sheet gửi kèm trong trần `MaxReferences`; ràng buộc cấm chữ vẫn nằm ở phần khoá.
- AC#5 sửa 2026-12-07 theo Plan 19 §6.8: Vision trên nháp chỉ để tham khảo, nên kết quả trả về ngay mà không lưu thành finding.
- Test xanh: `PanelWithoutImagePrompt_PromptReadsScriptAndBibleLikeArtistDesk`, `Regenerate_FromParentImage_SendsParentAsReference_OnlyWhenParentHasImage`, `CheckDraftConsistency_EditorOnly_AdvisoryWithoutFindings`.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Prompt ảnh panel giờ đọc kịch bản và Bible giống bàn vẽ Artist:
- dòng kịch bản xếp theo thứ tự, bỏ SFX;
- mô tả lấy theo bản Bible hiệu lực, bỏ mục đám đông;
- ảnh Model Sheet gửi làm tham chiếu.

Lệnh sinh lại nhận prompt đã sửa và tuỳ chọn gửi ảnh nháp cha (Gemini) để giữ bố cục.

Endpoint Vision mới cho nháp: chỉ Editor gọi được, chỉ để tham khảo, không ghi finding.

3 test handler mới xanh. Đã merge vào BE `trungkien` (`5eb3b164`), chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
