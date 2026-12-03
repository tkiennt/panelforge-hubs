---
id: TASK-17.6
title: >-
  SPL-06. [BE] Cứng hoá OpenCvPanelSplitter: kiểm magic bytes, chặn Pixel Bomb +
  downscale chuẩn hoá DPI, hỗ trợ Vertical và hoàn tất ART-13
status: Done
assignee: []
created_date: '2026-12-02T03:41:21Z'
updated_date: '2026-12-02T04:28:21Z'
labels:
  - be
  - panel-split
  - security
dependencies: []
references:
  - PanelForge_FA26SE251/src/PanelForge.API/Controllers/PagesController.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Pages/Queries/SplitArtwork/SplitArtworkQuery.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Infrastructure/ExternalServices/OpenCvPanelSplitter.cs
documentation:
  - docs/note/plans/04_ARTWORK_PLAN.md
parent_task_id: TASK-17
priority: high
type: enhancement
ordinal: 226000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cứng hoá an toàn bộ nhớ, bảo mật đầu vào và hoàn thiện parity cho endpoint `POST /api/pages/{pageId}/split-artwork` (`OpenCvPanelSplitter.cs`, kết hợp các việc còn mở của `ART-13`):
- **Kiểm magic bytes:** Dùng `AssetRules.DetectImageContentType` trên đầu stream/bytes thay vì chỉ tin `form.File.ContentType` do client gửi ở `PagesController.SplitArtwork`.
- **Chặn Decompression / Pixel Bomb & Downscale an toàn:** Kiểm tra kích thước ảnh trước/ngay khi đọc header hoặc giới hạn trần điểm ảnh tối đa (vd từ chối ảnh > 100MP với mã `400 Validation`); khi ảnh hợp lệ nhưng lớn hơn ngưỡng phân tích (vd cạnh dài > `2400px`), thu nhỏ bản `gray` về kích thước chuẩn để tìm contour/bubble rồi nhân tỉ lệ trả toạ độ về pixel ảnh gốc — giảm tiêu thụ RAM native từ hàng trăm MB xuống vài MB mỗi request và giúp kernel đóng `3x3` hoạt động nhất quán mọi DPI.
- **Hướng đọc & ngưỡng:** Hỗ trợ `ReadingDirection` đầy đủ (`RightToLeft`, `LeftToRight`, `Vertical`) thay vì chỉ `bool rightToLeft` (giữ tương thích ngược cho form cũ); hạ hợp lý `minArea` hoặc xét tỷ lệ cạnh cho khung hẹp có viền rõ.
- **Hoàn tất kiểm chứng Docker Linux (`ART-13`):** Xác nhận `OpenCvSharpExtern` không thiếu thư viện `.so` trong stage `runtime` của `Dockerfile`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 File giả mạo Content-Type nhưng sai magic bytes hoặc ảnh vượt trần tổng số pixel cho phép bị trả 400 Validation thay vì tiêu tốn hàng GB RAM
- [ ] #2 Ảnh độ phân giải lớn (vd 4000x6000px) được downscale nội bộ khi dò contour và trả toạ độ chính xác theo kích thước gốc
- [ ] #3 API hỗ trợ hướng đọc Vertical bên cạnh RTL/LTR (tương thích ngược với tham số rightToLeft hiện tại)
- [ ] #4 Có unit test cho SplitArtworkQuery + OpenCvPanelSplitter và xác nhận chạy thành công trong container Linux
<!-- AC:END -->
