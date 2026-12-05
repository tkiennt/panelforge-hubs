---
id: TASK-38
title: '[Artist] Nộp lại bản mới khi bài đang chờ duyệt'
status: Done
assignee: []
created_date: '2026-12-03T08:00:24Z'
updated_date: '2026-12-05T09:01:26Z'
labels:
  - artist
  - review
dependencies: []
references:
  - TASK-16.12
priority: medium
type: feature
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 03/12 (Master Spec, khối "Chốt bổ sung 2026-12-03", bổ sung BR-27): Artist được nộp lại khi bài đang chờ duyệt. Bản mới thay bản đang chờ. Bản cũ được đặt trạng thái riêng ("đã có bản mới") để Editor thấy rõ và không duyệt nhầm bản cũ. Quay lại sửa Pencil và Rút bài (BE 40f97f1e) vẫn giữ.

Đây là thay đổi máy trạng thái StageTask nên BE phải chặn ở server, FE chỉ phản chiếu. Liên quan lịch sử phiên bản artwork (TASK-16.12). Nguồn: note chung #25.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Artist nộp được bản mới khi ô đang chờ duyệt, không cần Rút bài trước
- [x] #2 Bản cũ có trạng thái riêng hiện rõ cho Editor; BE từ chối duyệt bản cũ (409)
- [x] #3 Editor mở màn duyệt luôn thấy bản mới nhất
- [x] #4 Quay lại sửa Pencil và Rút bài vẫn hoạt động
- [x] #5 Test BE cho nộp lại và chặn duyệt bản cũ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 đối chiếu tài liệu: spec hiện quy định hai đường sửa bài đã nộp: Self-Rollback Ink → Pencil khi trang chưa vào UnderReview (BR-27, Master Spec dòng 276, 397, 472) và Withdraw Submitted → InProgress (audit STATE_MACHINE_AUDIT:73). "Nộp chồng" không có trong spec, làm sẽ đổi BR-27 và máy trạng thái StageTask (bất biến hệ thống — cần Kiên chốt và ghi vào nhật ký quyết định trước khi làm).

03/12 Kiên chốt, chuyển từ Draft sang To Do. Còn hỏi: bản cũ bị xoá hẳn hay giữ trong lịch sử? Quy tắc dự án ghi lịch sử theo append-only, nên mặc định giữ bản cũ ở trạng thái "đã có bản mới" và ẩn khỏi hàng duyệt. Cũng cần chốt: Editor đã mở duyệt (UnderReview) thì Artist còn nộp lại được không.

03/12: merged vào trungkien: BE d3f86b39, FE a0791035. Artist nộp bản mới khi ô Submitted; bản cũ chuyển Superseded (không cần migration); UnderReview → 409; duyệt bản cũ → 409; nộp lại y hệt → 409. API: approve nhận submissionId tùy chọn, StageTaskDto có currentSubmissionId. Test BE 142 pass, FE 59 pass + typecheck. Còn thiếu: FE `canUploadCurrentPageArtwork` (ArtistDeskView ~1930) chưa cho tải ảnh khi ô Submitted, sẽ sửa sau khi TASK-32 merge. Lưu ý: tải Ink/Color khi Submitted có thể bật cờ kiểm bóng thoại.

03/12: FE 7f81a17a cho người giữ ô Submitted tải ảnh mới (canUploadCurrentPageArtwork), nên Nộp bản mới đã dùng được ảnh mới.
<!-- SECTION:NOTES:END -->
