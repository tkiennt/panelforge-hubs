---
id: TASK-7.6
title: '[Editor] editor-e4. Duyệt trang E10/E11 (tách useChapterReview)'
status: Done
assignee:
  - '@agy'
created_date: '2026-11-29T10:18:36Z'
updated_date: '2026-12-05T08:52:49Z'
labels:
  - agy
dependencies: []
parent_task_id: TASK-7
ordinal: 279000
---

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Làm tự động theo yêu cầu của Kiên (30/11), worktree .worktrees/fe-editor-screens, nhánh trungkien-editor-screens, chia ba lượt; cả ba đạt mới chuyển Done.
1. editor-e4a (từ d1a8e7af, .agy-briefs/editor-e4a-page-review.md): commit đầu sửa lỗi còn lại của TASK-7.5; sau đó luồng V3: nhận/nhả ô, chọn khung, gửi yêu cầu sửa, duyệt.
2. editor-e4b: hành động trên từng phiếu (mục 4.1) và kiểm tra nhất quán.
3. editor-e4c: ba chế độ xem ảnh và khoanh vùng tự do.
Theo backend thay cho đặc tả cũ: request-changes V3 bắt buộc có items theo khung và tạo ChangeRequest. Không gọi với items rỗng, vì service sẽ tự điền mọi khung của trang. Không sửa hành vi của ChapterReviewView/ReviewView. Chương V2 chỉ xem ở lượt đầu. Không làm TASK-9.
Test thu hẹp, -SkipVerify, không i18n:check; Claude tự chạy tsc sau mỗi lượt. Không sửa backend, không merge, không push.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Nghiệm thu editor-e4a (cef94fb4, 80168735, 81fe474b, 9a6936cc): CHƯA ĐẠT, giữ In Progress. Claude tự chạy npm run typecheck: 0 lỗi. agy báo 55 test đạt, nhưng có sửa thêm sau lần test cuối và chưa chạy lại; Claude không chạy lại. Báo cáo ghi model claude-sonnet-5-5-low (model dự phòng). Chưa kiểm trên trình duyệt.
Nghiêm trọng (theo đọc code, chưa tái hiện): nhận ô xong thì lưới tải lại và cleanup nhả luôn ô vừa nhận, có thể lặp nhận/nhả; test dùng lưới cố định nên không bắt được. Trang có ô Gate 1 đã duyệt vẫn bị coi là chờ bố cục. Toast không được nối nên không thấy kết quả hay lỗi.
Còn: vai trò viết cứng EDITOR; tải lần nộp lỗi hoặc chưa biết người dùng vẫn nhận ô; phiếu lỗi vẫn duyệt được ở FE; mã OTHER_EDITOR_REVIEWING không tồn tại; tự đoán công đoạn Gate 2; chọn ô không chờ duyệt; nháp lẫn giữa bản nộp, lớp và trang; trang tiếp theo tính từ dữ liệu cũ; chương V2 và chỉ xem vẫn hiện form.
Bản sửa: .agy-briefs/editor-e4a-fix.md, run id editor-e4a-fix, từ 9a6936cc. Yêu cầu test có backend giả có trạng thái và lưới tải lại thật. Chưa làm phần 2.

30/11 03:15 DỪNG vì hết hạn mức agy: lượt editor-e4a-fix không chạy được Gemini, chuyển sang Claude rồi cũng hết hạn mức sau 2 phút. Chưa sửa code nào: worktree Editor sạch tại 9a6936cc. Khi chạy tiếp: run id mới (ví dụ editor-e4a-fix-b), giữ brief .agy-briefs/editor-e4a-fix.md, từ 9a6936cc. Chờ Kiên đổi tài khoản hoặc yêu cầu chạy tiếp sau khi có hạn mức.

30/11 11:2x: Kiên yêu cầu chạy tiếp. Đã gọi thử được cả Gemini và Claude. Giao lại bản sửa với run id editor-e4a-fix-b, từ 9a6936cc, theo .agy-briefs/editor-e4a-fix.md.

Nghiệm thu editor-e4a-fix-b (05a17cc9, 677756ce, 7b806489): tiến bộ lớn nhưng CHƯA ĐẠT phần 1, giữ In Progress. Claude tự chạy: typecheck 0 lỗi; đúng 4 file test của phần này, 78/78 đạt; eslint trên các file đổi từ d1a8e7af còn 1 lỗi prettier (useStageTaskPageReview.test.tsx:683), trái với báo cáo eslint 0 lỗi. Chưa kiểm trên trình duyệt.
Đã sửa theo diff: tải lại lưới không còn kết thúc phiên và nhả ô; lệnh nhận/nhả theo ô chạy lần lượt; Gate 1 đã duyệt không còn khoá tranh/chữ; không chọn ô không chờ duyệt; bỏ đoán Gate 2; đã nối toast và lỗi trong panel; phiếu lỗi thì không duyệt; chế độ chỉ xem không có form.
Còn (theo đọc code): quay lại trang cũ không nhận lại ô; đổi trang khi đang gửi quyết định có thể nhả ô; trang tiếp theo vẫn tính từ dữ liệu cũ; nháp cũ còn ở bản nộp mới; khung có toạ độ hỏng không chọn được; vai trò mặc định vẫn là Editor; thiếu nút thử lại; chương Tiền SX hiện thông báo V2. Test chưa tải lại lưới thật.
Bản sửa: .agy-briefs/editor-e4a-fix2.md, run id editor-e4a-fix2, từ 7b806489. Đạt rồi mới giao phần 2 (editor-e4b).

30/11 12:24 TẠM DỪNG theo yêu cầu của Kiên (không phải do hết hạn mức). Lượt editor-e4a-fix2 chạy từ 12:19, mới đọc code, CHƯA sửa và chưa commit gì. Worktree .worktrees/fe-editor-screens sạch tại 7b806489; các lỗi phần 1 ghi ở lần nghiệm thu trước vẫn còn. Log: .agy-runs/editor-e4a-fix2-paused-20261130 (agy.jsonl, console.log, task.md).
Khi chạy tiếp: run id mới (ví dụ editor-e4a-fix2-b), từ 7b806489, dùng lại .agy-briefs/editor-e4a-fix2.md. Sau khi đạt: editor-e4b, editor-e4c. Chưa nên thử duyệt trang với dữ liệu thật.

30/11 12:3x (UTC 05:3x): Kiên yêu cầu chạy tiếp. Đã đối chiếu backlog với git: worktree sạch tại 7b806489, khớp ghi chú. Giao agy editor-e4a-fix2-b từ 7b806489 theo .agy-briefs/editor-e4a-fix2.md, -SkipVerify.

Nghiệm thu editor-e4a-fix2-b (66114b63, 7731748f): ĐẠT phần 1. Claude tự chạy: tsc 0 lỗi; eslint trên mọi file đổi từ d1a8e7af 0 lỗi; 4 file test của phần này 85/85 đạt. Theo diff: nhả xong làm mới lưới + hàng đợi, chỉ nhận lại khi lưới mới hơn lần nhả; ô đang có quyết định không bị nhả; trang tiếp tính từ dữ liệu refetch (throwOnError) bằng computePagesReviewStatus dùng chung; nháp theo taskId:submissionId:lớp; khung chỉ xét thuộc trang, trang không có khung có lý do riêng; bỏ vai trò mặc định; nút thử lại theo nguồn; V2 chỉ khi có bằng chứng assignment; bỏ onShowToast. Còn nhỏ: lỗi nhả ô vẫn nuốt (đúng yêu cầu không chặn người dùng). Chưa kiểm trên trình duyệt. Tiếp: phần 2 editor-e4b.

Nghiệm thu editor-e4b (90688183): ĐẠT phần 2 sau sửa nhỏ của Claude (e36eee00). Theo diff: danh sách phiếu + hành động Bỏ yêu cầu/Đạt/Chưa đạt đúng quyền backend (ResponsibleUserId không tự xử, Reject chỉ người tạo hoặc Producer), tranh luận qua adapter changeRequestDispute (mặc định đọc objectedAt/objectionReason thật, Giữ yêu cầu chưa gọi API), kiểm tra nhất quán với lý do bắt buộc; ReasonForm thêm initialValue tuỳ chọn (OCP). Claude sửa: bắt 409/403 bằng status mà service gắn thay vì so chuỗi, bỏ any và trường tự đặt (submittedAt/updatedAt/panelId trên finding), mock tranh luận không dùng giờ hiện tại, test 409/403 theo đúng dạng lỗi của service. Test: tsc 0 lỗi, eslint 0 lỗi, 5 file 101/101. PageReviewPanel.tsx đã ~1.400 dòng (nên tách sau). Tiếp: phần 3 editor-e4c (.agy-briefs/editor-e4c-view-modes.md).

Phần 3 (editor-e4c): agy hết hạn mức (Gemini dừng, Claude dự phòng 429), không sửa gì. Claude tự code, commit 369a3efd: 3 chế độ xem (?view=full|art|compare; Chỉ tranh = công đoạn không phải Letterer; So sánh = ảnh công đoạn Gate 1 khi ô Gate 1 của trang Approved, không có thì chip khoá có lý do), khoanh vùng bằng ArtworkCanvas (vùng phải nằm trong khung, lưu trong nháp, gửi item có region), vùng của phiếu cũ hiện trên ảnh; hook gộp 3 handler nháp thành updateDraft; FilterChips thêm disabled/title tuỳ chọn. tsc 0 lỗi, eslint 0 lỗi. Test để lại cho lượt test cuối TASK-7 (theo Kiên). Cần kiểm lại khi test: đơn vị toạ độ region backend (đang gửi 0–1 như ArtworkCanvas), test cũ có thể dựa vào <img> cũ.
<!-- SECTION:NOTES:END -->
