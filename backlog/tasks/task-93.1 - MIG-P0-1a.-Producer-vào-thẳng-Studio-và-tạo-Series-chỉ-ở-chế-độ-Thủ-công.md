---
id: TASK-93.1
title: MIG-P0-1a. Producer vào thẳng Studio và tạo Series chỉ ở chế độ Thủ công
status: Done
assignee:
  - claude-mig-p0-1
created_date: '2026-12-16T08:07:22Z'
updated_date: '2026-12-18T17:52:16Z'
labels:
  - v3
  - MIG
  - P0
  - be
  - fe
  - producer
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 569000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bước đầu luồng V3. Spec V3 §6.3 (X12, X12a) ẩn chế độ AI DraftPerStep tới khi làm chế độ AI, nhưng CreateSeries vẫn nhận nó và hộp tạo Series vẫn cho chọn. Producer chỉ có một Studio vẫn phải chọn Studio mỗi lần đăng nhập. Gồm plan 32 STY-15 (BE), plan 33 RDS-V03, RDS-V12 (FE).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 CreateSeries và UpdateSeries trả 400 khi nhận DraftPerStep; Series cũ đang ở DraftPerStep vẫn đọc được
- [x] #2 Hộp tạo Series không còn lựa chọn AI
- [x] #3 Producer có đúng một Studio đăng nhập xong vào thẳng /workspaces/{id}; có nhiều Studio thì giữ màn chọn
- [x] #4 Chuỗi song ngữ vi/en; test đơn vị của file đụng tới xanh
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox: panelforge-agent-mig-p0-1 (feature/mig-p0-1-be, feature/mig-p0-1-fe), không merge/push.
1. BE STY-15: CreateSeriesCommand/UpdateSeriesCommand trả Validation (HTTP 400) khi AiImageLevel = DraftPerStep; SeriesController chỉ chuyển DraftPerStep từ body vào command (mức khác vẫn bỏ qua như cũ). Test SeriesCommandTests: ca SuggestOnly thay DraftPerStep, thêm 2 ca 400 (create, update; Series cũ DraftPerStep giữ nguyên).
2. FE RDS-V12: bỏ DraftPerStep khỏi kiểu AiImageLevel (series.service.ts), chuỗi levelDraftPerStep vi/en, mọi nhánh UI; giá trị lạ từ Series cũ hiện nhãn trung tính. Hộp tạo Series chỉ Thủ công.
3. FE RDS-V03: resolveMemberLanding trả /workspaces/{id} khi Producer có đúng 1 Studio; nhiều/không có Studio giữ /workspaces. Test memberLanding.test.ts.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
BE xong: commit 20894753 (feature/mig-p0-1-be). Hợp đồng API: POST /api/workspaces/{workspaceId}/series và PUT /api/series/{seriesId} với body aiImageLevel = "DraftPerStep" (hoặc 2) → 400 { error }. Các mức khác vẫn bị bỏ qua (Series mới luôn Off). GET Series cũ ở DraftPerStep vẫn trả aiImageLevel = DraftPerStep. Test SeriesCommandTests 23/24 xanh; ca hỏng CreateSeries_WithoutTemplate_FallbackPipelineAssignsReviewAndApprovedToEditor (stage review IsEnabled) có sẵn trên trungkien, không liên quan.

Chưa làm phần 'đánh dấu deprecated AiPageReviewRules/ChapterLockGate' của plan 32 STY-15: ngoài AC task này; [Obsolete] sẽ sinh warning ở nhiều chỗ gọi.

FE xong: 92f2fc07 (feature/mig-p0-1-fe). AiImageLevel = 'Off' | 'SuggestOnly'; bỏ levelDraftPerStep (features.json) và aiSeriesNote (common.json) vi/en; StartProductionModal bỏ nhánh AI và lời gọi getSeriesById (prop seriesId giữ trong interface cho caller). resolveMemberLanding: 1 Studio → /workspaces/{id} cho mọi vai; ≥2 Studio: Producer giữ /workspaces, vai khác /my-work. Hộp tạo Series vốn không có lựa chọn AI; thêm test khẳng định. E2E 04 mở thẳng /workspaces nên không cần sửa.

Kiểm: tsc xanh; vitest memberLanding, StartProductionModal, CreateSeriesModal, ArtistDeskView xanh; i18n:check xanh. Chưa merge vào trungkien, chưa push (session điều phối merge).

Đã merge vào trungkien (chưa push): BE 92d1f622, FE a9c27af9.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã merge vào trungkien (BE 92d1f622, FE a9c27af9). Đối chiếu AC với code ngày 2026-12-19: handler tạo và sửa Series chặn DraftPerStep, FE vào thẳng Studio khi chỉ có một. Test memberLanding xanh; SeriesCommandTests còn một ca hỏng có sẵn (CreateSeries_WithoutTemplate_FallbackPipelineAssignsReviewAndApprovedToEditor).
<!-- SECTION:FINAL_SUMMARY:END -->
