---
id: TASK-89.6
title: STY-06. Luật kiểm mạch truyện mới dựa trên tuyến truyện và trạng thái nhân vật
status: To Do
assignee: []
created_date: '2026-12-14T07:10:50Z'
labels:
  - v3
  - STY
  - be
  - consistency
milestone: m-0
dependencies:
  - TASK-89.3
  - TASK-89.4
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-89
priority: medium
type: feature
ordinal: 522000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi đã có tuyến truyện và dữ kiện nhân vật theo chương, kiểm nhất quán bằng luật code bắt được các lỗi rẻ mà chắc: nhân vật xuất hiện sau khi chết, ở hai nơi trong cùng chương, giải nút trước khi cài, tuyến truyện quá hạn giải quyết. Dùng lại vòng triage và lịch sử của ConsistencyFinding hiện có. Danh sách luật và mức ở plan 32 §4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các luật sống chết, đạo cụ, bí mật đọc dữ kiện nhân vật theo chương thay cho DetailsJson
- [ ] #2 Nhân vật ở hai địa điểm trong một chương không có dòng di chuyển cho ra cảnh báo
- [ ] #3 Mốc giải đứng trước mốc cài cho ra cảnh báo
- [ ] #4 Tuyến mở quá chương dự kiến cho ra cảnh báo và một tình huống cần xử lý
- [ ] #5 Chế độ kể (hồi tưởng, mơ, nói dối, tin đồn) được miễn như luật hiện có
- [ ] #6 Mỗi luật có unit test cả trường hợp báo và không báo
<!-- AC:END -->
