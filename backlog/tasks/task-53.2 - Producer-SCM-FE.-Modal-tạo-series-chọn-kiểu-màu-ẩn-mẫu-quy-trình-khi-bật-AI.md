---
id: TASK-53.2
title: '[Producer] SCM-FE. Modal tạo series chọn kiểu màu, ẩn mẫu quy trình khi bật AI'
status: Done
assignee:
  - Codex
created_date: '2026-12-07T04:21:38Z'
updated_date: '2026-12-07T04:51:34Z'
labels:
  - producer
  - fe
dependencies: []
parent_task_id: TASK-53
priority: medium
type: enhancement
ordinal: 369000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần FE của TASK-53 cho modal tạo series (CreateSeriesModal). Dùng hợp đồng API ghi ở TASK-53.1: `colorMode` ('Monochrome' | 'FullColor' | 'ColorFirstPages') và `colorFirstPageCount`. Ô mẫu quy trình chỉ hiện khi AI sinh ảnh tắt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Modal tạo series có 3 lựa chọn màu; chọn màu trang đầu hiện ô nhập số trang (1-100)
- [x] #2 Mặc định theo định dạng: Manga không màu, Webtoon có màu, Producer đổi được
- [x] #3 Bật AI sinh ảnh thì ô mẫu quy trình ẩn và không gửi pipelineTemplateId
- [x] #4 Gửi colorMode và colorFirstPageCount khi tạo series
- [x] #5 Chuỗi giao diện đủ vi/en; test Vitest cho modal
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Codex chạy brief `.agy-briefs/codex-task-53-2.md` trong sandbox `panelforge-agent-task-53-2/panelforge-fe` (nhánh feature/task-53-2-fe). Sửa CreateSeriesModal (3 lựa chọn màu + ô N, ẩn select mẫu quy trình khi bật AI), StudioOverviewView.handleCreateSeries (gửi colorMode/colorFirstPageCount, bỏ pipelineTemplateId khi bật AI), series.service.ts (SeriesColorMode), locale workspace vi/en, test CreateSeriesModal.test.tsx. Claude review diff, chạy tsc + eslint + vitest đúng file đó, gộp vào trungkien.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 Claude: Codex (gpt-5.6-sol) commit 48f16f4f trong sandbox panelforge-agent-task-53-2; Claude review đủ diff (SeriesModals.tsx, StudioOverviewView.tsx, series.service.ts, workspace.json vi/en, CreateSeriesModal.test.tsx), gộp vào trungkien bằng 68c75434. Kiểm tra: npx tsc --noEmit xanh, vitest CreateSeriesModal.test.tsx 3/3. ESLint không chạy được: node_modules dùng chung có ESLint v10 không đọc .eslintrc.cjs (lỗi cấu hình sẵn có, không do task này).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Modal tạo series có 3 thẻ chọn kiểu màu (không màu / có màu / màu N trang đầu kèm ô nhập N 1-100). Chọn Manga thì mặc định không màu, Webtoon thì có màu, Producer đổi được. Bật AI sinh ảnh thì ẩn ô mẫu quy trình và không gửi pipelineTemplateId. Payload gửi colorMode, và colorFirstPageCount chỉ khi ColorFirstPages. Chuỗi vi/en ở workspace.json, có test Vitest. Commit 48f16f4f (Codex), merge 68c75434 trên trungkien, chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
