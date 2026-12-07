---
id: TASK-16
title: '[Audit] Theo dõi triển khai sau audit workflow'
status: In Progress
assignee:
  - codex
created_date: '2026-12-01T05:50:52Z'
updated_date: '2026-12-07T05:24:17Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
priority: high
type: task
ordinal: 91000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP phases 0–9. Ưu tiên luồng dịch, UI và các điều kiện bảo vệ dữ liệu. TASK-10.x vẫn là nơi triển khai TRN, TASK-12 vẫn là nơi cải thiện UI Editor hiện có.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Mọi IMP có task sở hữu hoặc trạng thái tùy chọn; các xác nhận BC có người chốt trước khi đổi nghiệp vụ.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đối chiếu từng mục IMP và người chốt BC với task con và đặc tả hiện hành. Ghi nhận bằng chứng đã có, xử lý phần còn thiếu trên studio và chỉ đóng các tiêu chí đã kiểm chứng.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Ưu tiên: TASK-10.5 (quyền dịch tự động) và TASK-10.12 (gate phát hành); TASK-10.3/4/5 cho provider/quota; TASK-10.7–10.10 và TASK-16.6/7/13 cho UI và tích hợp. TASK-10.11/13 kiểm thử luồng dịch.
Ánh xạ IMP: 0.1/0.2/0.4/0.5 → 16.10; 0.3 → 10.5; 1.* → 16.11; 2.1/3.2/3.3 → 16.13; 2.2–2.4 → 16.12; 3.1 → 16.15; 4.* → 16.8 cùng 10.6; 5.1 → 10.4/5/10.10; 5.2 → 10.3/13; 5.3 → 10.5/7; 5.4 → 10.4/7/11/13; 6.1/6.2/6.4/6.5 → 16.9; 6.3 → 10.12; 7.* → 16.14; 8.1/8.6 → 16.7; 8.2/8.4/8.8 → 16.6; 8.3 → 10.8; 8.5/8.7 → 16.13 phối hợp 10.9 và 12; 8.9 → 16.6/7; 9.* → 16.15 phối hợp các task QA hiện có.
Các mục [O] giữ tùy chọn như audit. Region UI (8.5) chỉ bật khi đã có hợp đồng lưu vùng phù hợp từ phần 3.3. Xác nhận BC-01 → 16.1; BC-07..09 → 16.2; BC-10/11 → 16.3; BC-04..06 → 16.4; BC-02/03/12 → 16.5. Các thay đổi phụ thuộc quyết định chờ xác nhận; phần độc lập có thể tiến hành trước.

2026-12-07 rà soát: 10/14 task con đã Done (16.1, .2, .3, .4, .5, .6, .9, .10, .12, .13, .14; 16.2 đóng hôm nay). Còn mở 16.7, 16.8, 16.11, 16.15, AC đã viết lại theo code hiện tại. AC #1 của task cha đạt theo bảng ánh xạ IMP trong ghi chú, trừ IMP-6.5 (ExportJob theo ngôn ngữ, tuỳ chọn) chưa có task sở hữu. Giữ mở tới khi các task con còn lại đóng.

Sửa dòng trên: 11/15 task con Done (16.1–16.6, 16.9, 16.10, 16.12–16.14), còn mở 4 task.

Sửa tiếp: IMP-6.5 có trong bảng ánh xạ (6.1/6.2/6.4/6.5 → 16.9, đã Done), nên không phải 'chưa có task sở hữu'. Nếu 16.9 đóng mà không làm ExportJob theo ngôn ngữ thì mục này vẫn là tuỳ chọn chưa làm.

07/12 đối chiếu 44 IMP gồm 33 mục bắt buộc có task phụ trách và 11 mục tùy chọn. BC-01–12 đã chốt trong TASK-16.1–16.5. Cả 15 task con trực tiếp và 2 task cháu đều Done. Kiểm thử E2E bàn giao vẫn thuộc TASK-2.4.

07/12 gộp origin/trungkien: TASK-16.8 và TASK-16.15 mở lại (In Progress) vì còn mục AC chi tiết chưa làm, nên task cha giữ In Progress tới khi hai task này đóng.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã hoàn tất điều phối sau audit. Củng cố phiên bản kịch bản và readiness, phân vai điều hướng và kiểm tra phiên bản lớp dịch ở duyệt trang, duyệt ấn bản và snapshot. Cập nhật ma trận test và tài liệu BR-34. Backend studio a6ef2bec, frontend studio 93738841. 270 ca backend và 358 ca frontend đạt, typecheck và i18n đạt. SQL migration đã kiểm tra, chưa chạy trên cơ sở dữ liệu.
<!-- SECTION:FINAL_SUMMARY:END -->
