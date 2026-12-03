---
id: TASK-19
title: 'Editor UI v2: đồng bộ 2 cấp Studio/Series theo Producer v2'
status: In Progress
assignee: []
created_date: '2026-12-02T07:05:50Z'
updated_date: '2026-12-03T08:00:25Z'
labels:
  - editor
  - fe
  - ui
dependencies:
  - TASK-18
ordinal: 119000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 02/12: lên kế hoạch cải thiện Editor theo Producer v2. Kế hoạch: .agy-runs/editor-ref/EDITOR_UI_V2.md (vấn đề A–K đã xác minh trong code; cấu trúc 2 cấp; gom thành phần dùng chung NeedsYouPanel/SeriesCompactList/ChapterPicker/PipelineTab; 8 lượt, phân agy/Claude). Phụ thuộc: merge TASK-18 (Producer UI v2) vào trungkien trước.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
02/12: Lượt 1 (gom dùng chung §4: NeedsYouPanel, InlineRetry, SeriesCompactList, ChapterPicker, PipelineTab thống nhất, StageMiniBar/pipelineSummary) merged — d6ea4c80, đã sửa theo review (stage click giữ ?stage, summary bỏ công đoạn tắt + ô huỷ, gate theo vai, copy chỉ xem). Badge sidebar nhẹ chưa làm. Kế tiếp: lượt 2 (khung + cấp Studio) và 3 (cấp Series).

03/12 (kiểm note chung #15): Editor có 2 màn kịch bản tuỳ lối vào. Hàng đợi "Việc của tôi" (`EditorStudioOverview.tsx:433`, `targetToHref` E08) mở `chapters/:id/script/review` = `ScriptReviewView`; sidebar/tổng quan series (`EditorSeriesOverview.tsx:437`) mở `production?tab=script` = `roles/editor/views/production/ScriptTab.tsx` (chỉ có link "Mở màn duyệt đầy đủ"). Cần chọn một màn chuẩn và cho hai lối vào cùng dẫn về đó (sửa `targetToHref.ts:35-39` hoặc link sidebar).
<!-- SECTION:NOTES:END -->
