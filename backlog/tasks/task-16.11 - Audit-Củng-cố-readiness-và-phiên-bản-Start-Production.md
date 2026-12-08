---
id: TASK-16.11
title: '[Audit] Củng cố readiness và phiên bản Start Production'
status: Done
assignee:
  - codex
created_date: '2026-12-01T05:51:23Z'
updated_date: '2026-12-07T05:24:17Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: medium
type: task
ordinal: 102000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-1.1/1.3/1.5; 1.2/1.4 tùy chọn. BC-04/05/06 chi phối thay đổi nghiệp vụ Script, Canon và Crowd. Phần UI Producer phối hợp task hợp nhất màn chương.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Không có bản Bible được gắn thì Gate không lấy bản khoá mới nhất của biến thể bất kỳ; bản đã khoá nhưng đã bị thay thế bị chặn (IMP-1.1)
- [x] #2 Bắt đầu sản xuất bắt buộc phiên bản script dự kiến (`ExpectedSubmittedVersionId` không còn tuỳ chọn); lệch phiên bản trả 409 (IMP-1.3)
- [x] #3 Có test PP-04, PP-06, PP-07, PP-08
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Chặn yêu cầu Start Production thiếu ID bản nộp trước khi ghi dữ liệu. Giữ lỗi xung đột khi phiên bản đã đổi. Kiểm tra luồng modal, lý do readiness từ API, quy tắc Era và Crowd theo BC-05/06. Chạy PP-04/06/07/08 theo phạm vi.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-1.1 chưa làm (`ChapterCastGate.cs:168-177,213` vẫn lùi về revision khoá mới nhất của mọi biến thể khi chưa gắn). IMP-1.3 chưa làm (`StartChapterProductionCommand.cs:30,91` vẫn cho `ExpectedSubmittedVersionId` null). IMP-1.5 làm dở: quyền Crowd tách sang TASK-39 (`BibleController.cs:516` cho Writer, Producer, Editor). Phần giải thích chặn biến thể phụ thuộc TASK-28.

2026-12-07 rà soát: viết lại AC, bỏ phần Crowd/Era vì đã xong: nút Crowd chỉ cho Writer (`BibleController.cs:605`, TASK-39 Done); giải thích chặn biến thể từ server đi theo TASK-28 (Done). IMP-1.1 chưa làm: không có bản gắn thì rơi về bản khoá mới nhất của biến thể bất kỳ (`ChapterCastGate.cs:168-177`). IMP-1.3 chưa làm: `ExpectedSubmittedVersionId` nullable, chỉ kiểm khi có (`StartChapterProductionCommand.cs:31,97`); FE đã gửi (`PreProductionTab.tsx:305`). Chưa kiểm danh sách mục miễn Crowd phía Producer ngoài chip ở `ScriptBibleSubTab.tsx:286`.

Kiểm tra bổ sung: chương cũ có bản đã nộp nhưng thiếu con trỏ vẫn bắt đầu được với đúng phiên bản và ghim phiên bản đó. Bộ test cuối đạt 270 ca backend Release, commit a6ef2bec.

07/12 gộp origin/trungkien với rà soát local: code studio (BE a6ef2bec) đã vào trungkien qua merge BE e7a64de9. IMP-1.1 xong: không gắn bản thì dùng biến thể mặc định (`GetDefaultVariantRevision` trong `ChapterCastGate.cs`), bản khoá đã bị thay thế chặn bắt đầu. IMP-1.3 xong: thiếu `ExpectedSubmittedVersionId` thì trả lỗi. Test PP-06/07 ở `ChapterCastGateTests`, khớp `TEST_COVERAGE_MATRIX.md`.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
IMP-1.1/1.3/1.5: Gate 1 bắt buộc ID bản nộp, giữ 409 cho phiên bản đã đổi, dùng biến thể mặc định khi thiếu binding và báo bản Canon thay thế cho binding tự suy ra. Màn Producer hiển thị lý do server và tên Quần chúng được miễn khóa. TASK-39 đã áp dụng quyền Writer. Xác minh PP-04/06/07/08 bằng 44 test backend Release và 33 test frontend. Typecheck và i18n đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
