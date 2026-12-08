---
id: TASK-41.4
title: >-
  [Bible] ERA-FE-P. [FE] Producer: danh sách thời kỳ chương cần, kèm trạng thái,
  ở Tiền sản xuất
status: Done
assignee: []
created_date: '2026-12-04T05:09:33Z'
updated_date: '2026-12-05T09:01:39Z'
labels:
  - fe
  - producer
  - era
  - executor:agy
dependencies: []
references:
  - >-
    panelforge-fe/src/roles/producer/views/chapter-production/PreProductionTab.tsx
  - panelforge-fe/src/services/chapterCast.service.ts
  - >-
    panelforge-fe/src/shared/features/production-workspace/useChapterProductionHub.ts
documentation:
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - D:/FPT-STUDY/10_FALL-2026/SEP490/.agy-briefs/era-fe-p.md
parent_task_id: TASK-41
priority: medium
type: feature
ordinal: 330000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Executor: agy (FE hẹp; orchestrator chạy typecheck, i18n và commit). Không cần chờ BE: dữ liệu đã có ở `GET /api/chapters/{chapterId}/cast` (`chapterCastService.getChapterCast`): mỗi `entities[]` có `name`, `isCrowd`, `boundRevision { variantLabel, versionNumber, status, isCanonLocked }`, `chosenByWriter`, `inheritedFromChapterNumber`, `panelRevisions[] { pageNumber, panelNumber, variantLabel, versionNumber, status, isCanonLocked }`; `gate.canStart` và `gate.blockers`.

Vì sao: Tab Tiền sản xuất của Producer chỉ có một dòng "Series Bible" với chip đạt/chưa và nút "Xem Bible"; Producer không biết chương cần thời kỳ nào, cái nào còn chờ Artist hay chờ Editor, nên không biết đợi ai trước khi Bắt đầu sản xuất. Producer chỉ đọc (Q19), không đổi thời kỳ.

Giao diện tối giản (Q40): dưới dòng Series Bible của `PreProductionTab`, một bảng gọn (không thẻ rời) chỉ gồm thực thể hình ảnh không phải Quần chúng: Tên · Thời kỳ v{n} · Nguồn ("Writer chọn" / "Kế thừa Ch N" / "Trang p · Panel q" cho bản theo Panel, mỗi bản theo Panel là một dòng) · chip trạng thái (Nháp – chờ Artist vẽ / Đã nộp – chờ Editor khoá / Vẽ lại / Đã khoá). Dòng chưa khoá lên đầu. Tiêu đề bảng: "Thời kỳ chương cần (đã khoá x/y)". Nút Bắt đầu sản xuất giữ nguyên điều kiện `readiness.canStartProduction` (BE Gate 1 là nguồn đúng). Chương đã bắt đầu sản xuất thì không hiện bảng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tab Tiền sản xuất hiện bảng thời kỳ chương cần, mỗi bản của chương và mỗi bản theo Panel một dòng, bỏ Quần chúng
- [x] #2 Mỗi dòng có nguồn và chip trạng thái đúng màu ngữ nghĩa; dòng chưa khoá xếp trước; tiêu đề đếm đã khoá x/y
- [x] #3 Producer không có thao tác đổi thời kỳ nào; nút Bắt đầu sản xuất vẫn chỉ bật theo readiness.canStartProduction
- [x] #4 Chương đã bắt đầu sản xuất không hiện bảng
- [x] #5 Chuỗi giao diện đủ vi/en; có vitest cho xếp thứ tự, đếm x/y và dòng theo Panel
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05: merged into FE trungkien 1e6cd970 (Producer era list with status in pre-production). Local only, not pushed.
<!-- SECTION:NOTES:END -->
