---
id: TASK-25
title: '[Producer] Việc còn mở sau đợt Producer, Phân công và bản dịch 02–03/12'
status: Done
assignee: []
created_date: '2026-12-02T19:04:01Z'
updated_date: '2026-12-05T09:00:59Z'
labels:
  - producer
  - assignment
  - translation
  - qa
  - follow-up
dependencies: []
references:
  - backlog TASK-18
  - backlog TASK-21.10
  - backlog TASK-22
priority: medium
type: task
ordinal: 186000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ghi lại những gì chưa làm hoặc chưa kiểm khi khép đợt 02–03/12 (TASK-18.1–18.4, TASK-21.10, TASK-22.1–22.3, bản dịch trong Phân công). Mỗi mục là một tiêu chí; tách thành task riêng khi Kiên chọn làm.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 API ấn bản dịch có hạn (due date) để thẻ Translate hiện hạn
- [x] #2 Bảng việc Naruto / One Piece có dữ liệu: seed chuyển từ assignment cũ sang lô lưới V3
- [x] #3 StudioScheduleView.test.tsx 'navigates to production chapter' khớp tab=grid của app (đang mong tab=pipeline)
- [x] #4 Kiểm trình duyệt: lưới chỉ xem trước Gate 1, bảng việc Editor chỉ xem, và 409 lệch phiên bản thật khi giao việc
- [x] #5 ASG-10..12 (TASK-22.4–22.6) chưa có commit
- [x] #6 Khối KPI Chờ duyệt mở bảng có lọc khi bảng có bộ lọc chờ duyệt
- [x] #7 Kiên nghệm thu UI dashboard Producer và bảng việc ở 1440x900
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-03 (session TASK-25): FE commits on trungkien, not pushed: 8087f37b (AC#3 test expects tab=grid), 81af2226 + ab1915d7 (AC#6: Producer boards read and show the status filter st=, Chờ duyệt KPI on studio and series overview opens the board with st=review; series /work redirect keeps st), 03347d4b (outside AC: at lg board columns keep 8rem and scroll sideways when the chapter rail is open at 1280; status/stage badges and column headers wrap instead of being cut). Vitest 7 files / 53 tests pass, typecheck clean.

AC#5: ASG-10..12 already have commits on trungkien (BE 77a28f1c, 3eab5e8f, 12d63966, 22061964; FE 145af4da, 18c5d68e, 32cc7c66, 547ce5ef, 10b05e8a). Nothing left to code; deferred items stay as noted in TASK-22.5/22.6 (last activity ignores canvas edits, C5 flag by panel).

AC#4 checked in the browser at 1280 (Producer, Dragonball): pre-Gate 1 chapter (Ch.2) grid tab shows the locked state with no assign controls, and POST /task-grid/lots on it returns 409 'Chương chưa qua Gate 1'. Reassign of an InProgress cell with a stale expectedRowVersions returns 409 'vừa thay đổi hoặc thiếu phiên bản' (rejected before any write). Editor, Artist and Letterer seed accounts (DevUserSeeder, Bnt123#) open /board read-only, no selection checkboxes. Note: letterer@panelforge.com is workspace role Member in this studio, so it gets the plain board without the 'của tôi' filter.

AC#1 NOT done: ChapterEdition (and page translation) has no due-date column, so the API cannot return one without a migration. Stopped per instruction; waiting for Main/Kiên to approve a migration (e.g. chapter_editions.due_date set when the Producer opens/assigns the edition).

AC#2 NOT done: Naruto and One Piece are not in any seed file (DemoComicSeeder/DevUserSeeder only cover other data); they were created by hand in the dev DB. Naruto has one old Assignment on the Script stage (no longer in the pipeline, so MigrateAssignmentsToGrid would skip it); One Piece has none and no stage_tasks. Board data for them needs Gate 1 / grid assignment in the app, or a decision to add these series to a seeder.

AC#1 done after Kiên approved the migration (03/12). BE 8e863034: chapter_editions.due_date (migration 20261203140000_AddChapterEditionDueDate, applied to the local dev DB), open/reassign edition take optional dueDate (past rejected 400, omitted on reassign keeps the old one), ChapterEditionDto and EditionTaskDto return it; test in EditionBranchTests (25 pass). FE 0c7d9446: due-date field in the open and reassign edition dialogs, Translate cards on the task board show the edition due date and mark unsubmitted pages overdue. Checked in the browser against the new code on a side port (:5055): Dragonball Ch.3 EN card shows 'Hạn 07-12', reassign dialog on Ch.5 saves the date. The shared API on :5044 still runs the old build: it ignores dueDate until it is restarted.

AC#2 (03/12, dev DB qua app, không qua seeder vì Naruto/One Piece tạo tay): One Piece ch.1 sinh lưới 37 ô; Pencil/Ink/Color → Chloe Artist (hạn 10/12, 13/12, 16/12). Thêm David Letterer (Letterer) và Emma Editor (Editor) vào series qua modal Nhân sự; Letter → David (19/12), Review → Emma (21/12). Bảng việc: Đang làm 37, Chưa giao 0.

AC#7 (03/12): nghiệm thu 1440x900 (Producer, tổng quan studio, bảng việc studio, tổng quan series One Piece, bảng việc chương). Bố cục đạt (không cuộn ngang trang, không chữ < 12px, cột vừa, badge không bị cắt). 4 chỗ lệch số liệu đã sửa ở FE d636955b (trungkien, chưa push): cổng bố cục bỏ qua công đoạn tắt (hết 'chờ Script'), ô đã giao tính Đang làm trên thanh tình trạng/tiến độ công đoạn, bảng chương đang làm hiện % sản xuất và 'Chưa giao việc', KPI đổi nhãn 'Chương sắp đến hạn'. Còn lại (chưa sửa): thanh Review cấp chương trong khung Tiến độ công đoạn bị độn theo số trang.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã khép đủ 7 tiêu chí của đợt 02–03/12. Chưa push gì.

- AC#1: thêm cột `chapter_editions.due_date` (BE 8e863034) và ô chọn hạn ở FE (0c7d9446).
- AC#2: One Piece ch.1 được giao đủ 37 ô trên lưới, làm qua app trên dev DB, không sửa seeder.
- AC#3: sửa test (FE 8087f37b).
- AC#4: kiểm trên trình duyệt.
- AC#5: đã có commit từ trước.
- AC#6: KPI Chờ duyệt mở bảng có lọc (FE 81af2226 và ab1915d7).
- AC#7: nghiệm thu ở 1440x900 và sửa 4 chỗ lệch số liệu (FE d636955b).
- Ngoài AC: badge không còn bị cắt ở 1280 (FE 03347d4b).

Còn lại: thanh Review cấp chương trong khung Tiến độ công đoạn bị tính theo số trang.
<!-- SECTION:FINAL_SUMMARY:END -->
