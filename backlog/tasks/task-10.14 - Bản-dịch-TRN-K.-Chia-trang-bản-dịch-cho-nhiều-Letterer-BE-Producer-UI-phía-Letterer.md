---
id: TASK-10.14
title: >-
  [Bản dịch] TRN-K. Chia trang bản dịch cho nhiều Letterer (BE + Producer UI +
  phía Letterer)
status: Done
assignee: []
created_date: '2026-12-01T04:25:31Z'
updated_date: '2026-12-05T08:54:49Z'
labels:
  - translation
  - producer
  - letterer
dependencies: []
parent_task_id: TASK-10
ordinal: 237000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 01/12: cho phép phân công bản dịch theo nhiều người, có giao diện phân công cho Producer. Mỗi trang một người dịch; trang chưa chia thuộc người phụ trách chính (người được giao khi mở ấn bản). Producer đổi người của trang chỉ khi trang chưa nộp/chưa duyệt. Chỉ người dịch của trang được sửa/nộp/rút trang đó.

Tiến độ 01/12:
- BE worktree .worktrees/be-edition-pages, nhánh trungkien-edition-pages, b1b3e66f: PageTranslationReview.AssigneeUserId + migration AddPageTranslationAssignee; PUT api/chapters/{id}/editions/{lang}/pages/assignee {pageIds, assigneeUserId|null}; guard theo trang cho upsert/remove/submit/recall; 4 mắt theo người dịch trang; GET pages, workspace, my edition tasks thêm trường. 71/71 test edition.
- FE worktree .worktrees/fe-edition-pages, nhánh trungkien-edition-pages: 755e7586 kiểu + service; 7b538c94 bảng chia trang EditionPageAssignment trong ChapterLanguageEditions (chọn/Shift-chọn, chip theo người, trả về phụ trách chính, trang chờ duyệt/đã duyệt khoá); chỉ Letterer được giao (QĐ 11).
- agy ep-letterer-mine (worktree fe-agy-epmine): phía Letterer — bàn dịch chỉ sửa trang của mình, LocTab/MyWork hiện "Trang của bạn".
Chưa merge, chưa push; Kiên kiểm thử trước.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 11:4x: agy ep-letterer-mine bea1aff1 (bàn dịch chỉ sửa trang của mình theo page.canEdit, nhãn 'Của bạn', 'Trang này do {name} dịch', LocTab/MyWork 'Trang của bạn', 'Phụ trách chính') ĐẠT. Claude bb2ec05c dùng lại formatPageRanges. Gộp vào trungkien-edition-pages cả nhánh agy-ltdesk (bàn chữ nói rõ lý do Chỉ xem + nút Bắt đầu: 98801006 + 67b28a1a). HEAD FE 9d843728: tsc 0, 19 file test 112/112. BE b1b3e66f. Chờ Kiên kiểm thử trước khi merge vào trungkien.

01/12 12:0x: Kiên cho merge. BE trungkien 7cd14631 (merge không conflict với 8332557d của phiên Translate Logic; 240/240 test edition/translation/script/element; snapshot sạch). FE CHƯA merge: checkout panelforge-fe (trungkien) đang có thay đổi chưa commit của phiên 'Translate Logic' trên đúng các file bàn dịch (useTranslationDesk, LettererTranslationDeskView, LettererLocTab, translationCells, production.json) — đã nhắn phiên đó commit trước, chờ. Nhánh FE trungkien-edition-pages HEAD 9d843728 sẵn sàng.

01/12 12:2x: FE merge vào trungkien f9a0c6bc sau khi phiên Translate Logic commit fd7eee02. Conflict production.json vi/en: gộp 3 chiều, giữ việc xoá blockStale (luật bản dịch độc lập với gốc), thêm khoá chia trang. Code tự gộp giữ setForbidden(null) theo trang + readOnly theo page.canEdit, không còn stale. tsc 0, 19 file test 113/113. BE trungkien 7cd14631. Đã gỡ worktree fe/be-edition-pages và xoá nhánh đã gộp. Chưa push. DB local cần `dotnet ef database update` (migration AddPageTranslationAssignee).
<!-- SECTION:NOTES:END -->
