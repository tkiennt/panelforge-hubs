---
id: TASK-92.5
title: ERR-05. Kiểm tra alert, toast, hộp xác nhận và ErrorBoundary dùng chung
status: In Progress
assignee: []
created_date: '2026-12-14T08:12:08Z'
updated_date: '2026-12-25T07:59:05Z'
labels:
  - v3
  - ERR
  - audit
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
  - docs/audit/err-2026-12/APPENDIX.md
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
- [x] #1 Đếm và liệt kê chỗ dùng Alert, Toast, ConfirmDialog, window.confirm, window.alert và khung lỗi tự dựng
- [x] #2 Kiểm tra toast: thời gian hiển thị, xếp chồng, trùng lặp khi bấm lại, có aria-live
- [ ] #3 Kiểm tra Alert lỗi có role=alert, đọc được bằng trình đọc màn hình
- [ ] #4 Thử làm sập một component: ErrorBoundary hiện gì, có nút tải lại, có mất dữ liệu đang gõ không
- [x] #5 Đề xuất quy tắc dùng từng kiểu, ghi vào báo cáo ERR, không sửa code
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Quét nơi dùng từng kiểu thông báo, đọc Alert, Toast, ToastContext, ConfirmContext, ErrorBoundary. Ghi vào REPORT.md §5 và APPENDIX.md mục E.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25, chỉ đọc tĩnh. Alert 359, gọi toast 240, ConfirmDialog 16, confirm() 35, window.confirm 1 (dự phòng), window.alert 0, role=alert tự dựng 52. 29 chỗ nghi báo trùng, mới đọc kỹ một phần (ghi rõ trong §5). Còn thiếu: #3 Alert có role=alert trong mã nhưng chưa nghe thử bằng trình đọc màn hình; #4 chưa làm sập component.
<!-- SECTION:NOTES:END -->
