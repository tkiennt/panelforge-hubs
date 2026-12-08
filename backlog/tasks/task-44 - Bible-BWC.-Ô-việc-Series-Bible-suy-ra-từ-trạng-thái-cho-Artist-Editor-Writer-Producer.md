---
id: TASK-44
title: >-
  [Bible] BWC. Ô việc Series Bible suy ra từ trạng thái cho Artist, Editor,
  Writer, Producer
status: Done
assignee: []
created_date: '2026-12-05T08:04:36Z'
updated_date: '2026-12-07T07:08:40Z'
labels:
  - bible
  - my-work
  - task-board
dependencies: []
references:
  - TASK-41
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
  - panelforge-hub/docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - panelforge-hub/docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
priority: medium
type: feature
ordinal: 342000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bible work only shows up when someone opens the Series Bible screen or gets a notification:
- An Artist has no Bible items in cross-studio "Việc của tôi" or on the task board.
- An Editor has no "Chờ khoá Canon" queue anywhere.
- Draft entries auto-created from the script, which the Writer must complete, appear nowhere except the Gate.
- The Producer can only see Gate 1 blocked by the Bible one chapter at a time.

So Bible work gets overlooked, and Gate 1 stalls without anyone knowing whose turn it is.

Direction approved by Kiên (2026-12-05):
- No formal Bible assignment, no new assignment entity, no state-machine change. The V3 grid stays for production after Gate 1 only.
- Work cells are derived from Bible state, for every entry (Character / Location / Prop), not only eras.
- 4 kinds:
  - Artist "Cần vẽ concept" (Draft / ReworkRequired).
  - Editor "Chờ khoá Canon" (ConceptSubmitted; the person who drew it does not see it, Q20).
  - Writer "Hoàn thiện mục nháp" (IsStub, not crowd).
  - Producer "Bible chặn Gate 1" per chapter.
- One source feeds "Việc của tôi" (series and cross-studio), the task board, and the sidebar badge, so counts match.
- Reuse the design queue from TASK-41.3 and the Pre-production era list from TASK-41.4.

Plan, proposed API/DTO, waves, risks and open questions (Q-a…Q-e, including the display-only "người phụ trách" field): plan 18.

Related: the plan 17 / CTR work, run in a separate session, is changing MyWorkView and MyWorkHubView at the same time, so the FE part must coordinate with it.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Kiên has decided Q-a…Q-e in plan 18 and the decisions are recorded in the plan
- [x] #2 Artist, Editor, Writer and Producer each see their Bible work (by the 4 kinds in plan 18) in "Việc của tôi" at series and cross-studio level
- [x] #3 Bible cards on the task board are read-only, cannot be assigned, and open the right Bible entry or chapter
- [x] #4 The Bible count matches across the sidebar badge, Việc của tôi, the task board, and Pre-production for the same series
- [x] #5 No new entity, state or role; Bible artist assignment is nullable columns on existing Bible tables per Q-a; design-queue API changes are additive only
- [x] #6 Subtasks BWC-BE, BWC-BE-MW, BWC-FE-MW, BWC-FE-TB, BWC-QA, BWC-QC-FE (TASK-44.8) and BWC-QD-FE (TASK-44.9) are Done
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06 FE xong 44.3 (`55c08550`), 44.4 (`f9e25a3b`), 44.7 (`b507386c`); 44.5 có test đối chiếu tự động (`ec519da6`), còn chạy tay 4 vai trên local.

2026-12-07 rà soát: AC #5 viết lại theo Q-a (giao người vẽ Bible có chính thức từ 44.6/44.7) và tick theo code: migration `20261205091733_AddBibleArtistAssignment` chỉ thêm 4 cột nullable vào `bible_entries`/`bible_entry_revisions`; `BibleRevisionStatus` vẫn Draft/ConceptSubmitted/ReworkRequired/CanonLocked; design-queue chỉ thêm trường tuỳ chọn ở cuối (`BibleDtos.cs:369-371`). AC #1 chưa đạt: plan 18 mới ghi Q-a 'Chốt 2026-12-05', Q-b..Q-e vẫn là đề xuất, header vẫn 'chưa code, chờ Kiên chốt'; code đã theo đề xuất Q-b (design-queue gồm ConceptSubmitted), Q-c (`EarliestWaitingDueDate`), Q-d làm nửa (GateBlock có làn trên bảng việc, chưa có bề mặt tổng quan series của Producer). Mô tả task và plan 18 §2 nguyên tắc 1 ('Suy ra, không giao') đã cũ so với 44.6/44.7. AC #6 chờ 44.5 QA.

2026-12-07: Xác minh AC #5. TASK-44.1/.2 suy ra ô việc từ trạng thái hiện hữu. TASK-44.6 chỉ lưu người vẽ trên BibleEntry/BibleEntryRevision, không thêm thực thể giao việc, trạng thái Bible hay vai mới. Đối chiếu với DTO trước 605578d7 và gọi design-queue thật ở local (One Piece): giữ toàn bộ trường cũ, thêm 3 trường phân công tuỳ chọn. 15 test BE và 29 test FE liên quan qua. Plan 18 §8 ghi Kiên chốt Q-a; Q-b đến Q-e được triển khai và mô tả trong TASK-44.1 nhưng vẫn ghi dưới cột Đề xuất, chưa có biên bản Kiên chốt nên giữ AC #1 mở. AC #6 chờ TASK-44.5.

2026-12-07 — TASK-44.5 đã chạy đủ vòng local trên One Piece chương 2 với bốn vai. API series/xuyên studio khớp ID ô việc, và GateBlock khớp Tiền kỳ từ 1 về 0 khi khóa Canon. Chrome tái hiện hai lỗi: thiếu thẻ Bible trong Phân công Tiền kỳ của Editor/Producer (TASK-44.5.1) và đích mở ô Artist từ Tổng quan series thiếu revisionId (TASK-44.5.2). Mở lại AC #4 do lệch bề mặt trên luồng thật. AC #6 chờ TASK-44.5; AC #1 vẫn chờ Kiên xác nhận Q-b đến Q-e.

2026-12-07 Kiên chốt Q-b…Q-e, ghi ở plan 18 §8. Q-b: đồng ý (ConceptSubmitted vẫn hiện cho Artist, chỉ xem, không đếm; code khớp vì ô việc suy ra EditorLock). Q-c: hạn là hạn Editor đặt khi giao, Editor thấy hạn chương để tham khảo; ô hiển thị assignmentDueDate ?? earliestWaitingDueDate; form giao còn thiếu hạn chương → TASK-44.8. Q-d: đồng ý; Tổng quan series Producer còn thiếu GateBlock → TASK-44.9. Q-e: mô tả nhân vật là nguyên tác của Writer, Artist sửa; code khớp (ReworkRequired chỉ là ArtistDesign). AC #1 tick; AC #6 thêm 44.8, 44.9.

2026-12-07 đóng nhánh việc còn lại trong sandbox tsk-44, merge cục bộ vào trungkien (chưa push): BE e4215b67 → merge d3e8a7ca; FE 1bef32c4, 32587cdb, bcf01f60 → merge 35a92259. TASK-44.5.1/44.5.2 (FE 9d43861e đã có trên trungkien) nghiệm thu bằng trình duyệt; TASK-44.8, 44.9 xong; TASK-44.5 chạy lại đủ vòng trên fixture QA BWC 44 (One Piece Ch.90). AC #4: số đếm Bible khớp giữa badge sidebar, Việc của tôi, Bảng việc/Phân công Tiền kỳ và Tiền kỳ ở mọi bước (chi tiết trong TASK-44.5). AC #6: 9 subtask Done.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Ô việc Series Bible được suy ra từ trạng thái Bible và hiện cho Artist (cần vẽ / vẽ lại), Editor (chờ khóa Canon), Writer (hoàn thiện mục nháp) và Producer (Bible chặn Gate 1). Các ô này hiện ở Việc của tôi (series và xuyên studio), trên Bảng việc và Phân công Tiền kỳ (chỉ đọc), ở badge sidebar Series Bible, và với Producer ở khối Tổng quan series.

Một nguồn dữ liệu (work-cells, /me/work) cho mọi bề mặt, nên số đếm khớp. Editor giao người vẽ cho cả mục hoặc từng thời kỳ, chỉ thêm cột nullable (Q-a). Form giao hiện chương đang chờ và hạn chương để tham khảo (Q-c). Không thêm thực thể, trạng thái hay vai mới. Các thay đổi API design-queue đều là trường tuỳ chọn thêm vào cuối.

Mọi subtask 44.1–44.9 đã Done. QA local với 4 vai đi qua đủ vòng giao, nộp, trả sửa, nộp lại, khóa, và số đếm cùng đích bấm khớp nhau.

Commit cuối: BE d3e8a7ca, FE 35a92259 trên trungkien, chưa push.

Còn mở, ngoài phạm vi:
- Thẻ EditorLock mở màn xem trước, cần bấm thêm 'Mở hồ sơ' để khóa.
- Các chuỗi `{{x}}` ngoài khối assignDesign chưa sửa.
- Fixture QA BWC 44 còn trên DB local.
<!-- SECTION:FINAL_SUMMARY:END -->
