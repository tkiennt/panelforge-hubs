---
id: TASK-94.3
title: 'COL-03. [BE] SeriesCollaboration: Đề nghị, Rút, Từ chối, chương mẫu chỉ đọc'
status: Done
assignee: []
created_date: '2026-12-17T07:22:48Z'
updated_date: '2026-12-17T07:49:31Z'
labels: []
milestone: m-0
dependencies:
  - TASK-94.1
parent_task_id: TASK-94
priority: high
type: feature
ordinal: 585000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SeriesCollaboration (Pending, Active, Declined, Withdrawn), TermsAcceptedAt, chương mẫu kèm phiên bản chụp lúc đề nghị. Gồm các lệnh Đề nghị (email Producer, chương mẫu, lời nhắn, điều khoản COL-09), Rút (COL-15) và Từ chối có lý do. Query cho Producer đọc chương mẫu chỉ đọc (COL-02). Gửi thông báo. Mỗi nguyên tác tối đa một hợp tác Pending hoặc Active (COL-06).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Đề nghị chưa tick điều khoản trả 400
- [x] #2 Đề nghị thứ hai khi còn Pending hoặc Active trả 409
- [x] #3 Producer đọc được chương mẫu, không đọc được chương khác, không góp ý được
- [x] #4 Rút chỉ được khi Pending; Từ chối cần lý do
- [x] #5 Producer và Writer nhận thông báo
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merged into trungkien BE 84c6e93c.
- SeriesCollaboration with sample chapters pinned to their version.
- Propose, Withdraw and Decline commands; the Studio is resolved from the Producer's email, and a 400 lists the choices when several match.
- Read-only sample for the Producer while Pending; returns 404 otherwise.
- Writer and Studio inbox lists.
- Notifications CollaborationProposed and CollaborationDeclined.
- COL-06 is enforced by a filtered unique index.
- 17 new tests.
<!-- SECTION:FINAL_SUMMARY:END -->
