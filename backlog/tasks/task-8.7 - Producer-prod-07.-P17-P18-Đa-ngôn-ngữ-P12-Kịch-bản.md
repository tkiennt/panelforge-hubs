---
id: TASK-8.7
title: '[Producer] prod-07. P17/P18 Đa ngôn ngữ + P12 Kịch bản'
status: Done
assignee:
  - agy
created_date: '2026-11-29T10:25:27Z'
updated_date: '2026-12-05T08:53:31Z'
labels:
  - producer
dependencies: []
parent_task_id: TASK-8
ordinal: 271000
---

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Giao agy (run id prod-07), worktree .worktrees/fe-producer-screens, nhánh trungkien-producer-screens, theo .agy-briefs/prod-07-languages-script.md. Xếp hàng sau prod-06-fix2, chỉ chạy khi agy của lượt đó kết thúc SUCCESS và worktree sạch.
1. Tab Kịch bản (P12): chỉ xem, hiện bản đã gửi hoặc đã chốt, không hiện bản Writer đang sửa. Nhân vật và biến thể lấy từ dữ liệu thật của chương.
2. Tab Đa ngôn ngữ (P17/P18): dùng lại ChapterLanguageEditions, chỉ bổ sung phần thiếu có nguồn thật.
3. Theo spec V2.6: Publisher phát hành, không thêm nút phát hành cho Producer; không tính era theo số chương (Q16).
4. Test, i18n vi/en. Claude nghiệm thu diff. Không sửa backend, không merge, không push.

Bản sửa (tự động theo yêu cầu của Kiên 30/11): agy run id prod-07-fix, từ cb46c7fe, theo .agy-briefs/prod-07-fix.md. Test thu hẹp, -SkipVerify, không merge, không push. Đạt rồi mới giao TASK-8.8.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
30/11 TẠM DỪNG (Kiên đổi tài khoản agy): đã dừng lượt prod-07, chạy từ e1d91629. Code dở chưa commit vẫn nằm trong .worktrees/fe-producer-screens; không checkout, reset hay xoá. Bản sao: .agy-runs/prod-07-paused-20261130 (tracked.patch, untracked.tar, log, task.md).
Khi chạy tiếp: dùng run id mới, đọc git status, git diff và file mới trước rồi làm tiếp theo .agy-briefs/prod-07-languages-script.md, không làm lại từ đầu. Chỉ chạy các file test được chỉ định.

30/11 nghiệm thu prod-07b (c4a4f8bc, cb46c7fe): CHƯA ĐẠT. Tab Đa ngôn ngữ đúng yêu cầu, chỉ còn phải kiểm tra route của nút ngôn ngữ phát hành. agy chỉ chạy các file test được chỉ định; theo báo cáo agy: 24 test, tsc và eslint đạt.
Lỗi tab Kịch bản: isUsedInChapter luôn trả true; lỗi tải cast/Bible bị nuốt nên hiện 'Thiếu Bible'; bản đã chốt thiếu ID thì lấy versions[0]; entityId của dòng (ID dòng kịch bản) bị dùng làm ID Bible; dữ liệu chương cũ có thể đè chương mới; createdBy bị hiện là Writer; link Series Bible sai tham số; nhân vật quần chúng bị tính là chưa đạt.

30/11 nghiệm thu prod-07-fix (c50d6a85): ĐẠT. Đã đọc toàn bộ phần code thay đổi, không tự chạy lại test. Theo báo cáo agy: 27 test trong 3 file được chỉ định, tsc và eslint đạt (agy chạy thêm routePaths.test.ts). Chuyển sang TASK-8.10: nút 'Thêm ngôn ngữ phát hành' đang ẩn vì chưa có màn cài đặt series.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Tab Kịch bản (P12) và tab Đa ngôn ngữ (P17/P18) trên nhánh trungkien-producer-screens, commit c4a4f8bc, cb46c7fe, c50d6a85. Tab Kịch bản chỉ xem: hiện bản đã gửi hoặc bản đã chốt theo đúng ID, không lộ bản nháp; nhân vật, biến thể và mục Bible lấy từ dữ liệu cast, Bible và refs của chương; lỗi tải hiện rõ, không báo nhầm "Thiếu Bible". Tab Đa ngôn ngữ dùng lại ChapterLanguageEditions, không có nút phát hành của Publisher. Test được chỉ định, tsc và eslint đạt theo báo cáo agy. Chưa chạy toàn bộ test, chưa kiểm tra trên trình duyệt, chưa merge, chưa push. Nút thêm ngôn ngữ phát hành đang ẩn, làm ở TASK-8.10.
<!-- SECTION:FINAL_SUMMARY:END -->
