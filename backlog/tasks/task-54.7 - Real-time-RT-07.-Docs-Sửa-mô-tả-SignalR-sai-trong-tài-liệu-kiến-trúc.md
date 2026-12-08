---
id: TASK-54.7
title: '[Real-time] RT-07. [Docs] Sửa mô tả SignalR sai trong tài liệu kiến trúc'
status: Done
assignee:
  - '@codex'
created_date: '2026-12-07T04:22:47Z'
updated_date: '2026-12-07T04:52:02Z'
labels:
  - signalr
  - docs
dependencies:
  - TASK-54.2
  - TASK-54.3
parent_task_id: TASK-54
priority: low
type: docs
ordinal: 376000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tài liệu trong panelforge-hub/docs mô tả sai phần real-time, dễ làm người mới và agent làm sai: deployment-architecture.md ghi Caddy đổi /api/hubs/* thành /hubs/*, trong khi Caddyfile giữ nguyên đường dẫn và code map hub ở /api/hubs; PANELFORGE_CORE_FLOWS_AND_EXCEPTION_HANDLING_GUIDE.md mô tả hai sự kiện SignalR không tồn tại trong code (báo lỗi job export và báo số dư ví mới). Tài liệu cũng chưa có bảng hợp đồng sự kiện hiện hành.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 deployment-architecture.md mô tả đúng đường dẫn hub /api/hubs/* qua Caddy
- [x] #2 CORE_FLOWS guide không còn mô tả sự kiện SignalR không tồn tại, hoặc ghi rõ cơ chế thực tế (polling/thông báo) cho export và ví
- [x] #3 Tài liệu kiến trúc có bảng hợp đồng sự kiện: hub, route, sự kiện, payload, nơi phát, nơi nghe, cập nhật theo kết quả RT-02 và RT-03
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đối chiếu route, sự kiện và các nơi phát/nghe với mã. Sửa mô tả Caddy, export và ví.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kiểm tra tự động đối chiếu ba route, bốn sự kiện, payload StepRecorded, Caddy và cơ chế polling của xuất chương và ví. git diff --check đạt.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Cập nhật tài liệu triển khai và sơ đồ nghiệp vụ. Bảng kiến trúc mô tả nơi phát, nơi nghe và payload của cả bốn sự kiện.
<!-- SECTION:FINAL_SUMMARY:END -->
