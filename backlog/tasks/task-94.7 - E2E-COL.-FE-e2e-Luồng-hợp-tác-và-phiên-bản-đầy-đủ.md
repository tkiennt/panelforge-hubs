---
id: TASK-94.7
title: E2E-COL. [FE e2e] Luồng hợp tác và phiên bản đầy đủ
status: Done
assignee: []
created_date: '2026-12-17T07:22:53Z'
updated_date: '2026-12-17T08:46:02Z'
labels: []
milestone: m-0
dependencies:
  - TASK-94.2
  - TASK-94.5
  - TASK-94.6
parent_task_id: TASK-94
priority: high
type: task
ordinal: 589000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Playwright specs for both flows, with a screenshot of every step.
Flow 1, Writer writes alone: Viết riêng → Series, arc, tuyến, Bible chữ, chương → viết kịch bản, lưu nhiều bản, xem lịch sử và so sánh, khôi phục bản cũ; các mục Studio bị ẩn.
Flow 2, collaboration: Đề nghị (tick COL-09) → Producer đọc chương mẫu, chấp nhận → nhập bản sao, Writer vào ê-kíp → Producer góp ý, Writer sửa thành v2 → khôi phục v1 thành v3 → gửi duyệt → Gate 1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Spec luồng 1 (Writer viết riêng) chạy xanh trên máy cục bộ
- [x] #2 Spec luồng 2 (hợp tác đến Gate 1) chạy xanh trên máy cục bộ
- [x] #3 Ảnh chụp từng bước của cả hai luồng lưu trong _scratch
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17: E2E worker started against API :5045 (BE 3435d2bd) and FE :5173 (142264e3), including a real-Postgres late-failure rollback check.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã merge vào FE trungkien tại 05a5266c: hai spec 12-col-flow1-personal và 13-col-flow2-collab cùng fixture e2e/fixtures/col.ts. Chạy trên Postgres thật: 17/17 test qua.

- Luồng 1: Viết riêng → tạo Series, đổi tên (COL-16) → arc, tuyến, Bible chữ, chương → v1, v2, xem diff → khôi phục v1 thành v3 → các mục Studio bị ẩn.
- Luồng 2: đề nghị (tick điều khoản, chọn Studio) → Producer đọc chương mẫu chỉ đọc, chấp nhận → Series CoProduced có "Nguyên tác", chương là v1 Import đã gửi duyệt → Producer góp ý, Writer sửa ra v2, đánh "Đã sửa" → khôi phục v1 thành v3 (góp ý vẫn đóng) → readiness "Chờ Bible" → Artist nộp concept, Editor khoá Canon → Ready → Gate 1, chương Frozen. Kèm từ chối có lý do và rút đề nghị.
- Rollback trên Postgres thật: trigger tạm làm import lỗi muộn → accept trả 500 → không có Series, chương, thành viên hay audit nào được ghi, đề nghị vẫn Pending. Trigger đã xoá (pg_trigger = 0).
- Lỗi tìm thấy và đã sửa: sau "Viết riêng", cache ['workspaces','mine'] cũ làm trang tổng quan rơi về Studio khác (bc3ecf26, có unit test).
- Ảnh chụp: _scratch/e2e-col/flow1-*.png, flow2-*.png.
- Chưa phủ: Gửi sang Studio, nhãn Nguyên tác trên catalog, API chặn tải ảnh trong Personal, màn lịch sử của Producer/Editor.
<!-- SECTION:FINAL_SUMMARY:END -->
