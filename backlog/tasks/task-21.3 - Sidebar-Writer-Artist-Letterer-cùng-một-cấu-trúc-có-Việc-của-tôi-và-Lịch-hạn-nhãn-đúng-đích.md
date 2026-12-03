---
id: TASK-21.3
title: >-
  Sidebar Writer, Artist, Letterer: cùng một cấu trúc, có Việc của tôi và Lịch
  hạn, nhãn đúng đích
status: Done
assignee:
  - Codex
created_date: '2026-12-02T16:55:21Z'
updated_date: '2026-12-03T04:11:11Z'
labels:
  - writer
  - artist
  - letterer
  - fe
  - ui
dependencies: []
parent_task_id: TASK-21
priority: medium
type: enhancement
ordinal: 207000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12. Điều hướng ba vai chưa theo khung 2 cấp như Producer: (1) màn studio (chọn bộ truyện) không có sidebar; (2) ở cấp series sidebar có "Tài nguyên series / Sản xuất", vào bàn viết/bàn vẽ thì đổi hẳn sang "Việc của tôi / Sản xuất chương CH.xx / Quản lý series", nên người dùng mất chỗ bám; (3) mục đầu sidebar hiện "← ← Việc của tôi" vì chuỗi panelforge-fe/src/locales/vi/navigation.json "backToMyWork" có sẵn mũi tên cộng icon ArrowLeft, và mục này đưa về màn chọn bộ truyện chứ không về Việc của tôi; (4) Writer: mục "Góp ý & Yêu cầu chỉnh sửa" (AppShell.tsx ~793, FocusWorkspaceLayout.tsx ~695, my-work?view=feedback) mở màn tổng quan "Không gian sáng tác" không có danh sách góp ý, trong khi chuông thông báo có 3 góp ý cũ trên Ch.1; (5) Lịch hạn /workspaces/{id}/schedule chạy được với Letterer nhưng không có mục nào trên sidebar dẫn tới; (6) ở cấp series của Artist/Writer không có mục "Việc của tôi" (chỉ có trong sidebar của bàn làm việc).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Writer, Artist, Letterer dùng cùng cấu trúc sidebar ở cấp studio, cấp series và trong bàn làm việc; chỉ khác mục riêng của vai
- [x] #2 Mục quay lại chỉ có một mũi tên và dẫn tới màn Việc của tôi đúng như nhãn
- [x] #3 Có mục Lịch hạn mở /workspaces/{id}/schedule lọc theo series đang mở cho cả ba vai
- [x] #4 Mục Góp ý & Yêu cầu chỉnh sửa của Writer mở danh sách góp ý trên kịch bản (có trạng thái rỗng), hoặc đổi nhãn cho khớp nội dung
- [x] #5 Mục đang mở được tô sáng đúng (vd. danh sách kịch bản /script không tô sáng Sản xuất chương nếu đó là màn khác)
- [x] #6 Test điều hướng cập nhật cho 3 vai
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đồng bộ mục Việc của tôi và Lịch hạn theo series trong sidebar cấp series và Focus Workspace. Sửa liên kết quay lại và trạng thái active. Cấp studio hiển thị khung điều hướng cho thành viên, dùng nhãn đúng nội dung. Kiểm thử điều hướng cho ba vai.

Nghiệm thu trên Toei Animation › Dragonball. Dùng lại sidebar Focus Workspace trong bàn chữ và mở danh sách yêu cầu sửa của Writer có trạng thái rỗng. Kiểm tra Lịch từ series và bàn làm việc của cả ba vai.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
AppShell, Focus Workspace và routes đã qua 62 test. Nhóm Việc của tôi và Lịch xuất hiện trong sidebar của các vai, link lịch có bộ lọc series. Mục góp ý trỏ sai đã gộp về Việc của tôi. Chờ kiểm tra luồng Lịch với dữ liệu seed của ba vai.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Toei Animation › Dragonball ở 1440×900, ba tài khoản seed có nhóm Việc của tôi và Lịch ở studio, series và bàn làm việc. Từ series và bàn làm việc, Lịch lọc đúng Dragonball. Quay lại chỉ có một mũi tên và mở Việc của tôi. Writer có mục Yêu cầu chỉnh sửa riêng, hiển thị trạng thái rỗng và tô sáng đúng mục. Test điều hướng đạt. FE d0f2d38c.
<!-- SECTION:FINAL_SUMMARY:END -->
