---
id: TASK-87.5
title: F5. Quyết định bật hay gỡ job nháp ảnh AI đang không chạy
status: To Do
assignee: []
created_date: '2026-12-14T07:08:27Z'
labels:
  - v3
  - v3-fix
  - ai
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/30_V3_MASTER_PLAN.md
parent_task_id: TASK-87
priority: medium
type: bug
ordinal: 508000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
AiImageDraftWorker có code (xử lý nháp ảnh AI, dọn file, nháp chờ quá 30 ngày chuyển sang đã bỏ) nhưng không được đăng ký trong Program.cs, nên không chạy. Cần xác định đây là cố ý hay sót. Lưu ý: phần tự bỏ nháp sau 30 ngày là tự đổi dữ liệu, cần đối chiếu nguyên tắc V3-D2 và Q63.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ghi lý do job không được đăng ký (tra lịch sử git)
- [ ] #2 Hoặc job được đăng ký và chạy, hoặc code job được gỡ kèm ghi chú trong plan 30
- [ ] #3 Nếu bật: phần tự bỏ nháp được Kiên xác nhận theo Q63
<!-- AC:END -->
