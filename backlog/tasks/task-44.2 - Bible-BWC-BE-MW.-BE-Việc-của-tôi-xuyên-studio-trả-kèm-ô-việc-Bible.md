---
id: TASK-44.2
title: '[Bible] BWC-BE-MW. [BE] Việc của tôi xuyên studio trả kèm ô việc Bible'
status: Done
assignee: []
created_date: '2026-12-05T08:05:10Z'
updated_date: '2026-12-05T09:03:55Z'
labels:
  - bible
  - be
  - my-work
dependencies:
  - TASK-44.1
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: feature
ordinal: 345000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
`GET /api/me/work` currently returns only V3 grid lots, the Editor's review queue, and the Writer's script chapters. People whose only work is Bible work (an Artist drawing concepts before Gate 1) see an empty screen. Add the optional field `bibleCells` (only cells that are "mine") to each studio, using the BWC-BE query once for all of the user's series. Adding it must not break existing clients. Depends on BWC-BE (query and DTO).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Each studio in /api/me/work has bibleCells with the caller's own cells; old clients that do not read this field keep working
- [x] #2 A studio where the user has only Bible work is still returned
- [x] #3 The number of DB queries does not grow with the number of series (one batch call for all series)
- [x] #4 Narrow unit test for GetMyWork covering the Artist with only Bible work and the Editor who drew the concept
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 (session bible-be). BE commit `605578d7` (cùng commit với TASK-44.1).

## Hợp đồng API
`GET /api/me/work` (không đổi route/quyền). `MyWorkStudioDto` thêm trường cuối, tuỳ chọn:
```ts
interface MyWorkStudioDto {
  workspaceId: string; workspaceName: string; lots: MyTaskLotDto[]; reviewQueue: TaskGridReviewItemDto[];
  scriptChapters?: MyScriptChapterDto[] | null;
  bibleCells?: BibleWorkCellDto[] | null;   // MỚI: chỉ ô isMine=true, cùng DTO và cùng thứ tự với GET /api/series/{id}/bible/work-cells?mine=true (TASK-44.1)
}
```
- Không có GateBlock (plan 18 Q-d). Mỗi ô có `seriesId/seriesTitle/workspaceId` để FE nhóm theo series.
- Studio chỉ có việc Bible (vd. Artist vẽ concept trước Gate 1) vẫn được trả (`lots=[]`, `bibleCells=[...]`).
- Client cũ không đọc `bibleCells` vẫn chạy (trường thêm cuối record).

## Hiệu năng
Một truy vấn lấy các series mà người gọi giữ vai Artist/Editor/Writer trong các studio của họ, rồi `BibleWorkCellBuilder.BuildAsync` một lần cho tất cả (series, series_members, series_bibles, bible_entries+revisions, chapters, bindings, panel variants — số truy vấn cố định, không theo số series).

Test: `GetBibleWorkCellsTests.MyWork_ReturnsStudioWithOnlyBibleWork_AndMatchesSeriesCells` (Artist chỉ có việc Bible thấy studio, ô khớp endpoint series; Editor thấy EditorLock; Editor đã vẽ concept không có ô; Producer không có ô). `TaskGridHandlerTests.MyWork_*` thêm DbSet Bible rỗng vào mock.
<!-- SECTION:NOTES:END -->
