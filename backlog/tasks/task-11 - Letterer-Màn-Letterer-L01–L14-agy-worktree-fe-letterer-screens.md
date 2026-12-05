---
id: TASK-11
title: '[Letterer] Màn Letterer L01–L14 (agy, worktree fe-letterer-screens)'
status: Done
assignee: []
created_date: '2026-11-30T09:49:30Z'
updated_date: '2026-12-05T08:54:51Z'
labels:
  - letterer
  - fe
  - agy
dependencies:
  - TASK-7
  - TASK-8
references:
  - .agy-runs/editor-ref/LETTERER_SPEC.md
  - layout-html/letterer.html
  - .agy-briefs/studio-ui-common.md
  - .agy-runs/ORCHESTRATION.md
priority: high
ordinal: 252000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dựng lại màn Letterer theo đúng cấu trúc layout-html/letterer.html. Đặc tả: .agy-runs/editor-ref/LETTERER_SPEC.md (Claude viết 30/11 từ mock + đối chiếu code FE/BE). agy code, Claude nghiệm thu diff; agy hết hạn mức thì Claude tự code. Bắt đầu sau khi Editor (TASK-7) và Producer (TASK-8) test xanh và đã merge vào trungkien (bước #6b của .agy-runs/ORCHESTRATION.md) — worktree .worktrees/fe-letterer-screens, nhánh trungkien-letterer-screens tách từ trungkien sau merge (có sẵn widget Phase 0 và StudioScheduleView/GanttTimeline). Code first test later: mỗi lượt chỉ tsc + eslint file đổi; không test theo bước; không bao giờ i18n:check; test một lần khi code xong hết. Không push; chưa được merge vào trungkien.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
30/11 21:3x: Editor + Producer đã merge vào trungkien (local). Tạo worktree .worktrees/fe-letterer-screens, nhánh trungkien-letterer-screens từ c3536c9d (node_modules junction — rmdir junction trước khi git worktree remove). lt-01 brief .agy-briefs/lt-01-nav-overview-schedule.md, agy chạy sau trn-e-fix (hàng đợi 6). BE Letterer: lt-be1 đạt (37dfc843), trn-e đang sửa (trn-e-fix) trên trungkien-letterer-api.

01/12 02:0x: phiên gốc tạm dừng theo yêu cầu Kiên. lt-01, lt-02, lt-03 Done; lt-04 commit 15b67385 (nghiệm thu + lt-05 do phiên 'Letter' local_f201c477). Còn: lt-05, lt-06, test một lần; BE trungkien-letterer-api (1e490922) chưa merge. Kế hoạch Artist/Writer: .agy-runs/editor-ref/ARTIST_WRITER_SPEC.md (DRAFT-1), 6 câu chờ Kiên.

01/12 06:0x: 11.1–11.9 Done; FE merge vào trungkien b6b9707c, BE ec83df8c (chưa push). Seed DB local cho David Letterer ở Dragonball để xem UI (.agy-runs/letterer-seed-rollback.sql). Việc Letterer còn lại nằm ngoài TASK-11: TASK-9.1/9.2 (cờ kiểm tra lại bóng thoại), TASK-14 SFX, phần dịch AI TASK-10.x.
<!-- SECTION:NOTES:END -->
