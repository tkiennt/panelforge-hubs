---
id: TASK-21.3
title: >-
  Sidebar Writer, Artist, Letterer: cùng một cấu trúc, có Việc của tôi và Lịch
  hạn, nhãn đúng đích
status: To Do
assignee: []
created_date: '2026-12-02T16:55:21Z'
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
ordinal: 124000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12. Điều hướng ba vai chưa theo khung 2 cấp như Producer: (1) màn studio (chọn bộ truyện) không có sidebar; (2) ở cấp series sidebar có "Tài nguyên series / Sản xuất", vào bàn viết/bàn vẽ thì đổi hẳn sang "Việc của tôi / Sản xuất chương CH.xx / Quản lý series", nên người dùng mất chỗ bám; (3) mục đầu sidebar hiện "← ← Việc của tôi" vì chuỗi panelforge-fe/src/locales/vi/navigation.json "backToMyWork" có sẵn mũi tên cộng icon ArrowLeft, và mục này đưa về màn chọn bộ truyện chứ không về Việc của tôi; (4) Writer: mục "Góp ý & Yêu cầu chỉnh sửa" (AppShell.tsx ~793, FocusWorkspaceLayout.tsx ~695, my-work?view=feedback) mở màn tổng quan "Không gian sáng tác" không có danh sách góp ý, trong khi chuông thông báo có 3 góp ý cũ trên Ch.1; (5) Lịch hạn /workspaces/{id}/schedule chạy được với Letterer nhưng không có mục nào trên sidebar dẫn tới; (6) ở cấp series của Artist/Writer không có mục "Việc của tôi" (chỉ có trong sidebar của bàn làm việc).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writer, Artist, Letterer dùng cùng cấu trúc sidebar ở cấp studio, cấp series và trong bàn làm việc; chỉ khác mục riêng của vai
- [ ] #2 Mục quay lại chỉ có một mũi tên và dẫn tới màn Việc của tôi đúng như nhãn
- [ ] #3 Có mục Lịch hạn mở /workspaces/{id}/schedule lọc theo series đang mở cho cả ba vai
- [ ] #4 Mục Góp ý & Yêu cầu chỉnh sửa của Writer mở danh sách góp ý trên kịch bản (có trạng thái rỗng), hoặc đổi nhãn cho khớp nội dung
- [ ] #5 Mục đang mở được tô sáng đúng (vd. danh sách kịch bản /script không tô sáng Sản xuất chương nếu đó là màn khác)
- [ ] #6 Test điều hướng cập nhật cho 3 vai
<!-- AC:END -->
