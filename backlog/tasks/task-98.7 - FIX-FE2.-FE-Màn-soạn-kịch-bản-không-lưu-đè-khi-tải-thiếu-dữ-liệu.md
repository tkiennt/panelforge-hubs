---
id: TASK-98.7
title: FIX-FE2. [FE] Màn soạn kịch bản không lưu đè khi tải thiếu dữ liệu
status: Done
assignee:
  - '@claude'
created_date: '2026-12-25T08:29:38Z'
updated_date: '2026-12-25T09:39:28Z'
labels:
  - v3
  - ERR
  - fe
  - writer
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: high
type: bug
ordinal: 615000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Làm đầu tiên: có nguy cơ mất kịch bản. Đã chạy thử trên chương 5 trang, 15 khung, 25 dòng lời. Khi danh sách trang, khung hoặc lời thoại tải lỗi, màn soạn không báo gì và coi như rỗng. Bấm lưu thì gửi đi bản thiếu: lỗi trang còn 1 trang 1 khung, lỗi khung còn 5 khung mất hết id, lỗi lời thoại còn 0 dòng. Khi khung lỗi, app còn tự lưu bản nháp thiếu dù Writer chưa gõ gì.

Mã phiên bản gửi kèm vẫn đúng nên chốt xung đột của BE không cản được; theo mã BE, khung và lời vắng mặt sẽ bị xoá, trừ khung đã có tranh hoặc đang sản xuất.

Phát hiện N1. Cách thử và ảnh ở REPORT.md §8.1. TASK-97.3 đang sửa cùng màn soạn, cần phối hợp trước khi bắt đầu.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Trang, khung hoặc lời thoại tải lỗi thì màn soạn báo không tải được kèm nút Thử lại, không hiện như kịch bản trống
- [x] #2 Khi chưa tải đủ, không lưu, không tự lưu bản nháp và không gửi duyệt được, kể cả bằng phím tắt
- [x] #3 Tải lại lỗi giữa phiên không làm mất chữ Writer đang gõ
- [x] #4 Chương thật sự trống vẫn soạn được bình thường
- [x] #5 Tải lại thành công thì soạn và lưu đủ trang, khung, lời như ban đầu
- [x] #6 Có test cho từng lời gọi lỗi, khẳng định không có lệnh ghi nào được gửi
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. useScriptPages: lời gọi trang, khung, lời thoại lỗi thì ném lỗi, không trả rỗng. Thêm một trạng thái nội dung theo chương: loading, ready, failed (chưa có gì để soạn), stale (tải lại lỗi, chữ cũ còn trên màn).
2. useScriptWorkingCopy: chỉ lưu, tự lưu, gửi duyệt khi trạng thái là ready, kể cả Ctrl+S. Làm mới lỗi sau khi đã lưu thành công thì giữ nguyên chữ đang có.
3. useScriptReload: tải đủ nội dung rồi mới đổi mã phiên bản và nội dung; lỗi thì giữ chữ cũ, chuyển sang stale.
4. Giao diện: failed hiện khung lỗi kèm Thử lại thay cho editor; stale hiện thông báo kèm Thử lại và editor chỉ đọc. Câu vi và en.
5. Test từng lời gọi lỗi, chương trống thật, tải lại lỗi giữa phiên, thử lại thành công. Chạy lại phép thử trình duyệt ở REPORT.md §8.1.
Làm trong worktree panelforge-agent-task-98-7 vì phiên plr-fe đang sửa ScriptEditorView, ScreenplayBody và writer.json.

Bổ sung theo góp ý của phiên điều phối: applyContent bỏ qua chương không còn mở; chữ gõ trong lúc tải lại được giữ cùng mã phiên bản cũ; chưa biết có bản nháp tự lưu hay không thì chưa tự lưu, có nút Thử lại.
Phát hiện thêm khi làm: mã phiên bản chỉ đổi cùng lúc với chữ (trước đây tự nhảy sang bản mới của người khác, né được 409); lưu xong mà tải lại lỗi thì editor không quay về chữ cũ; mở lại chương luôn tải lại.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Màn soạn kịch bản không còn coi tải lỗi là chương trống. Trang, khung hoặc lời thoại tải lỗi thì hiện báo lỗi kèm Thử lại, khoá soạn, lưu, Ctrl+S, tự lưu và gửi duyệt. Lỗi giữa phiên thì chữ cũ còn trên màn, chỉ đọc cho tới khi tải lại được.

FE commit c5bca0e4, gộp vào trungkien ở 3d4ffc60. Chưa push.

Kiểm tra: trên trungkien sau gộp, 67 test của ScriptEditorView và useScriptPages đạt, typecheck đạt, i18n đủ hai ngôn ngữ. Trước gộp, eslint và ui:check đạt; lượt chạy 216 test của script-editor và components/script có 3 test quá 5 giây lúc máy nặng tải, chạy lại riêng file đó thì 61/61 đạt. Thử trên trình duyệt với chương 5 trang: ba lỗi đều không gửi lệnh ghi nào, Thử lại rồi lưu gửi đủ 5 trang, 15 khung có id, 25 lời.

Chưa kiểm: lỗi giữa phiên và lỗi tải bản nháp mới có test tự động, chưa thử trên trình duyệt; lệnh ghi trong phép thử bị chặn nên chưa lưu thật vào BE.

Còn lại: danh sách phiên bản lỗi ngay lần mở đầu, người khác lưu bản mới trước khi Writer bấm Thử lại, thì mã phiên bản mới đi với chữ cũ. Lỗi này có từ trước, khe hẹp. pageService.getPagesByChapter vẫn nuốt lỗi ở các màn khác (TASK-98.12).
<!-- SECTION:FINAL_SUMMARY:END -->
