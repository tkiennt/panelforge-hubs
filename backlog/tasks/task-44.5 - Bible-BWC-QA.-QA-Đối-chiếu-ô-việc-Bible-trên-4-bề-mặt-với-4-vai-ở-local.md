---
id: TASK-44.5
title: '[Bible] BWC-QA. [QA] Đối chiếu ô việc Bible trên 4 bề mặt với 4 vai ở local'
status: Done
assignee: []
created_date: '2026-12-05T08:05:14Z'
updated_date: '2026-12-07T07:08:26Z'
labels:
  - bible
  - qa
dependencies:
  - TASK-44.3
  - TASK-44.4
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: task
ordinal: 348000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Each subtask has its own tests, but the value of the feature is that counts and click targets agree across surfaces and across roles. Run by hand on local with the seed accounts (DevUserSeeder) on a series that has a chapter in Pre-production. Move one entry through the whole cycle: Writer creates a draft → Artist submits a concept → Editor requests rework → Artist resubmits → Editor locks. Compare surfaces after each step. Depends on BWC-FE-MW and BWC-FE-TB.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 After each step of the cycle, the sidebar badge, Việc của tôi (series and cross-studio), the task board and Pre-production show the same number for the right role
- [x] #2 Clicking a cell from each surface opens the right entry/revision or chapter
- [x] #3 An Editor who drew the concept does not see it as their own work; a Producer has view-only access
- [x] #4 Results and any defects are recorded in the task notes; defects become new subtasks
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Tạo fixture QA local riêng cho mục Bible/chương. Chạy các chuyển trạng thái qua API bằng từng tài khoản seed. Dùng Chrome đối chiếu badge, Việc của tôi trong series và xuyên studio, Bảng việc và Tiền kỳ, kiểm tra link mở mục/bản/chương và quyền. Ghi bảng kết quả, lỗi tái hiện và cập nhật tiêu chí task cha theo chứng cứ.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06 FE `ec519da6` test(bible): bảng test src/shared/lib/bibleCountConsistency.test.ts đi qua vòng nháp → nộp → trả sửa → nộp lại → khoá cho Writer/Artist/Editor/Producer, so số đếm badge sidebar = Việc của tôi = bộ lọc 'Của tôi' trên Bảng việc, so href bấm từ Việc của tôi và Bảng việc, kiểm tra Producer không gán được thẻ Bible và Editor tự vẽ concept không thấy là việc của mình (theo isMine BE trả). Lỗi tìm được và đã sửa: Bảng việc tính GateBlock là 'của tôi' còn badge/Việc của tôi thì không → dùng chung isMyBibleTodoCell. Còn lại: chạy tay trên local với tài khoản DevUserSeeder (AC #1–#3) và đối chiếu Tiền kỳ; phiên cloud không có DB nên chưa chạy được.

2026-12-07: QA local trên One Piece với 4 tài khoản DevUserSeeder. Đối chiếu ID ô việc giữa work-cells?mine=true và /me/work theo series: Writer 4/4, Artist 1/1, Editor 0/0, Producer 0/0, cả bốn tập trùng nhau. GateBlock của Producer có 5 blocker Bible, khớp 5 mục BIBLE_REFERENCE_BLOCKED trong readiness cùng chương. 29 test FE, 15 test BE và 1 bài tích hợp PostgreSQL luồng stub→draft→submit→endorse→Canon→Gate 1 đã qua. Chrome mở được màn theo vai; đường dẫn series /my-work đưa Writer/Artist sang Tổng quan, và /board đưa Editor/Producer sang Sản xuất chương. Cần đối chiếu các bề mặt hiện hành theo vai và kiểm tra thao tác bấm qua đủ vòng nộp→trả sửa→nộp lại→khoá trên dữ liệu QA; kết quả trên mới là ảnh chụp trạng thái hiện tại. Giữ AC #1–#3 mở.

2026-12-07 — QA local trực tiếp bằng Chrome và API với Writer, Artist, Editor, Producer. One Piece chương 2, mục QA BWC 2F6B512D. Mục a1978f5c-4eb8-4f68-95a9-bc2173440824, bản v1 ec307e5c-908c-4fe2-8f7e-350e93d9a1e5.

Ma trận ô việc cá nhân theo thứ tự Writer / Artist / Editor / Producer, kèm số mục chặn Gate 1 trong ngoặc. Stub 1/0/0/0 (1) → Định nghĩa 0/1/0/0 (1) → Nộp 0/0/1/0 (1) → Trả sửa 0/1/0/0 (1) → Nộp lại 0/0/1/0 (1) → Canon 0/0/0/0 (0). Cả sáu bước, ID ô cá nhân từ work-cells và /me/work khớp cả bốn vai. Nộp lại tạo conceptEventId mới trên cùng v1. Editor khóa theo event cũ nhận 409. Khóa đúng event thành công, ô cá nhân và GateBlock biến mất.

Sidebar mở đúng Series Bible ở cả bốn vai. Chrome thấy số cá nhân của Writer, Artist và Editor tại các bước có việc tương ứng. Producer dùng nhãn chờ duyệt; GateBlock nằm ngoài việc cá nhân theo Q-d. Việc của tôi xuyên studio và trong series hiển thị ô ở các bước Artist và Editor tương ứng. Writer mở đúng stub từ Tổng quan series và Bảng việc trên fixture quyền. Ô Writer xuyên studio lúc tạo stub của One Piece đã đối chiếu qua API; lần kiểm tra Chrome riêng chưa xác nhận được.

Bảng việc Writer mở đúng Chi tiết của stub và mở đúng chương Tiền kỳ từ GateBlock. Thẻ Artist xuất hiện ở hai bước cần vẽ. Thẻ Bible đã kiểm tra không có nút chọn gán. Editor và Producer thiếu thẻ ở tab Phân công Tiền kỳ dù API có ô. Theo dõi ở TASK-44.5.1.

Hàng Artist ở Tổng quan series thiếu revisionId. Chrome xác nhận URL entry chỉ mở màn Bible, còn entityId + revisionId mở đúng Chi tiết. Theo dõi ở TASK-44.5.2. Tiền kỳ Producer hiển thị một mục chưa xác nhận trước khi khóa và Canon đã khóa sau khi khóa. Nút Xem Bible mở tab Kịch bản của đúng chương.

Quyền đã xác minh trực tiếp trên series QA riêng. Đổi vai người nộp từ Artist sang Editor trong series đó: 0 ô cá nhân ở cả series và xuyên studio, 1 ô chỉ xem trong danh sách chung. Editor khác có 1 ô và khóa thành công. Người tự vẽ và Producer đều nhận 403 khi khóa. Đã phục hồi vai Artist của fixture. Ba bài kiểm thử quyền liên quan đều qua.

AC #3 và #4 đã xác minh. AC #1 và #2 còn mở theo hai lỗi đã tách. Giữ dữ liệu có nhãn QA BWC trên local để đối chiếu.

2026-12-07 chạy lại đối chiếu trên code đã sửa 44.5.1/44.5.2 (FE 9d43861e) cộng 44.8/44.9, bằng API và trình duyệt trong app với 4 tài khoản DevUserSeeder. Fixture mới có nhãn QA BWC 44 trên One Piece (series c5f7f25d-048a-4512-9208-60e577e2b881): chương Ch.90 a2f4eea6-ebab-4cf7-ba04-c894b60fea90 (Tiền kỳ, hạn 2027-01-15, kịch bản có thoại của 'QA BWC 44'), mục 1a2f3b6e-bfea-42fa-9433-4ba8d1c97dd0, bản mặc định fdceee2d-6c89-400c-966c-a9ee1f048211. Mục QA cũ a1978f5c… không còn trong DB.

Vòng giao (Editor giao Chloe, hạn 2027-01-10) → nộp → trả sửa → nộp lại → khóa event cũ 409 → khóa event mới 200. Ở mọi bước, ID ô work-cells?mine=true trùng /me/work cho Writer/Artist/Editor/Producer; GateBlock Ch.90 = 1 = readiness BIBLE_REFERENCE_BLOCKED cho tới khi khóa, sau khóa 0.

Trình duyệt:
- Producer: khối Tổng quan 'Bible chặn Gate 1' (Ch.90, 1 mục) = làn GateBlock ở Phân công Ch.90 = Tiền kỳ '1 mục chưa xác nhận'; cả hai mở tab Tiền kỳ của Ch.90; Việc của tôi 0.
- Editor sau nộp: sidebar Việc của tôi 2 = Series Bible 2 = API 2; thẻ EditorLock ở Phân công Ch.90 mở đúng mục/bản, 'Mở hồ sơ' có nút khóa.
- Artist sau trả sửa: Tổng quan series 4 hàng Bible = badge 4 = API 4, hàng QA mở thẳng Chi tiết đúng revision; sau khóa 3 hàng = badge 3, không còn GateBlock.
- Form giao của Editor hiện 'Chương đang chờ: Ch.90 · hạn chương sớm nhất 15 thg 1, 2027'.

AC #1, #2 đạt. Dữ liệu QA BWC 44 giữ lại trên DB local (Ch.90 và mục, mục đã khóa Canon) để đối chiếu; xoá được khi không cần.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã đối chiếu ô việc Bible trên local với 4 vai qua một vòng đầy đủ: giao, nộp, trả sửa, nộp lại, khóa.

Đã khớp:
- Ở từng bước, số đếm khớp giữa badge sidebar, Việc của tôi (series và xuyên studio), Bảng việc/Phân công Tiền kỳ và Tiền kỳ.
- Đích bấm mở đúng mục/revision hoặc chương.
- Người tự vẽ và Producer không có quyền khóa (đã xác minh trước đó).

Hai lỗi QA tìm ra đã sửa và nghiệm thu: TASK-44.5.1 (thẻ Bible trong Phân công Tiền kỳ) và TASK-44.5.2 (đích mở ô Artist thiếu revisionId).

Kiểm chứng gồm test tự động bibleCountConsistency, test theo module, API so ID ô việc và trình duyệt trên fixture QA BWC 44.

Lưu ý: thẻ EditorLock mở màn xem trước, cần bấm thêm 'Mở hồ sơ' để khóa. Fixture QA BWC 44 còn trên DB local.
<!-- SECTION:FINAL_SUMMARY:END -->
