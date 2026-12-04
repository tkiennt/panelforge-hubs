---
id: TASK-41.5
title: >-
  ERA-QA. [QA] Kịch bản đầu-cuối luồng thời kỳ: Writer tạo nháp → Artist nộp →
  Editor khoá → Gate 1 mở
status: To Do
assignee: []
created_date: '2026-12-04T05:09:55Z'
labels:
  - qa
  - bible
  - era
  - executor:claude
dependencies:
  - TASK-41.1
  - TASK-41.2
  - TASK-41.3
  - TASK-41.4
documentation:
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - D:/FPT-STUDY/10_FALL-2026/SEP490/.agy-briefs/era-qa.md
  - panelforge-hub/docs/standards/MODULE_TEST_EXECUTION_MATRIX.md
parent_task_id: TASK-41
priority: medium
type: task
ordinal: 331000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Executor: Claude session (xuyên BE + FE, kèm rà kết quả của agy/Codex). Làm sau khi 4 subtask kia đã merge vào trungkien.

Vì sao: mỗi subtask có test riêng, nhưng chưa test nào đi trọn luồng qua 4 vai và qua Gate 1 với cả bản của chương lẫn bản theo Panel. Đây là chỗ hay vỡ khi ghép (kế thừa chương sau, `panel_bible_variants` lưu cùng kịch bản, Gate 1 không tự rơi về bản cũ — Q23).

Kịch bản chính: Ch2 đã có Naruto "Mặc định" v1 khoá. Writer tạo "Lúc nhỏ" cho Panel 2.3 (bindTo=panel) và "Timeskip" cho cả chương (bindTo=chapter) → Artist series nhận 2 thông báo, design queue có 2 mục (một mục có panelUsages 2.3) → Gate 1 chặn với 2 blocker → Artist nộp concept cả hai → Editor (khác Artist) khoá cả hai → Gate 1 mở, Producer bắt đầu sản xuất → Ch3 chưa chốt kế thừa "Timeskip", không kế thừa "Lúc nhỏ" → sau Gate 1, tạo thời kỳ với chapterId Ch2 bị 409 (Q32).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có một test kịch bản BE (unit/in-memory, không cần Postgres) đi trọn kịch bản chính và pass
- [ ] #2 Gate 1 chặn đúng 2 blocker trước khi khoá và mở sau khi khoá cả hai bản
- [ ] #3 Chương sau kế thừa bản của chương nhưng không kế thừa bản theo Panel
- [ ] #4 Tạo thời kỳ cho chương đã qua Gate 1 trả 409
- [ ] #5 Chạy vitest của các file FE đã sửa trong ERA-FE-W/A/P và test module bible BE; ghi kết quả vào Implementation Notes
- [ ] #6 Rà diện mạo 4 vai trên máy local (Writer, Artist, Editor, Producer) và ghi lại lỗi còn lại thành subtask mới nếu có
<!-- AC:END -->
