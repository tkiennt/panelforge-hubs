---
id: TASK-10.10
title: >-
  [Bản dịch] TRN-I. [FE] Admin: provider dịch + quota dịch trong màn Cấu hình AI
  / Tài nguyên (TRN-17)
status: Done
assignee: []
created_date: '2026-11-30T06:41:55Z'
updated_date: '2026-12-05T08:54:36Z'
labels:
  - translation
  - frontend
  - admin
dependencies:
  - TASK-10.5
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 256000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dùng các màn Admin hiện có.
- Provider dịch: thêm khối Dịch thuật vào Cấu hình AI cho Azure Translator, Gemini và OpenAI. Admin bật/tắt, xem trạng thái, độ trễ, tình trạng cấu hình khóa và chạy kiểm tra. Ẩn giá trị khóa sau khi lưu.
- Quota dịch: Admin cấp hạn mức ký tự và token theo từng Studio tại Tài nguyên, nhập lý do và dùng audit RESOURCE_ALLOCATION_UPDATED hiện có.
- Tái sử dụng mục Quota dịch trong Chi tiết Studio từ TASK-10.4 để đọc mức dùng và giữ chỗ theo provider trong kỳ. Hạn mức và số dư Studio chỉ hiển thị một lần theo từng đơn vị. Mục này chỉ hiển thị số liệu vận hành.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Admin bật/tắt và kiểm tra provider dịch được
- [x] #2 Admin cấp quota ký tự/token cho từng Studio
- [x] #3 Không có raw key trong DOM/network/log
- [x] #4 typecheck + i18n:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo TASK-10.1 (1, 2, 3, 8): quota dịch nằm trong màn Tài nguyên hiện có (cùng storage, token AI, request) — 2 meter Ký tự dịch và Token; quota mặc định cho Workspace mới (đổi mặc định không đổi Workspace cũ); giảm dưới usage hiển thị Exhausted, không cho nhập số âm; lịch sử thay đổi qua audit có lý do.

Thêm khối trạng thái Azure/Gemini/OpenAI vào Cấu hình AI hiện có, dùng GET/PUT/test chỉ trao đổi metadata. Cấp hai meter dịch trong form tài nguyên Studio hiện có với lý do, 0 không giới hạn, trống giữ nguyên. Kiểm thử UI provider/quota và kiểm tra i18n.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.1. Admin bật/tắt và quản lý provider/quota, bảo vệ key và chỉ hiển thị trạng thái cấu hình. Admin không mở, phân công hoặc sửa ấn bản.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Admin bật/tắt và chạy câu mẫu Azure/Gemini/OpenAI trong Cấu hình AI, xem trạng thái và độ trễ. API chỉ trao đổi trạng thái khóa, khóa nằm trên máy chủ. Form Tài nguyên hiện có cấp hạn mức ký tự/token theo Studio, bắt buộc lý do. Test giao diện theo phạm vi, typecheck và i18n đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
