---
id: TASK-32
title: 'Artist: kiểm kích thước và tỉ lệ ảnh tải lên cho từng panel'
status: To Do
assignee: []
created_date: '2026-12-03T07:59:35Z'
labels:
  - artist
  - fe
dependencies: []
references:
  - panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx
  - TASK-17.1
priority: medium
type: enhancement
ordinal: 320000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi tải ảnh, hệ thống mới kiểm tỉ lệ ảnh so với cả trang (484c2c8c). Ảnh panel lệch tỉ lệ khung vẫn qua được và chỉ lộ ra khi ghép trang (hở hoặc méo khung). Nguồn: note chung #27. TASK-17.1 (đã Done) chỉ chuẩn hoá ánh xạ toạ độ ảnh ↔ trang, không kiểm theo panel.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Tải ảnh cho một panel có tỉ lệ lệch khung quá ngưỡng thì Artist thấy cảnh báo nêu panel và tỉ lệ kỳ vọng trước khi lưu
- [ ] #2 Ảnh đúng tỉ lệ khung không bị hỏi thêm
- [ ] #3 Artist vẫn chọn được giữ ảnh lệch sau khi đã thấy cảnh báo
- [ ] #4 Chuỗi giao diện có đủ vi/en; có test cho ảnh đúng, rộng hơn và cao hơn khung
<!-- AC:END -->
