---
id: TASK-9
title: '[Letterer] Trang đã nộp không kẹt "chờ duyệt" vì cờ kiểm tra lại bóng thoại'
status: Done
assignee: []
created_date: '2026-11-29T14:36:45Z'
updated_date: '2026-12-06T05:54:57Z'
labels:
  - review
  - lettering
  - artist
  - editor
dependencies: []
priority: high
type: bug
ordinal: 53000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Lỗi: Editor "duyệt rồi" nhưng trang vẫn "chờ duyệt".

Nguyên nhân (theo phân tích Kiên gửi 29/11/2026, chưa đối chiếu lại với code khi tạo task):
- Khi Colorist tải ảnh mới, hệ thống bật cờ kiểm tra lại bóng thoại. Lúc nộp hệ thống không kiểm tra cờ này, nhưng lúc duyệt thì bị chặn.
- Nút "Đạt" của Editor chỉ xác nhận phiếu sửa, không duyệt trang, nên dễ tưởng là đã duyệt.

Cách gỡ tạm trang đang kẹt: Colorist hoặc Producer mở Artist Desk, xác nhận đã kiểm tra bóng thoại, rồi Editor bấm Duyệt.

Hướng sửa là đề xuất trong phân tích, làm trên trungkien, chia thành 3 task con: chặn nộp khi còn cờ; thêm nút gỡ cờ ở màn Letterer; gợi ý Duyệt trang sau khi "Đạt" phiếu cuối.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
29/11: đã đối chiếu code BE (120b359d). Nộp ở lưới V3 chỉ kiểm tra cờ ở ô Lettering, còn duyệt chặn mọi ô cấp trang. Bắt đầu với TASK-9.1; 9.2 và 9.3 chưa giao.

29/11: Kiên yêu cầu không chạy TASK-9.1, nên chưa có task con nào đang làm.

30/11: Bằng chứng trên pg_dev (deploy, chỉ đọc): ô Color trang 5134e529… bị trả sửa 12:20 (CR Artwork khung 51dd…). 12:22:37 UploadArtwork bật cờ Balloon Fit cho 3 khung có bóng thoại (ART-06). 12:22:40 nộp lại khi chưa gỡ cờ. 12:23:43 Editor bấm "Đạt", CR chuyển Verified, ô vẫn Submitted. ApproveStageTask/ApproveStageTasks bị chặn bởi BalloonFitRules.PendingReasonAsync; màn ChapterScrollReviewView khoá nút Duyệt (scrollReview.page.balloonCheckBlocker). AcknowledgeBalloonCheck chỉ cho người giữ ô vẽ/chữ của trang hoặc Producer; FE chỉ có nút gỡ ở ArtistDeskView. RequestStageTaskChanges lớp Artwork cũng gọi FlagAsync, nên vòng trả sửa lớp Artwork nào trên trang có bóng thoại cũng gặp lỗi này.

01/12 phân loại: 9.2, 9.3 CLAUDE (luồng nghiệp vụ); 9.1 Kiên đã dặn không làm.

05/12 tái cấu trúc backlog: thuộc mảng vòng duyệt TASK-5 (không đổi cha được qua MCP). Xem docs/note/BACKLOG_RESTRUCTURE_2026-12-05.md.

2026-12-06: đóng theo yêu cầu Long Thần; 9.2, 9.3 Done, 9.1 đã lưu trữ (Kiên dặn không làm).
<!-- SECTION:NOTES:END -->
