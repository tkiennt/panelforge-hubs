---
id: TASK-55.4
title: >-
  [AI ảnh] AIIMG-03-FE. [FE] AI Studio dùng cột kịch bản, Model Sheet, kiểm
  Vision và so nháp của luồng thường
status: To Do
assignee: []
created_date: '2026-12-07T04:35:07Z'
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
- [ ] #1 AI Studio hiện kịch bản của panel đang chọn bằng cùng component bàn vẽ Artist đang dùng
- [ ] #2 PanelModelSheetBlock nằm ở shared, bàn vẽ Artist và AI Studio cùng dùng, bàn vẽ Artist không đổi hành vi
- [ ] #3 Sinh lại cho chọn gửi ảnh nháp đang xem làm tham chiếu kèm prompt đã sửa
- [ ] #4 Editor chạy kiểm Vision trên nháp, thấy cảnh báo lệch nhân vật nhưng vẫn chốt được ảnh
- [ ] #5 So hai nháp của cùng panel bằng AiVersionGraphModal
- [ ] #6 Chuỗi hiển thị có đủ vi/en, typecheck xanh, test của EditorAiStudioView và các component chuyển chỗ cập nhật
<!-- AC:END -->
