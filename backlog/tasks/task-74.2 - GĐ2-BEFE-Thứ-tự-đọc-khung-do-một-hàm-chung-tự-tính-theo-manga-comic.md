---
id: TASK-74.2
title: GĐ2 [BE+FE] Thứ tự đọc khung do một hàm chung tự tính theo manga/comic
status: Done
assignee:
  - '@claude'
created_date: '2026-12-09T06:42:36Z'
updated_date: '2026-12-09T08:25:23Z'
labels:
  - artwork
dependencies: []
parent_task_id: TASK-74
priority: high
type: feature
ordinal: 441000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ba nơi tính thứ tự đọc (khung mẫu, tách khung OpenCV, tách khung Python) cho kết quả khác nhau và lệch spec §1.3 (ART-01). Kiên chốt 2026-12-09: một cách tính duy nhất, 2 loại manga (phải→trái) và comic (trái→phải); Artist không chỉnh tay; làm lại Pencil vẫn phải tải ảnh mới.
Về truyện Dọc, Kiên chốt: cuộn dọc chỉ là cách hiển thị cho người đọc, không ảnh hưởng logic sản xuất. Mọi series luôn có hướng trái hoặc phải để sản xuất. Hiện enum ReadingDirection trộn Dọc chung với hướng, và tạo series không phải manga đang mặc định ra Dọc, nên cần tách hướng sản xuất khỏi kiểu hiển thị.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Khối gom theo hàng (chồng nhau theo chiều dọc), hàng trên→dưới, trong hàng phải→trái với manga, trái→phải với comic
- [x] #2 Mọi nơi tạo hoặc đổi vị trí khung đều dùng cách tính này; thứ tự đọc client gửi lên bị bỏ qua
- [x] #3 FE chỉ hiển thị thứ tự đọc, không cho sửa tay
- [x] #4 Series có hướng sản xuất (trái/phải) tách riêng với kiểu hiển thị (trang/cuộn dọc); Dọc không ảnh hưởng thứ tự khung, tách khung hay khổ ảnh sản xuất
- [x] #5 Series Dọc hiện có được chuyển sang hướng trái→phải + hiển thị cuộn dọc, trình đọc web và mobile vẫn cuộn dọc như cũ
- [x] #6 Tạo series mới luôn có hướng trái hoặc phải; không còn mặc định ra Dọc
- [x] #7 Test cho manga, comic, hàng nhiều khung, khung lệch cao và series cuộn dọc
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox panelforge-agent-scene-gd2 (feature/scene-gd2-{be,fe,mobile}).

BE
1. Domain `Services/PanelReadingOrder.Compute(boxes, ReadingDirection)` theo spec §1.3: sắp theo y đỉnh, cùng hàng khi |cyA−cyB| < min(hA,hB)/2 với một khung trong hàng, hàng trên→dưới, trong hàng cx giảm (RightToLeft) / tăng (LeftToRight). Kèm `PanelReadingOrder.Apply(panels, direction)` đọc BoundingBox (normalized hoặc px) và gọi Panel.UpdateReadingOrder.
2. Áp dụng: PageLayoutReplacer tự tính lại ReadingOrder theo hướng của Series sau khi ghép theo PanelNumber (dùng chung cho ApplyFrameTemplate, ReplacePageLayout); ApplyFrameTemplate dùng hàm chung thay OrderForReading; UpdatePanelCoordinates + CreatePanel + AI ReviewSuggestion tính lại cả trang; bỏ ReadingOrder client gửi lên.
3. Bộ tách: OpenCvPanelSplitter + app.py chỉ trả toạ độ (sắp trên→dưới, không nhận hướng); SplitArtworkQuery lấy hướng của Series và đánh số bằng hàm chung, ánh xạ lại PanelOrder của bóng thoại.
4. Tách hướng/hiển thị: enum ReadingDirection chỉ còn RightToLeft|LeftToRight; enum mới ReaderLayout {Paged, VerticalScroll}, cột series.reader_layout. Migration: series + ai_workflow_runs reading_direction 'Vertical' → 'LeftToRight', series đó reader_layout = 'VerticalScroll'. CreateSeries: non-manga mặc định LeftToRight (+ VerticalScroll nếu Format Webtoon); Create/Update nhận readerLayout; đầu vào cũ "Vertical" được hiểu là LeftToRight + VerticalScroll. DTO series/catalog/reader thêm readerLayout. AI chọn khổ ảnh luôn StandardPage; ContentRules bỏ nhánh Vertical.
5. Test xUnit: hàm thứ tự (manga, comic, hàng nhiều khung, lệch cao, series cuộn dọc), CreateSeries, cập nhật test splitter/AI.

FE: kiểu ReadingDirection bỏ Vertical, thêm readerLayout; reader web/landing/modal cuộn dọc theo readerLayout; Series settings/create chọn hướng + kiểu hiển thị; bỏ gửi hướng cho split; i18n vi/en; Vitest.
Mobile: model đọc readerLayout để cuộn dọc.
Docs hub: master spec §1.3 + quyết định 2026-12-09.

Điều chỉnh: không ánh xạ đầu vào cũ "Vertical" (enum bỏ giá trị → 400); FE/mobile đổi cùng lúc nên không cần lớp tương thích.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
BE xong trong sandbox: Domain/Services/PanelReadingOrder.cs + Application Panels/Common/PageReadingOrder.cs; enum ReaderLayout + cột series.reader_layout, migration 20261209074639_SplitReadingDirectionAndReaderLayout (Vertical → LeftToRight + VerticalScroll, ai_workflow_runs Vertical → LeftToRight). IPanelSplitter bỏ tham số hướng; SplitArtworkQuery đánh số theo hướng Series và ánh xạ lại PanelOrder của bóng thoại; app.py bỏ rtl; expected.json parity chuyển sang một kết quả (trên→dưới). Đầu vào cũ 'Vertical' giờ bị 400 (enum không còn giá trị) — FE/mobile cập nhật cùng lúc. db/check_db_sync.ps1: DB local trống, không có ý nghĩa cho migration này. Spec: Master Spec Q54 + §1.3, plan 04 ART-01 ✅.

Merge local --no-ff into trungkien (not pushed): BE 234aac24 (feature 6ad5197d, 7171e438, test 0f66a57c), FE 1570129d (feature 95a74ac4), mobile d8b2225 (feature 61211e7). Before merging, GĐ3 was merged into the sandbox (BE 26039ebf, FE 015926f9). FE conflict in ReaderChapterView: took trungkien's version (the public web reader always scrolls vertically, so readerLayout is not needed there). Each trungkien tree is identical to its sandbox branch, which passed the checks.

Checks: dotnet build OK; xUnit for reading order/panel/series/split/TaskGrid/StageProgress/DeletePanel/ScriptLayoutLock/AiReviewScope: 164/164 pass. ChapterChangeTests now seeds series+chapter because UpdatePanelCoordinates recomputes reading order. FE typecheck OK; Vitest for 13 related files: 128/128 pass. i18n:check: new keys have vi/en parity; the remaining errors are missing keys production.cast.* and bible.overview.searchPlaceholder in files this task did not touch. Mobile: flutter analyze shows only old infos; reader_layout_test passes.

Pre-existing on trungkien, not from this task: PageCommentTests.ReworkHandler_* (4) fail with a NullReference at ReopenStageTask line 117 (TASK-74.1 audit log; the mock DB has no AuditLogs). Vitest StudioOverviewView/AiAssistPanel/aiComponents/PublicPreviewView fail on copy mismatches that already exist in HEAD.

Possible follow-up: mobile ComicManifest (offline package from the export) does not read readerLayout yet; OpenJson export already includes readerLayout. The FE client-side panelDetection still has a 'vertical' option that nothing passes any more.
<!-- SECTION:NOTES:END -->
