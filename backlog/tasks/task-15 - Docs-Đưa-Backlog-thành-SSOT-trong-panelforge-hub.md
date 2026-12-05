---
id: TASK-15
title: '[Docs] Đưa Backlog thành SSOT trong panelforge-hub'
status: Done
assignee:
  - Codex
created_date: '2026-12-01T05:32:16Z'
updated_date: '2026-12-05T08:56:52Z'
labels: []
dependencies: []
documentation:
  - panelforge-hub/.agents/AGENTS.md
modified_files:
  - .agents/AGENTS.md
  - .gitignore
  - .mcp.json
  - AGENTS.md
  - CLAUDE.md
  - README.md
  - docs/note/BACKLOG_WORKFLOW.md
  - backlog/
priority: high
type: docs
ordinal: 236000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Backlog hiện nằm ngoài các repository được chia sẻ nên team và AI Agent không có cùng một nguồn công việc sau khi clone. Cần đặt toàn bộ dữ liệu backlog trong repository hub để theo dõi và cộng tác qua GitHub.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Toàn bộ task, draft, document và cấu hình Backlog hiện có được lưu trong repository panelforge-hub mà không mất dữ liệu
- [x] #2 Quy tắc Agent chỉ rõ panelforge-hub/backlog là nguồn Backlog duy nhất và yêu cầu đọc hướng dẫn Backlog đầu phiên
- [x] #3 Cấu hình và tài liệu thiết lập cho phép team mở workspace SEP490 nhưng thao tác Backlog trên panelforge-hub
- [x] #4 Các thay đổi Backlog và rule được commit và push lên GitHub mà không đưa các thay đổi không liên quan vào commit
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Chuyển working copy của hub khỏi nhánh protected sang nhánh công việc dựa trên origin/main và bảo toàn thay đổi chưa commit hiện có. 2. Di chuyển toàn bộ backlog gốc vào panelforge-hub/backlog, cập nhật cấu hình MCP workspace để trỏ tới hub. 3. Bổ sung quy tắc Backlog SSOT trong bộ rule dùng chung và tài liệu hướng dẫn team. 4. Kiểm tra số lượng/dữ liệu, chỉ stage file đúng phạm vi, commit và push nhánh công việc lên GitHub.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đã di chuyển 90 task, 1 draft, 5 document và config vào hub; Backlog CLI overview đọc được 90 task từ vị trí mới. Đã thêm entrypoint/rule Agent, cấu hình MCP và hướng dẫn team; root workspace MCP cục bộ đã trỏ sang panelforge-hub.

Commit ae1a557 đã push thành công lên origin/codex/backlog-hub-ssot; staging được giới hạn theo đường dẫn và không chứa docs/audit hay thay đổi người dùng khác.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã chuyển Backlog.md từ root workspace vào panelforge-hub để team dùng chung qua GitHub; thêm rule Agent, entrypoint AGENTS.md, cấu hình MCP, ignore runtime locks và tài liệu thiết lập. Xác minh Backlog CLI đọc đủ 90 task, 1 draft, 5 document; doctor không phát hiện ID trùng, dependency tự tham chiếu hoặc chu kỳ. Đã push nhánh codex/backlog-hub-ssot; cần merge nhánh này theo quy trình bảo vệ để Backlog xuất hiện trên main.
<!-- SECTION:FINAL_SUMMARY:END -->
