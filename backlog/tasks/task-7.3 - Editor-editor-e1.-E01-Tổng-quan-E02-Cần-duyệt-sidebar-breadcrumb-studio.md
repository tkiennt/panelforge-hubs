---
id: TASK-7.3
title: '[Editor] editor-e1. E01 Tổng quan + E02 Cần duyệt + sidebar/breadcrumb studio'
status: Done
assignee: []
created_date: '2026-11-29T10:18:34Z'
updated_date: '2026-12-05T08:52:30Z'
labels:
  - agy
dependencies: []
parent_task_id: TASK-7
ordinal: 282000
---

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
editor-e1: lượt đầu chết giữa chừng (Start-AgyTask.ps1 coi stderr của agy là lỗi dừng) → Claude vá script (EAP Continue quanh lời gọi agy, hub chưa commit), chạy tiếp. Commits 9595776c, d58d13f0, c7ed791b. Nghiệm thu chưa đạt: link ô lưới V3 trỏ route assignment V2 (mở sai), ?pageId=số trang; 3 test cũ đỏ thật (AppShellNavbarActions Ctrl+K, NotificationBell Bàn duyệt, EditorChapterDashboardView redirect); localStorage + 'Bạn' cứng, nút tự viết hex, text-[11px], catch rỗng, eslint prettier → giao editor-e1-fix.

Claude tự sửa (agy hết token), commit 4b08b784: ô lưới V3 mở màn cuộn dọc lọc stageId, chỉ assignment V2 dùng chapters/:cid/review/:assignmentId; giữ URL editor/desk + editor/dashboard cho Producer (route chuyển Editor sang review-queue, khôi phục EditorDeskView cho Producer — agy đã xoá và đổi URL dùng chung làm hỏng Producer); E01 đọc đúng SeriesProgressDto (status thật, đếm công đoạn, PhaseBar) thay vì đoán trường; bỏ hex/any/chuỗi cứng/'vi-VN'/catch rỗng; khối chưa có API vẫn hiện (rỗng/—); routes truyền currentUser. Test: tsc PASS, 12 file liên quan 112/112 PASS, i18n 100%, eslint 0 lỗi.

Lưu ý: series list API không trả currentUserRole → Editor workspace thấy mọi series (backend C1 sẽ lọc). Series link ở sidebar/thẻ còn trỏ series root (chờ E04 overview).
<!-- SECTION:NOTES:END -->
