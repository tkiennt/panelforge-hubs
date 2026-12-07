---
id: TASK-54.2
title: '[Real-time] RT-02. [BE] Sự kiện StepRecorded không gửi kèm nội dung đầu ra AI'
status: To Do
assignee: []
created_date: '2026-12-07T04:22:37Z'
labels:
  - signalr
  - be
  - ai
  - security
dependencies: []
parent_task_id: TASK-54
priority: low
type: enhancement
ordinal: 371000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
AiStreamPublisher gửi StepRecorded kèm outputJson cùng nhiều trường khác, trong khi FE (aiStream.service.ts, AiAssistPanel) chỉ dùng runId rồi gọi lại GET run để lấy dữ liệu. outputJson là trường nặng nhất và chứa nội dung chưa phát hành, nên việc đẩy nó qua hub vừa tốn băng thông vừa làm rò rỉ ở RT-01 nặng hơn. Thu payload về mức tín hiệu, dữ liệu đầy đủ vẫn đi qua API có kiểm quyền.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Payload StepRecorded không còn outputJson, errorMessage chi tiết hay trường nội dung nào khác ngoài định danh và trạng thái của bước/run
- [ ] #2 AI panel trên FE vẫn hiển thị đúng tiến độ và kết quả từng bước sau thay đổi
- [ ] #3 Hợp đồng sự kiện mới được ghi vào tài liệu kiến trúc trong panelforge-hub/docs
<!-- AC:END -->
