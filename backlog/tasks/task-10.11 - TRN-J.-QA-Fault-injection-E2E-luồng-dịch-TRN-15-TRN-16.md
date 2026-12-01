---
id: TASK-10.11
title: TRN-J. [QA] Fault-injection + E2E luồng dịch (TRN-15, TRN-16)
status: To Do
assignee: []
created_date: '2026-11-30T06:41:55Z'
updated_date: '2026-12-01T05:52:54Z'
labels:
  - translation
  - qa
dependencies:
  - TASK-10.7
  - TASK-10.8
  - TASK-10.9
  - TASK-10.10
  - TASK-10.12
  - TASK-10.13
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: medium
type: task
ordinal: 68000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chạy test theo module (run_module_tests.ps1, không chạy full).
- Fault: tắt Gemini, giả lập 429/5xx/timeout, tắt container LibreTranslate, hết token, hết ký tự, request song song.
- E2E: Admin cấu hình provider + quota → Producer mở ấn bản, cấu hình Series → người được giao dịch nhanh/tinh chỉnh, sửa tràn chữ, nộp → Editor duyệt/trả sửa → Producer duyệt ấn bản → Publisher đặt giá + phát hành → Reader thấy ấn bản.
- Hồi quy: Reader, Catalog, Producer, Editor, lettering bản gốc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 UI không crash khi provider lỗi, vẫn dịch tay được
- [ ] #2 Quota không vượt khi chạy song song
- [ ] #3 E2E xanh, không hồi quy module liên quan
- [ ] #4 Không lộ secret
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.4/9.1. QA dịch sở hữu lỗi provider, retry dedupe, batch một phần và dịch tay; dùng provider giả lập.
<!-- SECTION:NOTES:END -->
