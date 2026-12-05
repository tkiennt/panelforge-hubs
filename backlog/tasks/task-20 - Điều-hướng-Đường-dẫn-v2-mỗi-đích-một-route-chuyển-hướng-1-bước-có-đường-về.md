---
id: TASK-20
title: >-
  [Điều hướng] Đường dẫn v2: mỗi đích một route, chuyển hướng 1 bước, có đường
  về
status: Done
assignee: []
created_date: '2026-12-02T07:36:35Z'
updated_date: '2026-12-05T08:59:51Z'
labels:
  - fe
  - routing
  - producer
  - editor
dependencies:
  - TASK-18
ordinal: 224000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 02/12: kiểm tra đường dẫn, quy định lại màn nào ở đâu, có gì. Kiểm kê + đề xuất: .agy-runs/editor-ref/ROUTES_V2.md (lỗi đi sai/403, tham số chết, 3 màn chương, 5 màn việc đang làm, 4 đường đọc chương, nhãn lệch, màn không đường về, chuyển hướng nhiều bước; bản đồ chuẩn cấp Studio/Series; quyền Admin; breadcrumb; 5 lượt R1–R5). Làm sau khi merge Bảng việc (trungkien-task-board) và gom dùng chung Editor (trungkien-editor-shared).
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kiên chốt 02/12: Admin CHỈ ở cổng /admin. Không thêm ADMINISTRATOR vào guard studio/series; guard chung ở layout studio đưa Admin về /admin trong 1 bước; cổng admin và thông báo không dẫn Admin vào màn Producer; AppShell không hiện sidebar studio/series cho Admin. Chi tiết ROUTES_V2.md §2.3, làm ở R1.

02/12 R1–R5 xong trên trungkien (không push): b123cd3a, 273e7058, d5733da5, 3f7c3918, 97935222 + sửa review a6128d0f (Admin theo vai hệ thống, chờ vai series rồi mới chuyển hướng), b6a27987 (link thông báo trung lập vai, pageId→page). Test: 12/13 file liên quan xanh; StudioOverviewView.test 5 ca hỏng có từ trước (đã xác minh ở ceb285e3). Kiểm tra trình duyệt: chapters→production, export→postproduction, Duyệt kịch bản có nút về + sidebar sáng. Còn: Bible chưa có tham số hàng chờ duyệt; vai giữ vai series khi quay về trang studio (có từ trước); StudioOverviewView còn panel tab thừa.
<!-- SECTION:NOTES:END -->
