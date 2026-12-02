---
id: TASK-21.1
title: >-
  Vào series từ màn studio đưa Writer, Artist, Letterer tới đúng màn việc của
  vai
status: To Do
assignee: []
created_date: '2026-12-02T16:55:20Z'
labels:
  - writer
  - artist
  - letterer
  - fe
dependencies: []
parent_task_id: TASK-21
priority: high
type: bug
ordinal: 122000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12. Letterer (letterer@ seed) vào studio Toei Animation, bấm "Xem việc của tôi" ở thẻ Dragonball thì sang /series/{id}/overview và gặp "403 - Không có quyền truy cập ... (LETTERER)": ngõ cụt ngay bước đầu. Ở Studio Hub vai của Letterer tại Toei hiện "Thành viên", nên đường vào chọn theo vai workspace chung thay vì vai trong series. Writer và Artist bấm cùng nút thì vào danh sách chương (/script, /artist) chứ không vào màn "Công việc của tôi" (/my-work) như nhãn nút nói. Mã liên quan lúc audit: panelforge-fe/src/shared/views/StudioOverviewView.tsx handleOpenSeries (~dòng 777), roles/roles.ts getRoleDefaultPath và ROLE_MANIFEST.defaultRoute. Liên quan TASK-16.7 (vai lấy từ phiên đáng tin cậy).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Letterer có ô Letter ở series bấm thẻ series hoặc "Xem việc của tôi" ở màn studio mở màn việc của Letterer, không ra 403
- [ ] #2 Writer và Artist bấm "Xem việc của tôi" mở màn việc của vai; nếu giữ đường vào danh sách chương thì nhãn nút đổi cho khớp đích đến
- [ ] #3 Vai dùng để chọn đích là vai của người dùng trong series đó, kể cả khi vai workspace là thành viên chung
- [ ] #4 Người không có vai nào trong series thấy thông báo rõ và nút quay lại studio thay vì trang 403 trống
- [ ] #5 Có test cho hàm chọn đích với 3 vai và ca vai workspace chung
<!-- AC:END -->
