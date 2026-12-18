---
id: TASK-88.1
title: UHC-00. Bảng việc cần xử lý và job quét định kỳ dùng chung
status: Done
assignee: []
created_date: '2026-12-14T07:09:32Z'
updated_date: '2026-12-18T11:09:13Z'
labels:
  - v3
  - UHC
  - be
  - db
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
parent_task_id: TASK-88
priority: high
type: feature
ordinal: 511000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nhắc việc hiện nay (SendAssignmentReminders, chạy 15 phút) chống gửi trùng bằng so nguyên văn nội dung thông báo, mỗi sự việc chỉ báo quá hạn một lần, có hai khoá cấu hình lệch nhau và chạy nhiều instance sẽ gửi trùng. Các nhóm UHC-01..04 cần một nền chung: một bản ghi cho mỗi tình huống (có nhắc lại, leo thang, đánh dấu đã xử lý) và một job quét. Nguyên tắc: job chỉ thêm hoặc đóng bản ghi tình huống, không đổi dữ liệu nghiệp vụ. Chi tiết plan 31 §2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mỗi tình huống đang mở chỉ có một bản ghi, kể cả khi job chạy song song
- [x] #2 Bản ghi có mốc phát hiện, lần báo gần nhất, số lần báo, người và cách xử lý
- [x] #3 Khi điều kiện hết, bản ghi tự đóng mà không đổi dữ liệu nghiệp vụ
- [x] #4 Nhắc việc hiện có (phiếu sửa, lô quá hạn, ô bị ngâm) chuyển sang nền mới, không mất loại nhắc nào
- [x] #5 Cấu hình ngưỡng nằm một chỗ, bỏ cặp khoá lệch nhau
- [x] #6 Migration chỉ chạy khi Kiên cho phép; có test cho chống trùng và tự đóng
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
2026-12-18 merged into BE trungkien (merge of Codex 4326d7fa). attention_items table with partial unique index on (kind, subject_type, subject_id) WHERE resolved_at IS NULL; ScanAttentionItemsCommand opens, renotifies (AttentionOptions.RenotifyHours) and auto-closes items, tolerating unique-index races; AttentionScanWorker replaces AssignmentReminderWorker; detectors ChangeRequest, Lot, CellsStale, ThreadOverdue (89.6 AC#4); ResolveAttentionItemCommand writes AuditLog. Config moved to one section `Attention`. Migration 20261218104113_AddAttentionItems created, NOT applied to any DB (needs Kiên's OK). Unit suite: no new failures vs base efcb6905.
<!-- SECTION:FINAL_SUMMARY:END -->
