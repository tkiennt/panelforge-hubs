---
id: TASK-17.7
title: >-
  SPL-07. [BE] Cắt chia nhiều dải ảnh (multi-strip slicing) khi xuất chương
  Webtoon vượt giới hạn chiều cao JPEG
status: Done
assignee: []
created_date: '2026-12-02T03:41:23Z'
updated_date: '2026-12-02T04:28:22Z'
labels:
  - be
  - export
  - webtoon
  - panel-split
dependencies: []
references:
  - >-
    PanelForge_FA26SE251/src/PanelForge.Infrastructure/Exports/SkiaChapterExportRenderer.cs
documentation:
  - docs/note/plans/06_RELEASE_PLAN.md
parent_task_id: TASK-17
priority: medium
type: enhancement
ordinal: 225000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Giải quyết giới hạn không xuất được chương Webtoon dài (`MaxWebtoonHeight = 65_000px` của định dạng JPEG) tại `SkiaChapterExportRenderer.cs`:
- Hiện tại preset `WEBTOON` ghép toàn bộ các trang của chương thành 1 file JPEG duy nhất nên chương dài (> ~40 trang dọc) bị ném `InvalidOperationException`.
- Cải tiến: bổ sung cấu hình `maxStripHeight` (mặc định hợp lý vd `10000`–`16000px`, tối đa không quá `65000px`). Khi tổng chiều cao chương vượt `maxStripHeight`, tự động cắt chia dải ảnh dài thành nhiều strip đánh số thứ tự (`001.jpg`, `002.jpg`, ...) đóng gói trong file `.zip` (hoặc giữ 1 file `.jpg` nếu chỉ có 1 dải ngắn, thống nhất theo hợp đồng preset export); ưu tiên điểm cắt tại ranh giới trang hoặc hàng pixel đồng màu trắng/đen để không cắt ngang mặt nhân vật hay chữ thoại.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Chương Webtoon có tổng chiều cao vượt 65,000px vẫn xuất thành công thành các dải ảnh hợp lệ thay vì ném lỗi InvalidOperationException
- [ ] #2 Điểm cắt giữa các dải ưu tiên nằm ở ranh giới trang hoặc hàng nền đồng màu để hạn chế cắt đôi chữ/nhân vật
- [ ] #3 Không cấp phát một SKSurface khổng lồ chứa toàn bộ chương cùng lúc trong RAM mà render cuốn chiếu từng dải
- [ ] #4 Có unit test xuất chương Webtoon ngắn (1 dải) và chương dài vượt ngưỡng (nhiều dải)
<!-- AC:END -->
