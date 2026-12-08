---
id: TASK-10.11
title: '[Bản dịch] TRN-J. [QA] Fault-injection + E2E luồng dịch (TRN-15, TRN-16)'
status: Done
assignee: []
created_date: '2026-11-30T06:41:55Z'
updated_date: '2026-12-05T08:54:40Z'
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
ordinal: 257000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chạy kiểm thử theo module translation. Giả lập provider tắt, 429, 5xx, timeout, quota ký tự/token cạn và các request đồng thời. Xác minh luồng từ Admin cấp quota/bật provider, Producer mở và cấu hình ấn bản, Letterer nhận và chấp nhận gợi ý, Editor trả sửa và duyệt trang, Producer nghiệm thu và bàn giao, Publisher định giá và phát hành, đến Reader truy cập đúng ngôn ngữ. Kiểm tra hồi quy Catalog, Reader, Producer, Editor và Lettering gốc. Provider hiện hành: Azure, Gemini và OpenAI.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 UI không crash khi provider lỗi, vẫn dịch tay được
- [x] #2 Quota không vượt khi chạy song song
- [x] #3 E2E xanh, không hồi quy module liên quan
- [x] #4 Không lộ secret
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Chạy chuỗi handler đầu-cuối với provider giả lập để kiểm chứng thao tác nhận/chấp nhận, dự phòng, nộp/duyệt, bàn giao và phát hành/Reader. Kết hợp test fault HTTP, quota đồng thời trên PostgreSQL và test giao diện theo module translation. Azure/Gemini/OpenAI thay bộ lỗi LibreTranslate cũ.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.4/9.1. QA dịch sở hữu lỗi provider, retry dedupe, batch một phần và dịch tay; dùng provider giả lập.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
225 backend tests theo module translation kèm hồi quy, gồm PostgreSQL thật và kiểm thử luồng nghiệp vụ qua handler với provider giả lập. 90 frontend tests module dịch và 11 frontend tests Reader/Series Reader đã qua; ca Reader đợi hiệu ứng ghi lượt xem hoàn tất. API/log quản trị kiểm tra không trả nội dung thoại hay khóa dịch. Chưa chạy provider thật hoặc nghiệm thu trên trình duyệt.
<!-- SECTION:FINAL_SUMMARY:END -->
