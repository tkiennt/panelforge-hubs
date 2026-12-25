---
id: TASK-78.6
title: >-
  ULP-X. [FE] Rà giảm thẻ và phân trang cho Editor/Publisher, gắn phân trang cho
  Reader
status: Done
assignee: []
created_date: '2026-12-10T18:21:43Z'
updated_date: '2026-12-25T07:27:31Z'
labels:
  - ui-loop
  - reader
  - publisher
dependencies: []
parent_task_id: TASK-78
priority: low
type: task
ordinal: 486000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần còn lại khi dừng hai làn:
- Editor/Publisher chưa rà màn nhiều thẻ, chưa lập bảng phân trang.
- Reader chưa gắn phân trang: lịch sử Ví, danh sách chương, Thư viện, catalog.
- Gắn phân trang phải dùng `src/shared/ui/Pagination.tsx` và `useClientPagination` do làn Admin đang làm. Chỉ bắt đầu sau khi hai thứ đó đã merge.

Ngoài làn, giao cho Main:
- Hồ sơ (`UserProfileView` dùng chung): thu ảnh bìa, bỏ dòng mô tả.
- P2 `ChapterFrame` dùng chung: tab và chip ở 375 px.
- Route guard báo "Vai trò USER" ngay sau khi đăng nhập.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 lane-reader (phần Reader): đã gắn Pagination/useClientPagination cho lịch sử Ví (20), chương trang series (20, Codex `1cfd2181`), Thư viện (24); catalog duyệt đổi sang Pagination dùng chung (server 24). Trên `feature/ui-reader-fe`, CHƯA merge. Cần API phân trang cho lịch sử Ví (BE cắt 50). Thông báo Reader dùng NotificationCenterView chung, ngoài làn.

2026-12-11 lane ui-editor-publisher (phần Editor/Publisher): đã làm trên `feature/ui-editor-publisher-fe` `5c690580..befcd82c`, CHƯA merge.
- Hàng đợi duyệt Editor: 1 dòng chữ tổng thay 2 chip; mỗi thẻ còn 1 chip; chip thời gian chờ chỉ hiện khi quá hạn; mỗi cột có "Xem thêm" 12 thẻ.
- Bible Editor: "Xem thêm" 24 mục.
- Publisher: xem TASK-79.
- Bảng giảm thẻ và bảng phân trang ở ui-loop-editor-publisher.md, mục Vòng 4.
- Còn lại ngoài làn: `ChecksTab` và `ChapterAiMarksModal` vẫn ghi cứng locale; `ReviewView` chờ AIH.

2026-12-11 phần Reader đã merge vào trungkien tại `2e96d9c3` (Codex `1cfd2181` cho chương series + catalog). Còn lại: Editor/Publisher, và API phân trang lịch sử Ví ở BE (đợt 2).

2026-12-11 Merge: phần Editor/Publisher đã vào trungkien ở `8b4fd9ca` (chưa push). Ảnh trước và sau ở 1440/375 nằm trong `ep-r4-shots/`.

### Sau deploy
- Đã làm xong, đang chờ Orchestrator audit, CHƯA merge. Nằm trên nhánh `feature/ui-editor-publisher-fe` tại `fa117001` (= trungkien `8b4fd9ca` + 2 merge):
  - `38c2786c`: merge agy `f66596ce` fix(ui). `ReviewInsights` chuyển 15 chuỗi `vi ? … : …` sang `production.reviewInsights.*` (vi/en) và có test mới.
  - `fa117001`: merge Codex `e86fca19` fix(editor). `ReviewView`, `ChecksTab` và `ChapterAiMarksModal` định dạng ngày bằng `Intl.DateTimeFormat(lang)`.
  - Test: 4 file, 32/32 xanh.
- `ChapterAiMarksModal` KHÔNG gate qua `AI_IMAGE_UI_ENABLED`. Modal này chỉ mở từ banner 409, tức khi BE chặn duyệt vì còn dấu AI chưa xác nhận. Nếu gate thì Editor không còn đường xác nhận để qua cổng duyệt, mà xác nhận đầu ra AI là bước con người bắt buộc.

2026-12-11 (gom nhánh): `feature/ui-workbench-fe` (f1662b3a thu gọn inspector Artist + phân trang lịch sử trang/chương/kịch bản; eb131b61 Reader đọc từng chương, mục lục phân trang 20) đã merge trungkien vào nhánh (859e4c49). typecheck, i18n:check xanh; 95/96 test liên quan xanh, 1 lỗi ArtistCanvaSidebar 'Script tab' cũng hỏng trên trungkien (có sẵn, không do nhánh). Đã vào trungkien FE ở `3f506d54` (chưa push). Nhánh và worktree đã xoá.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Phân trang và giảm thẻ cho Editor, Publisher, Reader đã merge FE 3f506d54 và fafa555d (2026-12-11). Đóng khi rà plan 2026-12-25, không chạy lại test.
<!-- SECTION:FINAL_SUMMARY:END -->
