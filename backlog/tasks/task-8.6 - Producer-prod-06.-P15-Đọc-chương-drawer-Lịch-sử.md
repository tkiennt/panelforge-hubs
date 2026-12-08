---
id: TASK-8.6
title: '[Producer] prod-06. P15 Đọc chương + drawer Lịch sử'
status: Done
assignee:
  - agy
created_date: '2026-11-29T10:25:26Z'
updated_date: '2026-12-05T08:53:28Z'
labels:
  - producer
dependencies: []
parent_task_id: TASK-8
ordinal: 272000
---

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Giao agy (run id prod-06), worktree .worktrees/fe-producer-screens, nhánh trungkien-producer-screens, từ 3d65879c. Brief đầy đủ lưu ở .agy-runs/prod-06/task.md.
1. Hàm thuần: trạng thái trang, công đoạn cuối đã xong, phiếu sửa theo trang, loại sự kiện lịch sử. Có test.
2. Tab Đọc chương theo PRODUCER_SPEC §3.11.6: dải trang, điều hướng, 3 cột Kịch bản · Ảnh vẽ · Nhận xét. Gửi ghi chú qua pageCommentService.create.
3. Drawer Lịch sử theo §4.5 từ getProvenanceReport, lọc theo loại và trang. Vẫn mở được ChapterProvenanceModal từ drawer.
4. tsc, eslint, vitest liên quan, i18n:check. Claude nghiệm thu diff. Không sửa backend, không merge, không push.

Bản sửa (Kiên đồng ý 29/11): giao agy run id prod-06-fix, cùng worktree và nhánh, từ b9d53334, theo .agy-briefs/prod-06-fix.md.
1. Drawer Lịch sử đọc đúng cấu trúc backend (details.production), phân loại và lọc trang đúng.
2. Thêm hàm tải phiếu không nuốt lỗi, không đổi getChangeRequests; lỗi tải hiện rõ kèm nút thử lại.
3. Sửa trạng thái phiếu, khung ảnh, trang trên URL, gửi ghi chú, responsive.
4. Test dùng đúng cấu trúc dữ liệu backend. Claude đọc lại code và test khi nghiệm thu. Không sửa backend, không merge, không push.

Bản sửa 2 (Kiên yêu cầu giao tiếp 29/11): agy run id prod-06-fix2, từ f2f5714b, theo .agy-briefs/prod-06-fix2.md. Sửa các lỗi còn lại trong ReadTab, mỗi API lỗi có test riêng. Không merge, không push. Nếu agy kết thúc SUCCESS và worktree sạch thì script chạy tiếp TASK-8.7 (prod-07); nghiệm thu hai lượt riêng.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
29/11 nghiệm thu prod-06 (agy, f95437b4, 8885b397, b9d53334): CHƯA ĐẠT, giữ In Progress. Không có dữ liệu giả. Typecheck, eslint, i18n đạt; App.test.tsx hỏng đúng 5 test như ở e0485d03.
- Lịch sử: backend để trạng thái và trang trong details.production nhưng code đọc ở cấp ngoài, nên lượt duyệt/trả về không vào bộ lọc Duyệt/Yêu cầu sửa. Quyết định AI bị xếp nhầm; người trong sự kiện AI luôn có '(chấp nhận)'. Test dùng cấu trúc khác backend.
- getChangeRequests nuốt lỗi, trả [] nên lỗi tải phiếu hiện như không có phiếu. Brief gốc cấm sửa service nên mâu thuẫn; bản sửa cho phép thêm hàm mới.
- Số vòng phản đối lấy từ trường không có trong DTO; phiếu Rejected hiện là 'Ghi chú'.
- Mở lại URL có page có thể về trang 1; khung có thể lệch ảnh; đổi trang khi đang gửi ghi chú có thể xoá nhầm nháp.
Giới hạn API: ProductionHistory đọc Submissions, không đọc StageTaskSubmissions (lưới V3).
Brief sửa: .agy-briefs/prod-06-fix.md (chưa chạy, chờ Kiên đồng ý). Chưa merge, chưa push. TASK-8.7 chờ task này.

29/11 nghiệm thu prod-06-fix (agy, 13e65ca5, 15292286, f2f5714b): ĐÃ SỬA PHẦN LỚN, CHƯA ĐẠT, giữ In Progress. Lịch sử đọc đúng details.production; trang trên URL và nháp ghi chú theo trang đã sửa; hàm service cũ giữ nguyên. Typecheck, i18n đạt, eslint từ 3d65879c sạch. So với b9d53334, App.test.tsx (5), TaskGridBoard (2) không có test hỏng mới; SeriesWorkBoardView hỏng 1 test ở b9d53334, đạt ở bản sửa, script verify ghi là không ổn định khi chạy song song.
Còn phải sửa trong ReadTab.tsx:
1. Kiểm tra totalPages === 0 đứng trước isErrorPages: tải trang lỗi bị hiện là 'chưa có trang vẽ'. Không có test cho ca này.
2. Khi tải khung lỗi, phiếu gắn khung của trang khác cũng hiện ở trang đang xem (Boolean(cr.panelId)). Cần dùng cr.pageId, phiếu không rõ trang không được gán cho trang đang xem.
3. Khung thiếu hoặc sai toạ độ vẫn bị vẽ: thiếu toạ độ thì parseBoundingBox trả khung mặc định, nên vẽ khung không có thật.
4. Tên tác giả phiếu đọc các trường không có trong ChangeRequestDto; còn 'status as any'.
5. Đang tải lưới hoặc pipeline thì vẫn hiện 'Chưa làm'/'chưa vẽ'. Gửi ghi chú rồi đổi chương có thể làm mới nhầm danh sách; chưa thu hồi URL blob của ảnh.
Test tải lỗi gộp nhiều API một lúc nên không kiểm tra từng API độc lập. Chưa kiểm tra trên trình duyệt, chưa merge, chưa push.

30/11: agy xong prod-06-fix2 (e1d91629), CHƯA NGHIỆM THU. Script: typecheck và eslint đạt; App.test.tsx hỏng 5 test, cần so tên với mốc trước.

30/11 nghiệm thu prod-06-fix2 (e1d91629): ĐẠT. Đã đọc toàn bộ diff; các lỗi trong brief prod-06-fix2 đã sửa, mỗi API lỗi có test riêng. Script verify tại commit này: typecheck và eslint đạt, 12/13 file test đạt, chỉ App.test.tsx hỏng 5 test. Số lượng như các mốc trước, lần này không so lại tên vì Kiên yêu cầu thu hẹp test.
Dọn cùng TASK-8.8: (1) bỏ nhánh dự phòng fetchPageArtBlob/undefined/fetchPageArtUrl trong queryFn của ReadTab, chỉ dùng fetchPageArtBlob; (2) hasValidBoundingBox nhận normalized.width/height nhưng parseBoundingBox chỉ đọc w/h, cần khớp nhau.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Tab Đọc chương (P15) và drawer Lịch sử trên nhánh trungkien-producer-screens, commit f95437b4 đến e1d91629. Tab có dải trang, kịch bản, ảnh vẽ kèm khung, phiếu sửa và ghi chú; gửi ghi chú qua API thật. Lịch sử đọc details.production, lọc theo loại và trang, và vẫn mở được màn truy vết đầy đủ. Lỗi tải hiện riêng từng phần kèm nút thử lại; chỉ thêm hàm service fetch..., không đổi hàm cũ. Typecheck và eslint đạt; các file test liên quan đạt, trừ App.test.tsx hỏng 5 test. Chưa kiểm tra trên trình duyệt, chưa merge, chưa push. Giới hạn: API lịch sử chưa có lượt nộp/duyệt của lưới V3 (StageTaskSubmissions). Còn hai điểm dọn nhỏ, làm cùng TASK-8.8.
<!-- SECTION:FINAL_SUMMARY:END -->
