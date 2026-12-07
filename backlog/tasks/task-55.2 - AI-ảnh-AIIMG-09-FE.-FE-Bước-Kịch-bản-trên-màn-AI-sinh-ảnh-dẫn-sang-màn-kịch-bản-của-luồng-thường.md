---
id: TASK-55.2
title: >-
  [AI ảnh] AIIMG-09-FE. [FE] Bước Kịch bản trên màn AI sinh ảnh, dẫn sang màn
  kịch bản của luồng thường
status: To Do
assignee: []
created_date: '2026-12-07T04:34:21Z'
labels:
  - ai-image
  - fe
dependencies:
  - TASK-55.1
documentation:
  - docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-55
priority: high
type: feature
ordinal: 380000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Người dùng thấy luồng AI chưa có phần soạn kịch bản: màn `/series/:id/ai-images` của Editor và Producer bắt đầu ở "Chốt ảnh", chương đang tiền sản xuất không có lối sang soạn hay duyệt kịch bản. Quyết định 2026-12-07 (Plan 19 §6.8 mục 1–2): thêm bước Kịch bản đứng đầu dải bước `AiChapterSteps`, dùng nguyên màn của luồng thường (Writer `ScriptEditorView`, Editor `ScriptReviewView`, Producer chốt Gate 1 ở `StartProductionModal`), không dựng màn soạn kịch bản riêng cho AI. Cần trường trạng thái kịch bản và mã lỗi từ AIIMG-09-BE (TASK-55.1).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Dải bước chương AI có bước Kịch bản đứng trước Chốt ảnh, trạng thái đúng theo dữ liệu tiến độ AI
- [ ] #2 Chương chưa qua Gate 1: Editor thấy trạng thái kịch bản và lối sang màn duyệt kịch bản, nút sinh ảnh không bấm được
- [ ] #3 Producer thấy trạng thái kịch bản trong bảng chương và lối mở Bắt đầu sản xuất (Gate 1) khi kịch bản đủ điều kiện
- [ ] #4 Không có màn hay component soạn kịch bản mới; chỉ dẫn sang màn sẵn có
- [ ] #5 Chuỗi hiển thị có đủ vi/en, typecheck xanh, test của AiChapterSteps và hai màn AI cập nhật
<!-- AC:END -->
