---
id: TASK-13.4
title: >-
  [Landing] landing-p3. Polish Catalog / Series detail / Chapter reader theo
  token landing mới
status: Done
assignee: []
created_date: '2026-11-30T17:57:03Z'
updated_date: '2026-12-05T08:56:28Z'
labels:
  - fe
  - reader
  - hallmark
dependencies:
  - TASK-13.2
parent_task_id: TASK-13
priority: low
type: enhancement
ordinal: 238000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan §4 P3. src/roles/reader: 2 eyebrow trước h1, 4 nhãn chữ hoa, 37 màu literal, 3 transition-all. Không đổi bố cục reader (đã redesign ở 69b10ea0), chỉ đồng bộ token/bo góc/bóng với landing mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 sloplint gate 10a/48/54/67 = 0 trên src/roles/reader
- [ ] #2 Ảnh trước/sau trong .hallmark/compare.html
- [ ] #3 Test reader liên quan (SeriesDetailView, ReaderChapterView, PublicPreviewView) xanh
<!-- AC:END -->
