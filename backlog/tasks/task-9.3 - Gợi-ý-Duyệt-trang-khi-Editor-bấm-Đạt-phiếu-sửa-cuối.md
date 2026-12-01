---
id: TASK-9.3
title: Gợi ý Duyệt trang khi Editor bấm "Đạt" phiếu sửa cuối
status: To Do
assignee: []
created_date: '2026-11-29T14:37:02Z'
updated_date: '2026-11-29T14:45:12Z'
labels:
  - review
  - editor
dependencies: []
parent_task_id: TASK-9
priority: medium
type: enhancement
ordinal: 56000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nút "Đạt" chỉ xác nhận phiếu sửa, không duyệt trang. Editor bấm "Đạt" hết các phiếu rồi tưởng trang đã duyệt, trong khi trang vẫn chờ duyệt. Đây chỉ là gợi ý, không tự duyệt thay Editor. Làm trên trungkien. Phần này có thể chạm cùng màn duyệt với TASK-7.6 (tách useChapterReview, nhánh trungkien-editor-screens), cần đối chiếu trước khi làm.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Bấm Đạt phiếu sửa cuối còn mở của trang thì hiện ngay gợi ý kèm nút Duyệt trang
- [ ] #2 Trang còn phiếu sửa mở thì không hiện gợi ý
- [ ] #3 Trang chỉ được duyệt khi Editor bấm Duyệt trang
- [ ] #4 Nếu duyệt bị chặn, Editor thấy lý do và trang không hiện là đã duyệt
- [ ] #5 Chuỗi giao diện có đủ bản vi và en, có test cho phiếu cuối và khi còn phiếu mở
<!-- AC:END -->
