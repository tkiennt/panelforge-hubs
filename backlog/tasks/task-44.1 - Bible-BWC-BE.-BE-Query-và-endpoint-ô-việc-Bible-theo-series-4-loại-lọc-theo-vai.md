---
id: TASK-44.1
title: >-
  [Bible] BWC-BE. [BE] Query và endpoint ô việc Bible theo series (4 loại, lọc
  theo vai)
status: Done
assignee: []
created_date: '2026-12-05T08:05:06Z'
updated_date: '2026-12-05T09:03:52Z'
labels:
  - bible
  - be
dependencies: []
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: feature
ordinal: 344000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Every work surface needs one source of Bible work cells, so the counts on every screen match. Plan 18 §3 defines 4 kinds (ArtistDesign, EditorLock, WriterComplete, GateBlock), and §4 proposes the DTO and the endpoint `GET /api/series/{seriesId}/bible/work-cells?mine=`. The query must take a list of series so that BWC-BE-MW can call it once for the cross-studio My Work. The artist desk (TASK-41.3) still uses `design-queue`, so its contract must stay the same. Wait for Kiên's decision on Q-a (the "người phụ trách" field) before writing the "mine" rule for ArtistDesign. When done, write the API contract (route, DTO, sample JSON) into the implementation notes for the FE.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The endpoint returns cells of all 4 kinds following the rules in plan 18 §3, for Character/Location/Prop entries
- [x] #2 Crowd entries and chapters already frozen produce no cells
- [x] #3 An Editor who drew the concept does not get EditorLock as their own work, unless the series allows solo creator review
- [x] #4 mine=true returns only cells the caller's series role can act on; a non-member of the series gets 403/404
- [x] #5 The existing design-queue response is unchanged (regression test)
- [x] #6 Narrow unit tests for each kind and each edge case above pass; the API contract is written in the task notes
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 (session bible-be, worktree feature/bible-be-be → trungkien). BE commit `605578d7` feat(bible): derive bible work cells per series and in my work.

## Hợp đồng API (cho FE, TASK-44.3/44.4)

`GET /api/series/{seriesId}/bible/work-cells?mine=true|false` · quyền `[RequireWorkspaceRole]` (thành viên series; ngoài studio → 403, series không có → 404). Trả `BibleWorkCellDto[]` (camelCase, enum là chuỗi).

- `mine=false` (mặc định): mọi ô ArtistDesign/EditorLock/WriterComplete + GateBlock. `isMine` cho biết vai Series của người gọi làm được hay không.
- `mine=true`: chỉ ô `isMine=true`; không bao giờ có GateBlock.

```ts
type BibleWorkCellKind = 'ArtistDesign' | 'EditorLock' | 'WriterComplete' | 'GateBlock';
interface BibleWorkCellDto {
  kind: BibleWorkCellKind; isMine: boolean;
  workspaceId: string; seriesId: string; seriesTitle: string;
  entryId: string | null; revisionId: string | null;      // null với GateBlock; revisionId có thể null với WriterComplete (stub chưa có bản)
  entryName: string | null; category: 'Character'|'Location'|'Prop' | null;
  stageName: string | null; status: 'Draft'|'ConceptSubmitted'|'ReworkRequired' | null; versionNumber: number | null;
  reworkFeedback: string | null;
  conceptEventId: string | null; conceptArtistUserId: string | null; // chỉ EditorLock; gửi conceptEventId khi confirm
  conceptImageUrl: string | null;
  waitingChapterNumbers: number[];                         // chương chưa đóng băng đang chờ; GateBlock = [chương đó]
  panelUsages: { chapterNumber: number; pageNumber: number; panelNumber: number }[];
  chapterId: string | null; chapterNumber: number | null; chapterTitle: string | null; blockerCount: number | null; // chỉ GateBlock (số mục Bible chặn)
  earliestWaitingDueDate: string | null;                   // 'YYYY-MM-DD', TargetReleaseDate sớm nhất của chương đang chờ (Q-c, chỉ đọc)
  updatedAt: string;
}
```

Thứ tự: ArtistDesign (ReworkRequired trước) → EditorLock → WriterComplete → GateBlock (theo số chương); trong cùng loại: có chương chờ trước, chương nhỏ trước, mới cập nhật trước.

Ví dụ (Editor, `mine=true`):
```json
[{"kind":"EditorLock","isMine":true,"workspaceId":"5b0e…","seriesId":"9d2c…","seriesTitle":"Dragonball","entryId":"a1f3…","revisionId":"c77e…","entryName":"GOKU","category":"Character","stageName":"Thiếu niên","status":"ConceptSubmitted","versionNumber":2,"reworkFeedback":null,"conceptEventId":"e42b…","conceptArtistUserId":"0c19…","conceptImageUrl":"https://…/goku.png","waitingChapterNumbers":[3],"panelUsages":[{"chapterNumber":3,"pageNumber":1,"panelNumber":2}],"chapterId":null,"chapterNumber":null,"chapterTitle":null,"blockerCount":null,"earliestWaitingDueDate":"2026-12-20","updatedAt":"2026-12-05T08:12:00Z"}]
```
Ví dụ GateBlock (`mine=false`): `{"kind":"GateBlock","isMine":false,…,"entryId":null,"revisionId":null,"waitingChapterNumbers":[3],"chapterId":"77aa…","chapterNumber":3,"chapterTitle":"Giải đấu","blockerCount":2,"earliestWaitingDueDate":"2026-12-20",…}`

## Luật isMine (theo SeriesMembers.Role, spec D10)
- ArtistDesign: Artist của series (mục không stub/crowd, bản mới nhất mỗi giai đoạn ở Draft/ReworkRequired).
- EditorLock: Editor của series, trừ người là `ArtistUserId` của concept (Q20/BR-06) trừ khi `AllowSoloCreatorReview`.
- WriterComplete: Writer của series (mục IsStub, không crowd).
- GateBlock: không của ai (Q-d). Nguồn = `ChapterCastGate.EvaluateStartAsync` cho chương PreProduction chưa đóng băng, cùng nguồn với readiness/Tiền sản xuất.
- Producer/Owner không có dòng SeriesMember chuyên môn → không có ô nào `isMine`.

## Giả định đã chọn (plan 18 §8, Kiên chưa chốt)
- Q-a: KHÔNG thêm trường "người phụ trách"; ArtistDesign là của mọi Artist trong series.
- Q-b: ConceptSubmitted không tính là việc của Artist trong work-cells (thành EditorLock); `design-queue` giữ nguyên (vẫn trả ConceptSubmitted) cho bàn vẽ.
- Q-c: có `earliestWaitingDueDate` chỉ đọc, không lưu hạn riêng.
- Q-d: GateBlock chỉ ở `mine=false`, không vào /me/work.
- Q-e: ReworkRequired không phải việc của Writer.

## Thiết kế
`Features/Bible/Common/BibleDesignItems.cs` là nguồn chung (một lượt truy vấn cố định cho nhiều series) của `design-queue` và `BibleWorkCellBuilder` (`Features/Bible/Queries/GetBibleWorkCells/`). Không migration, không bảng mới, không trạng thái/vai mới.

Test: `GetBibleWorkCellsTests` (5) — 4 loại, crowd/thuật ngữ/chương đóng băng bị loại, lọc mine theo vai, Editor đã vẽ / AllowSoloCreatorReview, design-queue = ArtistDesign ∪ EditorLock, /me/work.
<!-- SECTION:NOTES:END -->
