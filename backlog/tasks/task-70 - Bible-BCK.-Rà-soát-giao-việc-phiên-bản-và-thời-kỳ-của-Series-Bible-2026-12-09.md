---
id: TASK-70
title: >-
  [Bible] BCK. Rà soát giao việc, phiên bản và thời kỳ của Series Bible
  (2026-12-09)
status: Done
assignee:
  - '@claude'
created_date: '2026-12-09T06:07:31Z'
updated_date: '2026-12-09T06:08:05Z'
labels:
  - bible
  - era
  - qa
dependencies: []
references:
  - TASK-41
  - TASK-41.6
  - TASK-44
documentation:
  - panelforge-hub/docs/note/plans/02_BIBLE_PLAN.md
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
modified_files:
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Commands/CancelReplacementRevision/CancelReplacementRevisionCommand.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Common/BibleNotifications.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Queries/GetBibleWorkCells/GetBibleWorkCellsQuery.cs
  - panelforge-fe/src/shared/features/series-bible/BibleEntityDetailModal.tsx
  - panelforge-fe/src/shared/features/series-bible/SeriesBibleView.tsx
priority: medium
type: bug
ordinal: 434000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu (2026-12-09) rà lại logic giao việc Series Bible sau TASK-41 (thời kỳ) và TASK-44 (ô việc, giao người vẽ): ai nhận việc ở trạng thái nào, revision append-only, chống ghi đè đồng thời, thời kỳ áp cho chương và Gate 1, giao lại/huỷ giữ lịch sử, thông báo và ô việc khớp giữa 4 vai. Lỗi rõ ràng sửa ngay; điểm cần đổi nghiệp vụ chuyển sang task quyết định riêng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có báo cáo rà soát BE và FE theo mức độ, kèm bằng chứng file:line
- [x] #2 Huỷ bản thay thế đang được Panel dùng không còn lỗi 500; Panel quay về bản bị thay
- [x] #3 Thời kỳ mới của mục đã giao người vẽ chỉ báo cho người được giao
- [x] #4 Ô Chờ khoá Canon tính cả trường hợp Editor tự khoá Model Sheet AI như lệnh khoá cho phép
- [x] #5 Series bật AllowSoloCreatorReview thì Editor thấy nút khoá Canon cho concept mình nộp
- [x] #6 Mỗi lỗi sửa có test; test Bible + Consistency BE xanh; đã merge local vào trungkien, không push
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Rà soát 2026-12-09 (đọc code trungkien BE + FE, không chạy app trên trình duyệt).

Đã kiểm, khớp spec:
- Quyền theo vai ở mọi endpoint BibleController: tạo/sửa/thay/huỷ/xoá bản và đổi bản chương chỉ Writer; nộp concept chỉ Artist; khoá Canon và giao người vẽ chỉ Editor; vẽ lại Producer+Writer+Editor (Q20/Q22). Handler kiểm lại HasSeriesRoleAsync.
- Append-only: chỉ xoá bản nháp chưa có lịch sử duyệt; bản khoá không sửa, đổi phải supersede; giao/bỏ giao ghi AuditLog BIBLE_DESIGN_ASSIGNED/UNASSIGNED.
- Ghi đồng thời: xmin là concurrency token trên bible_entries và bible_entry_revisions, ConcurrencyConflictFilter trả 409; nộp concept có ExpectedVersionNumber; khoá theo conceptEventId cũ trả 409.
- Thời kỳ: Gate 1 (ChapterCastGate.EvaluateStartAsync) chặn bản chương và bản theo Panel chưa CanonLocked; chương đã từng Frozen không bị kế thừa lại (ChapterCastInheritanceResolver); tạo/đổi thời kỳ cho chương Frozen trả 409 (Q32/Q40-4).
- FE PreProductionTab hiện nguyên lý do blockers từ API.

Đã sửa (BE 23faab0b, merge 1d9e203b; FE 2b58fa07, merge 8a6a3239, trên trungkien, chưa push):
1. Cao: huỷ bản thay thế đang được Panel dùng làm bản riêng → khoá ngoại Restrict panel_bible_variants.revision_id làm SaveChanges lỗi 500. Nay Panel quay về bản bị thay. Test CancelReplacementRevision_UsedAsPanelVariant_MovesPanelBackToReplacedRevision.
2. TB: Writer tạo thời kỳ mới cho mục đã giao người vẽ → báo cho mọi Artist, nhưng chỉ người được giao có ô việc và nộp được (403). Nay chỉ báo người được giao. Test NewVariant_EntryAssignedToArtist_NotifiesOnlyAssignee.
3. TB: Editor dùng Model Sheet AI (Series bật AI) được tự khoá (ConfirmBibleEntryRevision, plan 19) nhưng ô EditorLock coi là không phải việc của Editor đó; Series một Editor thì không ai thấy. Nay ô dùng cùng điều kiện. Test EditorWhoUsedAiModelSheet_OwnsEditorLock_LikeConfirmCanonAllows.
4. TB: FE ẩn nút khoá Canon khi Editor tự nộp concept kể cả khi Series bật AllowSoloCreatorReview (spec bước 3 cho phép). Vitest mới trong BibleEntityDetailModal.test.tsx.

Kiểm chứng: dotnet test filter Application.Bible|Application.Consistency 255/255 trong sandbox; cây merge trùng sandbox. Vitest BibleEntityDetailModal + SeriesBibleView: test mới qua, 2 test cũ hỏng sẵn ('Các era / biến thể của nhân vật' không còn trong source sau đổi chữ). typecheck xanh. i18n:check báo key thiếu production.cast.syncedDrawerChanges ở ScriptRightBiblePanel.tsx (có sẵn trên trungkien, không thuộc task này).

Điểm cần Kiên quyết: TASK-71.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Rà soát giao việc, phiên bản và thời kỳ Series Bible. Phần lõi khớp spec (quyền theo vai, append-only, 409 khi ghi chồng, Gate 1 theo chương + Panel, giữ bản cho chương đã chốt). Sửa 4 lỗi kèm test: huỷ bản thay thế đang dùng ở Panel lỗi 500; thông báo thời kỳ mới gửi cả Artist không được giao; ô Chờ khoá Canon lệch luật tự khoá Model Sheet AI; FE ẩn nút khoá Canon cho Series tác giả solo. BE 23faab0b / FE 2b58fa07, merge local trungkien, chưa push. Câu hỏi nghiệp vụ còn lại ở TASK-71.
<!-- SECTION:FINAL_SUMMARY:END -->
