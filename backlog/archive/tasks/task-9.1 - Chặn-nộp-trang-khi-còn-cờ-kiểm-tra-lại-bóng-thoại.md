---
id: TASK-9.1
title: Chặn nộp trang khi còn cờ kiểm tra lại bóng thoại
status: To Do
assignee: []
created_date: '2026-11-29T14:37:00Z'
updated_date: '2026-12-03T08:33:23Z'
labels:
  - review
  - lettering
  - artist
dependencies: []
parent_task_id: TASK-9
priority: high
type: bug
ordinal: 54000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ảnh mới của Colorist bật cờ kiểm tra lại bóng thoại, nhưng lúc nộp không kiểm tra cờ. Trang vẫn sang "chờ duyệt", rồi bị chặn khi Editor duyệt và kẹt lại đó. Cần báo ngay lúc nộp, khi người nộp còn xử lý được. Làm trên trungkien.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nộp trang còn cờ kiểm tra lại bóng thoại bị backend từ chối và trang không chuyển sang chờ duyệt
- [ ] #2 Người nộp thấy thông báo nêu rõ cần kiểm tra lại bóng thoại
- [ ] #3 Sau khi cờ được gỡ, trang nộp và duyệt được bình thường
- [ ] #4 Có test cho trường hợp còn cờ và đã gỡ cờ
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Giao agy (run id balloon-submit), chỉ backend. Worktree .worktrees/be-balloon-submit, nhánh trungkien-balloon-submit tách từ trungkien 120b359d, theo .agy-briefs/balloon-submit.md.
1. SubmitStageTasksCommand (V3): ô cấp trang thuộc cổng duyệt mà trang còn cờ thì trả 409, dùng lại BalloonFitRules.PendingReasonAsync. Cả lượt bị từ chối, không ghi dữ liệu.
2. Giữ nguyên kiểm tra của ô Lettering; ô vẽ không phải cổng duyệt vẫn nộp được. Quyền gỡ cờ không đổi, người giữ ô vẽ tự gỡ được nên không tạo vòng chờ giữa Color và Lettering.
3. FE đã hiện lý do API trả về (submitStageTasks), không sửa FE; cần kiểm tra trên giao diện khi nghiệm thu.
4. Test trong TaskGridHandlerTests. Không sửa luồng V2. Claude nghiệm thu, Kiên kiểm thử rồi mới merge vào trungkien. Không push.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
29/11: Kiên yêu cầu không chạy task này. Đã dừng lượt agy balloon-submit ngay sau khi bắt đầu; lúc kiểm tra trước khi dừng chưa có file sửa hay commit. Không giao lại nếu Kiên chưa yêu cầu. Brief .agy-briefs/balloon-submit.md và kế hoạch chỉ giữ để tham khảo.

03/12 dọn backlog: Kiên đã dặn không làm task này (29/11). Cách gỡ kẹt hiện hành là TASK-9.2 (Letterer xác nhận kiểm tra bóng thoại ngay ở bàn chữ, FE 8c141262). Archive; mở lại nếu sau nghiệm thu 9.2 vẫn còn trang kẹt.
<!-- SECTION:NOTES:END -->
