---
id: TASK-75
title: '[Docs] Viết lại 5 core flow CF1–CF5 theo code hiện tại'
status: Done
assignee: []
created_date: '2026-12-09T09:33:40Z'
updated_date: '2026-12-09T09:44:24Z'
labels: []
dependencies: []
references:
  - docs/architecture/core-flows-sequence-diagrams.md
  - docs/spec/CORE_FLOWS_DEMO_SCRIPT.md
modified_files:
  - docs/architecture/core-flows-sequence-diagrams.md
  - docs/README.md
priority: high
type: docs
ordinal: 447000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu 2026-12-09. Tài liệu `docs/architecture/core-flows-sequence-diagrams.md` viết theo spec cũ, nhiều endpoint và lệnh không còn đúng (Gate 1 còn giao việc, ngưỡng 15%, Publisher hệ thống, Marten toàn hệ thống...). Hai ngày qua nhiều thay đổi lớn đã merge vào `trungkien` (Gate 1 không giao việc, cổng Pencil theo trang, thứ tự đọc tự tính, cấu hình AI một tuyến, gói Studio, tài khoản ngân hàng Studio, bảo mật đường dẫn). Cả nhóm cần một bản core flow đúng với hệ thống thật để demo và viết báo cáo.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Đủ 5 flow CF1–CF5, mỗi flow có mục tiêu, vai, điểm bắt đầu/kết thúc, bước chính (ai, màn, API), state machine/cổng, quy tắc BR/Q, ngoại lệ, một sơ đồ Mermaid
- [x] #2 Có bảng tóm tắt 5 flow ở đầu tài liệu
- [x] #3 Nội dung đối chiếu với code trungkien; phần đang đổi (gỡ Scene) ghi rõ
- [x] #4 Có mục điểm lệch spec và code
- [x] #5 Mermaid render được (build hub qua)
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Viết lại `docs/architecture/core-flows-sequence-diagrams.md` theo code `trungkien` ngày 2026-12-09 (BE b369f965, FE 017fc7ab, mobile d8b2225): bảng tóm tắt 5 flow, vai và bảng enum trạng thái, mỗi flow CF1–CF5 có mục tiêu, vai, điểm đầu/cuối, bước theo màn hình và API, cổng duyệt, quy tắc BR/Q, ngoại lệ và một sơ đồ Mermaid. Thêm phần dùng chung (Việc của tôi, cấu hình AI, bảo mật đường dẫn), 19 điểm lệch spec–code (L1–L19) và bảng phần đang đổi (gỡ Scene GĐ4, cấu hình AI Admin/Producer, tách AI ảnh). Gate 1 ghi đúng là không giao việc (TASK-22.9). 6 sơ đồ render được bằng mermaid 11.17 của hub. Điểm lệch cần mở task: L12 (đơn Nạp Ví và mở khoá vào tài khoản nền tảng không ai đối soát tay được), L16 (từ cấm cấp Studio bị gỡ ở nhánh ai-config-fe trái với brief).
<!-- SECTION:FINAL_SUMMARY:END -->
