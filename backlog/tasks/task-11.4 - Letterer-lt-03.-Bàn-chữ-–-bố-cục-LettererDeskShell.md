---
id: TASK-11.4
title: '[Letterer] lt-03. Bàn chữ – bố cục (LettererDeskShell)'
status: Done
assignee:
  - '@claude'
created_date: '2026-11-30T09:49:50Z'
updated_date: '2026-12-05T08:55:09Z'
labels:
  - letterer
  - agy
dependencies: []
parent_task_id: TASK-11
ordinal: 247000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
LETTERER_SPEC §4.0, 4.1, 4.4, 5.9, §6 hàng lt-03. Route letterer/desk, vỏ 3 cột bọc component có sẵn; không làm mất chức năng ở §4.0 (đuôi bóng, đổi kích thước, vùng cấm, cảnh báo lệch, AI rút gọn, lọc, thứ tự đọc, giới hạn 30 từ, nền 3 mức). Chốt API props của shell cho lt-04/lt-05. Phụ thuộc lt-02.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 00:4x: agy hết hạn mức → Claude (subagent) code theo .agy-briefs/lt-03-desk-shell.md: bước 0 sửa nốt lt-02, tách hook useLetteringDesk khỏi ArtistDeskView (hành vi Artist giữ nguyên), LettererDeskShell theo §4.1, đọc ?page, chạy test cũ của bàn vẽ/bàn chữ để chắc tách hook không đổi hành vi.

01/12 01:1x: một phiên fork đã chạy song song lượt lt-03 trong cùng worktree (nay đã dừng): 7626ba40 bước 0, 4d66ac5a tách useLetteringDesk + lettering kit sang src/shared/features/lettering, 235aeab7 (git add -A quét nhầm file dở của agent lượt này, message sai). Agent lt-03 của phiên này đã được báo: kiểm lại các commit đó, làm nốt, ghi rõ nội dung từng commit. Theo phiên fork: test 'Item F' trong ArtistDeskView.test.tsx hỏng sẵn từ trước.

01/12 01:3x: lt-03 code xong (Claude subagent): 7626ba40 bước 0, 4d66ac5a tách useLetteringDesk + chuyển bộ đặt chữ sang src/shared/features/lettering, 4cb6cf5c, 8c141262 LettererDeskShell + route letterer/desk (?chapter=&page=), artist/desk → letterer/desk với LETTERER. 235aeab7 trộn file đã được reset --soft và commit lại (chưa push, không force). Theo báo cáo: khoá 0 thiếu, tsc 0, eslint 0 lỗi, 16 file test bàn vẽ/bàn chữ 139/139. Props shell cho lt-04/lt-05: onExit, seriesTitle, chapters, chapterId, onSelectChapter, modes/mode/onSelectMode, headerActions, onOpenHistory, pages{id,pageNumber,detail,status}, selectedPageId, onSelectPage, toolbar, canvas, aside, isLoading. Đang nghiệm thu độc lập.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
lt-03 (Claude tự code khi agy hết hạn mức): 7626ba40 bước 0 (sửa nốt lt-02), 4d66ac5a tách useLetteringDesk + chuyển bộ đặt chữ sang src/shared/features/lettering (git mv; Artist re-export), 4cb6cf5c, 8c141262 LettererDeskShell + route letterer/desk?chapter=&page= (artist/desk → letterer/desk chỉ với LETTERER, FocusWorkspaceLayout toàn màn hình). Nghiệm thu độc lập: ĐẠT — hành vi bàn vẽ Artist giữ nguyên (đối chiếu từng khối bị chuyển), 16 file test bàn vẽ/bàn chữ 139/139, tsc 0, eslint 0 lỗi, khoá i18n mới 0 thiếu, không mất chức năng §4.0 (nudge mũi tên chưa từng nối từ trước). Còn: deskError gộp nguồn phụ che canvas, Esc vùng cấm chưa bỏ qua isComposing, endsWith route, isFrameLoading chờ nguồn chậm, đối chiếu luồng nộp ô với Artist, 5 khoá i18n cũ thiếu, nối nudge → bước 0 của lt-04.
<!-- SECTION:FINAL_SUMMARY:END -->
