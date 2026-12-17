---
id: TASK-94.4
title: 'COL-04. [BE] Chấp nhận hợp tác: nhập bản sao vào Studio, Gửi sang Studio'
status: Done
assignee: []
created_date: '2026-12-17T07:22:49Z'
updated_date: '2026-12-17T08:09:17Z'
labels: []
milestone: m-0
dependencies:
  - TASK-94.3
parent_task_id: TASK-94
priority: high
type: feature
ordinal: 586000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chấp nhận trong một giao dịch: tạo Series mới trong Studio với OwnershipMode CoProduced, SourceSeriesId, OriginAuthorUserId và pipeline từ template hệ thống. Sao chép arc, tuyến, Bible dạng chữ và mọi chương, mỗi chương là ScriptVersion v1 Source=Import, InReview, LastSubmittedVersionId=v1. Thêm Writer vào Studio và ê-kíp Series, ghi audit BR-18. Lệnh Gửi sang Studio đưa chương viết sau thành v1 Import InReview.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Chấp nhận tạo Series CoProduced đủ arc, tuyến, Bible và chương; bản gốc không đổi (COL-03)
- [x] #2 Mỗi chương có v1 Import, InReview, đã gửi duyệt
- [x] #3 Writer vào Studio và ê-kíp Series với vai Writer
- [x] #4 Lỗi giữa chừng không để lại dữ liệu nửa vời
- [x] #5 Gửi sang Studio thêm chương mới vào Series Studio
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17: worker in panelforge-agent-p1-col-b. Contract in the shared notes p1-col-contract.md.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merged into trungkien as BE 3435d2bd (commit 87c30564, migration AddCoProducedSeriesImport).

Accept runs in one transaction:
- Creates a CoProduced Series with a system pipeline.
- Copies arcs (status Planned), threads, text-only Bible entries (as Draft) and chapters (pages, panels, script lines).
- Each chapter gets v1 Import, submitted through ScriptSubmitRules, status InReview.
- The Writer becomes a Studio member and a Series Writer.
- Writes an audit row and sends a CollaborationAccepted notice.

Send-to-studio copies one chapter; a second send returns 409, also enforced by a unique index.

COL-16: SeriesEditAccess allows a Personal owner or the origin author to edit basics, and SeriesDto.canEditBasics exposes this. A cover upload in a Personal workspace is still rejected by the storage gate.

Tests: 11 new (SeriesImportTests, SeriesBasicsEditTests). Rollback is only partly proved: EF InMemory has no real transactions.
<!-- SECTION:FINAL_SUMMARY:END -->
