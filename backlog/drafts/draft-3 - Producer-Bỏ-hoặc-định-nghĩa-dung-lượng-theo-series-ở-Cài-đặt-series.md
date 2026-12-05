---
id: DRAFT-3
title: '[Producer] Bỏ hoặc định nghĩa dung lượng theo series ở Cài đặt series'
status: Draft
assignee: []
created_date: '2026-12-03T08:00:23Z'
updated_date: '2026-12-05T08:48:17Z'
labels:
  - producer
  - storage
dependencies: []
references:
  - panelforge-fe/src/roles/producer/views/SeriesSettingsView.tsx
documentation:
  - panelforge-hub/docs/note/plans/10_PLATFORM_OPS_PLAN.md
  - panelforge-hub/docs/note/plans/08_UI_QUALITY_PLAN.md
type: spike
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cài đặt series lấy dung lượng từ adapter chờ (`revenuePendingAdapter.getSeriesStorage`) rồi lùi về dung lượng studio, nên con số không phản ánh series. Nguồn: note chung #4.

Đối chiếu tài liệu 03/12: (1) Format đã có định nghĩa: là hướng đọc RTL/LTR/Vertical (Master Spec Module 1 §1, dòng 216; plan 08 UIQ-11l, FE b2379f26); ngoài ra BE tắt Color khi format chứa "MANGA" (audit ART-04). Phần Format của note #4 không còn mở. (2) Dung lượng và hạn mức trong tài liệu chỉ tính theo Studio (plan 10 OPS-01, OPS-20, OPS-41: kho tài nguyên Producer); không có khái niệm dung lượng theo series. Cần chốt: bỏ số dung lượng series, hay thêm khái niệm này vào spec và BE.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ghi quyết định: bỏ hiển thị dung lượng series, hoặc thêm dung lượng theo series vào spec và BE
- [ ] #2 Cài đặt series không còn dùng adapter chờ cho dung lượng
- [ ] #3 Nếu bỏ: màn chỉ hiện dung lượng Studio với nhãn rõ là của Studio
<!-- AC:END -->
