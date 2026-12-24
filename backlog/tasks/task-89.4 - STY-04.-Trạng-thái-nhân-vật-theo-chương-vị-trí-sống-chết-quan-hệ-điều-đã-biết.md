---
id: TASK-89.4
title: >-
  STY-04. Trạng thái nhân vật theo chương: vị trí, sống chết, quan hệ, điều đã
  biết
status: Done
assignee: []
created_date: '2026-12-14T07:10:47Z'
updated_date: '2026-12-18T05:23:49Z'
labels:
  - v3
  - STY
  - be
  - db
  - fe
milestone: m-0
dependencies:
  - TASK-87.4
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-89
priority: medium
type: feature
ordinal: 520000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bible đã theo dõi thời kỳ tạo hình của nhân vật theo chương, nhưng không có vị trí nhân vật trong chương, quan hệ giữa nhân vật, trạng thái bị thương/mất tích, hay điều nhân vật đã biết. Các mốc sống chết, có đạo cụ, biết bí mật hiện nằm trong DetailsJson (xem F4). Đề xuất dữ kiện có hiệu lực từ chương N (StoryFact, plan 32 §3), tách khỏi bản đồ thực thể Gate 1 để không làm lệch hash.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ghi được dữ kiện nhân vật có hiệu lực từ chương N (và tùy chọn đến chương M)
- [x] #2 Các mốc sống chết, có đạo cụ, biết bí mật trong DetailsJson được chuyển sang, không mất dữ liệu
- [x] #3 Lưới nhân vật × chương hiển thị trạng thái đang có hiệu lực
- [x] #4 Sửa dữ kiện không làm đổi hash Gate 1 của chương đã gửi duyệt
- [x] #5 Sửa sau Gate 1 theo quyết định STY-Q3
- [x] #6 Test module bible và script xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: bỏ phụ thuộc TASK-91 vì Q61 và STY-Q3 đã chốt (Master Spec V3 §2). Giữ phụ thuộc TASK-87.4 (F4). Mục "Thông tin mới" trên bảng Liên kết của mock là StoryFact chờ Editor duyệt (plan 34 §5.1, mức P2).

2026-12-18 BE merged trungkien e17c4a27 (Codex e2a77901 + a85220cc, migration 20261218044841_AddStoryFacts). 127 filtered tests green incl. Gate 1 hash unchanged.

## API contract (FE)
Base api/series/{seriesId}/story/facts. StoryFactDto {id, seriesId, subjectEntryId, predicate: At|Status|Knows|Has|RelatesTo, objectEntryId|null, value|null, fromChapter, toChapter|null (exclusive), source: Manual|Migrated, createdBy, updatedBy, updatedAt, rowVersion}. Status value ∈ Alive|Dead|Injured|Missing|Available; At/Knows/Has/RelatesTo need objectEntryId; value ≤200; chapters decimal(5,1), toChapter > fromChapter.
- GET ?subjectEntryId=&atChapter= (all series roles, studio Producer/Publisher) → StoryFactDto[] (from ≤ n < to).
- POST {subjectEntryId, predicate, objectEntryId?, value?, fromChapter, toChapter?} (series Writer) → StoryFactDto.
- PUT /{factId} same body + rowVersion. POST /{factId}/end {toChapter, rowVersion}. DELETE /{factId}?rowVersion=N.
- Errors 400/401/403/404/409 stale. Writable after Gate 1 (STY-Q3).
- Admin POST api/admin/maintenance/backfill-story-facts → {added, existing, unresolvedCharacters, invalidMarkers}; idempotent. Mapping: diesAt → Status Dead until revival; revivesAt → Status Alive; availableFrom on Prop → Status Available; knownBy → Knows (subject = character by id or unique normalized name). revealedFromChapter stays in DetailsJson (reader knowledge).
Deploy: apply migration, then call the backfill once. Remaining: AC #3 (grid FE), AC #6 (FE tests).

2026-12-18: FE grid + fact editor -> Codex worker ctx_5eb3c0cf7721, worktree panelforge-agent-sty-04-fe, brief _scratch/.agy-runs/tasks/sty-04-fe.md.

2026-12-18 FE merged trungkien 4e267521 (Codex 74e82719): StoryFacts.tsx grid character × chapter (sticky column, +N overflow, Migrated badge) + Writer fact dialog (create/edit/end/delete, 409 refetch). Checked: tsc 0, ui:debt OK, story vitest 27/27.
<!-- SECTION:NOTES:END -->
