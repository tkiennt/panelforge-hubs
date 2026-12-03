---
id: TASK-23
title: >-
  Bản dịch trong Phân công: lý do chờ trên thẻ Translate, nút giao việc dịch,
  khoá cổng duyệt Pencil
status: Done
assignee:
  - '@claude'
created_date: '2026-12-02T19:03:58Z'
updated_date: '2026-12-02T19:04:17Z'
labels:
  - translation
  - producer
  - fe
  - be
  - assignment
dependencies:
  - TASK-10
references:
  - PanelForge_FA26SE251@fad82aef
  - PanelForge_FA26SE251@c0202bca
  - panelforge-fe@6e9636b2
  - panelforge-fe@0ed84235
  - panelforge-fe@22f58c37
  - panelforge-fe@f441cd83
  - panelforge-fe@455f1415
  - panelforge-fe@24ddb307
priority: high
type: feature
ordinal: 188000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 03/12: không làm khu đa ngôn ngữ riêng trong Phân công; việc dịch giao và theo dõi ngay trên cột Translate của bảng việc. Quản lý ấn bản (nhận, mở lại, Letterer chính, chia trang) chuyển sang tab Hậu kỳ. Theo BR-34: trang dịch được khi Editor đã duyệt Pencil của trang và Letterer Original đã nộp trang.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 GET /api/chapters/{id}/editions/readiness trả lý do khoá từng trang (waitingForPencil / waitingForOriginalLetter) dùng chung EditionWorkGuard
- [x] #2 Thẻ Translate hiện 'Chờ Pencil' / 'Chờ Letter' khi trang chưa dịch được
- [x] #3 Cột Translate có nút 'Giao việc dịch' mở ấn bản chưa mở và giao Letterer chính; chỉ bảng Producer có
- [x] #4 Quản lý ấn bản nằm ở Hậu kỳ; link cũ tab=languages mở Hậu kỳ; tab Đa ngôn ngữ riêng đã bỏ
- [x] #5 Cổng duyệt Pencil luôn bật: migration EnforcePencilApprovalGate, lệnh thêm/sửa stage giữ cổng, checkbox khoá trong cài đặt pipeline; Pencil tự duyệt cũ (không reviewer) vẫn tính là đã duyệt
- [x] #6 Gợi ý mở ấn bản khớp spec: mở được bất kỳ lúc nào trừ chương lưu trữ, mở khoá theo từng trang
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE trungkien: fad82aef (readiness query), c0202bca (migration 20261203120000_EnforcePencilApprovalGate + giữ cổng Pencil; Kiên chọn coi Pencil tự duyệt cũ là đã duyệt). FE trungkien: 6e9636b2 (badge chờ trên thẻ Translate), 0ed84235 (sửa gợi ý mở ấn bản và test LanguagesTab), 22f58c37 (khoá checkbox cổng Pencil; key locale trong 666c80fe), f441cd83 → 455f1415 (ấn bản vào Phân công rồi chuyển sang Hậu kỳ theo ý Kiên), 24ddb307 (nút Giao việc dịch ở cột Translate). Kiểm tra trình duyệt 03/12 sau khi chạy migration: Ch.3 Translate EN tr.1 'Đã giao' không badge, tr.2–3 'Chờ Letter'. Còn mở: API ấn bản chưa có hạn nên thẻ Translate không hiện hạn (theo dõi ở task việc còn mở). Chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
