---
id: TASK-36
title: '[Producer] Đánh dấu trang màu ở modal Bắt đầu sản xuất'
status: To Do
assignee: []
created_date: '2026-12-03T08:00:23Z'
updated_date: '2026-12-07T04:51:47Z'
labels:
  - producer
  - pipeline
dependencies: []
references:
  - panelforge-fe/src/shared/views/studio-overview/SeriesModals.tsx
  - panelforge-fe/src/shared/modals/StartProductionModal.tsx
priority: medium
type: feature
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Truyện đen trắng thường có vài trang màu. Kiên chốt 03/12 (Master Spec, khối "Chốt bổ sung 2026-12-03"; mở lại BC-12 cho phần Color, stage Final vẫn ngoài phạm vi):

- Không cấu hình màu lúc tạo series hay chương, vì khi đó chưa biết số trang.
- Sau khi kịch bản và Series Bible đạt, modal Bắt đầu sản xuất (`StartProductionModal.tsx`) cho Producer đánh dấu cả chương hoặc 1, 2…N trang là trang màu.
- Chỉ trang màu sinh việc Color trên lưới việc V3. Việc Color giao được theo công đoạn (một người làm Color cho mọi trang màu) hoặc theo trang, kết hợp với cách chia việc hiện có để ra số việc của mỗi người.

Hiện tại BE tắt Color khi format chứa "MANGA" (`SeriesPipelineFactory.cs:68-73`), Producer chỉ chỉnh được cả stage. Nguồn: note chung #2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Modal Bắt đầu sản xuất cho Producer chọn cả chương hoặc từng trang là trang màu, lưu vào BE
- [ ] #2 BE chỉ sinh việc Color cho trang đã đánh dấu; chương không có trang màu thì không có việc Color
- [ ] #3 Producer giao việc Color theo công đoạn hoặc theo trang trên lưới việc
- [ ] #4 Không còn cấu hình màu ở modal tạo series
- [ ] #5 Test BE cho sinh việc Color theo trang và test FE cho modal
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 đối chiếu tài liệu: TRÁI với chốt 2026-12-02 trong Master Spec (dòng 74) và TARGET_WORKFLOW:74 — "Stage Final và cờ monochrome riêng nằm ngoài phạm vi đợt này" (BC-12). Hiện Color tắt theo heuristic format chứa "MANGA" (`SeriesPipelineFactory.cs:68-73`, audit ART-04). Làm draft này nghĩa là mở lại BC-12; cần Kiên quyết trước, nếu giữ ngoài phạm vi thì archive.

03/12 Kiên chốt hướng trên, chuyển từ Draft sang To Do. Cần làm rõ khi triển khai: đổi trang màu sau khi đã bắt đầu sản xuất có được không (kịch bản Frozen sau Gate 1).

05/12 tái cấu trúc backlog: liên quan TASK-16.11 (readiness Start Production), không đổi cha được qua MCP. Xem docs/note/BACKLOG_RESTRUCTURE_2026-12-05.md.

2026-12-07 (TASK-53, Kiên chốt): đổi phần chốt màu 2026-12-03. Kiểu màu giờ chọn khi tạo Series (Monochrome / FullColor / ColorFirstPages với N trang đầu mỗi chương), lưu ở Series.ColorMode / ColorFirstPageCount; không đánh dấu trang màu ở modal Bắt đầu sản xuất nữa. Lưới việc chỉ sinh việc Color cho trang màu. Ghi ở Nhật ký quyết định spec Q46. BE 2080135b + 2412a36d (merge 4529c788), FE 48f16f4f (merge 68c75434) trên trungkien.
<!-- SECTION:NOTES:END -->
