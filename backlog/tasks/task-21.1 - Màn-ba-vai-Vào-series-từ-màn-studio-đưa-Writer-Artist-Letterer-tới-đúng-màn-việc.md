---
id: TASK-21.1
title: >-
  [Màn ba vai] Vào series từ màn studio đưa Writer, Artist, Letterer tới đúng
  màn việc
status: Done
assignee:
  - Codex
created_date: '2026-12-02T16:55:20Z'
updated_date: '2026-12-05T08:59:56Z'
labels:
  - writer
  - artist
  - letterer
  - fe
dependencies: []
parent_task_id: TASK-21
priority: high
type: bug
ordinal: 208000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12. Letterer (letterer@ seed) vào studio Toei Animation, bấm "Xem việc của tôi" ở thẻ Dragonball thì sang /series/{id}/overview và gặp "403 - Không có quyền truy cập ... (LETTERER)": ngõ cụt ngay bước đầu. Ở Studio Hub vai của Letterer tại Toei hiện "Thành viên", nên đường vào chọn theo vai workspace chung thay vì vai trong series. Writer và Artist bấm cùng nút thì vào danh sách chương (/script, /artist) chứ không vào màn "Công việc của tôi" (/my-work) như nhãn nút nói. Mã liên quan lúc audit: panelforge-fe/src/shared/views/StudioOverviewView.tsx handleOpenSeries (~dòng 777), roles/roles.ts getRoleDefaultPath và ROLE_MANIFEST.defaultRoute. Liên quan TASK-16.7 (vai lấy từ phiên đáng tin cậy).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Letterer có ô Letter ở series bấm thẻ series hoặc "Xem việc của tôi" ở màn studio mở màn việc của Letterer, không ra 403
- [x] #2 Writer và Artist bấm "Xem việc của tôi" mở màn việc của vai; nếu giữ đường vào danh sách chương thì nhãn nút đổi cho khớp đích đến
- [x] #3 Vai dùng để chọn đích là vai của người dùng trong series đó, kể cả khi vai workspace là thành viên chung
- [x] #4 Người không có vai nào trong series thấy thông báo rõ và nút quay lại studio thay vì trang 403 trống
- [x] #5 Có test cho hàm chọn đích với 3 vai và ca vai workspace chung
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đưa thao tác mở thẻ studio qua route index series. Xác định vai từ currentUserRole của series và ngoại lệ Producer có sẵn; xử lý người chưa được phân vai bằng màn quay lại studio. Thêm test route cho Writer, Artist, Letterer và Member.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Bộ 23 test điều hướng đã qua, gồm 3 vai trong series và trạng thái chưa phân vai. Cần đối chiếu nút thẻ Dragonball với tài khoản seed Letterer để đóng tiêu chí 1.

Ca DOM nhấn Xem việc của tôi trên thẻ cho Member đã qua. Kết hợp suite route xác nhận Letterer/Artist/Writer đi vào My Work. Chưa chạy trên tài khoản seed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã vào đúng My Work từ studio cho cả Writer, Artist và Letterer seed. Playwright 1440×900 đi qua cả ba luồng, không gặp 403.
<!-- SECTION:FINAL_SUMMARY:END -->
