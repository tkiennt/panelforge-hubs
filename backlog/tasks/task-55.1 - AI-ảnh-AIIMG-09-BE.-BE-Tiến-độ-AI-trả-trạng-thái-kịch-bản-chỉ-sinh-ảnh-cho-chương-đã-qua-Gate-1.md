---
id: TASK-55.1
title: >-
  [AI ảnh] AIIMG-09-BE. [BE] Tiến độ AI trả trạng thái kịch bản, chỉ sinh ảnh
  cho chương đã qua Gate 1
status: To Do
assignee: []
created_date: '2026-12-07T04:34:07Z'
labels:
  - ai-image
  - be
dependencies: []
documentation:
  - docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
parent_task_id: TASK-55
priority: high
type: feature
ordinal: 379000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn AI sinh ảnh cần biết kịch bản của từng chương đang ở đâu để hiện bước Kịch bản trước bước Chốt ảnh (Plan 19 §6.8 mục 1–2). Hiện `GET /api/series/{id}/ai-progress` chỉ trả trạng thái chương và số panel, không có trạng thái kịch bản. Trạng thái lấy theo luồng thường (`Chapter.ScriptStatus`, Gate 1), không thêm luật riêng cho AI. Sinh ảnh panel chỉ có nghĩa khi kịch bản đã chốt qua Gate 1. FE (AIIMG-09-FE) đọc các trường mới này.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `GET /api/series/{id}/ai-progress` trả trạng thái kịch bản của từng chương theo cùng giá trị luồng thường đang dùng
- [ ] #2 Sinh ảnh panel cho chương chưa qua Gate 1 trả 409 với mã lỗi riêng, kèm trạng thái kịch bản
- [ ] #3 Series không bật AI không đổi hành vi
- [ ] #4 Hợp đồng API (trường mới, mã lỗi) ghi vào task để FE nối
- [ ] #5 Test handler cho tiến độ và ca chặn sinh ảnh chạy xanh
<!-- AC:END -->
