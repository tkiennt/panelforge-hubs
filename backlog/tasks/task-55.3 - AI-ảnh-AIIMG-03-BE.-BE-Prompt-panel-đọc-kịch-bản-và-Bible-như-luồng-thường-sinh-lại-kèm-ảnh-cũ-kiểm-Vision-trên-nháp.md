---
id: TASK-55.3
title: >-
  [AI ảnh] AIIMG-03-BE. [BE] Prompt panel đọc kịch bản và Bible như luồng
  thường, sinh lại kèm ảnh cũ, kiểm Vision trên nháp
status: To Do
assignee: []
created_date: '2026-12-07T04:34:39Z'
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
- [ ] #1 Prompt panel chứa các dòng kịch bản của panel theo thứ tự và mô tả ngoại hình từ bản Bible hiệu lực của chương, kể cả nhân vật gắn qua liên kết Bible và biến thể của panel; bỏ qua mục đám đông
- [ ] #2 Ảnh Model Sheet Canon của các nhân vật trong panel được gửi làm ảnh tham chiếu, trong trần số ảnh tham chiếu hiện có
- [ ] #3 Lời thoại chỉ dùng làm ngữ cảnh biểu cảm; ràng buộc ảnh thuần luôn có trong prompt và tổng độ dài không vượt trần prompt
- [ ] #4 Sinh lại nhận prompt đã sửa và tuỳ chọn gửi ảnh nháp cha làm tham chiếu; nháp mới lưu nháp cha và provenance
- [ ] #5 Editor chạy được kiểm Vision trên nháp đã sẵn sàng; kết quả lưu lại và không chặn chốt ảnh
- [ ] #6 Artist và Producer gọi các endpoint mới nhận 403; Series tắt AI nhận AI_DISABLED
- [ ] #7 Hợp đồng API ghi vào task; test handler cho prompt, sinh lại và Vision chạy xanh
<!-- AC:END -->
