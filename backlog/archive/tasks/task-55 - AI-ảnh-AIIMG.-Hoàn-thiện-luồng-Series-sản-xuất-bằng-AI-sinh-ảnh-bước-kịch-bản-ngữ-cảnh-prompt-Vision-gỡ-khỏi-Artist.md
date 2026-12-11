---
id: TASK-55
title: >-
  [AI ảnh] AIIMG. Hoàn thiện luồng Series sản xuất bằng AI sinh ảnh: bước kịch
  bản, ngữ cảnh prompt, Vision, gỡ khỏi Artist
status: In Progress
assignee: []
created_date: '2026-12-07T04:33:55Z'
updated_date: '2026-12-11T05:46:00Z'
labels:
  - ai-image
  - be
  - fe
  - qa
  - out-of-scope
dependencies: []
references:
  - TASK-53.2
documentation:
  - docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
  - docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
priority: high
type: feature
ordinal: 378000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan 19 (Q45) đã làm phần lớn luồng Series bật AI sinh ảnh ngày 2026-12-06: Producer bật AI cấp Series, Editor sinh và chốt ảnh panel trên màn `/series/:id/ai-images`, Model Sheet Bible bằng AI, lớp chữ tự động, Editor dịch, nộp chương, Producer duyệt từng trang và bàn giao. Nhưng luồng chưa trọn:
- Màn AI sinh ảnh không có phần kịch bản: không thấy trạng thái kịch bản, dải bước bắt đầu ở "Chốt ảnh", chương còn tiền sản xuất không có lối sang soạn/duyệt kịch bản.
- Prompt ảnh panel chưa đọc dòng kịch bản và liên kết Bible của panel; sinh lại không gửi ảnh cũ làm tham chiếu; chưa kiểm nhân vật trên nháp trước khi chốt.
- Artist vẫn còn sót quyền và công cụ AI.
- Chưa chạy đầu-cuối trên Postgres.

Người dùng chốt 2026-12-07: làm nốt phần còn thiếu, gồm phần soạn kịch bản; UI và logic lấy từ luồng sản xuất truyện bình thường (Writer `ScriptEditorView`, Editor `ScriptReviewView`, Gate 1 `StartProductionModal`, component bàn vẽ Artist), không dựng màn hay luật riêng cho AI. Giữ provider Gemini + Cloudflare FLUX, không làm inpainting, ảnh AI vẫn là thành phẩm do Editor chốt (Q45). Kiểm nhân vật trên nháp chỉ cảnh báo.

Chi tiết quyết định: Plan 19 §6.8. Không đụng phần ẩn mẫu quy trình ở modal tạo Series (TASK-53.2). Code song song phải dùng worktree sandbox theo quy tắc dự án.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Một chương của Series bật AI đi trọn: soạn kịch bản → duyệt kịch bản → Gate 1 → sinh và chốt ảnh → lớp chữ → nộp → Producer duyệt → bàn giao, không cần Artist hay Letterer
- [ ] #2 Các subtask AIIMG-09, AIIMG-03, AIIMG-10, AIIMG-08 đều Done
- [x] #3 Plan 19 §5.1 và §6 ghi trạng thái cuối và commit liên quan
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07: 55.1–55.6 Done và đã merge vào `trungkien` (BE `5eb3b164`, `2f110a68`; FE `ca59b3cd`, `3c1ae8cb`, `ad0e44bb`), chưa push. Còn 55.7: chạy đầu-cuối trên Postgres và app local. Test tích hợp Postgres trên máy này đang lỗi xác thực mật khẩu, và API/AI local đang do phiên khác chạy, nên chưa làm.

2026-12-11: Kiên chốt TASK-55 nằm ngoài phạm vi. Không làm tiếp 55.7. Code và API giữ nguyên, toàn bộ lối vào UI sinh ảnh bị ẩn sau cờ `AI_IMAGE_UI_ENABLED = false` (FE `5ac9ea39`, `b6cb47b4`). Phần UI còn sót được gom vào task ẩn UI sinh ảnh mới. Task được lưu trữ, khôi phục bằng task_restore nếu mở lại.
<!-- SECTION:NOTES:END -->
