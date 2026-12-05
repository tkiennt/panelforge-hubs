---
id: TASK-16.15.1
title: '[Audit] Đồng bộ tài liệu mục tiêu với các quyết định tháng 12'
status: Done
assignee: []
created_date: '2026-12-01T18:01:52Z'
updated_date: '2026-12-05T08:58:51Z'
labels: []
dependencies: []
parent_task_id: TASK-16.15
priority: high
type: docs
ordinal: 233000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các tài liệu mục tiêu đang lẫn quy tắc cũ về mở dịch, Producer, Publisher và các công đoạn ngoài phạm vi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Target Workflow và Implementation Plan phản ánh duyệt trang, cổng dịch theo trang, quyền Producer, Publisher theo Studio, bàn giao theo ấn bản và bỏ LibreTranslate.
- [x] #2 Các quyết định lịch sử được phân biệt với quy tắc mục tiêu, nhất là Pencil toàn chương và Final/monochrome.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Cập nhật Target Workflow và Implementation Plan theo quyết định đã chốt, đối chiếu quy tắc Pencil/Letter, Producer, bàn giao/Publisher và provider. Giữ báo cáo audit hiện trạng làm lịch sử; kiểm tra diff.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã cập nhật Target Workflow, Implementation Plan và bổ sung quyết định ngày 02/12 vào nhật ký Master Spec. Ghi rõ Producer vẫn duyệt, cổng dịch theo trang, Publisher theo Studio, bàn giao theo ấn bản, bỏ LibreTranslate và Final/monochrome ngoài phạm vi. Báo cáo audit giữ nguyên vai trò mốc hiện trạng. git diff --check đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
