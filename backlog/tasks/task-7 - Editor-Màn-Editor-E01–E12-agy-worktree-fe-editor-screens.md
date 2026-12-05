---
id: TASK-7
title: '[Editor] Màn Editor E01–E12 (agy, worktree fe-editor-screens)'
status: Done
assignee: []
created_date: '2026-11-29T10:18:22Z'
updated_date: '2026-12-05T08:52:17Z'
labels:
  - editor
  - fe
  - agy
dependencies: []
references:
  - .agy-runs/editor-ref/EDITOR_SCREENS_DETAIL.md
  - .agy-runs/editor-ref/editor.html
  - .agy-briefs/studio-ui-common.md
ordinal: 286000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dựng lại màn Editor theo EDITOR_SCREENS_DETAIL.md + mock editor (5).html. agy code trong worktree .worktrees/fe-editor-screens (nhánh trungkien-editor-screens, tách từ trungkien). Claude viết brief + nghiệm thu. Kien kiểm thử trước khi merge vào trungkien. Không push. Phase 0 (token + widget dùng chung) cũng làm ở đây để thread Producer dựng tiếp. Endpoint C1/C2x chưa có → dùng nguồn tạm của spec.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TẠM DỪNG 2026-11-29 (Kiên yêu cầu; agy hết token). Trạng thái: worktree .worktrees/fe-editor-screens, nhánh trungkien-editor-screens, 8 commit trên trungkien, sạch, chưa merge, chưa push. Xong: 7.1 Phase 0a (widget), 7.2 Phase 0b (useEditorQueue), 7.3 E01+E02+sidebar studio.

BƯỚC TIẾP: (1) 7.5→ đổi thứ tự đã chốt: khung Sản xuất chương + E10 chỉ xem — brief sẵn .agy-briefs/editor-e2a.md; sau đó E11 duyệt trang (tách useChapterReview từ ChapterReviewView 3.027 dòng, ChapterReviewView chỉ được ReviewView dùng với assignment V2); E07–E09; E04–E06; E03 + E12. (2) Quy tắc chung cho agy: .agy-briefs/studio-ui-common.md (khối chưa có API dựng qua src/services/pending/*.adapter.ts, rỗng mặc định, mock khi VITE_PENDING_API_MOCK=true).

Lỗi test có sẵn trên trungkien (không do nhánh này): App.test.tsx, TaskGridBoard.test.tsx; ExportView/NotificationBell/StudioOverviewView flaky khi chạy song song.

Công cụ: panelforge-hub/scripts/agy/Start-AgyTask.ps1 đã vá (EAP Continue quanh lời gọi agy, stderr agy không còn giết lượt chạy) — CHƯA commit trong hub. Lệnh agy run_command không thấy node: brief phải dặn thêm $env:PATH = "C:\Program Files\nodejs;$env:PATH".

Đã gửi Phase 0a (a52aa81d) cho thread Producer (worktree fe-producer-screens). Khi merge 2 nhánh: chỉ đụng nhẹ ở header AppShell (EditorBreadcrumb cạnh producerBreadcrumb) và route series/:sid/production (dùng chung, chọn view theo vai trò).

30/11 Kiên yêu cầu tự động hoàn thành lần lượt TASK-7 và TASK-8: tự giao agy, nghiệm thu, giao sửa nếu chưa đạt rồi làm task tiếp, không hỏi lại trước mỗi lượt. Chỉ hỏi khi cần Kiên chốt nghiệp vụ hoặc bị chặn. Vẫn không merge, không push.
Test thu hẹp: chỉ chạy file test của chỗ gây lỗi; không vitest related, không i18n:check toàn hệ thống; chạy Start-AgyTask với -SkipVerify. Claude vẫn đọc diff khi nghiệm thu.
Thứ tự: 7.5 → 7.6 (E10/E11) → E07–E09 → 7.4 (E04–E06) → E03 và 7.7 (E12). Run hiện tại: editor-e2a-fix2b.

30/11 12:24 TẠM DỪNG theo yêu cầu của Kiên, không có lượt agy nào chạy. TASK-7.5 Done. TASK-7.6 In Progress: phần 1 chưa đạt, chạy tiếp từ 7b806489 (xem ghi chú TASK-7.6). Thứ tự còn lại: 7.6 (bản sửa phần 1, phần 2, phần 3) → E07–E09 → 7.4 (E04–E06) → E03 → 7.7 (E12). Nhánh trungkien-editor-screens chưa merge, chưa push, chưa kiểm trên trình duyệt.

30/11 14:46: Kiên yêu cầu không test từng bước. Các bước còn lại (sau editor-e4c đang chạy): brief chỉ yêu cầu tsc + eslint file đổi, không viết/chạy test theo bước; nghiệm thu bằng đọc diff + tsc. Code xong hết TASK-7 mới viết test còn thiếu và chạy test một lần.

30/11 18:3x: code TASK-7 xong hết (E12 đạt sau sửa c1aa17ef). Lượt test một lần (Claude, subagent): 17 file test có sẵn xanh trừ AppShell.test.tsx 3 test; viết 10 file test mới E03–E12 (46ded0e1, c646c661), ScriptTab 1 đỏ, ScriptBibleSubTab 2 đỏ. Lỗi code: (1) navigation.json menu.chapterProductionBoard đè nhãn Sản xuất của Producer (1e162845); (2) sidebar Editor cấp series 2 mục Tổng quan studio (37ffa5fa); (3) Enter gửi góp ý kịch bản (ScriptCommentCard); (4) link Mở Series Bible thiếu cat/entry/rev; (5) thiếu khối không có era cho chương; (6) E04 lý do yêu cầu sửa không lọc series. + 5 lệch nhỏ (tên Writer ở Draft, chữ cứng SubmittedScriptPane, ẩn KPI tranh luận/Lý do, Writer xác nhận, editions gọi khi 1 ngôn ngữ). Kế hoạch sửa: .agy-briefs/editor-testfix.md, agy run editor-testfix (hàng đợi 3, sau trn-e), rồi chạy lại chỉ file test hỏng.

30/11 20:3x: editor-testfix (agy, b0dd734f, 9f1bca24) sửa 11 mục; Claude nghiệm thu, bỏ nguồn tên Writer bịa qua `as any` (chỉ còn authorName của bản đã đẩy) và `as any` revision id (f08623b6). Claude tự chạy: tsc 0, eslint 0, 7 file test từng đỏ/liên quan 65/65 xanh (AppShell, ScriptTab, ScriptBibleSubTab, TranslationsTab, EditorSeriesOverview, EditorSeriesBibleView, ScriptCommentCard). 16 file test khác đã xanh ở lượt test một lần. TASK-7 xong code + test; chờ Producer xanh để merge vào trungkien (bước #6b).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Màn Editor E01–E12 xong và đã merge vào trungkien local (195baa0c, chưa push). Code bởi agy + Claude, nghiệm thu từng lượt; test một lần (10 file test mới) rồi sửa (editor-testfix + f08623b6). Sau merge: tsc 0, eslint 0, mọi file test Editor xanh; sửa sau merge 59df1fe9 (test route Editor theo E01/E03). Nhánh trungkien-editor-screens và worktree .worktrees/fe-editor-screens vẫn giữ. Chưa kiểm trên trình duyệt.
<!-- SECTION:FINAL_SUMMARY:END -->
