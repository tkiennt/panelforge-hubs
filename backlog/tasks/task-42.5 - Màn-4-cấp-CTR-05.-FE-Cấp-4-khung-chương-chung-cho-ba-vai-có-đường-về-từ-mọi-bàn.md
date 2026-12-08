---
id: TASK-42.5
title: >-
  [Màn 4 cấp] CTR-05. [FE] Cấp 4 khung chương chung cho ba vai, có đường về từ
  mọi bàn
status: Done
assignee:
  - '@claude-ctr-05'
created_date: '2026-12-05T08:01:45Z'
updated_date: '2026-12-05T15:51:39Z'
labels:
  - fe
  - ui
  - writer
  - artist
  - letterer
dependencies:
  - TASK-42.2
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: medium
type: enhancement
ordinal: 338000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cấp chương đang có hai khuôn khác nhau (một cho Writer/Artist, một cho Letterer) và một khuôn thứ ba nghi là mã chết, nên cùng một thao tác hiện khác nhau giữa các vai và sửa một chỗ phải sửa ba chỗ. Bàn làm việc mở từ thông báo không có đường về đúng chương. Plan 17 §3.5, §5.4: một khung với tab Việc của tôi (theo vai), Bản dịch (Letterer), Lưới chương (ô người khác chỉ xem), Kịch bản, Tiến độ, Đọc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Writer, Artist, Letterer dùng cùng một khung chương; khác biệt giữa vai nằm ở cấu hình vai
- [x] #2 Tab Việc của tôi chỉ có hành động trên ô của mình; tab Lưới chương hiện ô người khác ở chế độ chỉ xem
- [x] #3 Letterer có tab Bản dịch với lý do khoá trang (chờ Pencil, chờ Letter gốc)
- [x] #4 Bàn viết, bàn vẽ, bàn chữ, bàn dịch có nút quay về đúng chương và tab, kể cả khi mở thẳng từ thông báo
- [x] #5 Test hiện có của khung chương Letterer vẫn đạt sau khi chuyển sang khung chung
- [x] #6 Khuôn không còn nơi dùng được xác minh và gỡ cùng test của nó
- [x] #7 Chuỗi vi và en; theo DESIGN_RULES
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 vỏ khung chương dùng chung đã có (phiên Shared component, FE `d405d714`, merge `a77c874d` vào trungkien, chưa push): `src/shared/features/production/ChapterFrame.tsx`. Props: `seriesId`, `chapter` (id, chapterNumber, title, status, pagesCount, targetReleaseDate), `selector?` (ChapterCardList/ChapterRail đặt trên khung), `tabs`/`activeTab`/`onTabChange`, `tabsPlacement?: 'header' | 'below'`, `headerLeading?`, `meta?` (thay "N trang · Hạn"), `actions?`, `stepper?` (ChapterStageStepper), `renderHistory?` (hàm nhận {isOpen,onClose} hoặc `false`; mặc định drawer dùng chung), `historyOpen?`/`onHistoryOpenChange?` (điều khiển từ ngoài), `data-testid`, `children` = nội dung tab. Tiêu đề thống nhất `Chương N · tên` (bỏ tên nếu trùng mặc định). AuthorChapterProductionView (Writer/Artist) và LettererChapterProductionView đã dùng vỏ (Letterer `tabsPlacement='below'`); nội dung tab giữ nguyên. CTR-05 còn: hợp nhất hai màn thành một `ContributorChapterFrame` theo cấu hình vai, tab grid/script/read, đường về từ bàn làm việc.

2026-12-05 @claude-ctr-05: code xong trên `feature/ctr-05-fe` (sandbox panelforge-agent-ctr-05), CHƯA merge trungkien (chờ ctr-11 merge vào nhánh này rồi merge một lần theo chốt của Kiên).
- 20fc0b99 feat(ui): `ContributorChapterFrame` + `contributorChapterConfig` (cấu hình vai: tab Việc của tôi `work`/`letter` + bí danh `mine`, `loc` chỉ Letterer, `grid`/`script`/`pipe`/`read` chung; Artist ẩn công đoạn Letter, Letterer đánh dấu Letter song song). `AuthorChapterProductionView`, `LettererChapterProductionView` còn là lớp bọc mỏng để không sửa routes.tsx → CTR-06 có thể trỏ route thẳng vào `ContributorChapterFrame`. GridTab thêm `highlightUserId` (viền cam ô của tôi, còn lại chỉ xem); ReadTab thêm role `viewer` (không gửi ghi chú, không xác nhận). Tab Việc của tôi W/A chỉ lô của mình, mỗi dòng có nút mở bàn đúng trang/công đoạn. Bàn vẽ, bàn viết về `production?chapter=&tab=work`; bàn dịch (vai không phải Producer) về khung chương; bàn chữ/bàn dịch Letterer vốn đã về `tab=letter|script|loc`. Gỡ `RoleChapterProductionView` + test (không còn nơi import).
- 84d8de6e: ChapterFrame thêm prop tuỳ chọn `rail`, `phase`; `ChapterFrameStepper` dùng chung cho mọi vai.
- Kiểm: typecheck sạch; vitest theo file: ContributorChapterFrame.test (4 mới), LettererChapterProductionView.test (5, không sửa), ChapterFrame.test, ArtistDeskView.test 31/31 (cập nhật kỳ vọng href thêm `&tab=work`), ScriptEditorView.test, languageEdition.test, EditorChapterProductionView.test 31/31 đều đạt. Chưa kiểm trình duyệt.
- Để CTR-06: nhãn nút quay về của FocusWorkspaceLayout vẫn là tên series (plan muốn "‹ Ch.N"); `chapterPath` của bàn vẽ còn trỏ `/workspace?chapterId=`.

05/12 Main chốt: session CTR-05 bị dừng trước khi tự chuyển Done. Code đã vào FE trungkien: 20fc0b99 (khung chung), 84d8de6e (rail/phase/stepper), cf894525 (test đường về từ bàn viết/dịch), merge 64621ef3 cùng CTR-11 (đã push origin theo yêu cầu của Kiên ở phiên CTR-06). Main đã gỡ sandbox panelforge-agent-ctr-05 và nhánh feature/ctr-05-fe.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Writer, Artist, Letterer dùng chung `ContributorChapterFrame` theo cấu hình vai (`contributorChapterConfig`): tab Việc của tôi theo vai, Bản dịch cho Letterer, Lưới chương chỉ xem (tô ô của tôi), Kịch bản, Tiến độ, Đọc. Bàn vẽ, bàn viết, bàn dịch, bàn chữ có đường về đúng chương và tab, kể cả từ deep link. Gỡ `RoleChapterProductionView` cùng test. Vỏ `ChapterFrame` có thêm `rail`, `phase`, stepper chung để CTR-11 dùng. FE trungkien merge 64621ef3.
<!-- SECTION:FINAL_SUMMARY:END -->
