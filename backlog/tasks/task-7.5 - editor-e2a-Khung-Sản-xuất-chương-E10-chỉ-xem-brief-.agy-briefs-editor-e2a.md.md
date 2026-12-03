---
id: TASK-7.5
title: >-
  editor-e2a: Khung Sản xuất chương + E10 chỉ xem (brief
  .agy-briefs/editor-e2a.md)
status: Done
assignee:
  - agy
created_date: '2026-11-29T10:18:35Z'
updated_date: '2026-11-30T05:19:25Z'
labels:
  - agy
dependencies: []
parent_task_id: TASK-7
ordinal: 281000
---

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Giao agy (run id editor-e2a), worktree .worktrees/fe-editor-screens, nhánh trungkien-editor-screens, từ 4b08b784. Làm theo .agy-briefs/editor-e2a.md, dặn thêm PATH node và chờ lệnh chạy xong.
1. Route series/:seriesId/production, sidebar cấp series, breadcrumb.
2. Khung EditorChapterProductionView (thẻ chương, 4 tab, 3 giai đoạn, URL).
3. Tab review chỉ xem (E10), hàm thuần pageReviewStatus.ts, test.
4. tsc, eslint, vitest liên quan, i18n:check. Claude nghiệm thu diff. Không merge, không push. E11 và E12 ngoài phạm vi.

Bản sửa (Kiên đồng ý 29/11): giao agy run id editor-e2a-fix, cùng worktree và nhánh, từ f55f59de, theo .agy-briefs/editor-e2a-fix.md.
1. Thay toàn bộ dữ liệu giả bằng nguồn thật; không có nguồn thì để trạng thái trống.
2. Sửa trạng thái trang, URL, sidebar, breadcrumb, lịch sử trang.
3. Đủ i18n vi/en, dùng component và token có sẵn, eslint 0 lỗi.
4. Test dùng dữ liệu riêng và kiểm tra nội dung đổi theo trang. Claude đọc lại toàn bộ code màn này khi nghiệm thu. Không merge, không push.

Bản sửa 2 (Kiên yêu cầu giao tiếp 29/11): agy run id editor-e2a-fix2, từ 16c64536, theo .agy-briefs/editor-e2a-fix2.md. Sửa lịch sử theo dữ liệu backend, lỗi tải, phiếu, trang, i18n; mỗi API lỗi có test riêng. Đạt rồi mới giao TASK-7.6. Không merge, không push.

Bản sửa 3 (tự động theo yêu cầu của Kiên 30/11): agy run id editor-e2a-fix3, từ 1e162845, theo .agy-briefs/editor-e2a-fix3.md. Test thu hẹp, -SkipVerify, không merge, không push. Đạt rồi mới giao TASK-7.6.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Bước tiếp theo khi làm lại. Brief đã viết sẵn. Sau đó: E11 (tách useChapterReview), E07–E09.

29/11 nghiệm thu editor-e2a (agy, 5e1b1b32 → f55f59de): KHÔNG ĐẠT, giữ In Progress.
- Màn E10 hiển thị dữ liệu giả: trang SVG vẽ sẵn, kịch bản viết cứng (Kai/Linh), '0 yêu cầu sửa', sự kiện lịch sử và số trang mặc định 24. Phiếu sửa thật không được tải. Bộ lọc lịch sử không có tác dụng, 'Lịch sử trang N' không mở đúng trang N.
- Breadcrumb ghép UUID chương thành Ch.<uuid>. Đổi series có thể giữ query cũ, cần kiểm tra khi sửa.
- Không sửa locale; thiếu 10 khoá vi/en, màn mới viết cứng tiếng Việt. ESLint: 46 lỗi prettier/prettier.
- Typecheck đạt. App.test.tsx hỏng đúng 5 test như ở 4b08b784, không có test hỏng mới trong file này.
Brief sửa: .agy-briefs/editor-e2a-fix.md (chưa chạy, chờ Kiên đồng ý). Chưa merge, chưa push. TASK-7.6 chờ task này.

29/11 nghiệm thu editor-e2a-fix (agy, 5cc905a8, 16c64536): CHƯA ĐẠT, giữ In Progress. Dữ liệu giả cũ đã bỏ; typecheck đạt, App.test.tsx hỏng đúng 5 test như 4b08b784.
- Lịch sử đọc trường không có trong node: lượt nộp/duyệt/trả về bị xếp vào Giai đoạn, người luôn là 'Hệ thống'.
- Phiếu: getChangeRequests nuốt lỗi, bỏ qua cr.pageId, đếm Resolved là đang mở, hiện UUID khung. Bộ tải trang dùng getPagesByChapter, hàm này trả MOCK_PAGES khi API lỗi. Ảnh đang tải hoặc lỗi hiện như chưa có ảnh.
- Tìm trang theo vị trí mảng; breadcrumb chỉ ẩn UUID, chưa hiện số chương.
- Khoảng 89 dòng tiếng Việt viết cứng, thiếu 3 khoá vi/en, còn text-[10px]/[11px], 1 lỗi prettier (routePaths.test.ts).

30/11 TẠM DỪNG (Kiên đổi tài khoản agy): đã dừng lượt editor-e2a-fix2. Code dở chưa commit vẫn nằm trong .worktrees/fe-editor-screens; không checkout, reset hay xoá. Bản sao: .agy-runs/editor-e2a-fix2-paused-20261130 (tracked.patch, untracked.tar, log, task.md).
Khi chạy tiếp: dùng run id mới, đọc git diff trước và làm tiếp, không làm lại từ đầu. Bỏ thay đổi ngoài phạm vi trong src/lib/i18n.tsx nếu không có lý do bắt buộc. Không chạy vitest related trên service dùng chung, chỉ chạy các file test được chỉ định.

30/11 nghiệm thu editor-e2a-fix2b (e93c60b3, 1e162845): GẦN ĐẠT, chưa chuyển Done. i18n.tsx đã hoàn tác; lịch sử, lỗi tải, MOCK_PAGES và cách đếm phiếu đã sửa. Theo báo cáo agy: 12 test được chỉ định, tsc và eslint đạt.
Còn: phiếu đang tải/lỗi làm trang xong hiện 'Chờ duyệt'; tải trang lỗi làm mất page trên URL; breadcrumb không cập nhật số chương; so versionNumber giữa các công đoạn nên có thể chọn sai ảnh; cr.pageId ngoài danh sách vẫn được ghép cách khác; đọc panelNumber không có trong DTO; nhãn trạng thái chưa dịch, 6 khoá chưa có trong file dịch.

Nghiệm thu bản sửa 3 (7562040f): các lỗi về trạng thái phiếu, page trên URL, breadcrumb, ghép phiếu, số khung, ảnh edition-art và bản dịch đã sửa đúng theo diff (108 khoá đủ vi/en). CHƯA ĐẠT: hàm chọn ảnh selectPageArtwork không được dùng khi chạy; artwork.service.ts có bản chép đọc orderIndex trong khi DTO chỉ có stageOrder, nên phác thảo v5 vẫn có thể thắng màu v1. Query ảnh không chờ công đoạn. Claude tự chạy npm run typecheck và có lỗi TS2345 tại ChapterReviewTab.tsx(160,73), trái với báo cáo tsc 0 lỗi của agy. Bản sửa 4: .agy-briefs/editor-e2a-fix4.md, run id editor-e2a-fix4. Chưa kiểm trên trình duyệt.

Nghiệm thu bản sửa 4 (d1a8e7af): lỗi chọn ảnh đã sửa. Chỉ còn một hàm selectPageArtwork dùng stageOrder, được fetchPageArtUrl gọi khi chạy; query chờ công đoạn và có thứ tự công đoạn trong key. Claude tự chạy npm run typecheck: 0 lỗi. agy báo 25 test được chỉ định đạt (Claude không chạy lại). Chưa kiểm trên trình duyệt.
CÒN 1 LỖI MỚI, giữ In Progress: bản sửa bỏ trạng thái tải/lỗi của lưới, nên khi lưới lỗi trang không có phiếu hiện 'Chưa làm' và mất các ô cần sửa. Sửa ở commit đầu của lượt editor-e4a (TASK-7.6), đạt thì chuyển Done.

Nghiệm thu commit cef94fb4: khi lưới lỗi, dải trang hiện trạng thái chưa rõ, có cảnh báo và nút thử lại (đạt theo diff). CÒN: khi lưới đang tải, panel phải vẫn có thể hiện '0 đang mở' và 'Không có yêu cầu sửa'. Sửa ở mục D1 của lượt editor-e4a-fix; giữ In Progress.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Khung Sản xuất chương của Editor và tab Duyệt trang chỉ xem (E10) dùng dữ liệu thật, trên nhánh trungkien-editor-screens. Chưa merge, chưa push.

Đã có: route production cấp series, breadcrumb có số chương, thẻ chương, 4 tab và 3 giai đoạn, dải trang và trạng thái trang, ảnh trang (công đoạn cao nhất theo stageOrder khi đang sản xuất; edition-art khi Hậu kỳ hoặc đã phát hành), kịch bản theo trang, phiếu sửa và lịch sử chương. Lỗi tải hiện cảnh báo và nút thử lại, không hiện dữ liệu giả. Lưới đang tải hoặc lỗi không còn hiện "Chưa làm", "0 đang mở" hoặc "Không có yêu cầu sửa".
Commit: 5e1b1b32, 26d2d8f3, f55f59de, 5cc905a8, 16c64536, e93c60b3, 1e162845, 7562040f, d1a8e7af, cef94fb4, 05a17cc9.

Kiểm tra: Claude đọc diff của từng lượt. Tại 7b806489 (gồm cả phần đang làm của TASK-7.6), Claude tự chạy typecheck (0 lỗi) và 4 file test của màn này (78/78 đạt). ESLint còn 1 lỗi prettier trong test của TASK-7.6, sửa ở editor-e4a-fix2.
Chưa kiểm: trình duyệt, toàn bộ test, i18n:check (thu hẹp theo yêu cầu của Kiên). Luồng duyệt thật (E11) thuộc TASK-7.6 và chưa xong.
<!-- SECTION:FINAL_SUMMARY:END -->
