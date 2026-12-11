---
id: TASK-55.7
title: >-
  [AI ảnh] AIIMG-08. [QA] Nghiệm thu đầu-cuối Series AI trên Postgres và app
  local
status: To Do
assignee: []
created_date: '2026-12-07T04:35:25Z'
labels:
  - ai-image
  - qa
dependencies:
  - TASK-55.1
  - TASK-55.2
  - TASK-55.3
  - TASK-55.4
  - TASK-55.5
  - TASK-55.6
documentation:
  - docs/note/plans/19_EDITOR_AI_IMAGE_STUDIO_PLAN.md
  - docs/standards/MODULE_TEST_EXECUTION_MATRIX.md
parent_task_id: TASK-55
priority: high
type: task
ordinal: 385000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Luồng Series AI (Plan 19) mới được kiểm bằng unit test từng phần, chưa từng chạy đầu-cuối trên Postgres và app thật, kể cả các migration của luồng nộp và duyệt trang AI (Plan 19 §6.5, AIIMG-08). Sau khi các subtask TASK-55 xong, cần chạy trọn một chương để chắc các phần nối với nhau đúng. Theo quy tắc dự án: chỉ chạy test của các module liên quan bằng `run_module_tests.ps1`, không chạy toàn bộ test hệ thống.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Trên DB local đã áp migration, một Series bật AI chạy trọn: tạo Series → Writer soạn kịch bản → Editor duyệt → Producer Gate 1 → Editor sinh, kiểm Vision, sinh lại, chốt ảnh → lớp chữ → nộp → Producer trả một trang rồi duyệt cả chương → bàn giao
- [ ] #2 Model Sheet Bible sinh bằng AI, Editor tự khoá Canon và ảnh đó xuất hiện làm tham chiếu khi sinh ảnh panel
- [ ] #3 Artist và Producer bị chặn đúng ở các bước sinh/chốt ảnh; người sinh ảnh không tự duyệt được (BR-06)
- [ ] #4 Test module liên quan theo MODULE_TEST_EXECUTION_MATRIX chạy xanh; lỗi phát hiện ghi thành subtask hoặc sửa trong task tương ứng
- [ ] #5 Plan 19 §5.1 và TEAM_WORKBOARD ghi kết quả nghiệm thu
<!-- AC:END -->
