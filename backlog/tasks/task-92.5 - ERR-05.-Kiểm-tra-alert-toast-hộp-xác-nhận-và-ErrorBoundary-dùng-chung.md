---
id: TASK-92.5
title: ERR-05. Kiểm tra alert, toast, hộp xác nhận và ErrorBoundary dùng chung
status: To Do
assignee: []
created_date: '2026-12-14T08:12:08Z'
labels:
  - v3
  - ERR
  - audit
  - fe
milestone: m-0
dependencies: []
parent_task_id: TASK-92
priority: medium
type: spike
ordinal: 559000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chỉ kiểm tra, chưa sửa. shared/ui đã có Alert, Toast, ConfirmDialog; shared/components có ErrorBoundary dùng ở App, AppShell, FocusWorkspaceLayout. Vẫn còn khoảng 31 chỗ window.confirm và nhiều màn tự dựng khung báo lỗi riêng. Cần biết mỗi kiểu thông báo đang được dùng ở đâu và có nhất quán không.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Đếm và liệt kê chỗ dùng Alert, Toast, ConfirmDialog, window.confirm, window.alert và khung lỗi tự dựng
- [ ] #2 Kiểm tra toast: thời gian hiển thị, xếp chồng, trùng lặp khi bấm lại, có aria-live
- [ ] #3 Kiểm tra Alert lỗi có role=alert, đọc được bằng trình đọc màn hình
- [ ] #4 Thử làm sập một component: ErrorBoundary hiện gì, có nút tải lại, có mất dữ liệu đang gõ không
- [ ] #5 Đề xuất quy tắc dùng từng kiểu, ghi vào báo cáo ERR, không sửa code
<!-- AC:END -->
