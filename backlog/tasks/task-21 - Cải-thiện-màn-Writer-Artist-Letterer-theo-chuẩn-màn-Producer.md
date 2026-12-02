---
id: TASK-21
title: Cải thiện màn Writer, Artist, Letterer theo chuẩn màn Producer
status: To Do
assignee: []
created_date: '2026-12-02T16:54:25Z'
updated_date: '2026-12-02T20:07:26Z'
labels:
  - writer
  - artist
  - letterer
  - fe
  - ui
dependencies: []
references:
  - https://uxpilot.ai/blogs/dashboard-design-principles
  - layout-html/writer.html
  - layout-html/artist.html
  - layout-html/letterer.html
documentation:
  - .agy-runs/editor-ref/ARTIST_WRITER_SPEC.md
  - .agy-runs/editor-ref/LETTERER_SPEC.md
  - panelforge-hub/docs/spec/DESIGN_RULES.md
  - panelforge-hub/docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
priority: high
type: enhancement
ordinal: 121000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 02/12: sau khi làm xong dashboard Producer (KPI, tiêu đề rõ, việc cần làm nổi lên đầu, điều hướng, chuyển động Lucian), cần cùng tiêu chí đó cho Writer, Artist và Letterer. Audit ngày 02/12 (đăng nhập writer/artist/letterer seed trên localhost:3000, studio Toei Animation › Dragonball, 1440x900) cho thấy ba vai còn: đường vào series sai vai (Letterer ra 403), số việc mỗi màn đếm một kiểu, sidebar mỗi màn một kiểu, tên công đoạn/vai còn tiếng Anh, việc cần làm bị chìm giữa việc đã xong, và một số lỗi dữ liệu ở bàn vẽ/bàn chữ. Task cha gom các subtask; mỗi subtask là một khoảng trống độc lập. Không đụng logic nghiệp vụ BE trừ khi subtask ghi rõ. Đặc tả nháp Artist/Writer: .agy-runs/editor-ref/ARTIST_WRITER_SPEC.md (DRAFT-1, 6 câu hỏi chờ Kiên ở §6); Letterer: .agy-runs/editor-ref/LETTERER_SPEC.md. Ảnh chụp lúc audit: side-session-notes của phiên audit (w-script, w-mywork, w-desk, a-mywork, a-desk, l-desk).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi subtask của task này ở trạng thái Done hoặc được Kiên chuyển sang task khác có ghi lý do
- [ ] #2 Kiên kiểm thử lại ba vai (writer@, artist@, letterer@ seed) ở 1440x900 và xác nhận việc cần làm nằm trên cùng màn đầu tiên sau khi vào studio
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 (Claude, phiên bảng việc vai sáng tác): Bảng việc của Producer mở cho Artist, Letterer, Editor, Writer (FE 14b96013, BE 31f9cd20 trên trungkien). Ô ngang = công đoạn, làn dọc = Đang làm / Chờ duyệt / Cần sửa / Hoàn thành / Chưa giao; lọc Của tôi / Người khác / Tất cả + chọn người, chip làn trạng thái, series/chương, cờ nhanh + 'Đang chờ công đoạn trước', tất cả nằm trên URL. Link sidebar 'Bảng việc' cho cả ba vai (studio và series). Liên quan: 21.3 (sidebar có thêm Bảng việc), 21.7 (Artist xem việc của mình theo trạng thái, mở thẳng bàn vẽ đúng chương/trang từ drawer; Việc của tôi chưa đổi). Chưa đánh dấu Done subtask nào vì phần còn lại do worktree codex/task-21-role-workflows làm. Làn Hoàn thành cần API khởi động lại để có includeApproved.

03/12 merge vào trungkien (local, chưa push): FE a3f2a8bd (merge codex/task-21-role-workflows f1827e65), BE b120a07a (cb66ff53, chỉ GetMyWorkQuery). Xung đột FE: AppShell/AppShellSidebar/ChapterRail/TaskGridBoard giữ bản trungkien mới hơn, bỏ link Góp ý của Writer theo 21.3, đưa formatWorkDeadline và statusBadge i18n vào; test Letterer giữ kỳ vọng hiện mọi chương của a78ee54d. Đã xoá worktree FE/BE và nhánh task-21 ở FE/BE. Hub CHƯA merge (panelforge.workBranch của hub chưa đặt): nhánh hub codex/task-21-role-workflows (6c48a6a) và worktree panelforge-agent-task-21/panelforge-hub vẫn giữ. Test lỗi do nhánh mang vào: WorkspaceListView (Editor '4 bài chờ duyệt'), ChapterReviewArtworkOverview (tiến độ 1→7).
<!-- SECTION:NOTES:END -->
