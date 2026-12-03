---
id: TASK-17.5
title: >-
  SPL-05. [FE] Cho phép chỉnh khung/đỉnh đa giác và cắt lại cục bộ từ ảnh trang
  cho ca khó (pinwheel, inset, phá khung) + dọn PageArtworkWorkflow
status: Done
assignee: []
created_date: '2026-12-02T03:41:19Z'
updated_date: '2026-12-02T05:42:29Z'
labels:
  - artist
  - fe
  - panel-split
  - ux
dependencies:
  - TASK-17.1
  - TASK-17.4
  - TASK-17.6
references:
  - panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx
  - panelforge-fe/src/roles/artist/components/desk/PanelFrameOverlay.tsx
  - panelforge-fe/src/roles/artist/components/PageArtworkWorkflow.tsx
  - panelforge-fe/src/services/panel.service.ts
parent_task_id: TASK-17
priority: medium
type: enhancement
ordinal: 227000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nối khép kín luồng nhận diện 2 tầng (FE `panelDetection.ts` + BE `/api/pages/{pageId}/split-artwork`), bổ sung thao tác **"Cắt lại"** cho các bố cục khó (pinwheel chữ T, khung inset lồng nhau, nhân vật phá khung) ngay trên `ArtistDeskView` và dọn dẹp component thừa:
- **Phối hợp tự động FE -> BE ở bước `Pencil`:** Lần tách đầu chạy `detectPanelsFromSketchImage` trên trình duyệt; nếu kết quả trả về `<= 1` khung, tự động fallback gửi file sang `panelService.splitArtwork` (`OpenCvPanelSplitter`) và quy đổi kết quả về cùng chuẩn toạ độ trang (`SPL-01`).
- **Nút hành động gọn tên `"Cắt lại"` (EN: `"Re-cut"`, không dùng thuật ngữ kỹ thuật như "Quét sâu viền kín"):**
  + Nếu Họa sĩ đã chỉnh tay bố cục trên bàn vẽ (thêm khung inset, xoá/gộp khung, kéo cạnh hộp hoặc đỉnh đa giác `corners`), bấm **"Cắt lại"** chỉ xén lại ảnh từ `currentSketch` theo đúng các khung hiện có mà không chạy lại nhận diện làm mất chỉnh sửa tay.
  + Nếu Họa sĩ chưa chỉnh tay mà bấm **"Cắt lại"** sau lượt tách trình duyệt chưa ưng ý, gọi sang `panelService.splitArtwork` (OpenCV) để lấy gợi ý đường bao kín rồi xén ảnh.
- **Dọn code thừa:** Gỡ `PageArtworkWorkflow.tsx` (không còn mount) hoặc gom phần dùng chung về một module cắt duy nhất, cập nhật lại comment trong `ArtistDeskView.tsx` đúng thực tế.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ở bước Pencil, khi panelDetection trên trình duyệt trả về <= 1 khung thì hệ thống tự động fallback sang POST /api/pages/{pageId}/split-artwork và quy đổi đúng chuẩn toạ độ trang
- [ ] #2 Giao diện hiển thị nhãn gọn "Cắt lại" (không lộ thuật ngữ kỹ thuật): nếu Họa sĩ đã chỉnh khung/đỉnh corners thủ công thì cắt lại theo khung hiện tại; nếu chưa chỉnh tay thì thử tách lại qua /split-artwork
- [ ] #3 Hỗ trợ tạo khung con đè lên khung nền (inset) hoặc chỉnh cụm khung phá rãnh rồi bấm "Cắt lại" để lấy tranh đúng cho từng khung từ currentSketch
- [ ] #4 Gỡ bỏ hoặc hợp nhất dứt điểm PageArtworkWorkflow.tsx không còn gắn màn hình, đạt i18n song ngữ vi/en và có unit/component test cho nút "Cắt lại"
<!-- AC:END -->
