---
id: TASK-26.6
title: '[UI chung] SUI-06. Thay markup lặp nhỏ trong role views bằng primitive'
status: In Progress
assignee: []
created_date: '2026-12-03T04:10:09Z'
updated_date: '2026-12-05T09:03:04Z'
labels:
  - frontend
  - SUI
dependencies:
  - TASK-26.2
  - TASK-26.3
  - TASK-26.4
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
parent_task_id: TASK-26
priority: medium
type: enhancement
ordinal: 152000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Role views tự dựng lại các mẩu nhỏ đã có primitive: 18 chỗ tự tính chữ cái đầu (có AvatarInitials/extractInitials), ~12 thanh tiến độ (có ProgressBar), 15 ô tìm kiếm (có SearchInput), 179 spinner, 42 skeleton, ~60 empty state, 67 pill + 5 badge cục bộ. Vị trí cụ thể ở plan 13 §2 (P3–P6, P11–P13). Làm theo role, mỗi commit ≤10 file; ô tìm kiếm trên sidebar Artist phải dùng token `--sb-*`, không đè class lên `.pf-sidebar`. Cần SUI-02 (Badge), SUI-03 (EmptyState/Skeleton), SUI-04 (Spinner) xong trước.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Avatar người dùng không còn tự tính chữ cái đầu ngoài extractInitials; hình tạm 1 chữ của SpeakerAvatar, ảnh nhỏ mục Bible và biểu tượng workspace giữ nguyên (Lead chốt 2026-12-05)
- [ ] #2 Thanh tiến độ, ô tìm kiếm, spinner, skeleton, empty state, pill trạng thái trong roles/* và shared/features dùng primitive tương ứng
- [ ] #3 Giao diện và hành vi màn hình không đổi ngoài chuẩn hoá cỡ/màu
- [ ] #4 Theme sidebar (paper, ink, ocean, plum) vẫn đúng ở thanh Artist
- [ ] #5 Test của từng view bị sửa và typecheck xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đối chiếu code trungkien 2026-12-05 (session khác làm, đã merge, chưa push). Role đã thay spinner/skeleton/progress/search/badge/avatar bằng primitive: producer `14f8676c`, editor `a9e19a27`, writer `3922d56e`, artist `dfbc1695`, admin `23238f46`, reader `b356264f`, publisher `6b00e146` + `33637dc7` (merge `bd619897`). `<Spinner>` đang dùng 68 chỗ.

Còn lại (đếm Loader2 animate-spin ngoài shared/ui, không tính test): shared/features 89, guest 6, shared/views 4, shared/components 4, editor 3, writer 3, app 3, artist 2; letterer, admin, producer, publisher, reader = 0. Phần lớn còn lại nằm ở shared/features → làm theo feature (task-board, collaboration, series-bible, production...). AC chưa tick: cần kiểm từng mục (initials, empty state, pill) trên phần còn lại.

2026-12-05 shared/features (merge FE `dbf74c6f` vào trungkien, chưa push): 86 spinner Loader2 → `Spinner` (4 commit `b1d2f7ac`, `910b451c`, `96ebc6bb`, `bd6c15bd`); 6 thanh tiến độ (WorkspaceView, AiImageUsagePanel) → `ProgressBar`, 4 skeleton tự dựng (NeedsYouPanel, SeriesCompactList) → `Skeleton` (`f1b8f1f3`); `SearchInput` thêm optional `size='sm'` (default giữ nguyên) và dùng cho TaskBoardFilters, BibleGlossaryPanel, SeriesBibleView (`78458339`). Typecheck xanh; test 25+6+7 file xanh (4 ca BibleEntityDetailModal đỏ khi chạy chung 25 file, chạy riêng 44/44 xanh — flaky do tải).

Còn trong shared/features: `production/ReadTab.tsx` 3 spinner (bỏ ra vì session khác đang sửa file, làm sau khi họ commit). Chưa làm: empty state và pill trạng thái tự dựng; 3 chữ cái đầu một ký tự (SpeakerAvatar, BibleEntityDetailModal thumbnail, WorkspaceOverview) là monogram 1 chữ chứ không phải avatar người — cần Lead chốt có đổi sang extractInitials (2 chữ) không. Ngoài shared/features còn spinner: guest 6, shared/views 4, shared/components 4, editor 3, writer 3, app 3, artist 2.

Lead chốt 2026-12-05: giữ hình tạm 1 chữ (SpeakerAvatar, ảnh nhỏ BibleEntityDetailModal, biểu tượng WorkspaceOverview) vì là tên nhân vật/đồ vật/studio, không phải avatar người dùng; AC #1 sửa theo.

2026-12-05 shared/features đợt 2 (merge FE `94fd879d` vào trungkien, chưa push): 32 pill trạng thái tự dựng → `Badge` theo tone (ai-agents, chapter-reader, collaboration, lettering, script-review `453fc688`; series-bible `2aec7bd5`); 4 empty state → `EmptyState` (DependencyGraphModal, TaskGridBoard, WorkspaceView, ChapterProvenanceModal) cùng pill ở 2 file sau (`1b627ebf`); `production/ReadTab.tsx` 3 spinner → `Spinner` (`9e15b1bb`). shared/features không còn Loader2 animate-spin. Test BibleEntityDetailModal: sửa ca workbench WRITER/LETTERER chờ `findByText` danh sách chương thay vì đọc ngay (đua với lần render đầu, lộ ra khi đổi sang Badge); 44/44 xanh, 11 file test liên quan xanh, typecheck xanh sau merge.

Giữ nguyên có chủ ý (không phải pill trạng thái/empty state): ô số tròn (AddRevisionModal, BibleEntityDetailModal), chip đếm (AiAssistPanel, SeriesBibleView, ProducerBibleLayout), tag metadata vuông (AiImageDraftsSection, AiVersionGraphModal, SeriesBibleView), dòng 'chưa có X' một dòng trong danh sách. Còn lại cho AC #2: spinner ngoài shared/features (guest 6, shared/views 4, shared/components 4, editor 3, writer 3, app 3, artist 2) và rà empty state/pill trong roles/*.
<!-- SECTION:NOTES:END -->
