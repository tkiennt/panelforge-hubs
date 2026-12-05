---
id: TASK-42.2
title: >-
  CTR-02. [FE] Một mô hình và một danh sách "việc của tôi" dùng chung cho cả 4
  cấp
status: To Do
assignee: []
created_date: '2026-12-05T08:00:50Z'
labels:
  - fe
  - writer
  - artist
  - letterer
dependencies: []
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: high
type: enhancement
ordinal: 335000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mỗi màn của ba vai đang tự gom việc theo cách riêng (hook việc của Letterer, hàm làm phẳng của màn Việc của tôi, tính hạn riêng), nên số việc từng lệch giữa các màn (TASK-21.2). Plan 17 §2 nguyên tắc 3: mọi danh sách việc ở cấp 1–4 đọc chung một mô hình (mức ưu tiên, nhóm hạn, dải trang, chip studio/series/vai, đích mở bàn làm việc) và chỉ khác bộ lọc. Đây là nền cho CTR-03, CTR-04, CTR-05.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có một mô hình việc dùng chung gộp việc lưới V3, chương kịch bản của Writer và việc dịch ấn bản, lọc được theo studio, series, chương, vai
- [ ] #2 Có một component danh sách việc nhóm theo hạn (Quá hạn, Hôm nay, 7 ngày, Sau, Chưa có hạn) với nút mở đúng bàn làm việc và đúng trang
- [ ] #3 Màn tổng quan studio của Letterer và màn Việc của tôi chuyển sang dùng mô hình này, số việc không đổi so với trước
- [ ] #4 Việc dịch không có hạn hiện ở nhóm Chưa có hạn, không bịa hạn
- [ ] #5 Có test đơn vị cho gộp, lọc và nhóm hạn; chuỗi hiển thị có đủ vi và en
<!-- AC:END -->
