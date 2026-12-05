---
id: TASK-32
title: '[Artist] Kiểm kích thước và tỉ lệ ảnh tải lên cho từng panel'
status: Done
assignee: []
created_date: '2026-12-03T07:59:35Z'
updated_date: '2026-12-05T09:01:15Z'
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
- [x] #1 Tải ảnh cho một panel có tỉ lệ lệch khung quá ngưỡng thì Artist thấy cảnh báo nêu panel và tỉ lệ kỳ vọng trước khi lưu
- [x] #2 Ảnh đúng tỉ lệ khung không bị hỏi thêm
- [x] #3 Artist vẫn chọn được giữ ảnh lệch sau khi đã thấy cảnh báo
- [x] #4 Chuỗi giao diện có đủ vi/en; có test cho ảnh đúng, rộng hơn và cao hơn khung
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien 7f81a17a (Codex, reviewed by Claude): before saving a panel image the desk compares the image ratio with the panel frame (same tolerance as the page check); a mismatch opens a warning naming the panel, expected and actual ratio, with keep/cancel. Pure helper isPanelImageAspectRatioMismatched in artistDeskSplit.ts with tests for equal/wider/taller. Same merge also lets the holder of a Submitted cell upload (TASK-38 follow-up). Artist tests 51/51, typecheck pass.
<!-- SECTION:FINAL_SUMMARY:END -->
