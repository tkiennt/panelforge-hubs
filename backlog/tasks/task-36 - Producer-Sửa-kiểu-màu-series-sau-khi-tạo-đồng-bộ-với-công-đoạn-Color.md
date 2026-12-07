---
id: TASK-36
title: '[Producer] Sửa kiểu màu series sau khi tạo, đồng bộ với công đoạn Color'
status: Done
assignee:
  - '@Claude'
created_date: '2026-12-03T08:00:23Z'
updated_date: '2026-12-07T05:15:51Z'
labels:
  - producer
  - pipeline
dependencies: []
references:
  - panelforge-fe/src/shared/views/studio-overview/SeriesModals.tsx
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Series/Commands/UpdateSeries/UpdateSeriesCommand.cs
priority: medium
type: feature
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Viết lại 2026-12-07 sau TASK-53 (spec Q46). Bản cũ (đánh dấu trang màu ở modal Bắt đầu sản xuất) bị thay: kiểu màu chọn khi tạo Series (Monochrome / FullColor / ColorFirstPages với N trang đầu mỗi chương), lưới việc chỉ sinh việc Color cho trang màu. Đã có ở TASK-53.

Phần còn thiếu:
- Producer chưa đổi được kiểu màu sau khi tạo: modal Sửa series không có ô màu, PUT /api/series/{id} không nhận colorMode.
- Hai nguồn sự thật lệch nhau: Series.ColorMode và công đoạn Color bật/tắt trong cấu hình quy trình. Producer tắt Color ở cấu hình quy trình thì ColorMode vẫn là có màu và ngược lại.
- Pipeline dự phòng (studio không có mẫu quy trình mặc định) không có công đoạn Color, nên chọn có màu vẫn không có việc Color.

Đổi kiểu màu khi chương đã sản xuất: theo cách bật/tắt công đoạn hiện có. Tắt màu bị chặn (409) nếu công đoạn Color đã có ô được giao; ô Color chưa giao của trang không còn là trang màu bị huỷ ngay; trang mới thành trang màu có việc Color ở lần "Sinh / Đồng bộ ô" sau.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 PUT series nhận colorMode và colorFirstPageCount; ColorFirstPages thiếu hoặc sai N trả 400
- [x] #2 Đổi kiểu màu bật/tắt công đoạn Color theo kiểu; tắt khi Color đã có ô được giao trả 409; pipeline không có công đoạn Color mà chọn có màu trả 400
- [x] #3 Ô Color chưa giao của trang không còn là trang màu bị huỷ khi đổi kiểu màu
- [x] #4 Bật/tắt công đoạn Color ở cấu hình quy trình cập nhật ColorMode của Series (tắt → không màu, bật khi đang không màu → có màu)
- [x] #5 Pipeline dự phòng có công đoạn Color (tắt khi không màu)
- [x] #6 Modal Sửa series có 3 lựa chọn màu dùng chung với modal tạo series, gửi colorMode/colorFirstPageCount
- [x] #7 Test BE cho đổi kiểu màu và đồng bộ công đoạn; test FE cho modal Sửa series
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Một agent (Claude), sandbox panelforge-agent-task-36 (feature/task-36-be, feature/task-36-fe), gộp vào trungkien, không push.
BE: UpdateSeriesCommand/Request thêm ColorMode, ColorFirstPageCount; handler nạp pipeline, bật/tắt Color (kiểm StageInUseOnGrid, MoveGateOffDisabledStage, huỷ ô chưa giao, RebuildTransitions), SetColorMode, huỷ ô Color chưa giao của trang > N; controller trả 409 khi Conflict. UpdatePipelineStage: bật/tắt stage slug color cập nhật Series.ColorMode. SeriesPipelineFactory: fallback thêm Color sau Ink. Test SeriesCommandTests + test UpdatePipelineStage.
FE: tách SeriesColorModeField trong SeriesModals.tsx dùng cho Create và Edit; EditSeriesModal thêm prop tuỳ chọn; StudioOverviewView giữ state màu khi sửa, gửi trong updateSeries; series.service UpdateSeriesRequest thêm 2 trường; test Vitest.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 đối chiếu tài liệu: TRÁI với chốt 2026-12-02 trong Master Spec (dòng 74) và TARGET_WORKFLOW:74 — "Stage Final và cờ monochrome riêng nằm ngoài phạm vi đợt này" (BC-12). Hiện Color tắt theo heuristic format chứa "MANGA" (`SeriesPipelineFactory.cs:68-73`, audit ART-04). Làm draft này nghĩa là mở lại BC-12; cần Kiên quyết trước, nếu giữ ngoài phạm vi thì archive.

03/12 Kiên chốt hướng trên, chuyển từ Draft sang To Do. Cần làm rõ khi triển khai: đổi trang màu sau khi đã bắt đầu sản xuất có được không (kịch bản Frozen sau Gate 1).

05/12 tái cấu trúc backlog: liên quan TASK-16.11 (readiness Start Production), không đổi cha được qua MCP. Xem docs/note/BACKLOG_RESTRUCTURE_2026-12-05.md.

2026-12-07 (TASK-53, Kiên chốt): đổi phần chốt màu 2026-12-03. Kiểu màu giờ chọn khi tạo Series (Monochrome / FullColor / ColorFirstPages với N trang đầu mỗi chương), lưu ở Series.ColorMode / ColorFirstPageCount; không đánh dấu trang màu ở modal Bắt đầu sản xuất nữa. Lưới việc chỉ sinh việc Color cho trang màu. Ghi ở Nhật ký quyết định spec Q46. BE 2080135b + 2412a36d (merge 4529c788), FE 48f16f4f (merge 68c75434) trên trungkien.

2026-12-07 Claude: viết lại task sau TASK-53/Q46; AC cũ (đánh dấu trang màu ở modal Bắt đầu sản xuất) không còn áp dụng.

2026-12-07 Claude: BE ce5d6b2c (merge 106c3674), FE 9971c6ab (merge b0cfe8a7) trên trungkien, chưa push. Kiểm tra: dotnet test lọc SeriesTests/SeriesPipeline/TaskGrid/DemoPipelineSeeder 149/149 sau khi gộp (có UpdateSeriesColorModeTests: tắt màu huỷ ô chưa giao, 409 khi Color đã giao, N trang đầu huỷ ô trang > N, N sai bị từ chối, pipeline không có Color, bật/tắt Color ở cấu hình quy trình đổi ColorMode); npx tsc --noEmit sạch; vitest EditSeriesModal + CreateSeriesModal 6/6. Xem trên app local (Vite trên trungkien): modal Chỉnh sửa Series hiện 3 lựa chọn màu, chọn Màu vài trang đầu hiện ô số trang; chưa bấm Lưu vì API đang chạy là bản build cũ (chưa có migration AddSeriesColorMode và trường mới). FE chỉ gửi colorMode khi Producer đổi. ESLint không chạy được (ESLint v10 trong node_modules).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Producer đổi được kiểu màu sau khi tạo series ở modal Chỉnh sửa Series (dùng chung ô chọn màu với modal tạo). PUT /api/series/{id} nhận colorMode/colorFirstPageCount. Kiểu màu và công đoạn Color luôn khớp nhau: đổi kiểu màu thì bật/tắt Color (409 nếu Color còn ô đã giao, 400 nếu quy trình không có Color), ô Color chưa giao của trang không còn màu bị huỷ ngay; bật/tắt Color ở cấu hình quy trình cũng đổi ColorMode. Pipeline dự phòng có Color sau Ink (tắt khi không màu). BE ce5d6b2c, FE 9971c6ab, gộp vào trungkien, chưa push. Test hẹp xanh; chưa thử lưu đầu-cuối vì API local chạy bản cũ, cần restart API + chạy migration.
<!-- SECTION:FINAL_SUMMARY:END -->
