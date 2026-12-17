---
id: TASK-94.6
title: >-
  VER-1..4. [BE+FE] Nguồn phiên bản, góp ý theo bản, lịch sử bản gửi, khôi phục
  giữ góp ý
status: Done
assignee: []
created_date: '2026-12-17T07:22:52Z'
updated_date: '2026-12-17T07:49:26Z'
labels: []
milestone: m-0
dependencies: []
parent_task_id: TASK-94
priority: high
type: feature
ordinal: 588000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bổ sung cho SCR-23 (spec §15.3).
- VER-1: ScriptVersion.Source (Save, Restore, Import) kèm nhãn "Nhập từ nguyên tác" và "Khôi phục từ vN".
- VER-2: mỗi bản hiện số góp ý mở trên bản và số góp ý đã sửa trong bản; bấm vào để xem.
- VER-3: Producer và Editor xem lịch sử gồm các bản đã gửi duyệt, so sánh hai bản gửi liên tiếp.
- VER-4: khôi phục không mở lại góp ý đã đóng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Migration thêm Source, bản cũ là Save; khôi phục ghi Restore và bản nguồn
- [x] #2 API lịch sử trả Source, bản nguồn khôi phục, số góp ý mở và đã sửa theo bản
- [x] #3 Producer, Editor thấy các bản đã gửi và so sánh hai bản gửi liên tiếp
- [x] #4 Khôi phục không đổi trạng thái góp ý, có test
- [x] #5 FE hiện nhãn nguồn và số góp ý, chuỗi song ngữ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17: worker started in panelforge-agent-p1-ver (feature/p1-ver-be, feature/p1-ver-fe).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merged into trungkien: BE 9cfdf8be (a40ca3c7, migration AddScriptVersionSource), FE c9e4d632 (549367af).
- ScriptVersion.Source (Save, Restore, Import) and RestoredFromVersionId.
- The history API returns source, restoredFromVersionNumber, openCommentCount and resolvedCommentCount.
- The writer's history drawer shows the source badges and the comment counts; clicking a count filters the comments panel.
- The reviewer's version picker shows the source.
- VER-3 was already covered by ScriptReviewGrant and SubmittedScriptReview.
- VER-4 has a test: Restore_CreatesRestoreVersion_AndKeepsCommentsOnTheirVersions.
- Not done: the reviewer screen does not show comment counts per version.
<!-- SECTION:FINAL_SUMMARY:END -->
