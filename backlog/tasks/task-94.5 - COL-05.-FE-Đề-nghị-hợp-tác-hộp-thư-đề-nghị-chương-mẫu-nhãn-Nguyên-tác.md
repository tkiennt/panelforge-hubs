---
id: TASK-94.5
title: COL-05. [FE] Đề nghị hợp tác, hộp thư đề nghị, chương mẫu, nhãn Nguyên tác
status: Done
assignee: []
created_date: '2026-12-17T07:22:51Z'
updated_date: '2026-12-17T08:19:24Z'
labels: []
milestone: m-0
dependencies:
  - TASK-94.3
  - TASK-94.4
parent_task_id: TASK-94
priority: high
type: feature
ordinal: 587000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hộp Đề nghị hợp tác (tick điều khoản COL-09), hộp thư đề nghị ở Studio (Chấp nhận, Từ chối có lý do), màn đọc chương mẫu chỉ đọc, nút Rút, nút Gửi sang Studio, nhãn "Nguyên tác: …" ở đầu Series và catalog (COL-07).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Writer gửi và rút được đề nghị
- [x] #2 Producer đọc chương mẫu, chấp nhận hoặc từ chối
- [x] #3 Nhãn Nguyên tác hiện ở đầu Series và catalog
- [x] #4 Chuỗi song ngữ, typecheck, i18n:check và ui:debt xanh
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merged into FE trungkien at 142264e3.

Writer side:
- ProposeCollaborationDialog: terms are required, and a Studio picker appears on 400.
- MyCollaborationsPanel: withdraw, decline reason, a link to the Studio series, and Gửi sang Studio.

Producer side:
- CollaborationInboxPanel sits on the Studio overview and shows only when something is Pending.
- It has a read-only sample reader, Accept, and Decline with a required reason.

Also:
- The "Nguyên tác" label shows on the series header, the catalog card and the catalog series detail. The ranking boards don't show it.
- Notifications cover CollaborationProposed, CollaborationDeclined and CollaborationAccepted.
<!-- SECTION:FINAL_SUMMARY:END -->
