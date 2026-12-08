---
id: TASK-44.5.2
title: '[Bible] Mở đúng bản tạo hình từ ô Artist trên Tổng quan series'
status: Done
assignee: []
created_date: '2026-12-07T04:51:11Z'
updated_date: '2026-12-07T07:07:34Z'
labels:
  - bible
  - artist
  - qa
dependencies: []
parent_task_id: TASK-44.5
priority: medium
type: bug
ordinal: 378000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
QA local TASK-44.5, One Piece chương 2, mục QA BWC 2F6B512D. Khi bản ở Draft và ReworkRequired, thẻ Artist trong Tổng quan series hiển thị đúng việc nhưng link chỉ truyền ?entry=<entryId>. URL thiếu revisionId và màn Bible Contributor không mở Chi tiết từ tham số entry. Cùng ô trên Việc của tôi xuyên studio và Bảng việc dùng ?entityId=<entryId>&revisionId=<revisionId>. URL dạng sâu với cùng dữ liệu đã hiện đúng workbench.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Từ Tổng quan series, bấm ô Artist cần vẽ hoặc vẽ lại để mở thẳng Chi tiết đúng mục và đúng revision.
- [x] #2 Với mục có nhiều thời kỳ, đích mở từ Tổng quan series khớp ô tương ứng trên Việc của tôi xuyên studio và Bảng việc.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng chung đích mở của ô Bible theo revision và nghiệm thu trên mục có nhiều thời kỳ.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 FE 9d43861e (studio, chưa push): hàng Artist ở Tổng quan series dùng todo.href (entityId + revisionId) như Việc của tôi và Bảng việc; redirect Bible cũ giữ revision (rev khi ngoài workbench, revisionId khi có workbench). Test ContributorSeriesOverview và legacyRedirectTargets qua. Còn lại: bấm thử trên mục nhiều thời kỳ ở local (AC #1–#2).

2026-12-07 QA trình duyệt bằng Artist (Chloe Artist) trên Tổng quan series One Piece sau khi Editor trả sửa mục QA BWC 44: hàng artist-bible-1a2f3b6e… có href bible?entityId=1a2f3b6e…&revisionId=fdceee2d…, hiện 'Chương đang chờ: 90' và lý do vẽ lại. Bấm mở thẳng Chi tiết 'QA BWC 44 · Mặc định · Chương 90 · Cần vẽ lại' kèm yêu cầu chỉnh sửa (AC #1). Mục nhiều thời kỳ: Zoro có Mặc định (Draft, cbdfd71e) và Giai đoạn chuẩn (ConceptSubmitted, 7a05e5bc); hàng Artist của Zoro trỏ revisionId=cbdfd71e, đúng revision của ô ArtistDesign trong work-cells mà Việc của tôi và Bảng việc dùng chung (todo.href) (AC #2). 4 hàng Bible = badge Series Bible 4; sau khóa còn 3 = badge 3.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Hàng Artist ở Tổng quan series dùng chung đích mở todo.href (entityId + revisionId) với Việc của tôi và Bảng việc. Redirect Bible cũ cũng giữ revision. Thay đổi nằm ở FE 9d43861e, đã có trên trungkien.

QA trình duyệt ngày 2026-12-07:
- Ô cần vẽ lại của QA BWC 44 mở thẳng Chi tiết đúng revision.
- Với Zoro, mục có hai thời kỳ, hàng trỏ đúng revision Draft của ô ArtistDesign.
- Số hàng khớp badge Series Bible trước và sau khi khóa.
<!-- SECTION:FINAL_SUMMARY:END -->
