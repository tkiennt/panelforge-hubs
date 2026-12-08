---
id: TASK-7.2
title: '[Editor] studio-ui-0b. useEditorQueue + adapter pending editor-dashboard'
status: Done
assignee: []
created_date: '2026-11-29T10:18:33Z'
updated_date: '2026-12-05T08:52:26Z'
labels:
  - agy
dependencies: []
parent_task_id: TASK-7
ordinal: 284000
---

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
agy 0b: commit 3104edb0 (hook + adapter + types, 11 test). Verify đỏ chỉ ở App.test/TaskGridBoard (có sẵn). Nghiệm thu KHÔNG đạt: lọc series no-op (luôn true, Producer = Editor); cổng Gate1 đoán bằng tên thay vì pipeline; nuốt lỗi mọi nguồn; waitingSince giả = now; fromUserName lấy nhầm reviewerName; chuỗi cứng tiếng Việt trong hook; đếm trùng dispute/resubmitted; gọi tuần tự N+1 → giao studio-ui-0b-fix.

0b-fix: commit 5c4ea0aa, 15 test PASS, tsc/eslint/i18n PASS. Đã sửa: lọc series theo vai Editor, Gate theo pipeline (resolveApprovalGateStages + stageOrder), lỗi theo nguồn (errors), waitingSince null xuống cuối, tên người nộp từ thành viên, describeQueueItem i18n, song song. Verify đỏ chỉ ở file có sẵn. Đạt.
<!-- SECTION:NOTES:END -->
