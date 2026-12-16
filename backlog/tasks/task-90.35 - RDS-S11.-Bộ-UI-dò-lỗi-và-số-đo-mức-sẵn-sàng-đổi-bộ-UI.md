---
id: TASK-90.35
title: RDS-S11. Bộ UI dò lỗi và số đo mức sẵn sàng đổi bộ UI
status: To Do
assignee: []
created_date: '2026-12-16T05:52:22Z'
labels:
  - v3
  - RDS
  - fe
  - qa
  - sync
milestone: m-1
dependencies:
  - TASK-90.25
  - TASK-90.29
parent_task_id: TASK-90
priority: high
type: task
ordinal: 567000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cần một cách đo khách quan còn bao nhiêu phần giao diện chưa đổi theo bộ UI. Thêm một bộ dò lỗi chỉ ở dev (ví dụ data-kit='probe') gán mọi token --studio-* một màu dễ thấy; chụp các màn bằng Playwright, phần nào vẫn giữ màu cũ là phần chưa đồng bộ. Kèm số đo từ ui:debt: tỉ lệ chỗ tô màu đi qua token so với ghi cứng. Làm sớm để mỗi task gom sau thấy tiến độ, và là phép thử thật cho RDS-22a.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có bộ probe trong styles/themes, chỉ bật ở dev, qua được test hợp đồng
- [ ] #2 Script chụp các màn đại diện ở v2 và probe, xuất ảnh cạnh nhau
- [ ] #3 ui:debt --readiness in tỉ lệ token/ghi cứng theo vai và theo thư mục
- [ ] #4 Kết quả đo đầu tiên ghi vào plan 33 làm mốc
- [ ] #5 Không đổi hình bộ v2
<!-- AC:END -->
