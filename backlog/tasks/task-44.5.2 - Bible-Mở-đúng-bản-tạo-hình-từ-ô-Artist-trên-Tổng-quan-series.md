---
id: TASK-44.5.2
title: '[Bible] Mở đúng bản tạo hình từ ô Artist trên Tổng quan series'
status: In Progress
assignee: []
created_date: '2026-12-07T04:51:11Z'
updated_date: '2026-12-07T05:09:11Z'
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
- [ ] #1 Từ Tổng quan series, bấm ô Artist cần vẽ hoặc vẽ lại để mở thẳng Chi tiết đúng mục và đúng revision.
- [ ] #2 Với mục có nhiều thời kỳ, đích mở từ Tổng quan series khớp ô tương ứng trên Việc của tôi xuyên studio và Bảng việc.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng chung đích mở của ô Bible theo revision và nghiệm thu trên mục có nhiều thời kỳ.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 FE 9d43861e (studio, chưa push): hàng Artist ở Tổng quan series dùng todo.href (entityId + revisionId) như Việc của tôi và Bảng việc; redirect Bible cũ giữ revision (rev khi ngoài workbench, revisionId khi có workbench). Test ContributorSeriesOverview và legacyRedirectTargets qua. Còn lại: bấm thử trên mục nhiều thời kỳ ở local (AC #1–#2).
<!-- SECTION:NOTES:END -->
