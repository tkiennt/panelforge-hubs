---
id: TASK-44.8
title: >-
  [Bible] BWC-QC-FE. [FE] Form giao người vẽ Bible hiện hạn chương đang chờ để
  Editor tham khảo
status: To Do
assignee: []
created_date: '2026-12-07T06:00:51Z'
updated_date: '2026-12-07T06:10:06Z'
labels:
  - bible
  - frontend
  - backend
dependencies: []
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: enhancement
ordinal: 387000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Quyết định Q-c (Kiên, 2026-12-07): hạn của ô việc Bible là hạn Editor đặt khi giao người vẽ. Khi đặt hạn, Editor được thấy hạn chương đang chờ mục/thời kỳ đó để tham khảo.

Hiện trạng: form giao người vẽ (`shared/features/series-bible/BibleDesignAssignment.tsx` và khối giao trong `BibleEntityDetailModal.tsx` quanh dòng 3587/3609) chỉ có ô chọn Artist và ô hạn, không hiện chương đang chờ hay hạn của chương. Ô việc Bible đã có `EarliestWaitingDueDate`, nhưng `design-queue` mà form dùng mới trả `WaitingChapterNumbers`, nên cần thêm một trường tuỳ chọn ở cuối DTO (xem ghi chú triển khai).

Hiển thị ô việc giữ như code: `assignmentDueDate ?? earliestWaitingDueDate` (`taskBoardModel.ts:103`, `myTodos.ts:295`).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Form giao người vẽ (cả mục và từng thời kỳ) hiện các chương đang chờ và hạn sớm nhất của chúng, chỉ đọc, cạnh ô chọn hạn
- [ ] #2 Khi không có chương nào đang chờ, form ghi rõ là chưa có chương cần mục này thay vì để trống
- [ ] #3 Hạn hiện trên ô việc ưu tiên hạn Editor đặt, chưa đặt thì dùng hạn chương; có test cho cả hai trường hợp
- [ ] #4 Chuỗi mới có đủ vi/en, ngày định dạng bằng Intl theo ngôn ngữ hiện hành
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 đã làm thử rồi hoàn tác theo yêu cầu Kiên (chưa làm). Cách làm đã kiểm chứng, dùng khi làm lại:
- BE cần thêm trường, mô tả 'không cần đổi API' là sai: `design-queue` chỉ trả `WaitingChapterNumbers`, chưa trả hạn chương. Thêm `DateOnly? EarliestWaitingDueDate = null` cuối `BibleDesignQueueItemDto` (`BibleDtos.cs` ~dòng 371) và gán `stage.EarliestWaitingDueDate` trong `GetBibleDesignQueueQuery.cs` (giá trị đã có sẵn ở `BibleDesignItems.cs:101`). Test: thêm case vào `GetBibleWorkCellsTests` đặt `TargetReleaseDate` cho Ch1 qua `UpdateDetails`, so hạn của design-queue với ô việc.
- FE: thêm `earliestWaitingDueDate` vào `BibleDesignQueueItemDto` (`bible.service.ts`); trong `BibleDesignAssignment.tsx` thêm hàm gộp `chapterDueReference(items)` (hợp chương, hạn sớm nhất) và component dòng tham khảo; modal giao hiện dòng này ở từng dòng và cạnh ô hạn cho các dòng đã chọn (giao cả mục thì tính mọi thời kỳ của mục); `BibleAssigneeRow` nhận prop tuỳ chọn `chapterDueItems`. Modal chi tiết Bible không có QueryClientProvider trong test, nên tải design-queue bằng hook useState/useEffect trong `bibleDesignAssignee.ts` giống `useSeriesArtists`, không dùng React Query. Ngày định dạng bằng `formatDate` (`@/lib/format`) với `timeZone: 'UTC'` vì chuỗi là yyyy-MM-dd.
- Lỗi có sẵn cần sửa cùng lúc: i18n của dự án (`src/lib/i18n.tsx` hàm `translate`) chỉ thay `{param}`. Các chuỗi `bible.assignDesign.*` của TASK-44.7 đang viết `{{name}}`, `{{due}}`, `{{count}}` nên hiện thừa ngoặc (vd. 'Vẽ: {Họa sĩ A}'). Chuỗi mới phải dùng một cặp ngoặc và đổi luôn khối assignDesign vi/en. Còn `{{...}}` khác ở bible.json (conceptIteration, approvedOn), artist, publisher, shared, workspace.
<!-- SECTION:NOTES:END -->
