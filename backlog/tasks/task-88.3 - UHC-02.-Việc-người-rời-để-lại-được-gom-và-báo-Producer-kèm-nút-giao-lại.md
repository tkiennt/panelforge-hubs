---
id: TASK-88.3
title: UHC-02. Việc người rời để lại được gom và báo Producer kèm nút giao lại
status: To Do
assignee: []
created_date: '2026-12-14T07:09:34Z'
updated_date: '2026-12-16T07:59:54Z'
labels:
  - v3
  - UHC
  - be
  - fe
milestone: m-0
dependencies:
  - TASK-88.1
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-88
priority: high
type: feature
ordinal: 513000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi thành viên rời Studio hoặc Series, bị đổi vai hay bị Admin vô hiệu hoá, hiện chỉ ô dở được nhả. Khoá duyệt của Editor bị gỡ khỏi Series thành mồ côi; ô đã nộp bị trả sửa thì phiếu giao cho người đã rời; phiếu sửa, ấn bản dịch, trang dịch, thiết kế Bible của người rời không ai được báo; Admin vô hiệu hoá tài khoản không nhả gì. Đây là các tình huống P1–P8 ở plan 31 §4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Gỡ hoặc đổi vai Editor ở cấp Series nhả khoá duyệt họ đang giữ và báo Producer
- [ ] #2 Trả sửa ô có người giữ không còn là thành viên bị chặn và gợi ý giao lại trước
- [ ] #3 Người rời hoặc bị vô hiệu hoá: Producer nhận một báo cáo gồm ô, phiếu sửa, ấn bản, trang dịch, thiết kế Bible còn để lại
- [ ] #4 Mỗi dòng trong báo cáo có nút giao lại đi qua lệnh hiện có hoặc lệnh mới có AuditLog
- [ ] #5 Ấn bản và trang dịch đã nộp giao lại được khi người cũ không còn là thành viên
- [ ] #6 Nhắc việc không còn gửi cho người đã rời
- [ ] #7 Test module assignment xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: spec V3 §12 đã chốt cách làm: gỡ thành viên tự trả ô dở (UHC-P3), hộp gỡ có xem trước và giao tại chỗ, thẻ "Việc chưa giao" trên Tổng quan Studio của Producer là báo cáo hậu kiểm (AC #3, #4), trả sửa khi người nộp đã rời (UHC-P2, AC #2). Plan 31 tách thêm UHC-07 (hộp gỡ) và UHC-08 (trả sửa), FE ở plan 33 RDS-V04, V13, V14; hai việc này chưa có task backlog riêng.
<!-- SECTION:NOTES:END -->
