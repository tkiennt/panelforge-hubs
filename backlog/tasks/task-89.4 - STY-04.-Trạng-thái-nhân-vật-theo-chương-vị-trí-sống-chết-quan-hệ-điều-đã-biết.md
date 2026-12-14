---
id: TASK-89.4
title: >-
  STY-04. Trạng thái nhân vật theo chương: vị trí, sống chết, quan hệ, điều đã
  biết
status: To Do
assignee: []
created_date: '2026-12-14T07:10:47Z'
labels:
  - v3
  - STY
  - be
  - db
  - fe
milestone: m-0
dependencies:
  - TASK-91
  - TASK-87.4
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-89
priority: medium
type: feature
ordinal: 520000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bible đã theo dõi thời kỳ tạo hình của nhân vật theo chương, nhưng không có vị trí nhân vật trong chương, quan hệ giữa nhân vật, trạng thái bị thương/mất tích, hay điều nhân vật đã biết. Các mốc sống chết, có đạo cụ, biết bí mật hiện nằm trong DetailsJson (xem F4). Đề xuất dữ kiện có hiệu lực từ chương N (StoryFact, plan 32 §3), tách khỏi bản đồ thực thể Gate 1 để không làm lệch hash.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ghi được dữ kiện nhân vật có hiệu lực từ chương N (và tùy chọn đến chương M)
- [ ] #2 Các mốc sống chết, có đạo cụ, biết bí mật trong DetailsJson được chuyển sang, không mất dữ liệu
- [ ] #3 Lưới nhân vật × chương hiển thị trạng thái đang có hiệu lực
- [ ] #4 Sửa dữ kiện không làm đổi hash Gate 1 của chương đã gửi duyệt
- [ ] #5 Sửa sau Gate 1 theo quyết định STY-Q3
- [ ] #6 Test module bible và script xanh
<!-- AC:END -->
