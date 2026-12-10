---
id: TASK-77.10
title: >-
  [Màn 4 cấp] CUX-10. [BE] Seed dev không còn chương Đang sản xuất với kịch bản
  bản nháp
status: To Do
assignee: []
created_date: '2026-12-10T09:10:44Z'
labels:
  - be
  - seed
dependencies: []
parent_task_id: TASK-77
priority: low
type: chore
ordinal: 478000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Seed dev có trạng thái không thể đạt qua Gate 1, làm lẫn kết quả kiểm UI. One Piece Ch.1, Ch.3, Ch.4 đang `InProduction` nhưng kịch bản vẫn `Draft`, Writer còn mở bàn viết sửa được, và Tổng quan series ghi "Sản xuất" cạnh "Kịch bản cần viết". Tiêu đề chương seed lặp số chương ("Chương 3: Hải Trình…" trên chương số 3), có chữ không dấu ("Chuong 1: Neo Tokyo Khoi Dau"). Ngoài ra ba tài khoản seed không có ô nào ở trạng thái Cần sửa, nên chưa kiểm được luồng trả sửa theo khung trên màn người đóng góp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không chương seed nào ở InProduction mà kịch bản chưa Frozen
- [ ] #2 Tiêu đề chương seed không lặp số chương và có dấu tiếng Việt
- [ ] #3 Mỗi tài khoản seed artist và letterer có ít nhất một ô Cần sửa có yêu cầu sửa theo khung
- [ ] #4 Seed chạy lại trên DB trống không lỗi
<!-- AC:END -->
