---
id: TASK-74.5
title: GĐ5 [FE] ScriptEditorView báo đúng lỗi lưu và không mất chữ đang gõ
status: To Do
assignee: []
created_date: '2026-12-09T06:42:39Z'
labels:
  - writer
dependencies: []
parent_task_id: TASK-74
priority: medium
type: bug
ordinal: 444000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-72 tìm ra 4 lỗi ở màn soạn kịch bản nhưng chưa sửa vì file đang có thay đổi của phiên khác. Chỉ làm khi ScriptEditorView.tsx đã được commit.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 409 do kịch bản đã khoá hiện đúng lý do khoá, không hiện xung đột phiên bản chung
- [ ] #2 Tải phiên bản lỗi thì báo lỗi có nút thử lại, không gửi lưu
- [ ] #3 Tự động lưu lỗi 403/400/500 hiện thông báo và giữ trạng thái chưa lưu
- [ ] #4 Chữ gõ trong lúc đang lưu không bị đánh dấu đã lưu
- [ ] #5 Vitest cho từng trường hợp; typecheck và i18n:check xanh
<!-- AC:END -->
